# SlimWire

Local-first context optimizer for AI agents.

SlimWire is a prototype layer designed to reduce context bloat before large tool outputs reach an LLM. It targets oversized source files, logs, JSON runs and repeated tool results that usually fill the context window with low-value noise.

This public repository is a product preview. The proprietary core is not included.

## Why

AI agents often resend the same heavy context at every step:

- full source files
- runtime logs
- JSON tool results
- repeated run history
- long diagnostic output

That increases cost, slows execution and leaves less room for reasoning.

SlimWire approaches the problem as an engineering layer: reduce the context deterministically, preserve structure, and keep the original available when detail is needed.

## What It Does

- compresses large tool outputs before they reach the model
- keeps structural signals such as imports, classes, functions, routes and key lines
- reduces repetitive logs and oversized JSON
- keeps original files local
- supports detail recovery by requesting specific sections again

## Measured Prototype Results

Measurements from real local TCT files:

| Input | Mode | Tokens Before | Tokens After | Reduction |
|---|---:|---:|---:|---:|
| `backend/app.py` | source optimizer | 65,821 | 4,594 | 93.0% |
| runtime log | text optimizer | 62,238 | 6,403 | 89.7% |
| `AipfPage.jsx` | source optimizer | 19,584 | 4,975 | 74.6% |
| `runs.json` | CCR JSON | 66,994 | 19,016 | 71.6% |
| `tasks.json` | CCR JSON | 56,093 | 24,734 | 55.9% |

These are early operational measurements, not an academic benchmark suite.

## Example

Instead of sending a 6,000+ line file to the model, SlimWire can send:

- file metadata
- head section
- tail section
- structural key lines
- recovery instruction for exact line ranges

The agent keeps orientation without paying for the entire file every turn.

See [`examples/source-before-after.md`](examples/source-before-after.md).

## Design Principles

- Local-first: original data stays in the user's environment.
- Deterministic: no general-purpose LLM summarizer in the compression path.
- Structure-aware: code, JSON and logs should not be treated as generic prose.
- Recoverable: compression should not destroy access to precise details.
- Agent-oriented: optimized for tool results and repeated context, not generic document summarization.

## Status

SlimWire is currently a proprietary prototype by MC Project Lab.

This repository is intentionally limited to:

- public positioning
- measured examples
- product notes
- early-access information

It does not include the implementation core, TCT integration code, private test files, or executable builds.

## Early Access

For demo access:

**mcprojectlab@proton.me**

Official site:

https://www.mcprojectlab.com/slimwire.html

## License

See [`LICENSE`](LICENSE).
