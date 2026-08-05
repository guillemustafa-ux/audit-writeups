# Atomic is not exclusive: transient router balances under arbitrary-code hooks

*A bug class writeup. Generic pseudo-code throughout; no specific protocol is described.*

## The pattern

A periphery router accepts native ETH, holds the caller's `msg.value` for the duration of a
`multicall`, and expects the caller to append a recovery step:

```solidity
router.multicall{value: V}([exactOutputSingle(...), refundETH()]);
```

The recovery helper is the familiar one:

```solidity
function refundETH() external payable {
    uint256 balance = address(this).balance;
    if (balance > 0) _transferETH(msg.sender, balance);
}
```

Permissionless, balance-based, pays `msg.sender`, silent at zero. `sweepToken` and `unwrapWETH9`
have the same shape. This is a widely copied periphery pattern and it is not a bug on its own.

Now add the other half. The pool invokes optional extensions through a raw call to an arbitrary
address:

```solidity
(bool ok, bytes memory ret) = extension.call(data);
if (selectorOf(ret) != expected) revert InvalidExtensionResponse();
```

The only constraint on the callee is that it returns the right four bytes. Pool creation is
permissionless, extension addresses are checked for non-zero and uniqueness but never
type-checked, and the `afterSwap` hook fires **after** the router has already paid.

So at the instant attacker-authored code runs: the swap is settled, and the router is still
holding the victim's residue. The extension calls `router.refundETH()` and takes it.

The victim's own `refundETH()` then runs against a zero balance and returns silently. The
transaction succeeds end to end, the router finishes empty exactly as in the honest path, and no
wallet or aggregator surfaces anything.

## The defense that fails, and why

Residue on a router is routinely assessed as harmless with this argument:

> The balance is atomically recoverable in the same transaction via the documented integration
> path — `multicall` + `refundETH`. This is the standard periphery payments pattern.

Both sentences are true. The conclusion does not follow, because the argument quietly assumes the
transaction window belongs to the victim. **Atomic does not mean exclusive.** The victim's own
swap hands control to third-party code *before* the multicall reaches the recovery step. The
window is shared with whoever the protocol calls in between.

This generalizes past routers. Any reasoning of the form "unsafe state X exists only within one
transaction, and the caller cleans it up" is valid only if nothing else executes inside that
transaction. In an architecture with hooks, extensions, callbacks, or arbitrary-token transfer
semantics, something always does.

## The inherited-pattern trap

The recovery helper is safe in the codebase it was copied from. It is safe there because that
protocol's pools **never call arbitrary user-supplied contracts mid-swap**. That precondition is
nowhere in the code being copied — it is a property of the surrounding architecture, and it does
not travel with the snippet.

This is a repeatable audit move. When a component is defended by "this is the standard pattern
from X":

1. Name the property that made it safe in X.
2. Check whether that property holds here.

Battle-tested code carries its threat model implicitly. Porting the code ports the implementation
and drops the assumptions. Hook-based and extension-based architectures are precisely where the
dropped assumption tends to be *"no untrusted code executes during our flows."*

## Post-settlement hooks invert the usual reentrancy reasoning

The ordinary defense of a hook that fires after state is finalized is that reentrancy cannot
corrupt anything: the invariant is already restored, accounting is complete, so re-entering is
harmless.

That reasoning is sound about **this** contract, and it is exactly why the attack works. The
reentrancy is not aimed at the pool's invariant. It targets a *different* contract — the router —
which is mid-flow and holding funds. Post-settlement is the ideal moment for the attacker, not
the safest: the swap is complete and cannot be disturbed, so nothing reverts.

When you see a hook fire after settlement, do not stop at "the pool's state is consistent." Ask
what else is in flight. Trace the call stack upward and list every contract that is between two
of its own steps at that moment, and what each one is holding.

## Composition, not a single defect

Three decisions, each defensible in isolation:

1. A permissionless, balance-based recovery helper that pays `msg.sender`.
2. Extensions as arbitrary code, validated only by a returned selector.
3. Hooks that fire after payment settles.

None is a finding alone. Reviewers assigned to the periphery see (1) and correctly recognize a
standard pattern. Reviewers assigned to the core see (2) and (3) and correctly observe that pool
accounting is safe. The vulnerability lives on the seam, which is where scope boundaries between
reviewers usually run.

