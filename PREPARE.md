# Evaluation Setup

This file is outside the editable surface. It defines how results are judged. Agents cannot modify the evaluator or the scoring logic — the evaluation is the trust boundary.

Consider defining more than one evaluation criterion. Optimizing for a single number makes it easy to overfit and silently break other things. A secondary metric or sanity check helps keep the process honest.

eval_cores: 1
eval_memory_gb: 1.0
prereq_command: yarn install --frozen-lockfile

## Setup

Install dependencies and prepare the evaluation environment.

```bash
yarn install --frozen-lockfile
```

This project is written in JavaScript and requires no build step. The `prereq_command` above ensures dependencies are installed before benchmarking.

## Run command

```bash
node benchmark.js
```

The benchmark exercises the core ICSS utilities:

- `extractICSS`: Extracts ICSS import/export statements from PostCSS AST
- `replaceSymbols`: Replaces symbol tokens in CSS declarations, selectors, and at-rule params
- `replaceValueSymbols`: String-level symbol replacement using regex matching

The benchmark runs 10,000 iterations of parsing a representative CSS document, extracting ICSS rules, and performing symbol replacements. This measures the hot path for CSS Modules processing.

## Output format

The benchmark prints `METRIC=<number>` to stdout, where the number represents operations per second.

## Metric parsing

The CLI looks for `METRIC=<number>` in the output. Higher values indicate better performance.

## Ground truth

Baseline metric: ~25,000-27,000 operations per second (measured on the initial codebase).

This represents the number of complete parse-extract-replace cycles per second on a representative CSS Modules document containing:

- Multiple :import and :export declarations
- CSS rules with symbol references
- Media queries with symbolic parameters
- 15+ symbol replacements per iteration

The metric is reproducible and sensitive to performance changes in:

- Regex-based symbol matching (`replaceValueSymbols.js`)
- AST traversal (`replaceSymbols.js`, `extractICSS.js`)
- String manipulation during replacement
- Object property lookups in replacement maps
