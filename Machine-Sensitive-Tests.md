# Machine-Sensitive Tests

Six multi-file tests exercise a plain `import B` of a sibling script whose binding is environment-sensitive upstream ([wala/ML#687](https://github.com/wala/ML/issues/687)): the same commit resolves the import on some machines (including GitHub Actions) and not on others, deterministically per machine. Root-cause details, the minimal pair, and the current enumeration-order hypothesis live on that issue and on [#374](https://github.com/ponder-lab/Hybridize-Functions-Refactoring/issues/374).

The affected tests:
- `testPythonSideEffects59`, `testPythonSideEffects60`, `testPythonSideEffects61`
- `testClassInDifferentFile`, `testClassInDifferentFile4`
- `testModule6`

## What You Will See

Each test is gated on the binding via a shared `gateOnImportBinding` helper. On a machine where the plain import does not bind, the six report as **skipped** with a wala/ML#687 message, and the local skip count rises by six. On CI (detected via the `CI` environment variable), the gate *asserts* instead: a binding regression there fails the build rather than silently skipping, and the tests enforce their full assertions.

## What To Do

- A locally elevated skip count on exactly this set is the known wala/ML#687 sensitivity, not a regression; no action is needed.
- CI is the oracle for these six: a CI failure on any of them is a real regression.
- When wala/ML#687 is fixed, the assumptions hold everywhere, the six enforce everywhere, and the gates can be removed.
