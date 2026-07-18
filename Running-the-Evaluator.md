The evaluator runs the Hybridize Functions analysis (and, optionally, the transformation) over a whole workspace of subjects and emits result CSVs. It can run inside the IDE (the `Evaluate Hybridize Functions` launch) or headlessly from the command line.

## Running Headlessly

The headless evaluator is the Eclipse application `edu.cuny.hunter.hybridize.eval.evaluate`. It enumerates the open Python projects in a workspace and writes the same result CSVs as the in-IDE evaluator, without the workbench.

### Prerequisites

- The headless evaluator: either the self-contained product (`edu.cuny.hunter.hybridize.eval.product`, materialized to a `hybridize-evaluator` launcher), or an Eclipse install containing the eval bundle and its runtime (the ponder-lab PyDev fork, WALA, Ariadne).
- A workspace already populated with the subjects as PyDev projects (imported once via the UI). Use the real workspace; do not hand-edit `.metadata` to subset projects, which corrupts the resource tree.

### Running it

The simplest way is the wrapper script `edu.cuny.hunter.hybridize.eval/run-headless-evaluator.sh`:

```sh
ECLIPSE=/path/to/hybridize-evaluator WORKSPACE=/path/to/workspace PERFORM_ANALYSIS=true ./run-headless-evaluator.sh
```

The script forwards only the knobs you set in the environment (it does not restate the tool's defaults), so set at least `PERFORM_ANALYSIS=true` for a useful run. Or invoke the launcher directly, passing configuration as `--kebab-case` program arguments (which avoids the `-vmargs` gotcha):

```sh
hybridize-evaluator -data <workspace> -consoleLog -nosplash --launcher.suppressErrors \
  --perform-analysis --perform-change=false --infer-input-signatures=false \
  -vmargs -Xms1024m -Xmx30480m
```

A bare flag (e.g. `--perform-analysis`) means `true`, `--name=value` sets an explicit value, and `--projects=A,B` restricts the subjects. An unrecognized option fails fast with exit code 3 and a list of the valid names. The equivalent `edu.cuny.hunter.hybridize.eval.*` system properties still work (passed after `-vmargs` as `-D...`), and remain how the IDE launch carries them; a name given as both a flag and a property takes the flag. The per-project `targetedCfaDepth` is not a flag, it is read from `eval.properties`.

### Memory

Real subjects need a large heap; the script and the IDE launch use `-Xmx30480m`. Omitting it can exhaust memory on large subjects.

### Applying vs. Analyzing

`performChange` controls whether the transformation is applied to the source. Leave it `false` for analysis-only runs, which leave the subjects untouched; set it `true` only when you intend to actually rewrite the subjects' source. Failures are reported on the console (`-consoleLog`), in the workspace `.log`, and via a non-zero exit code; the launcher's GUI error dialogs are suppressed (`--launcher.suppressErrors`).

### Selecting Projects

By default the evaluator runs over every open Python project in the workspace. To evaluate only a subset, set `edu.cuny.hunter.hybridize.eval.projects` (or `PROJECTS` in the run script) to a comma-separated list of project names; unset evaluates all.

The evaluator refreshes the workspace on startup, so it reflects the subjects' current on-disk state (for example, after a `git checkout` of the branch under evaluation) rather than a stale cached resource tree.

### Output

The result CSVs are written to the working directory: `results.csv` (per-project summary), `functions.csv` (per-function detail, including the inferred and supplied input-signature columns), `transformations.csv`, `candidate_functions.csv`, `optimizable.csv` / `nonoptimizable.csv`, `failed_preconditions.csv`, `statuses.csv`, `decorators.csv`, `blocked_parameters.csv`, `input_signatures.csv` (inferred and developer-supplied signatures at per-`TensorSpec` granularity), `parameters.csv` (one row per parameter, with its inferred tensor type(s) rendered), `parameter_dimensions.csv` (the normalized per-dimension tensor-type lattice underlying `parameters.csv`), and `calls.csv` (when `outputCalls` is on).

## System Properties

Booleans default to `false` and `projects` to all open projects; the run script forwards only the ones you set in the environment, not the defaults.

 Key | Type | Description
 --- | ---- | -----------
`edu.cuny.hunter.hybridize.eval.performAnalysis` | boolean | Whether the core plug-in analysis should be performed.
`edu.cuny.hunter.hybridize.eval.performChange` | boolean | Whether the refactoring should be performed. Should have no effect if the analysis is not performed.
`edu.cuny.hunter.hybridize.eval.alwaysCheckPythonSideEffects` | boolean | Always check Python side-effects, even if the preconditions do not need them checked. Useful for collecting data.
`edu.cuny.hunter.hybridize.eval.alwaysCheckRecursion` | boolean | Always check function recursion, even if the preconditions do not need them checked. Useful for collecting data.
`edu.cuny.hunter.hybridize.eval.alwaysCheckTensorComputation` | boolean | Always check whether a function performs a tensor computation, even if the preconditions do not need it checked. Useful for collecting data.
`edu.cuny.hunter.hybridize.eval.alwaysCheckEagerOnlyCalls` | boolean | Always check whether a function calls an eager-only API (e.g., `Tensor.numpy()`), even if the preconditions do not need it checked. Useful for collecting data.
`edu.cuny.hunter.hybridize.eval.processFunctionsInParallel` | boolean | True iff project functions should be checked in parallel. Does not apply to any analysis done for the functions' constituent project.
`edu.cuny.hunter.hybridize.eval.useTestEntrypoints` | boolean | Whether to automatically discover test (e.g., `pytest`) entrypoints.
`edu.cuny.hunter.hybridize.eval.alwaysFollowTypeHints` | boolean | Whether to always follow type hints regardless of any `tf.function` parameters (e.g., `experimentalFollowTypeHints`).
`edu.cuny.hunter.hybridize.eval.useSpeculativeAnalysis` | boolean | Whether to utilize *speculative* analysis, i.e., keyword-based name resolution.
`edu.cuny.hunter.hybridize.eval.inferInputSignatures` | boolean | Whether to emit an inferred `input_signature=...` keyword into the generated `@tf.function` decorator during the refactoring.
`edu.cuny.hunter.hybridize.eval.outputCalls` | boolean | Whether to output all function calls during the evaluation.
`edu.cuny.hunter.hybridize.eval.projects` | string | Comma-separated project names to evaluate; unset or blank evaluates all open Python projects.

## Project Properties (`eval.properties`)

Some settings are read per-project from an `eval.properties` file, searched from the project directory upward (mirroring the Java 8 stream-refactoring evaluator). To set one, place an `eval.properties` file at or above the project root containing the entry.

 Key | Type | Default | Description
 --- | ---- | ------- | -----------
`targetedCfaDepth` | int | `4` (`MODEL_FORWARD_CFA_DEPTH`) | The targeted k-CFA depth forwarded to the analysis engine for per-context input-signature precision. A deeper depth recovers sound per-context tensor shapes for parameters bound to model-forward outputs.
