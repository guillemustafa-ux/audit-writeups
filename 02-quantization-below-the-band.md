# The error the error budget cannot see: quantization upstream of a tolerance band

*A bug class writeup. Generic pseudo-code throughout; no specific protocol is described.*

## The pattern

A pricing component composes two oracle feeds into one synthetic price — `BASE/USD ÷ QUOTE/USD`
to get `BASE/QUOTE`. Feeds publish at a fixed scale, commonly 8 decimals, so the natural
implementation round-trips the ratio through that same scale:

```solidity
mid = mulDiv(mid1, 1e8, mid2);      // 8-decimal synthetic ratio
spreadBps = spreadBps1 + spreadBps2; // relative uncertainties of a ratio add
```

The second line is correct and shows the author was thinking carefully: relative uncertainties
*do* add across a ratio. That is exactly why the first line is easy to miss — the error budget
looks complete.

A reference band is then built on the result, and the band is the component's entire safety
argument. It is what bounds how wrong the quote may be:

```solidity
half   = spreadBps * ONE_BPS + minMargin;
refBid = bandEdge(mid, BPS_BASE - half, Floor);
refAsk = bandEdge(mid, BPS_BASE + half, Ceil);
```

`half` carries the two oracle spreads and a configured floor. It has no term for the
discretization introduced one line earlier, and it is applied to the truncated `mid` rather than
to the true ratio. The band does not bound that error. It inherits it.

## Why fixed-point scales fail asymmetrically

A fixed-point scale has uniform *absolute* precision and wildly non-uniform *relative*
precision. Truncating to 8 decimals costs at most one ulp — `1e-8` — regardless of magnitude. So
the relative error is:

```
relative error ≈ 1 / mid        (mid expressed in scale units)
```

which grows without bound as the ratio shrinks. At a ratio near 1 the mid is `1e8` and the error
is `1e-8` — invisible. At a ratio of `6.667e-8` the mid floors to `6`, and the relative error is
**~10%**, against a band half-width measured in basis points.

Two properties make this worse than ordinary rounding noise:

- **It is biased, not noisy.** `mulDiv` with floor rounding always truncates toward zero. The
  error never averages out across oracle updates; it re-arms on every push in the same direction.
  "Rounding error" as a mental category carries an implicit assumption of zero mean. Floor
  division does not have zero mean.
- **It moves both band edges together.** `refBid` and `refAsk` are both derived from the same
  truncated `mid`, so both shift down by the same relative epsilon. The band does not widen to
  cover fair value — it *translates* away from it. A band that is supposed to contain the true
  price stops containing it at all, while remaining a few basis points wide and looking healthy
  from the outside.

That last point is the one to internalize. A tolerance band whose center is wrong is not a
degraded safety mechanism. It is a confident wrong answer.

## The generalizable rule

**An error introduced downstream of an error budget is invisible to that error budget.**

The spread accumulation `spreadBps1 + spreadBps2` correctly models everything the component
knows about — the uncertainty of each input feed. The quantization is not an input uncertainty.
It is created by the composition step itself, after the budget was assembled, and nothing
propagates it forward.

So whenever you find a tolerance, band, deviation guard, or slippage bound, ask two questions in
this order:

1. What error sources does this bound account for?
2. What operations happen *between* those sources and the point where the bound is applied?

Anything in the second list that is not in the first is unbounded by construction. Division,
scale conversion, and truncation to a publishing decimal count are the usual occupants.

## The degenerate case is a separate failure mode

Push the ratio below one ulp and the mid floors to **zero**. The lower band edge becomes zero,
which typically trips a halt sentinel or a zero-price guard, and every quote reverts.

Worth checking explicitly, because it usually reads as a different bug than the mispricing and
gets a different severity:

- Are withdrawals gated on the same price path? If the quote path is reachable only from swap
  entrypoints, this is liveness-only and principal stays recoverable — which caps the severity.
  If redemption also reads it, the same truncation locks funds.
- Is the halt permanent or self-clearing? If the condition is a property of the pair's price
  ratio rather than of a stale feed, there is no operator action that clears it and no timeout
  that expires. The pair simply cannot be served.

