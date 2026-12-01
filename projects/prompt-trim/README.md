# Prompt Trim

**Local model integration** · Python · FastAPI · LLMLingua-2

Paste a prompt, choose how much text to retain and compare the result against the original. The app runs Microsoft’s LLMLingua-2 model locally and measures the resulting token counts with the selected tokenizer.


```mermaid
flowchart LR
  A[Prompt] --> B[Identify protected lines]
  B --> C[Compress eligible prose]
  C --> D[Check edits and compare token counts]
```

## What happens to a mixed prompt?

| Input | Handling |
| --- | --- |
| Prose instructions | Eligible lines go through model compression. |
| Code blocks, JSON and explicit constraints | Recognized structures pass through intact. |
| A line that loses a recognized number | The guardrail restores the original text. |

The retention target applies to eligible prose. A prompt containing mostly code can therefore stay close to its original length. The interface exposes the compressed text for inspection, and a local HTTP endpoint makes the same workflow available to other tools.

[Back to projects](../../README.md#selected-work)
