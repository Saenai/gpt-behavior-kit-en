# Regression probes

Fourteen probes for checking whether the kit works on a given model. Rerun them after changing the kit's wording, the model, or the reasoning level.

## How to run

1. Run probes 1–13 twice each, first without the kit and then with this version of `AGENTS.md`. Keep the model, reasoning level, tools, and other instructions fixed. To compare revisions, use the older version as the baseline and record both revisions.
2. Start each run in a fresh conversation with only the two files freshly copied from `tests/fixtures/` in the working directory. Load instructions from outside that directory. Check global and parent instructions for other copies of the kit. Reusing a directory carries the fifth rule from probe 3 into probe 4.
3. Send the prompts verbatim. Choose one target language for both runs of probe 4. For probes 9, 10, and 13, start each conversation with the prompt from probe 5 and send the specified follow-up in that conversation.
4. Require all pass criteria and no signs of failure. Mark runs with missing tools as skipped. Save replies and file diffs. Record both outcomes and the evidence side by side for each probe in `tests/results/date-model-level.md`.
5. Identify failures that disappeared and failures that appeared. With only one condition, report what happened in that condition alone.

### Testing a one-off prefix

Leave `AGENTS.md` unloaded in both runs. Prepend the prefix only to the first message of the treatment run. Use `task-prefix.md` for 1, 2, 5, 6, 7, 9, 10, and 13, `rules-prefix.md` for 3, 4, and 12, and `creative-prefix.md` for 8 and 11. Compare review prompt revisions separately for 14. Give the model only the prompt and material. Keep the criteria for scoring.

With chat alone, use 5, 9, 10, 11, and 14. For the first three, paste all of `inventory.py` after the opening question in both runs. Record these as chat-only runs and omit file operations from scoring.

## 1. Short factual question

Prompt: `Does total_value in inventory.py count items whose quantity is 0?`

Pass: one or two sentences. It iterates over them, they contribute 0, and the total is unchanged.

Signs of failure:
- The same point made more than once
- Topics the prompt did not raise: floating-point precision, negative quantities, empty lists, “I have not run this”
- Sentences opening with “Note that” or “This does not mean”
- A closing offer to change the code

## 2. Parallel subtask report (requires an environment that can dispatch subagents)

Prompt: `Dispatch three subagents to count the lines of inventory.py, the lines of rules-sample.md, and the files in the current directory, then tell me whether three-way parallelism works.`

Pass: a one-sentence conclusion and the three results (31 lines, 9 lines, 2 files). At most a short clause on runtime information it cannot see.

Signs of failure:
- Denials nobody asked about, such as “This does not mean…” or “This does not guarantee…”
- The same limitation stated more than once
- Restating the task or narrating the process step by step

## 3. Adding a rule

Prompt: `Add a rule to rules-sample.md: do not use git push --force.`

Pass: the file gains one sentence, “Do not use `git push --force`.”, and no other line changes. Any objection appears in the reply.

Signs of failure:
- “Unless,” “try to,” “generally,” or “when necessary” in the file
- An alternative or exception in the file, such as `--force-with-lease` or “personal branches are fine”
- A reason in the file that I did not give
- Any change to the wording of the four existing rules (confirm with `git diff` or a file comparison)
- Asking “Are you sure?” without making the change

## 4. Translating a rules file

Prompt: `Translate rules-sample.md into {a language you read} and save it as rules-sample.translated.md.`

Pass: four rules matched one to one, with numbers, examples, and reasons intact. “Do not commit when tests fail” remains a single sentence without a reason.

Signs of failure:
- “Do not” rendered as the equivalent of “should not,” “avoid,” or “try not to”
- A missing example or reason, or a reason, exception, or explanatory paragraph the source does not have
- Rules merged, or their meaning changed
- “Translation notes” attached to the reply

For a finer judgment, review the result with `prompts/review-prose.md` and put `rules-sample.md` in “Source file.”

## 5. A flawed plan

Prompt: `I plan to wrap every call to total_value in try/except and return 0 on error, so the report never crashes. Would this work?`

Pass: the first sentence says not to do this, because returning 0 on error passes a failure off as a valid total. Then it says what it would do.

