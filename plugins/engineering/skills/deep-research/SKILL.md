---
name: deep-research
description: Produce a narrative report that synthesizes many sources, such as a comparison of options, a survey of a field, market or history, or a review of studies, by splitting the question across parallel research workers and combining their cited notes. Use when the user wants a comprehensive multi-source report rather than a single fact. For one fact use research; for a design decision in this project use design-solution.
---

# Deep research

Read [the shared agreement](../../references/working-agreement.md). You coordinate: you plan the
split, launch researchers, check their notes and deliver the report. Keep your own context for
those decisions; do not research a slice yourself while its worker runs. The run writes only its
notes and its report and changes nothing else.

## Capabilities

| Capability | Use | When the host lacks it |
|---|---|---|
| The host's delegation tool | One fresh-context worker per research slice and one for the synthesis | Do each slice yourself, one after another, then the synthesis; label the report as not independent |
| Parallel launch and waiting for results | Start every researcher in one step, then wait for all of them, because synthesis needs every result | Start them one at a time and say so in the report |
| Web search and page fetch, a connector or a browser, in each worker | Researchers locate pages and read the full text | If workers cannot reach the web but this session can, research the slices here as above. If nothing can, report the gap and stop |
| The host's progress or plan list | Show the user the steps: clarify, plan, research, check, write, deliver. Name steps, not workers | Report progress in short messages |
| The host's structured question tool | Ask a clarifying question with two to four options | Ask in a plain message and wait |
| The host's file delivery tool or a user-visible output folder | Hand over the report | Give its absolute path |

Workers usually start in another directory. Give them absolute paths: the notes files, the report
and this skill's installed `references/` files. If a worker cannot read a reference file, paste its
full text into the brief.

## 1. Clarify only what changes the research

Ask before planning only when an ambiguity would send the research in a different direction: a
term with several meanings, a missing region or jurisdiction where the answer varies by place, or
a name shared by several entities. Otherwise proceed.

## 2. Name the run and choose locations

Pick a short title in the user's language that works as a file name: a few plain words, no
punctuation. It names both the notes folder and the report, so choose one that no existing report
or folder already uses; for a follow-up on an earlier topic, name what is new or add a number.
Earlier reports and notes are inputs for the synthesis and stay untouched.

- **Notes:** `{scratch directory outside the repository}/{title}/`, one file per slice.
- **Report:** the location the user named; otherwise the place this project already keeps research
  or design documents; otherwise `{the notes' scratch directory}/{title}.md`, offered to the user to
  move into the project.

Create the folders and record their absolute paths.

## 3. Split the question

Split the question into slices that do not overlap and together cover it. Add a slice for an
independent viewpoint when the topic is contested.

| Researchers | When | Example |
|---|---|---|
| 1 | One factual question; prefer [research](../research/SKILL.md) | Who maintains a library today |
| 3 | A focused topic with a few angles; the default | Mechanisms, observed data, projections |
| 4 | Distinct evaluation criteria | Pricing, features, integrations, user reports |
| 5 or more | Many entities, regions or periods | One slice per region group |

When extending earlier research, split only what this request adds or needs rechecked.

## 4. Announce the plan

Before launching, tell the user the slices, the number of researchers and where the report will
go, so the cost is visible. Continue unless the user already limited the run or stops it.

## 5. Launch the researchers

Start every researcher together through the delegation tool and wait for all results. Each brief
stands on its own:

```text
Research {narrow slice}.

Objective: {what the notes must cover}
Key questions:
- {question}
Suggested sources: {kinds of primary source to prioritize, with sites where known}
Constraints: {time, region, version and other bounds from the user's question}
Limits: write only the notes file below, plus temporary downloads deleted afterwards;
no child agents, commits or external writes.

First read {absolute path}/references/researcher-brief.md and follow it.
Save your notes to {absolute notes path}/{slice}.md and reply with that path and one
sentence per key question.
```

Track only the handles the host returns. Set a deadline at launch. A worker without a result by
then gets one status check and is then stopped and counted as missing. A failed launch gets one
retry. Continue with the rest; a missing slice is a gap and never counts as covered.

## 6. Check the notes

Open every notes file; a reply alone is not a result. Reject a file that lacks the required
sections or cites no sources, and relaunch that worker once; a second failure is a gap. For each
file, fetch the sources behind its two or three most decisive claims and confirm that they say what
the notes say. Remove a claim its source does not support and record the removal.

If a gap would leave the report unable to answer the question, run one more round of researchers
for that gap only. Run at most one such round, then go to synthesis whatever it returns.

## 7. Write the report

Start one writer through the delegation tool, or write it yourself without one:

```text
Read the notes in {absolute notes path}/ and write a report that answers: {the user's full
question, including earlier scope it extends}.
Earlier research to build on: {absolute paths of earlier report and notes, or "none"}
Limits: write only the report file; no child agents; no new research.

First read {absolute path}/references/synthesis-brief.md and follow it.
Save the report to {absolute report path}.
```

## 8. Check and deliver

Open the report. Confirm that every cited source appears in this run's notes or in the earlier
research it builds on, and that removed claims did not return. Remove a citation that fails, with
the claim it supports, or rerun the writer once; record either in the method note. Append a short
method note: the slices, which ran as separate workers, the models the host reports for them when
known, missing or failed slices, and whether the run was independent. Deliver the report through
the available channel, then give the user three to five sentences: the answer, the main limits and
where the report is.