Practical consequence: after sweeping each area, spend a pass composing across areas. Take each
"safe because X" conclusion and ask whether X is guaranteed by a *different* package than the one
you concluded it in.

## Silence is part of the impact

Enumerate what an observer would see:

- The victim's transaction succeeds.
- The victim's own `refundETH()` succeeds — it no-ops at zero balance rather than reverting.
- The router ends with zero balance, identical to the honest path. Repository invariant helpers
  asserting "router is empty" pass.
- The extension returns the expected selector, so nothing reverts.

Theft that leaves the system in the same final state as correct operation is worth stating
explicitly in the report. It is the difference between a loss that gets noticed once and one that
recurs. It also means a control test is mandatory in the PoC: run the identical victim
transaction through an honest pool, assert the residue comes back and the attacker gets nothing.
That isolates the hook as the cause and preempts the reviewer's first objection.

## Overturning a prior dismissal

If the residue has already been assessed as acceptable in a previous review, the report has to
argue against a documented decision. What carries that argument:

- **Quote the prior reasoning verbatim,** then attack its premise rather than its conclusion.
  Here the premise is that the recovery step is the first thing to run after the swap.
- **Grep for the guard being credited, and report the result.** If the defense assumes a
  reentrancy guard, search the package for `nonReentrant` / `ReentrancyGuard` and state that the
  search returns nothing. A named mitigation that does not exist is stronger evidence than an
  argument about whether it would suffice.
- **Name the architectural difference from the reference implementation.** "Their pools do not
  call arbitrary contracts mid-swap; these do" is one sentence and it is the whole finding.

## State the precondition plainly

The victim must route at least one hop through an attacker-created pool. That pool is certified
by the factory's own `isPool`, the attacker controls its quoted price, and attracting
price-driven routing is the intended lever — but it remains an external condition.

Say so, in the report, in those words. Severity rubrics commonly reserve the top tier for impact
reachable *without* extensive limitations from external conditions, so an unflagged precondition
is the fastest way to have a real finding downgraded on grounds of credibility rather than
substance. Claiming the tier the precondition supports, and explaining why, reads as competence.

## Detection checklist

1. **Every contract that holds a transient balance.** Routers, adapters, settlement helpers.
   For each, list every external call that can occur while the balance is non-zero.
2. **Permissionless, balance-based helpers.** `address(this).balance` plus `msg.sender` as
   recipient plus no access control equals "whoever calls first". Ordering is the only defense,
   and ordering is attacker-influenced.
3. **Silent no-ops on zero.** A helper that returns quietly when there is nothing to move makes
   the theft invisible to the victim's own transaction.
4. **Raw `.call` to a stored address with only a selector check.** That is arbitrary code with a
   politeness requirement.
5. **Hook ordering relative to payment.** Determine whether each hook fires before or after
   settlement, and for post-settlement hooks, enumerate what is in flight elsewhere.
6. **Permissionless registration reaching a trust predicate.** If anyone can create the object
   that `isPool()` blesses, `isPool()` is not a trust boundary.
7. **Grep for the guard the design assumes.** `nonReentrant`, `ReentrancyGuard`, transient locks.
   Absence across a whole package is a reportable fact.
8. **Sibling entrypoints.** The same base contract is usually inherited by a liquidity adder or a
   second router, with the same post-settlement hook. One PoC, several affected surfaces.

## Fix

Any one of these breaks the chain; the first two are robust:

1. **Reentrancy guard on the router and every sibling inheriting the same payments base**, so no
   externally triggered call can re-enter the recovery helpers while a flow is in progress.
2. **Bind recovery to the in-flight payer** rather than to `msg.sender` — refund to the payer
   recorded in transient storage, or require that no callback context is currently active.
3. **Refund automatically at the end of each payable entrypoint**, so residue never survives
   across an external call and the caller is not responsible for appending a recovery step.

Hardening only the extension surface is not sufficient, and say so in the recommendation: the
same reentrancy is reachable from any hostile contract the router touches mid-flow, and the
permissionless extension address is one instance rather than the cause.

## Takeaway

The residue was known. It had been reviewed and consciously accepted, with a correct-sounding
argument. What the argument missed was one word: the funds were recoverable *atomically*, and
that was read as *exclusively*.

Whenever a safety argument rests on "it gets cleaned up in the same transaction", write out
everything else that executes in that transaction. In a codebase that calls arbitrary contracts,
that list is never empty.
