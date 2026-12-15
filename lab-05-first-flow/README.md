# Lab 5: How to write a request that keeps the notes' words, and repair a weak draft

## Goal

You build your own Flow on the review's meeting notes and ask for RAID log entries twice: once in one vague line, once with a goal, context, source and expectations. The vague request gets a long, confident log that redefines RAID, invents rows from the discussion, and has no row for the one decision the meeting made. The four-part request gets three rows, each quoting its note.

## What you will learn

- How to build a two-widget Flow: an input that holds the notes and an AI Output that reads them with an **@ reference**
- What a vague request leaves the model to decide
- How a four-part request (goal, context, source, expectations) keeps the notes' own words
- How **few-shot** examples set the format of your role's document without adding facts
- How to repair one fault with a targeted follow-up, and check that nothing else changed

## Before you start

You need the event open in the browser you joined with. Files are in [`resources/`](resources/):

- [`F2 Disruption review notes.md`](resources/F2%20Disruption%20review%20notes.md): the review's notes, to copy and paste. The same notes as a Word file: `F2 Disruption review notes.docx`
- [`role-cards.md`](resources/role-cards.md): four role cards with example formats

The file ends with three numbered notes for the record. Keep them in view; every check in this lab compares a draft with them:

> **N1** Customer Service agreed to keep using the current rebooking message.
> **N2** Operations offered to review the wording. Owner to be confirmed.
> **N4** Four checks each had a confirmed replacement flight. Three links displayed the replacement. One still showed the cancelled flight. No cause was recorded.

There is no N3 in these notes. N3 comes from a later meeting, and Lab 6 uses it.

**RAID log:** the project's tracker of **R**isks, **A**ctions, **I**ssues and **D**ecisions. Some offices read the letters as Risks, Assumptions, Issues and Dependencies; this team uses Actions and Decisions.

⚠️ **Do not press Submit in this challenge.** Submit locks the Flow, and Lab 6 continues on this canvas. Post your work in the class chat instead.

## Part A: Build a Flow That Holds the Notes

**Step 1. Open Prompting Techniques and enter edit mode.**

On the event page, press **Start challenge** on **Prompting Techniques**. The canvas holds a headline example: **Product Name**, **Target Audience** and **Generated Headline**. Leave them; we add our own widgets below.

![The Prompting Techniques canvas](resources/20-prompting-techniques-canvas.png)

Press **Edit** (the pencil with the word Edit, top right). The header now shows **+** (**Add widget or variable**) and an exit arrow (**Leave edit**).

**Step 2. Add a Text Input called Meeting notes and paste the notes.**

Press **+** → **Widget** → **Text Input**.

![The Add widget list](resources/15-add-widget-menu.jpg)

A settings panel opens. Type `Meeting notes` in **Widget name** and close the panel with ×. Open `F2 Disruption review notes.md` in this folder, select all of its text, copy it and paste it into the new box.

*What you should see:* a widget titled **Meeting notes** whose box ends with the three notes and the line "These notes contain no passenger names, booking references or contact details."

*Another way: File Upload.* PartyRock's **File Upload** widget takes .pdf, .docx, .pptx, .html, .csv and .json files, so the Word file can go in as it is. We ran this lab with pasted text; if you upload instead, name the widget `Meeting notes` so the prompts below still work.

