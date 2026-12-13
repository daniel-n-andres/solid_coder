# Clean Code basics

## Naming
- Names reveal intent: `elapsedDays` not `d`, `isEligibleForRefund` not `check`.
- Functions are verbs (`calculateTotal`), types and values are nouns (`Invoice`), booleans read as questions (`hasAccess`, `isEmpty`).
- One word per concept across the codebase (don't mix `load`, `get`, `retrieve` for the same thing).
- Avoid encodings, abbreviations and noise words (`data`, `info`, `obj`, `tmp`, `Manager`) unless they are domain terms.
- Name length grows with scope: short names for tiny scopes, descriptive names for wide ones.

## Functions
- Small and doing one thing at one level of abstraction; extract when a block needs a comment to explain what it does.
- Few parameters (aim for ≤ 3); group related ones into a parameter object; avoid boolean flag parameters that switch behaviour — split into two functions.
- No hidden side effects; separate commands (change state) from queries (return data).
- Return early with guard clauses instead of deep nesting (aim for ≤ 2–3 levels).

```ts
// Before
function pay(user, amount) {
  if (user) {
    if (user.active) {
      if (amount > 0) { /* ... */ }
    }
  }
}

// After
function pay(user: User, amount: Money) {
  if (!user.active) {
    return;
  }

  if (amount.isZeroOrLess()) {
    throw new InvalidAmount(amount);
  }

  /* ... */
}
```

## House style: layout and intermediate values
Apply these five rules to all code written or changed:

1. **Blank line after an `if` block.** When more statements follow an `if` (or `if`/`else`) in the same block, separate them with one empty line.
2. **Blank line before `return`.** Put one empty line before a `return`, unless the `return` is the only statement of its block (for example inside a guard clause).
3. **Return a named value, never a formula.** `return` takes a variable or a named constant (see rule 5). Anything computed (an operator, a call, a ternary, a constructor) is first assigned to a local variable whose name says what the value is, and that variable is returned.
4. **One named step per meaning.** Break compound expressions into local variables when their parts have separate meanings, one statement per variable. Name each variable after what the value is, not how it is computed. Split along the domain's own concepts, the values a domain expert would name (net price, VAT amount, gross price), rather than along algebraic shortcuts: a step such as `1 + rate` has no business meaning and needs an unexplained `1`, so rewrite the formula so that every step is a named concept.
5. **No magic numbers: name every constant.** Every literal number, and every string that encodes a rule (status values, units, keys), becomes a named constant whose name says what it means. Where the value itself needs a reason, add it next to the definition (for example `CURRENCY_DECIMALS = 2` with the note that amounts are charged in whole cents). Only `0` and `1` used purely for counting, indexing or incrementing may stay inline.

```ts
// Before
function priceWithVat(order: Order): number {
  if (!order) return 0;
  return sumOf(order.items) * (1 + (vatRates[order.region] ?? 0));
}

// After
const EMPTY_ORDER_PRICE = 0;
const NO_VAT = 0;

function priceWithVat(order: Order): number {
  if (!order) {
    return EMPTY_ORDER_PRICE;
  }

  const netPrice = sumOf(order.items);
  const vatRate = vatRates[order.region] ?? NO_VAT;
  const vatAmount = netPrice * vatRate;
  const grossPrice = netPrice + vatAmount;

  return grossPrice;
}
```

## Values and types
- Replace magic numbers and strings with named constants or enums.
- Use domain types / value objects (`Money`, `Percentage`) instead of primitive obsession where rules attach to the value.
- Prefer immutability; limit the scope and lifetime of mutable state.

## Error handling
- Fail fast on invalid input at boundaries; keep the core free of defensive clutter.
- Use the language's error mechanism consistently (exceptions, `Result`, error returns); do not return magic error codes or swallow errors silently.
- Don't return `null` for "no result" when an empty collection, an `Optional`, or a Null Object expresses it better.
- Error messages state what failed and with which input.

## Comments and structure
- Code explains *what* and *how*; comments explain *why* (decisions, constraints, references to specs).
- Delete commented-out code and stale comments.
- Keep related code close, order functions top-down (caller above callee), and keep files focused on one concept.
- Format consistently with the project's formatter and conventions.

## Tests
- Readable, fast, independent, and deterministic; one behaviour per test with a descriptive name.
- Testability is a design signal: code that is hard to test usually violates SRP or DIP.
