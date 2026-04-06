> date: 2026-04-06
> ephemaral_version: v0.1.1

We asked Claude Code to check [Cal.com](https://github.com/calcom/cal.com)'s billing code with ephemaral. It found a real division-by-zero hiding in a proration function — one that passes code review because the danger is buried under Date arithmetic. It also proved that some functions are mathematically safe for every possible input. Not "we tested a lot of values" safe. Mathematically guaranteed safe.

Here's how that played out.

## What ephemaral does

The idea is simple. You write rules about your data — things that must always be true. "A payment amount can't be negative." "Remaining credits can never exceed total credits." Then you point ephemaral at a function and ask: can this function ever break these rules?

The tool doesn't test with sample inputs. It checks every possible input, exhaustively. When it finds one that breaks a rule, it shows you the exact values. When it can't find any, it tells you the function is proven safe — for all inputs, not just the ones you thought of.

## Starting out

The agent starts by reading Cal.com's types. EventType has fields like `length`, `price`, `beforeEventBuffer`. Payment has `amount` and `fee`. The agent writes its first invariants:

```
invariant length_positive:
  eventType.length >= 1

invariant price_non_negative:
  eventType.price >= 0
```

And immediately learns something: half of these rules are already enforced by Zod schemas at the API boundary. `length >= 1` is just restating `z.number().min(1)`. Writing these invariants is not wrong, but it's not interesting either.

The real insight comes when the agent looks deeper. Zod validates what users send in. But what about values that are *computed* inside the application? A `totalSubscriptionDays` derived from two dates. A `proratedAmount` calculated by dividing. These values never pass through Zod. Nobody checks them. That's where the bugs live.

## The discovery

The agent models Cal.com's monthly proration function — the one that calculates how much to charge when a team adds seats mid-billing-cycle. Here's the core of it:

```typescript
const totalSubscriptionDays = Math.ceil(
  (subscriptionEndDate.getTime() - subscriptionStartDate.getTime()) / (1000 * 60 * 60 * 24)
);

const proratedAmount = (pricePerSeat * netSeatIncrease * remainingDays) / totalSubscriptionDays;

return {
  proratedAmount: Math.round(proratedAmount),
  remainingDays,
};
```

To model this for ephemaral, the agent strips away the Date constructors, the millisecond conversions, the `Math.ceil` wrapping. What remains is the mathematical skeleton:

```
proratedAmount = round((pricePerSeat * netSeatIncrease * remainingDays) / totalSubscriptionDays)
```

One line. Four terms. One division.

And now the question that the Date arithmetic was hiding becomes obvious: what if the denominator is zero?

The agent runs ephemaral. Back comes the answer:

```
COUNTEREXAMPLE FOUND

Parameters:
  totalSubscriptionDays = 0
  netSeatIncrease = -1
  pricePerSeat = -1

Diagnosis: UNCONSTRAINED_PARAMETER
```

The function divides by `totalSubscriptionDays`. If `subscriptionStart` equals `subscriptionEnd`, that value is zero. `Math.round(NaN)` produces `NaN`, which gets stored in the database and potentially sent to Stripe.

The agent had read this function before running the tool. It understood the math. It still missed the bug — because the *caller* checks that both dates are non-null, which makes a reviewer think "dates are validated." The missing check is that the dates must *differ*. That's three reasoning steps across two methods. ephemaral found it mechanically in one run.

## The tool drives the conversation

What happens next is the part that surprised the agent most. Instead of trying to enumerate all possible edge cases, it just fixes the one thing the counterexample pointed at and runs again.

**Round 1:** COUNTEREXAMPLE — `totalSubscriptionDays = 0`. The agent adds a guard: if `totalSubscriptionDays <= 0`, return zero. Runs again.

**Round 2:** COUNTEREXAMPLE — `remainingDays = -1`. The guard for the denominator helped, but now negative days are leaking through to the output. The agent adds another guard. Runs again.

**Round 3:** COUNTEREXAMPLE — `netSeatIncrease = -1`. One more unchecked parameter. The agent guards it. Runs again.

**VERIFIED.** No valid input can break the rules.

Each counterexample pointed at exactly one thing. The agent didn't need to think about what might go wrong — the tool told it what *does* go wrong, with the specific values that cause it.

## The other side: proof

Not everything is broken. The agent also tests Cal.com's duration conversion function — the one that converts between minutes, hours, and days using `Math.ceil`. All six non-trivial conversion paths come back VERIFIED. `Math.ceil` preserves positivity for all positive inputs: if `length >= 1`, then `ceil(length / 1440)` is still `>= 1`. The tool proved this universally, not for a handful of test cases.

It also verifies that `Math.max(0, additions - removals)` always produces a non-negative result — a guard used in seat change tracking. And using the `sum` construct, it proves that a credit balance function correctly computes `totalCreditsUsed` as the sum of individual expense log entries, and that remaining credits never exceed the total. These are structural properties that unit tests typically assume rather than verify.

When ephemaral says VERIFIED, it means: there is no input satisfying the preconditions that can make this function produce an output violating the rules. That's a different kind of confidence than "our tests pass."

## The surprise at the end

The agent writes its fix for the proration function and verification passes. Three guards, all returning `{proratedAmount: 0, remainingDays: 0}` on bad inputs. VERIFIED.

Then it reviews its own fix against Cal.com's codebase — and realizes it's wrong.

The rest of the file throws errors when it encounters invalid state. Lines 131, 133, 144, 146 — all `throw new Error(...)`. The agent's fix silently returns zero, which the caller treats as "no charge required." A corrupt subscription with `start == end` would get processed as a free proration instead of surfacing the data problem. That's worse than the original bug.

The codebase-correct fix is simpler:

```typescript
if (totalSubscriptionDays <= 0) {
  throw new Error(
    `Invalid subscription period: subscriptionStart and subscriptionEnd
     are ${totalSubscriptionDays} days apart`
  );
}
```

One guard, one throw. It matches the file's error handling pattern and surfaces the problem loudly. The other two guards (negative price, negative seat increase) are dropped — the agent proved separately that the callers already guarantee those values are valid.

The lesson: ephemaral tells you what's *safe*. You still need to know what's *right* for your codebase. Verification-correct and production-correct are not always the same thing.

## Try it on your code

Start with functions that do arithmetic on values they receive from other services or from the database — not from user input. Those are the values nobody validates. Write one invariant for the output ("this field can't be negative"). Run ephemaral. If it comes back VERIFIED, you have a proof. If it comes back with a counterexample, you have the exact values that break it.

The interesting invariants are the ones your code doesn't already check.