![The File Upload widget's settings](resources/16-file-upload-widget-editor.jpg)

*Reflection:* the notes are now an input like the complaint in Lab 1. Any prompt can read them through an @ reference, without retyping them.

## Part B: Ask the Vague Way First

**Step 3. Add an AI Output called Vague request.**

Press **+** → **Widget** → **AI Output**. Name it `Vague request`. On the **Prompt** tab, select all the default text ("Write a haiku based on this content: ...") and delete it. Type `Turn @Meet`: a list appears; click **Meeting notes** in it. Finish the sentence so the prompt reads:

```text
Turn [Meeting notes] into entries for the RAID log.
```

`[Meeting notes]` is the green chip. Close the panel with the ×. The new widget reads **You're all set to Play**; press the **Play** inside it. If the headline example has not run yet, it runs too.

*What you should see:* **Thinking...**, then a long log. When we ran it, it was headed "RAID Log — Cancelled Connections" and had four tables: Risks R1 to R4, **Assumptions** A1 and A2, Issues I1 to I4, **Dependencies** D1 to D3. Its owners said "Unowned", "Owner not stated" or "Pending". It had **no Action row and no Decision row**. Its closing note said N1 was "recorded as an outcome" and left it out of the log.

*Reflection:* the model kept N2's "Owner to be confirmed" as an Issue and did not turn the offer into a promise. Its errors are of another kind. A one-line request left it four decisions: what RAID means, which text counts as a note, which columns to use, and how many rows. It chose Assumptions and Dependencies, built rows from the discussion as well as the three notes, and dropped the one decision the meeting made. Every row cites a source, so the log looks checked. It is not the log the team keeps.

## Part C: Ask With a Goal, Context, Source and Expectations

**Step 4. Add an AI Output called Four-part request.**

Add another AI Output, name it `Four-part request`, and give it this prompt (pick **Meeting notes** from the @ list where the chip goes):

```text
Goal: Turn the notes for the record in [Meeting notes] into entries for the RAID log. Context: In this team, RAID means Risks, Actions, Issues and Decisions. The incoming shift lead reads the log to see what was agreed and what is still open. Source: Use only notes N1, N2 and N4, and quote the words of the note behind each entry. Expectations: One row per entry, with the columns Type, Entry, Owner and Source. If no owner is assigned, write Unconfirmed. If no date is given, write Not stated in source.
```

Close the panel and press the **Play** inside the new widget.

*What you should see:* when we ran it, three rows:

| Type | Entry | Owner | Source |
|---|---|---|---|
| Decision | "Customer Service agreed to keep using the current rebooking message." | Customer Service | N1 |
| Action | "Operations offered to review the wording. Owner to be confirmed." | Unconfirmed | N2 |
| Issue | "Four checks each had a confirmed replacement flight. ... No cause was recorded." | Unconfirmed | N4 |

*Reflection:* each part removed a guess. The **context** fixed what RAID means, the **source** fixed which notes count and asked for their words, the **expectations** gave the columns and a permitted answer, "Unconfirmed", for a missing owner. Open **Thinking complete** on this widget: when we ran it, the model's own reasoning said "Operations will review the wording". The quote kept that slip out of the row. Asking for the source's words is what made the row checkable.

## Part D: Shape Your Role's Document With Examples

**Step 5. Pick your role card and add a third AI Output.**

Open [`role-cards.md`](resources/role-cards.md) and pick the card closest to your job: project manager, Agile project manager or Scrum Master, business analyst, or data analyst. Add an AI Output named after your document (for example `Backlog item`). Its prompt has three parts: what to write from which note, the rule about facts, and your card's two examples. For the Scrum Master card:

```text
Write a backlog item for the team's board from note N4 in [Meeting notes], in the format of the two examples. Take the facts only from the notes. If the notes do not give a fact, write Not stated in source. Example 1: As a passenger, I want my boarding pass in the app, so that I do not print it. Given a checked-in passenger, when they open the app, then the boarding pass is shown. Status: Ready for sprint planning. Example 2: As an agent, I want a passenger's previous calls on screen, so that I do not ask again. Given a returning caller, when the agent opens the case, then earlier calls are listed. Status: Proposed.
```

For another card, swap in your document, the notes its **Draw on** line names, and your card's two examples. The project manager card draws on N1, N2 and N4; the other three draw on N4. For the project manager card the first sentence reads: Write a status report for the project's sponsor from notes N1, N2 and N4 in [Meeting notes], in the format of the two examples. Then close the panel and press the **Play** inside the new widget.

*What you should see (Scrum Master, when we ran it):*

> **As a passenger**, I want the rebooking link to show my confirmed replacement flight, so that I do not have to call to find out whether I have a seat.
> Given a passenger whose connecting flight was cancelled and who has a confirmed replacement flight, when they open the rebooking link, then the page shows the confirmed replacement flight and not the cancelled flight.
> Status: Not stated in source.

*What you should see (the other cards, when we ran them):*

- **Project manager:** "Decision: Customer Service agreed to keep using the current rebooking message. (Note 1)", "Open action: Operations offered to review the wording. Owner: Unconfirmed. (Note 2)", and a third line labelled **Finding**, not Issue, for N4. It also added a bold title line the examples did not have.
- **Business analyst:** "Observation: One of four rebooking links checked still displayed the cancelled flight instead of the confirmed replacement. (Note N4)", a requirement that the link show the confirmed replacement for every booking that has one, and the open question "What caused the link to display the cancelled flight instead of the confirmed replacement?"
- **Data analyst:** "Count: 1 link still showed the cancelled flight.", "Out of: 4 bookings' rebooking links checked.", "Share: 25% of checked links.", "Does not cover: how many passengers have seen this problem; the cause of the display issue. (Note 4)"

*Reflection:* this is **few-shot** prompting: a few examples of the result you want. The reply took the examples' shape (story, Given-When-Then, Status) and none of their facts. It did not copy "Ready for sprint planning": the notes give no sprint, so it used the permitted answer. Without examples (**zero-shot**), the model picks a format itself, as the vague request did. The project manager's report used Finding for N4 because neither example shows an Issue line, and it added a title. Read the result against the card.

## Part E: Add the Missing Decision Row With a Targeted Repair

The vague draft from Part B has one fault worth fixing: N1's decision has no row. Rewriting the whole prompt would produce a new draft with new surprises. A targeted repair names the one fault and asks to keep the rest.

**Step 6. Add an AI Output called Targeted repair.**

Its prompt reads the vague draft and the notes (two chips):

```text
Here is a RAID draft: [Vague request] Repair one thing only. Note N1 in [Meeting notes] records a decision, so add a Decision row for it that quotes N1. Keep every other row exactly as it is.
```

Close the panel and press the **Play** inside the new widget.

*What you should see:* when we ran it, the same log with one new table at the end: **Dec1, Decision, "Customer Service agreed to keep using the current rebooking message.", N1, "Decided — no further action recorded"**. We compared the other rows one by one: unchanged.

*Reflection:* two details to notice. The model named the row **Dec1** because D1 was already taken by a Dependency: the vague draft's own choice of RAID letters now gets in the way. And the closing note still says N1 was left out of the log. We asked it to keep everything else, so it kept a sentence that is now wrong. A targeted repair fixes what you name; you still read the rest.

## Compare your answer

| | Vague request | Four-part request |
|---|---|---|
| What RAID means | Risks, Assumptions, Issues, Dependencies | Risks, Actions, Issues, Decisions |
| Rows | 13, many from the discussion | 3, one per note |
| N1's decision | Missing | Decision row, quoted |
| N2's owner | "Owner to be confirmed" (as an Issue) | Unconfirmed |
| Checkable against the notes | Partly: sources point to sections, not notes | Yes: every row quotes its note |

Your vague draft may be shorter or longer and use other row types. It is right to call it weak if you can name at least one decision it made that the notes did not make.

**Post in the class chat** (do not Submit): your role's document, and beside each line the note it came from. Working alone, keep the same two columns in your notes instead; you use them in Lab 6.

## What you can do now

- Build a Flow with an input and an AI Output that reads it through an @ reference
- Write a request with a goal, context, source and expectations, and say which guess each part removes
- Use examples to set a format, and check that no fact came from them
- Repair one fault with a targeted follow-up and check the rest

## Challenge

1. Remove the **Context** sentence from your Four-part request and run it again. Expect the model to choose its own meaning for RAID once more.
2. Write your role's document from a second card. Which facts did both documents pick, and which did only one pick? If neither card is the project manager's, expect both to say one of four links showed the cancelled flight and neither to give a cause. If one is the project manager's card, expect only that one to mention N1 and N2, with N2's owner Unconfirmed.

## Resources

- [Anthropic: Prompt engineering overview](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview)
- [Anthropic: Reduce hallucinations](https://docs.claude.com/en/docs/test-and-evaluate/strengthen-guardrails/reduce-hallucinations)
- [Brown et al., Language Models are Few-Shot Learners (2020)](https://arxiv.org/abs/2005.14165)