Note that the zero-guard is usually *present* — `if (mid2 == 0) revert` is almost always there.
Guarding the divisor against zero is instinctive. Guarding the *result* against having truncated
to a uselessly small value is not. The check that exists gives false comfort that the class was
considered.

## Configuration blindness

Check whether any admin parameter can compensate for this, and expect the answer to be no.

Deployment envelopes are typically keyed on a single feed identifier — the base leg — because
that is what identifies the market. Nothing in the deployment path is then aware of the *quote*
leg's magnitude, which is the term that actually determines whether the ratio has enough
precision to survive the round-trip. The parameter that would need bounding is not visible to
the code that does the bounding.

This is a good general smell: when a safety parameter is keyed on one input of a two-input
operation, the second input is unconstrained.

## On "rounding always favors the protocol"

Many designs state as a blanket property that rounding is always in the protocol's favor, and
many audit scopes accordingly pre-exclude rounding findings. Read the exclusion precisely before
dropping the lead, because the well-written version of that exclusion is conditional — typically
some form of *"if rounding is not in favour of the protocol and qualifies for Medium or higher
severity, it can be considered a valid issue."*

The direction matters and here it inverts. The pool systematically sells the base asset below
fair value; the loss lands on LPs and the gain on an arbitrageur who needs no setup, no capital
at risk, and no privileged position. That is rounding against the protocol, and it is squarely
inside the conditional the exclusion leaves open.

Two things to establish before claiming it:

- **Who bears the loss.** Trader-side and LP-side losses are not the same finding, and design
  docs usually bless only one of them.
- **Whether it is replayable.** A one-shot ulp is dust. This re-arms on every oracle push, which
  is what carries a per-swap loss over the severity bar regardless of individual swap size.

## Detection checklist

1. **Every division and scale conversion between an input and a tolerance.** Each one introduces
   an error the tolerance does not model.
2. **Relative versus absolute precision.** A fixed-point scale bounds absolute error. If the
   consuming logic is relative — basis points, percentages, ratios — the two are only compatible
   in the magnitude range someone had in mind while writing it.
3. **Rounding direction and bias.** Distinguish "noisy, zero-mean" from "always toward zero".
   Only the first one averages out, and only the first one deserves the label rounding error.
4. **Band center versus band width.** A wrong center is not covered by any width. Confirm the
   band is built on the value it is meant to bound, not on a derived approximation of it.
5. **Guards on the divisor versus guards on the result.** `x != 0` on an input is not a
   minimum-precision guard on the output.
6. **The magnitude range the code was written for.** Find the doc comment or test giving the
   intended example pair. That is the range the author validated. Ask what happens three orders
   of magnitude away — the answer is usually that nobody has looked.
7. **What the deployment envelope is keyed on.** If it keys on one leg of a two-leg operation,
   the other leg is unbounded.

## Fix

Do not round-trip through the publishing scale. Form the ratio directly at the working precision
the consumer needs:

```solidity
// instead of: mid = mulDiv(mid1, 1e8, mid2); then bandEdge(mid, ...)
midX64 = mulDiv(mid1, Q64, mid2);   // full working precision, one division total
```

and apply the band edges to `midX64`. The band-edge helper is usually already converting to the
working scale with its own `mulDiv`, so this removes a division rather than adding one — the
intermediate 8-decimal value was never needed.

If the intermediate must be kept for interface reasons, add an explicit minimum-precision guard:
reject deployments or reads whose synthetic mid falls below a threshold chosen so the
quantization error can never exceed the band half-width that is meant to bound it. State the
threshold in terms of the band, not as a magic constant — that keeps the two coupled if either
changes later.

## Takeaway

The band was the safety mechanism, and the band was built on a number that had already lost the
precision it needed. Nothing in the code was unguarded in the obvious sense: the divisor was
checked, the spreads were accumulated correctly, the rounding directions on the edges were
deliberate. The gap was one step of arithmetic sitting between the error budget and the place
the budget was spent.

When you audit a tolerance, audit the path from its inputs to its application. The tolerance can
only bound what reached it.
