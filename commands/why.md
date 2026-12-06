---
description: Explain why a line of code exists, from the agent turn that Trace recorded for it.
argument-hint: "<file>:<line> | <file>"
---

# Why is this line here?

Target: `$ARGUMENTS`

1. Work out the file and the line. If the target is empty, use the code the user is pointing at in this conversation, or ask for a `file:line`. If the target is a file without a line, run `trace blame <file>`. It prints, for every line, the agent and step that last wrote it and the attribution confidence. Ask which line matters if that is not obvious.
2. Run:

   ```sh
   trace why --messages <file>:<line>
   ```

   `--messages` adds the conversation around the edit. `trace why --json <file>:<line>` returns the same answer as a JSON list of records, each with `step`, `agent`, `time`, `prompt`, `reasoning`, `commit` and `confidence`.
3. For the whole turn, run `trace show <step>` with the step number from the answer.
4. Answer in plain language. Say what the user asked for in that turn, what the agent said it was doing, and how reliable the attribution is. `confidence` is `exact`, `normalized` (the line matched after reformatting), `inferred` or `uncertain`.

Two answers carry a commit and no step. `present at baseline` means the line was there before Trace started recording. `origin uncertain` means Trace could not match the line to its history. In both cases say that Trace has no recorded reason. Never invent one.

If `trace` is missing, or it fails with `trace is not initialized`, say so and point to `/trace:setup`.
