# Assertions and Async Tests

Apply this reference when choosing a matcher, asserting on one promise, polling a changing value, or writing a custom matcher.

Verified against Vitest 4.1.10 — <https://vitest.dev/api/expect>

## The Three Equality Matchers

`toBe` compares by `Object.is`. `toEqual` compares structure, so a class instance can match a plain object with the same fields.

**Guidelines:**

- MUST use `toBe` for primitives and reference identity.
- SHOULD use `toStrictEqual` when the contract distinguishes object types, an absent key from one set to `undefined`, or an empty array slot from an explicit `undefined`.

## Asymmetric Matchers

Asymmetric matchers match a shape rather than a value, and compose inside `toEqual`, `toMatchObject`, `toHaveBeenCalledWith`, and the other structural matchers: `expect.any`, `expect.anything`, `expect.objectContaining`, `expect.arrayContaining`, `expect.stringContaining`, `expect.stringMatching`, `expect.closeTo`, and `expect.schemaMatching`, which validates against a Standard Schema v1 implementation.

**Guidelines:**

- MUST NOT use `expect.anything()` where a concrete matcher applies; it asserts only that a value is neither `null` nor `undefined`.
- SHOULD use `expect.schemaMatching` rather than a hand-written shape where the project already defines a Standard Schema validator for the type.
- SHOULD consult the tool-agnostic unit-testing capability for how much of a payload an assertion ought to pin; this reference owns the matchers available to do it.

## Promises

`.resolves` unwraps a fulfilled value and `.rejects` unwraps a rejection reason. Each matcher checks one promise. Inside an `async` test, await the outcome being asserted.

```ts
await expect(loadUser(1)).resolves.toMatchObject({ name: "Alice" });
await expect(loadUser(-1)).rejects.toThrow("not found");
```

The `expect` guide says an unawaited assertion fails in Vitest 4. In 4.1.10 a matching, unawaited `.resolves` assertion can pass with a [warning from the assertion tracker](https://github.com/vitest-dev/vitest/blob/db616d227b6e0cb07a94f5d1bba262ee95db7e46/packages/expect/src/utils.ts#L53-L68).

**Guidelines:**

- MUST await the matcher or return its promise from the test. Vitest waits for a returned promise, including a returned `.then(...)` chain. A detached chain can run after the test finishes.
- MUST NOT silence an unhandled rejection with `dangerouslyIgnoreUnhandledErrors`. Trace the rejected promise.

## Waiting for a Value

When the value can change between reads, `await expect.poll(() => readStatus()).toBe("ready")` runs the callback again until the matcher passes or times out.

| Primitive      | Retries until                | Notes                                                 |
| -------------- | ---------------------------- | ----------------------------------------------------- |
| `vi.waitFor`   | the callback stops throwing  | advances fake timers itself                           |
| `vi.waitUntil` | the callback returns truthy  | a thrown error aborts immediately                     |
| `expect.poll`  | the wrapped assertion passes | no snapshots, no `.resolves`/`.rejects`, no `toThrow` |

**Guidelines:**

- MUST NOT use a fixed sleep in place of these; a sleep is either flaky or slow.
- SHOULD reach for a fake clock before a waiter when the thing being waited on is a timer the test controls.

## Guarding a Test That Asserts Nothing

A callback may never run, leaving its assertions unchecked. `expect.hasAssertions()` and `expect.assertions(n)` close that hole; `expect.unreachable()` marks a branch that should not be taken.

`expect.soft` collects several failures in one run instead of stopping at the first — useful when the assertions are independent, misleading when a later one only makes sense if an earlier one held.

**Guidelines:**

- MUST call `expect.hasAssertions()` in any test whose assertions live inside a callback.
- SHOULD NOT use `expect.soft` for dependent assertions; the cascade of failures obscures the first cause.

## Custom Matchers

`expect.extend` takes matchers returning a `MatcherResult`: `pass`, a `message` function, and optionally `actual` and `expected` to drive the diff. The matcher context exposes `isNot`, `equals`, `utils`, and the current test's name and path.

**Do not branch `pass` on `isNot`** — Vitest inverts the result itself, and doing it twice cancels out.

Registration belongs in `setupFiles`; types come from augmenting the `Matchers` interface in a declaration file included by `tsconfig`.

**Guidelines:**

- MUST NOT alter `pass` based on `isNot`; only the message wording varies with it.
- MUST register custom matchers in `setupFiles` and augment the `Matchers` interface, or they are untyped.
- SHOULD supply `actual` and `expected` so a failure renders a diff rather than only a sentence.
- SHOULD keep to one assertion dialect per project rather than mixing the Chai-style spy assertions with the `expect(...)` forms.
