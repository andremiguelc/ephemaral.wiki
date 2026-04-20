> date: 2026-04-20, ephemaral_version: v0.1.4


If you've got ten minutes and a TypeScript project with a `tsconfig.json`, you can write your first invariant and watch the parser map where it applies.

## Three things you need

1. **A rule file.** Plain text with a `.aral` extension. This is the contract.
2. **Your codebase.** TypeScript, with `node_modules` installed and a `tsconfig.json` — the parser uses the TypeScript compiler API to resolve types.
3. **Two tools.** `ts-to-ephemaral` (the parser, written in TypeScript) and `ephemaral` (the verifier, a native binary).

The mental model is: you write the contract once. The parser finds every place your code produces a value of that type. The verifier checks each one against the contract.

## The rule file

Here's the payment contract used on Cal.com. Fifteen lines, three rules:

```
# Payment records created across all payment providers.
# Source: Prisma Payment model

# Payment amount must never be negative.
invariant payment_record_amount_non_negative:
  payment.amount >= 0

# Payment fee must never be negative.
invariant payment_record_fee_non_negative:
  payment.fee >= 0

# Fee cannot exceed the payment amount —
# a negative net means paying the customer.
invariant payment_record_fee_bounded:
  payment.amount >= payment.fee
```

Reading the syntax: `invariant <name>:` on one line, the condition on the next. The `payment.` prefix is the important bit. It tells the verifier these rules belong to the type `Payment`. Anywhere in the codebase where a function produces a `Payment`, these three conditions must hold on the output.

The first two rules are non-negativity. The third is more interesting — it's a *relationship* between two fields on the same record. Fees can exist, but they can never eat the entire payment. That kind of relational constraint is where the contract earns its keep; it's not the sort of thing a type system or a Zod schema can express.

The grammar is narrow. If you've seen a spreadsheet formula, you've seen most of it: comparisons, `and`/`or`, arithmetic, `sum` and `each` for collections. The full reference lives in [dsl/LANGUAGE.md](../ephemaral/dsl/LANGUAGE.md). For a first invariant, three rules in ten lines is plenty.

> **A note on drafting.** The syntax is small enough to hand-write, but a language model makes a great first-pass translator. Give it a sentence or two of business-speak — *"fees can't go negative, and they can't exceed the payment"* — and ask for `.aral` syntax. Then review by eye; with three rules, you can see the whole file at once.

## Running the parser

Point the parser at the rule file and your project's `tsconfig.json`:

```bash
npx tsx ts-to-ephemaral/src/extract.ts \
  .ephemaral/rules/payment.aral \
  --tsconfig cal.com/apps/web/tsconfig.json
```

What the parser does: reads the `.aral` to learn that the fields of interest are `amount` and `fee` on type `Payment`, walks the TypeScript AST, and finds every place in the codebase where one of those fields is being assigned on a `Payment` value.

It prints a coverage report grouped by field:

```
ephemaral extract · payment.aral → Payment

  amount
    ✓ stripepayment-PaymentService :: create
    ✓ stripepayment-PaymentService :: collectCard
    ✓ paypal-PaymentService :: create
    ✓ paypal-PaymentService :: collectCard
    ✓ alby-PaymentService :: create
    ✓ mock-payment-app-PaymentService :: create
    ✓ mock-payment-app-PaymentService :: collectCard
    ⚠ hitpay-PaymentService :: create  (1 unconstrained: __ext_parseFloat_0)

  fee
    ✓ stripepayment-PaymentService :: create
    ...
```

Sixteen assignment sites across five payment providers. One rule file. One parser run.

This is the moment when the shape of the work changes. You didn't name any of those functions in the rule file. You didn't even know that Stripe had both a `create` and a `collectCard` method that assigns `amount`. The parser found them because it was looking for the fields, not the functions.

## Reading what the parser extracted

For each assignment site the parser writes one JSON file into `.ephemaral/parsed/payment/`. The stripe `amount` site looks like this:

