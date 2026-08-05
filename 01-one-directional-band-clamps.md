# When a safety band can only widen: one-directional clamps as an unbounded fee vector

*A bug class writeup. Generic pseudo-code throughout; no specific protocol is described.*

## The pattern

An oracle-anchored AMM wants to accept quotes from a source it has not reviewed. The standard
argument for why this is safe goes:

> The provider clamps every quote into a reference band derived from a trusted anchor feed.
> An unreviewed source therefore cannot push the price outside the band, so the source code
> does not need to be audited.

The implementation of that clamp is usually two lines:

```solidity
bidOut = Math.min(refBid, customBid);
askOut = Math.max(refAsk, customAsk);
require(bidOut != 0 && bidOut < askOut);
```

Read it carefully. `min` on the bid and `max` on the ask can only move the quote **outward**.
The clamp does not confine the quote inside the band. It guarantees the quote is *at least as
wide as* the band, and nothing else. A source returning `(refBid / K, refAsk * K)` passes every
check for arbitrarily large `K`.

The intuition behind writing it this way is sound as far as it goes: a wider quote is a more
conservative quote, so widening is the safe direction. That holds for a quote consumed as a
**price**. It is false for a quote consumed as a **spread**.

## Why the direction of safety flips

Downstream, an AMM that quotes two-sided prices typically derives its spread fee from the
quote width:

```solidity
mid     = sqrt(bid * ask);
baseFee = ceilDiv(ask * ONE, mid) - ONE;
```

The fee *is* the half-width. So an unbounded widening is an unbounded fee, not a conservative
quote. If the fee variable carries a documented assumption — a comment saying `baseFee` is
assumed `<= ONE` is common — check whether anything enforces it. Frequently nothing does,
because the enforcement was believed to live upstream in the clamp.

This is the whole finding in one sentence: **a bound that constrains one consumer correctly can
be the wrong bound entirely for a second consumer that reads the same value under a different
interpretation.** The clamp author was thinking about price. The fee formula reads width.

## The property that makes it invisible

The reason this survives review is that it defeats every guard in the oracle layer at once, and
it does so structurally rather than by racing them.

Scale the bid down by `K` and the ask up by `K`. Then:

```
sqrt((mid/K) * (mid*K)) == mid
```

The geometric mid is **unchanged**. Consequently:

- **Staleness checks** — they guard the anchor feed. The anchor is honest and untouched; the
  manipulation happens strictly downstream of it, inside the source quote.
- **Deviation guards** — they compare a reported mid against a reference mid. The mid did not
  move.
- **Per-swap drift caps** — they bound how far the mid may move per swap. The mid did not move.

Every mitigation named in the design docs operates on the mid, and the attack is a pure
width manipulation that holds the mid constant. There is no timing window to close and no
value to tighten. The guards are not weak here; they are looking at the wrong quantity.

When auditing this class, the useful question is not "is there a deviation guard?" but
**"what dimension of the quote does each guard actually constrain, and is any dimension
unconstrained?"** A two-sided quote has two degrees of freedom. If every guard watches the
first moment, the second is free.

## Second-order: the mid convention disagreement

The same widening tends to break a second component, and this part is the more interesting
half of the class.

Risk modules that sit alongside the pool — stop-loss extensions, watermark trackers, LP value
accounting — need a scalar price and often compute it as the **arithmetic** mean:

```solidity
mid = (bid + ask) / 2;
```

while the pool prices at the **geometric** mean. For an honest symmetric band the two agree
exactly: the arithmetic mean of `mid*(1-h)` and `mid*(1+h)` is `mid`. So the convention is not
a bug on its own terms, and reviewing that module in isolation finds nothing. The symmetry it
depends on is established somewhere else entirely — in the clamp.

Under `bid = mid/K, ask = mid*K`:

| Convention | Value | Who reads it |
| --- | --- | --- |
| Geometric | `mid` (unchanged) | pool, deviation guards |
| Arithmetic | `≈ mid*K/2` | risk module |

The two components now disagree by a factor of `K/2` while looking at the same quote. If the
risk module ratchets a high-water mark from its inflated view, restoring the honest source
leaves the true metric far below the watermark's drawdown threshold, and the module reverts
legitimate activity — converting a fee attack into a liveness outage with no further attacker
spend.

Worth checking on any decay-based recovery: whether the decay is linear in time-since-last-touch
and whether a touch persists the decayed value and restarts the clock. If both hold, the rule is
linear when the position is left alone but becomes **multiplicative** under regular traffic.
A poisoned value that would clear in weeks if untouched can take hundreds of days under normal
usage — and an attacker can force the slow regime with one dust interaction per day. Measure the
recovery horizon in a test rather than reasoning about it from the formula; the two answers
differ by an order of magnitude and the intuitive one is wrong.

## Detection checklist

Reusable questions for any oracle-anchored pricing surface:

1. **Direction of every clamp.** For each `min`/`max` applied to a bound, write down which
   direction it permits. A clamp that only widens is not a containment; it is a floor on width.
2. **Every consumer of the clamped value.** List them. A bound that is correct for a price
   consumer may be meaningless for a fee, collateral-factor, or liquidation-threshold consumer
   reading the same number.
3. **Documented assumptions with no enforcement.** Grep for comments of the form "assumes
   `X <= Y`". Then check whether any code enforces it. Assumptions frequently migrate into
   comments when the enforcement was believed to live upstream.
4. **Guards versus degrees of freedom.** A two-sided quote has two. Confirm each is constrained,
   not just the first moment.
5. **Cross-component price conventions.** Where two modules derive a scalar from the same pair,
   check whether they use the same mean. Agreement that depends on symmetry is agreement that
   depends on the clamp.
6. **Named mitigations that do not exist.** Design docs list defenses that were planned,
   renamed, or removed. Grep the deployed contract set for the term before crediting it. Stale
   test names and build artifacts are not implementations.
7. **Parameters exempted from bounds by an argument.** When a factory declines to bound a
   parameter and the comment explains why, that comment is a load-bearing claim. If the claim is
   the invariant you are testing, the exemption is a second delivery path for the same bug.

## Fix

Confine the quote inside the band rather than outside it, so the clamp bounds how wrong a
source can be in both directions:

```solidity
bidOut = Math.max(refBid, Math.min(customBid, refAsk));
askOut = Math.min(refAsk, Math.max(customAsk, refBid));
```

If quoting wider than the band must stay permitted for legitimate reasons, then bound the width
explicitly — cap `askOut / bidOut` against the reference ratio by a documented factor — and
independently enforce the fee bound at the point of consumption. Upstream containment and
downstream validation are not redundant here: they are two different invariants that happened to
be conflated because one value served two purposes.

## Takeaway

The failure is not a missing check. Every check the designers named was present and working.
The failure is that a single value crossed a component boundary and changed meaning on the way —
from *price*, where wider is conservative, to *spread*, where wider is expensive. The clamp was
audited against the first meaning and deployed against both.

Look for values that cross boundaries. Ask what each side thinks the value is.
