Introducing **Ephemaral**, an open-source tool, built on Lean and Z3, that you (or your agent of choice) can run locally directly from the terminal. It allows you to prove that your code is logically and mathematically correct.

This tool tries to solve the two biggest problems with LLM-generated code in practice:

- **Code slop**: diverging into verbose, difficult-to-maintain code  
- **Trust**: that it actually follows your business rules

## The hard filter

By having a way to deterministically and provably state what good code or bug-free code really is, LLMs can converge into code your organization can maintain, without relying on hammering prompts.

With Ephemaral, you and your LLM have an **oracle** that constrains code from the infinite space of possible solutions to a much smaller set of parseable and verifiable ones that adhere to your code standards.

I truly believe this is the way that we can collect the upside and speed of LLM-generated code: deterministically, by patterns, collapse all the code they can generate into verifiable code, giving LLMs a much more constrained "creativity."

**Ephemaral does not use AI to verify your code.** There is no LLM judge validating your code.

It uses a parsed version of your code and verifies its correctness. Everything inside Ephemaral is written in Lean 4 and its main theorems are proven for correctness and that they preserve semantics. Lean prepares everything into SMT and Z3 verifies it deterministically.

This tool is highly composable. Each organization/community/user can build their own parsing layer on top of this, adhering to their own standards, their special libraries, frameworks and languages, and this can be as deterministic and safe as they desire. This layer translates your code files into a model Ephemaral can reason about.

## What you need

You only need two things to verify your code:

1. **A parser**: to transform your code into a model that Ephemaral can read. The parser is a deterministic script that translates your code into the specific JSON schema that Ephemaral reads and verifies. It adapts your code to a verifiable model.  
   The cool thing about this is that the parser layer is totally open to the community. It stays outside the provable boundary and depends entirely on the language or coding style. Anyone can bring their own parser and build one using our documentation and JSON schema spec.

2. **A `.aral` file**: containing the business rules you want to check in your code.  
   Aral is a specification language that lets you define business rules as easily as typing Excel or Notion formulas. You specify, for example, what variables can't be negative, what the sum of a set of variables must equal.  
   It's currently scoped to mainly arithmetic computations but will expand from there.

### Example Invariant Rules

```
invariant order_total_correct:
  order.total == sum(order.lineItems, price * quantity)

invariant balance_non_negative:
  account.balance >= 0
```

## Making it easy

I'm providing a TypeScript parser for basic cases, but at this point I'd mostly rely on your LLM to adapt code to something Ephemaral can read — everything is guided with `SKILL.md` files for your AI agents. You can give these skills to your LLM agent of choice and it handles the translation. You can always inspect this layer.

Using an LLM for this translation loses a bit of the trust guarantee, but the schema is strict enough and the verification is strict enough that even if the LLM tries to "cheat" its way into a passing result, it has to actually find a correct function to do so.

## What's next

There is much more about the philosophy behind this new way of working with LLM-generated code that I would like to share, but this is it for now :)

> Not reinforcement learning, not better prompts or more tests. This is a **hard filter** where you embed your preferences and style, and code that can be mathematically verified.

**Try it:** [https://ephemaral.com](https://ephemaral.com)

**By André Miguel (@andremiguel0)**  
**March 31, 2026**

![ephemaral-banner](https://pbs.twimg.com/media/HEwAj6ZWgAALRLN?format=jpg&name=large)