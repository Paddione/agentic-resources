# Function Mocks and Spies

Apply this reference when creating a mock function, observing an existing method, or reasoning about what a reset actually clears.

Verified against Vitest 4.1.10; `mockThrow` and `vi.defineHelper` require 4.1.0+ — <https://vitest.dev/api/mock>

## Create a Boundary or Observe One

`vi.fn()` creates a new mock function — a boundary the test supplies. `vi.spyOn(object, "method")` wraps an existing method, recording calls while leaving behavior intact until an implementation is set.

The constraint that catches people: **a spy only sees calls made after it is installed.** Work done at import time, or during a module's top-level evaluation, happened before any `beforeEach` ran and is invisible to a spy set up there.

**Guidelines:**

- MUST install a spy before the code path under test runs; a spy cannot observe import-time work.
- SHOULD use `vi.spyOn` over replacing a method by assignment, so restoration is available.

## Setting Behavior

A mock takes its behavior from the setter family in the linked reference — `mockReturnValue`, `mockResolvedValue`, `mockRejectedValue`, `mockImplementation`, and `mockThrow` (4.1.0+), each with a `Once` twin, plus `withImplementation` and `mockReturnThis`.

Two things about that family are not obvious from the list. The `Once` twins **queue**: successive calls consume them in order and then fall back to the non-`Once` behavior, which is what expresses "fails twice, then succeeds" in one place instead of reassigning between assertions. And `mockThrow` exists because `mockImplementation(() => { throw e })` is the only other way to make a mock throw, which reads as a body when it is a value.

**Guidelines:**

- MUST use the `Once` variants for a call sequence rather than reassigning the implementation between calls, so the sequence is visible at one site.
- SHOULD prefer the specific setter over `mockImplementation` where one exists; the call name states the intent that a body only implies.

## The Three Resets, Precisely

Verified with Vitest 4.0.0 and 4.1.10 using standalone mocks, a method spy, and a function exported by an automocked module.

| Call                   | Global scope                                                               | Call history | Implementation and queued one-time behavior       | Original property descriptor       |
| ---------------------- | -------------------------------------------------------------------------- | ------------ | ------------------------------------------------- | ---------------------------------- |
| `vi.clearAllMocks()`   | All registered mocks, including `vi.fn()`, spies, and automocked functions | Clears       | Keeps both                                        | Spy stays installed                |
| `vi.resetAllMocks()`   | Same as `vi.clearAllMocks()`                                               | Clears       | Resets to initial behavior and discards the queue | Spy stays installed                |
| `vi.restoreAllMocks()` | Manually installed spies (`vi.spyOn`)                                      | Keeps        | Keeps both on the saved spy handle                | Reinstates the original descriptor |

After a reset, a bare `vi.fn()` and an automocked function return `undefined`, a `vi.fn(impl)` calls `impl`, and a method spy calls the original method while continuing to record calls. Resetting an automocked export leaves the module mocked.

For one mock, `mockClear()` clears its history and `mockReset()` also resets its behavior. On a spy, `mockRestore()` does both and reinstates the descriptor. On a standalone mock it has the same effect as `mockReset()`.

**Guidelines:**

- MUST use `spy.mockRestore()` when cleanup needs to clear the saved spy's state as well as restore the method.
- SHOULD use `restoreMocks: true` to restore spied properties automatically before each test.
- MUST use the [module mocking APIs](./module-mocking.md) to remove an automock registration.

## Inspecting Calls

`mock.calls`, `mock.lastCall`, `mock.results`, `mock.settledResults`, `mock.instances`, `mock.contexts`, and `mock.invocationCallOrder`.

Two v4 changes matter: `invocationCallOrder` now starts at `1`, and `getMockName()` returns `"vi.fn()"` rather than `"spy"` — the latter rewrites every snapshot containing a mock.

Prefer a matcher over reading these directly. `toHaveBeenCalledWith` and `toHaveBeenCalledExactlyOnceWith` produce a readable diff; an equality assertion against `mock.calls[0]` produces an array comparison.

**Guidelines:**

- SHOULD assert with the mock matchers rather than reading `mock.calls` and comparing manually.
- MUST NOT assert on `invocationCallOrder` values as absolute numbers; use `toHaveBeenCalledBefore` / `toHaveBeenCalledAfter` for ordering.

## Utilities

`vi.mocked()` casts a value to its mocked type for TypeScript; `vi.isMockFunction()` tests one; `vi.mockObject()` deeply mocks an object's methods; `vi.defineHelper()` wraps a shared assertion helper so a failure points at the call site rather than inside the helper.

**Guidelines:**

- SHOULD wrap a shared assertion helper in `vi.defineHelper` so its failures locate the caller.
- MUST NOT use `vi.mocked()` to assert a value is a mock; it is a type-level cast and checks nothing at runtime.
