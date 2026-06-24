# Source Optimizer Example

This is a simplified example of the public behavior concept. It is not the SlimWire core implementation.

## Before

An agent reads a large source file:

```text
backend/app.py
original_chars: 257,376
original_lines: 6,441
tokens_before: 65,821
```

Sending the full file repeatedly creates context bloat.

## After

SlimWire sends a reduced structural view:

```text
[SLIMWIRE SOURCE VIEW]
path: backend/app.py
original_chars: 257,376
original_lines: 6,441

Included:
- head lines
- tail lines
- imports
- classes
- functions
- route declarations
- selected key lines

Recovery:
To inspect precise code, request the original file with start_line/end_line.

tokens_after: 4,594
reduction: 93.0%
```

## Why This Matters

The agent can understand the shape of the file without carrying every implementation detail in the active context window.

When exact code is required, the agent asks for the specific line range.