```json
{
  "name": "paymentData-amount",
  "inputType": "Payment",
  "inputFields": ["amount"],
  "params": [],
  "assigns": [
    { "fieldName": "amount", "value": { "field": { "name": "amount" } } }
  ]
}
```

Walking the fields:

- **`inputType`** is the type the contract is written against — `Payment`.
- **`inputFields`** is the fields on the input that this expression reads.
- **`params`** is any extra parameters the function takes that aren't fields on the input. (Stripe's assignment passes through the input amount directly, so there are none.)
- **`assigns`** is the output. Here, the output's `amount` is set to the input's `amount` — a pass-through, represented as a `field` reference.

In the TypeScript, that assignment is literally `amount: payment.amount` inside a `prisma.payment.create({ data: { ... } })` call. The parser didn't execute anything — it read the expression as a tree and wrote it down as JSON.

The `fee` site is even simpler. Stripe hard-codes the fee to zero:

```json
{ "fieldName": "fee", "value": { "lit": 0 } }
```

This JSON file is the handoff to the verifier. Everything before it is parsing — inspectable, but unproved. Everything after it is formally verified in Lean 4. If the JSON looks right, the answer the verifier gives you is trustworthy.

## Running the verifier

Ask the verifier whether this assignment can ever break the rules:

```bash
ephemaral \
  .ephemaral/parsed/payment/stripepayment-PaymentService-715b8bcc-amount.aral-fn.json \
  .ephemaral/rules/payment.aral
```

The answer:

```
VERIFIED

Function: paymentData-amount
No valid input can make this function break the rules below.

Rules checked:
  payment_record_amount_non_negative
  payment_record_fee_bounded
```

The reasoning is short: if the *input* `amount` is non-negative (because the rule says so) and the *output* `amount` equals the input `amount`, then the output `amount` is non-negative too. The pass-through preserves the contract.

Across all sixteen sites, fifteen came back `VERIFIED`. Each provider's `create` and `collectCard` methods either pass the amount through directly or set the fee to zero. The contract holds in every case.

## The one site that didn't verify

That leaves HitPay's `amount` assignment — the one the parser marked with `⚠`. In the source it looks something like:

```typescript
amount: parseFloat(response.amount)
```

The parser doesn't model `parseFloat`. Instead of giving up, it emits a free variable with a readable name — `__ext_parseFloat_0` — and keeps going. The verifier then asks: *if this value could be literally anything, does the rule still hold?* It cannot, because `parseFloat` could return `-1` or `NaN`, and the rule says the output amount must be `>= 0`. So the verifier reports `UNCONSTRAINED_PARAMETER` and names the gap.

This is worth sitting with for a second. `__ext_parseFloat_0` is not a bug report. It's a map marker. It's saying: "your code trusts whatever `parseFloat` returns here — do you?" In HitPay's case, the value comes from an external API response, and the real question is whether you want to add a validation step, extract the API call's response schema into another invariant, or leave it as an acknowledged trust boundary.

> **A note on gaps.** This is another good moment for the language model in the loop. Paste the readable gap name and the surrounding code, and ask: *"should I extract coverage upstream or is this trust boundary intentional?"* The answer is usually closer to "that's an intentional edge" than to "fix the bug," but the rule makes you decide explicitly.

## What this unlocks

Fifteen lines of rules, sixteen assignment sites discovered automatically, fifteen proved safe across five different payment providers. No test suite. No sampling. For every input.

The compounding return is in the next new provider. The day someone adds `KlarnaPaymentService`, the parser will pick up its assignments the first time it runs, and the same three-rule contract will run against them. You didn't write a test for Klarna. You won't need to.

## Try it on your code

Pick a data type that matters — money, credits, inventory, durations. Write one non-negativity invariant. Run the parser. Look at the coverage report and see where your code actually sets that field. Pick one site, run the verifier, and read what comes back.

You're not writing new tests. You're writing a contract — once — and asking the tool to check every place the contract applies.
