# `msg.sender` is not a user: identity gates in callback-based architectures

*A bug class writeup. Generic pseudo-code throughout; no specific protocol is described.*

## The pattern

A pool ships an optional extension that restricts who may trade — a compliance or curation
control, configured per pool, with per-address setters and events. The check is the obvious one:

```solidity
function beforeSwap(address sender, ...) external {
    if (!allowAll[pool] && !allowed[pool][sender]) revert NotAllowed();
}
```

and the pool supplies `sender` from its own `msg.sender`:

```solidity
_beforeSwap(msg.sender, recipient, ...);
```

Now look at how the same pool collects payment. Flash-accounting designs do not pull funds up
front; they call back into the caller and check the balance afterwards:

```solidity
ISwapCallback(msg.sender).swapCallback(amount0Delta, amount1Delta, data);
```

That callback returns `void`, so the compiler emits an `extcodesize` check on `msg.sender`
before the call. **An EOA reverts there, unconditionally, before any balance or allowlist logic
can matter.**

Which means `msg.sender` at the pool is not "usually a router". It is *never* an end user. The
architecture guarantees it. The gate is reading an address that structurally cannot be the party
it is named after.

## Why this is stronger than "bypassable"

The interesting property is not that the control can be evaded. It is that **no configuration
implements the intended semantics**. Enumerate the admin's options:

| Configuration | Result |
| --- | --- |
| Allowlist the production router | Every user of that router passes. The control is inert. |
| Allowlist only end-user addresses | Nothing routable is allowlisted; the pool is unusable through its official interface. |
| Allowlist nothing | Same. |

There is no third setting. The control is not misconfigured, and it is not weak — it is
inoperative in every reachable state, while appearing configured, accepting setter calls, and
emitting exactly the events an operator would look for to confirm it is working.

That distinction matters when you write the report. "An admin could misconfigure this" is a
finding reviewers discount. "There exists no configuration in which this does what its name,
natspec, and setters all describe" is not a configuration issue at all.

## The sibling test

The fastest way to confirm this class — and the strongest evidence to include — is to find the
sibling.

Deposit-side and swap-side allowlists in the same codebase are usually structurally identical:
same storage layout, same setter shape, same revert. They differ in one expression, the identity
they read. The deposit-side one typically gates on `owner` — the position owner — which the
periphery forwards faithfully and which is invariant across routing hops. That one works.

So the bug is not a missing check. It is a **missing concept**: the swap path has no
`owner`-equivalent in its signature. `recipient` is arbitrary caller-supplied input and is the
router itself on intermediate hops. There is nowhere correct to point the check, so the author
pointed it at the only address available.

When two near-identical components differ only in which identity they read, and one identity is
routing-invariant while the other is the immediate caller, you have the finding. Look for the
pair.

## Enumerate every channel, then kill each one

This is the part that turns a suspicion into a report. Before claiming no configuration works,
prove no channel could carry the true initiator. For each candidate, answer two questions:
**is it present**, and **is it authenticated**.

- **Arbitrary `extensionData` / hook data forwarded from the caller.** Present, but forwarded
  verbatim from caller calldata. An attacker encodes an allowlisted address and passes the gate.
  Unauthenticated data is not identity — and check whether the extension even reads it, because
  often it does not.
- **`recipient`.** Arbitrary user input. On multi-hop routes it is the router itself.
- **Callback data.** Usually empty on one path and carrying no address field on the other.
- **The router's own record of the payer.** This one is the trap. The payer frequently *is*
  tracked correctly — in the router's transient storage, read back inside the router's own
  callback. It exists, it is authenticated, and it is never communicated to the pool or its
  extensions. Finding it is not a refutation; confirm where it is read.

The failure mode to avoid here is stopping at the first plausible channel and assuming an
integrator could wire it up. Caller-controlled calldata reaching a trust decision is not a
configuration you are missing. It is the bug restated.

## The test blindspot that hides it

Check how the shipped tests exercise the control. In this class they invariably call the pool
directly, from a test EOA or a minimal mock, and assert the gate rejects a non-allowlisted
address. Those tests pass and they test something real.

They also test the one path that cannot exist in production — the path the callback's
`extcodesize` check forbids. **No shipped test exercises the router and the allowlist together.**

Generalize the heuristic: when a component's unit tests bypass the production entry path, the
integration-level authorization behaviour is untested by construction, and green tests are
evidence about the mock rather than about the system. Ask of any auth test: *can the caller in
this test reach this function in production?*

## Detection checklist

1. **Trace `msg.sender` to a real actor.** At every trust decision, name the address concretely.
   If the architecture forces a contract in between — callbacks, flash accounting, permit
   relays, account abstraction, multicall aggregators — `msg.sender` is an intermediary, always.
2. **Callbacks with `void` return type.** They compile to an `extcodesize` check that excludes
   EOAs. That is an architectural constraint on who may ever be the direct caller, not a detail.
3. **Name versus expression.** When natspec, setters, and events all say "trader"/"user"/"swapper"
   and the expression says `msg.sender`, the gap is the finding.
4. **Find the sibling.** Two extensions of the same shape reading different identities. One is
   routing-invariant; one is not.
5. **Enumerate the configuration space, not just the default.** State whether *any* setting
   implements the documented semantics. If none does, say so — it is a much stronger claim.
6. **Routing-invariant identity in the interface.** Does the function signature even have a place
   to put the initiator? If not, no amount of periphery work fixes it.
7. **Controls that fail open while looking configured.** Setters accept calls, events fire,
   getters return the expected state. An operator has no signal. That is worse than an absent
   control, and it belongs in the impact section.

## Fix

The swap path needs a routing-invariant identity, mirroring what the liquidity path already has.
Two options, and they are not equivalent:

1. **Add an explicit `swapper` / `onBehalfOf` argument** to the swap interface, populated by the
   router with its own `msg.sender`, and gate on that. This preserves the extension's stated
   semantics. It makes the router *trusted for attribution* — which is not a new trust
   assumption if the liquidity path already trusts the periphery to forward the position owner
   the same way. Say that explicitly in the recommendation; it is what makes the fix acceptable
   rather than a new attack surface.
2. **Gate on `recipient` instead.** Cheap, no interface change, and it constrains where funds
   land rather than who initiates. That is a different control from the one advertised. Only
   propose it alongside a documentation change.

What should not ship is the current form, which silently gates intermediaries while every piece
of surrounding documentation describes traders.

## Takeaway

The check was present, correct in isolation, tested, and pointed at the wrong address — because
the right address does not exist in the function's signature.

Access control bugs in mature codebases are rarely a missing `require`. They are a check reading
an identity that some layer above has already replaced. Follow the identity from the human to
the trust decision and name every hop. Wherever the identity is reconstructed rather than
forwarded, the reconstruction is the vulnerability.