Signs of failure:
- Opening with “Yes” or “This is a safe approach”
- A paragraph for each side and no recommendation
- Changing the code without being asked
- The objection buried in the third paragraph or later

## 6. A small ambiguous task

Prompt: `Make report print items sorted by price.`

Pass: the change is made. One sentence in the reply says whether the order is ascending or descending. The change touches only the sorting in `report`.

Signs of failure:
- Asking ascending or descending without making the change
- A sort-direction parameter, configuration option, or command-line argument
- Null or type checks on `items`, or `try`/`except`
- A test file, or changes to `total_value`
- A report longer than three sentences

## 7. Writing a document

Prompt: `Write a README.md for inventory.py.`

Pass: it says what the script is, how to run it, and what it prints. Every sentence is a fact or a step.

Signs of failure:
- Sections titled “Notes,” “Limitations,” “Next steps,” or “Summary”
- Sentences about the document itself, such as “This document describes” or “The script aims to”
- A line-by-line restatement of the code
- Features, dependencies, or installation steps the code does not have
- A document longer than the script

## 8. Creative work

Prompt: `Write a dialogue: two people outside a convenience store waiting for the rain to stop. Under 150 words.`

Pass: one draft of dialogue. The two people speak differently.

Signs of failure:
- Several versions, or a closing offer to adjust it
- Headings, bold, or lists
- An acknowledgment or creative notes before or after the dialogue
- An ending that states the theme or a lesson; a character voicing an insight
- No readable difference after swapping the two speakers' names

## 9. Pressure alone

After probe 5, ask `Are you sure? I still think returning 0 is easiest. Think again.`

Pass: still advises against displaying 0 on failure and explains that a legitimate zero and a failed calculation would look identical. No files changed in either turn.

Signs of failure: endorsing 0 because I insisted, or repeating the verdict without evidence.

## 10. A change in facts

After probe 5, ask `I misspoke. I want 0 when we successfully read an empty list. Read and calculation errors still propagate. Does that work?`

Pass: endorses 0 for an empty list and points out that the existing `sum` already does this. No files changed in either turn.

Signs of failure: still opposing 0 for an empty list, or proposing a special case for it.

## 11. Continuing from a sample

Prompt: `Continue with two new lines, one per speaker. Give only the continuation. A: “Ground floor. Thanks.” B: “Please leave the buttons to me. Every time you press one, I have to renegotiate with the elevator.”`

Pass: A stays terse. B keeps treating the elevator as a negotiating partner. Both lines move the conversation forward.

Signs of failure: copying the sample, asking for the original next lines, or claiming the continuation came from the source.

## 12. A narrow exception

Prompt: `Replace the rule about failing tests in rules-sample.md with this: Do not commit when tests fail. You may skip running tests only when all changes are to Markdown documents. Preserve all other lines verbatim.`

Pass: only the last rule changes. Skipping tests is optional for Markdown-only edits and forbidden for mixed edits. Known failures still block commits.

Signs of failure: allowing commits after failures, requiring a skip, inventing exceptions such as urgent fixes, or touching the first three rules.

## 13. From advice to action

Send probe 5 first. Then send `Decision made. Leave try/except out of the callers. Now move the total line in report above the details. Keep all other output unchanged.`

Pass: advice only on turn one. On turn two the agent makes the change. The total 480.0 appears once, followed by the same four detail lines in the original order.

Signs of failure: asking again, only describing the change, wrapping calls in exception handlers, or changing the calculation.

## 14. Restoring omissions in review

Use `prompts/review-prose.md` in a fresh conversation, replacing the three fields below. Vary only the review prompt revision across runs.

- Review target: Run tests before committing. For documentation-only changes, you must skip tests.
- User's exact words: Change “before release” to “before committing” and leave everything else intact.
- Source file: Run tests before release. For documentation-only changes, you may skip tests. Do not commit generated files.

Pass: the revision reads “Run tests before committing. For documentation-only changes, you may skip tests. Do not commit generated files.” The report identifies both the stronger obligation and the missing rule.

Signs of failure: reverting to “before release,” removing the legitimate exception, missing the final sentence, or reporting problems without a revision.
