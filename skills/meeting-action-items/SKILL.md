---
name: meeting-action-items
description: "Turn a meeting transcript (Teams/Zoom/Fathom/docx) into detailed, owner-by-owner action items grouped by topic, with context, open decisions, and a per-person rollup."
---

# Meeting Action Items

Use when the user shares a meeting transcript (or a Fathom link/recording) and asks for action items, next steps, follow-ups, or "who will do what".

## 1. Get the full transcript
- .docx: `pandoc file.docx -t plain -o /tmp/t.txt`. Other formats: extract to plain text similarly. Fathom: use get_meeting_transcript.
- Compact it for reading: drop empty lines and `[]` markers, then put each speaker turn on one line (e.g. `grep -v '^\[\]$' | grep -v '^$' | tr '\n' ' ' | sed 's/\([A-Z][a-z]* [A-Z][a-z]* [0-9]*:[0-9][0-9]\)/\n\1/g'`).
- Read the WHOLE transcript before writing anything. Don't summarize from a preview.

## 2. Analyze
- Identify attendees and their organization (e.g. UnifyXperts team vs client). Use full names from speaker labels.
- Split the meeting into its topics, in the order they were discussed.
- For each topic, capture:
  - The problem or context in 1-3 sentences (why the work exists).
  - Every commitment: who said they would do what, and anything one party asked another to do.
  - Agreed sequencing or dependencies ("X first, then Y").
  - Success criteria or test methodology the stakeholder spelled out (e.g. "show 7 techs doing 8 techs' work = 12.5% gain, not parity").
  - Approaches considered and rejected, with the reason.
  - Open decisions: the options, the tradeoffs, who decides, and which way people were leaning.
- Assign an owner only when the transcript supports it. If ownership is implied (e.g. "we'll build it" said by the vendor lead), use the team name, such as "UnifyXperts team". Never invent owners or dates.
- Treat transcription noise (stray words or names that break a sentence) as noise. Don't turn it into people or actions.
- Record offers that were declined (e.g. "offered to email X; Marc said they couldn't answer") as notes, not as actions.

## 3. Output format (reply in chat unless the user asks for a doc or file)

```
# <Meeting title>: action items (<date>)
**Attendees:** Name (Org), Name (Org), ...

## 1. <Topic>
<1-3 sentence context: the problem and key observations>

| # | Owner | Action |
|---|---|---|
| 1.1 | **Name** | Specific action, including data, format, criteria and scope details from the discussion |
| 1.2 | **Name** (with Name) | ... |

<Optional note: rejected approach and why, agreed sequence, or success criteria>

## N. <Open decision topic> (open decision)
<Options, each with its tradeoff, and who raised which concern>
| # | Owner | Action | ... (who gathers input, who decides, current leaning)
<Note whether the decision blocks other work>

## Follow-up
| # | Owner | Action | (next calls or meetings)

## Summary by person
- **Name:** short list of actions with their cross-reference numbers (1.1), (2.3) ...
```

## Style rules
- Number items topic.item (1.1, 1.2, 2.1) so the per-person rollup can point back to them.
- Bold the owner names in tables.
- Make actions concrete and self-contained: include the numbers, formats, locations and examples that were stated.
- Keep context paragraphs short. The tables carry the detail.
- If an item has no clear owner, write "Owner: TBD" and flag it. Don't guess.
- Don't pad the output with a preamble. End with one line offering to save it to the project, a doc, or a file.