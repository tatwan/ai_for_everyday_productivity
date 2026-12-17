# Lab 5: How to turn meeting notes into a reliable first draft

## Goal

After the disruption review, the incoming shift lead needs the meeting's outcome in the team's RAID log: what was agreed, and what is still open. You have the meeting notes and an AI assistant.

You will ask for the log entries twice, once in one line and once in a structured request, and check each draft against the notes. Then you will draft your own role's document from the same notes, and repair one fault in a draft without starting again.

## The lesson: when a request leaves something out, the model fills the gap with a guess

The model writes from what it receives (Lab 1). Whatever the request does not say, the model still has to decide. If you ask for a RAID log without explaining what RAID means in your organisation, the model may use a different definition. The same goes for what a term means, which part of the text counts, what format to use, how many items to write, what to do when a fact is missing. It decides each one from what usually follows text like yours, not from what your team does. The reply then looks finished, and the decisions inside it are invisible unless you look for them.

So include the information the AI assistant needs to produce the document your team expects. This lab uses four parts:

- **Goal:** what to produce, and from which input.
- **Context:** what the words mean here, and who reads the result. ("In this team, RAID means Risks, Actions, Issues and Decisions.")
- **Source:** which text to use, and an instruction to quote its words. Quoted words let you check each line against the source in seconds.
- **Expectations:** the columns, the length, and a permitted answer for a missing fact ("Unconfirmed"), so the model does not invent one.

Two more tools follow. **Few-shot** prompting gives the model a few examples of the result you want; it copies their shape. The examples show the format; the facts still come from the source. And when one thing in a draft is wrong, a **targeted repair** names that one fault and asks to keep the rest, instead of starting again.

## What you will do

- Warm up on a ready-made Flow, then build your own: an input that holds the notes and AI Outputs that read it with an **@ reference**
- Ask for RAID log entries in one vague line, and list the decisions the model made
- Ask again with a goal, context, source and expectations, and compare
- Draft your own role's document using the examples from your role card
- Repair one fault in a draft and check that nothing else changed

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

⚠️ **Do not press Submit until you have finished this lab, including its Challenge.** Submit asks you to confirm that "your solution can no longer be modified". After that, you cannot edit the widgets or ask Whiskers for changes in this canvas.

## Part A: Warm Up on the Headline Example

**Step 1. Open Prompting Techniques and read what is already there.**

On the event page, press **Start challenge** on **Prompting Techniques**.

*What you should see:* a small ready-made Flow. Two Text Inputs, **Product Name** ("Wireless noise-canceling earbuds") and **Target Audience** ("Young professionals"), and one AI Output, **Generated Headline**, that reads "You're all set to Play".

![The Prompting Techniques canvas](resources/20-prompting-techniques-canvas.png)

Press the pencil on **Generated Headline**'s header and read its **Prompt** tab. Each green chip in the prompt is a widget the headline reads. Check which chips are there:

- **Both chips, Product Name and Target Audience:** the headline is written from whatever the two boxes hold. Go on.
- **Only Product Name:** the prompt reads something like "Create a catchy product headline for [Product Name]", so the headline ignores the audience box. Click at the very end of the prompt and type `, written for `. Then type `@Target`: a list appears; click **Target Audience** in it. The prompt now reads "Create a catchy product headline for [Product Name], written for [Target Audience]", with two green chips.

Close the panel with the ×, then press the exit arrow (**Leave edit**).

**Step 2. Repurpose the two inputs for the airline and press Play.**

Replace the text in the two boxes:

- **Product Name:** `The rebooking link in the airline's app`
- **Target Audience:** `Passengers whose connecting flight was cancelled`

Press **Play** at the top.

*What you should see:* a headline about the rebooking link, written for passengers. Your headline will differ from anyone else's. Read it the way you read the replies in Lab 1: does it promise anything (a faster rebooking, a guaranteed seat) that nobody told the model?

*Reflection:* you changed two inputs and the same prompt wrote for a new product and a new reader. That is the pattern of every Flow in this course: a prompt written once, with chips for the parts that change. The prompt behind this headline says nothing about what the product may promise, so the model decides. The rest of this lab is about closing gaps like that one.

## Part B: Build a Flow That Holds the Notes

You add your own widgets below the headline example. Leave the example as it is: it reads only its own two boxes, so nothing you build below changes it.

**Step 3. Enter edit mode and add a Text Input called Meeting notes.**

Press **Edit** (the pencil with the word Edit, top right). The header now shows **+** (**Add widget or variable**) and an exit arrow (**Leave edit**). Press **+** → **Widget** → **Text Input**.

![The Add widget list](resources/15-add-widget-menu.jpg)

A settings panel opens. Type `Meeting notes` in **Widget name** and close the panel with ×. Open `F2 Disruption review notes.md` in this folder, select all of its text, copy it and paste it into the new box.

*What you should see:* a widget titled **Meeting notes** whose box ends with the three notes and a short **Data in these notes** section: "These notes contain no passenger names, booking references or contact details. The passenger comment above was shared with those details removed."

*Another way: File Upload.* PartyRock's **File Upload** widget takes .pdf, .docx, .pptx, .html, .csv and .json files, so the Word file can go in as it is. We ran this lab with pasted text; if you upload instead, name the widget `Meeting notes` so the prompts below still work.

![The File Upload widget's settings](resources/16-file-upload-widget-editor.jpg)

*Reflection:* the notes are now an input like the complaint in Lab 1. Any prompt can read them through an @ reference, without retyping them.

## Part C: Ask the Vague Way First

**Step 4. Add an AI Output called Vague request.**

Press **+** → **Widget** → **AI Output**. Name it `Vague request`. On the **Prompt** tab, select all the default text ("Write a haiku based on this content: ...") and delete it. Type `Turn @Meet`: a list appears; click **Meeting notes** in it. Finish the sentence so the prompt reads:

```text
Turn [Meeting notes] into entries for the RAID log.
```

`[Meeting notes]` is the green chip. Close the panel with the ×. The new widget reads **You're all set to Play**; press the **Play** inside it. Only the widgets that need a run are run: the headline you made in Step 2 is not run again.

*What you should see:* **Thinking...**, then a long log. When we ran it, it was headed "RAID Log — Cancelled Connections" and had four tables: Risks R1 to R4, **Assumptions** A1 and A2, Issues I1 to I4, **Dependencies** D1 to D3. Its owners said "Unowned", "Owner not stated" or "Pending". It had **no Action row and no Decision row**. Its closing note said N1 was "recorded as an outcome" and left it out of the log.

*Reflection:* before you read ours, check your own draft against N1, N2 and N4 and write down in your notes every decision the model made that the notes did not make for it: what RAID stands for, which text it used, which rows it added, which note it left out.

In our run, the model kept N2's "Owner to be confirmed" as an Issue and did not turn the offer into a promise. Its errors were of another kind. A one-line request left it four decisions: what RAID means, which text counts as a note, which columns to use, and how many rows. It chose Assumptions and Dependencies, built rows from the discussion as well as the three notes, and dropped the one decision the meeting made. Every row cites a source, so the log looks checked. It is not the log the team keeps.

*If your result is different:* your vague draft may keep N1, or use Actions and Decisions. That is expected: a one-line request leaves the model free to choose. Look for the decisions it made anyway, such as the row types, the number of rows, an owner or a date the notes do not give. Part F works with whatever fault your draft has.

## Part D: Ask With a Goal, Context, Source and Expectations

**Step 5. Add an AI Output called Four-part request.**

Add another AI Output, name it `Four-part request`, and paste this prompt whole. `[Meeting notes]` turns into the green chip by itself. Each part sits under its own label, so you can see what each one settles:

```text
Goal
Turn the notes for the record in [Meeting notes] into entries for our RAID log.

Context
Our team uses RAID to mean Risks, Actions, Issues and Decisions.
The incoming shift lead needs to know what was agreed and what is still open.

Source
Use only N1, N2 and N4 from the notes for the record.
Quote the words from the note that support each entry.

Expectations
Create a table with four columns: Type, Entry, Owner and Source.
If nobody was assigned to an action, write Unconfirmed.
Do not add a deadline unless the notes give one.
```

Close the panel and press the **Play** inside the new widget.

*What you should see:* when we ran it, a title and three rows, one per note. Each Entry was the model's own sentence followed by the note's words as a quote:

| Type | Entry | Owner | Source |
|---|---|---|---|
| Decision | The current rebooking message will continue to be used, with no changes made at this time. Quote: "Customer Service agreed to keep using the current rebooking message." | Customer Service | N1 |
| Action | The wording of the rebooking message is to be reviewed. Quote: "Operations offered to review the wording. Owner to be confirmed." | Unconfirmed | N2 |
| Issue | Of four link checks on bookings with a confirmed replacement flight, one link still displayed the cancelled flight instead of the replacement, and the cause has not been identified. Quote: "One still showed the cancelled flight. No cause was recorded." | Unconfirmed | N4 |

Now check each row against its note, the strongest check you have. Put the model's sentence beside its quote and ask: does the sentence say anything the quote does not?

*Reflection:* compare the two drafts. Which differences can you trace to the instructions you added? The **context** fixed what RAID means, the **source** fixed which notes count and asked for their words, the **expectations** gave the columns, a permitted answer, "Unconfirmed", for a missing owner, and no deadlines. The rows still need reading. In our run, the Decision row added "with no changes made at this time", which N1 does not say, and the Action row turned an **offer** into "is to be reviewed". Because each row carries its quote, both slips take seconds to find.

Look at the Issue row too. N4 says no cause was **recorded**; the draft says the cause has not been **identified**. Could someone know the cause without having written it in the meeting notes? Which sentence can you defend using the evidence you have? Asking for the source's words is what made the rows checkable. Compare the final draft with the notes; do not rely on the **Thinking** panel to explain where an error came from.

## Part E: Shape Your Role's Document With Examples

**Step 6. Pick your role and add a third AI Output.**

Pick the role closest to your job: project manager, Agile project manager or Scrum Master, business analyst, or data analyst. [`role-cards.md`](resources/role-cards.md) explains each document; everything you need to paste is below. Add an AI Output named after your document (for example `Backlog item`), paste your role's prompt whole, close the panel and press the **Play** inside the new widget.

Each prompt has three parts: what to write from which note, the rule about facts, and examples of the format. The examples are about other topics on purpose: they show the shape, and the facts must still come from the notes.

**Project manager** (widget name `Status report`):

```text
Write a status report for the project's sponsor from notes N1, N2 and N4 in [Meeting notes], in the format of the three examples. Take the facts only from the notes. If the notes do not give a fact, write Not stated in source.

Example 1: Decision: Keep the paper boarding-pass printers at the gate until the app update is live. (Note 3)
Example 2: Open action: Ground staff offered to update the gate signs. Owner: Unconfirmed. (Note 5)
Example 3: Issue: Two of five kiosks printed the old gate number. No cause was recorded. (Note 2)
```

**Agile project manager or Scrum Master** (widget name `Backlog item`):

```text
Write a backlog item for the team's board from note N4 in [Meeting notes], in the format of the two examples. Take the facts only from the notes. If the notes do not give a fact, write Not stated in source.

Example 1: As a passenger, I want my boarding pass in the app, so that I do not print it. Given a checked-in passenger, when they open the app, then the boarding pass is shown. Status: Ready for sprint planning.
Example 2: As a customer service agent, I want a passenger's previous calls on screen, so that I do not ask again. Given a returning caller, when the customer service agent opens the case, then earlier calls are listed. Status: Proposed.
```

**Business analyst** (widget name `Requirement`):

```text
Write a requirement for the change, with the question it leaves open, from note N4 in [Meeting notes], in the format of the two examples. Take the facts only from the notes. If the notes do not give a fact, write Not stated in source.

Example 1: Observation: Two of five self-service kiosks printed the old gate number. (Note 2) Requirement: The kiosk prints the gate shown on the departures board. Open question: What should the kiosk print when the gate is not yet assigned?
Example 2: Observation: Agents re-type the passenger's phone number on each call. (Note 4) Requirement: The case screen shows the phone number already on the booking. Open question: Which number wins when the booking has two?
```

**Data analyst** (widget name `Checked count`):

```text
Write a checked count, with what it does and does not cover, from note N4 in [Meeting notes], in the format of the two examples. Take the facts only from the notes. If the notes do not give a fact, write Not stated in source.

Example 1: Count: 3 kiosks printed the wrong gate. Out of: 12 kiosks checked. Share: 25% of kiosks checked. Does not cover: how many passengers went to the wrong gate. (Note 6)
Example 2: Count: 9 calls mentioned a missing bag tag. Out of: 60 calls sampled. Share: 15% of sampled calls. Does not cover: calls outside the sample. (Note 1)
```

*What you should see (Scrum Master, when we ran it):*

> **As a passenger**, I want the rebooking link to show my confirmed replacement flight, so that I do not have to call to find out whether I have a seat.
> Given a passenger whose connecting flight was cancelled and who has a confirmed replacement flight, when they open the rebooking link, then the page shows the confirmed replacement flight and not the cancelled flight.
> Status: Not stated in source.

*What you should see (the other cards, when we ran them):*

- **Project manager:** a bold title the examples did not have, then "Decision: Customer Service agreed to keep using the current rebooking message. (Note N1)", "Open action: Operations offered to review the wording. Owner: Unconfirmed. (Note N2)" and "Issue: Four checks each had a confirmed replacement flight. Three links displayed the replacement. One still showed the cancelled flight. No cause was recorded. (Note N4)".
- **Business analyst:** "Observation: One of four rebooking link checks still displayed the cancelled flight instead of the confirmed replacement. (Note N4)", "Requirement: The rebooking link displays the confirmed replacement flight whenever one exists on the booking." and "Open question: What caused the one link to still show the cancelled flight?"
- **Data analyst:** "Count: 1 link still showed the cancelled flight.", "Out of: 4 link checks, each with a confirmed replacement flight.", "Share: 25% of checked links." and "Does not cover: how many passengers have seen this problem; no cause was recorded. (Note N4)"

*Reflection:* this is **few-shot** prompting: a few examples of the result you want. The reply took the examples' shape (story, Given-When-Then, Status) and none of their facts. It did not copy "Ready for sprint planning": the notes give no sprint, so it used the permitted answer. In **zero-shot** prompting, you describe the task without providing worked examples. You can still specify the format, as you did in Part D. In few-shot prompting, you also provide examples to demonstrate how the finished document should look. The project manager's report used all three labels, Decision, Open action and Issue, because its three examples show all three; in an earlier run with only two examples, it labelled N4 **Finding** instead of Issue. It still added a title nobody asked for. Read the result against the card.

## Part F: Repair One Fault With a Targeted Request

Rewriting the whole prompt would produce a new draft with new surprises. A **targeted repair** names one fault and asks to keep the rest.

**Step 7. Choose one fault to repair.**

Check your vague draft from Part C against N1, N2 and N4. Did it:

- leave out a decision?
- assign an owner who was never confirmed?
- introduce a deadline the notes do not give?
- suggest a cause for the link problem?

Choose one error to repair and write it down, with the note that shows it is wrong.

If your draft contains none of these errors, use the practice draft instead. Add a Text Input called `Practice draft` and paste this table into it. It contains one mistake, on purpose:

```text
| Type | Entry | Owner | Source |
|---|---|---|---|
| Decision | Customer Service agreed to keep using the current rebooking message. | Customer Service | N1 |
| Action | Operations will review the wording of the rebooking message. | Operations | N2 |
| Issue | One of four links still showed the cancelled flight. No cause was recorded. | Unconfirmed | N4 |
```

**Step 8. Add an AI Output called Targeted repair.**

The prompt reads the draft and the notes (two chips), names one fault and the note behind it, and asks to keep the rest. Use the version that fits your Step 7.

If you repair your own vague draft, fill in the middle line with your fault and its note:

```text
Here is a RAID draft: [Vague request]

Repair one thing only: <the fault, and the note in [Meeting notes] that shows it>.
Keep every other row exactly as it is.
```

In our run the fault was the missing decision, so the middle line read: `Note N1 in [Meeting notes] records a decision, so add a Decision row for it that quotes N1.`

If you use the practice draft:

```text
Here is a RAID draft: [Practice draft]

Repair one thing only: note N2 in [Meeting notes] says Operations offered to review the wording and the owner is to be confirmed. Rewrite the Action row so it quotes N2 and its Owner is Unconfirmed.
Keep every other row exactly as it is.
```

Close the panel and press the **Play** inside the new widget.

*What you should see (our vague draft, the missing N1):* when we ran it, the same log with one new table at the end: **Dec1, Decision, "Customer Service agreed to keep using the current rebooking message.", N1, "Decided — no further action recorded"**. We compared the other rows one by one: unchanged.

*What you should see (the practice draft):* when we ran it, the same three-row table with one row changed: **Action, "Operations offered to review the wording. Owner to be confirmed.", Unconfirmed, N2**. The Decision and Issue rows came back word for word.

*Reflection:* compare the repaired draft with the draft before it, row by row. Did the repair change only what you named? In our run on the vague draft, two details stood out. The model named the row **Dec1** because D1 was already taken by a Dependency: the vague draft's own choice of RAID letters now gets in the way. And the closing note still said N1 was left out of the log. We asked it to keep everything else, so it kept a sentence that is now wrong. A targeted repair fixes what you name; you still read the rest.

## Compare your answer

| | Vague request | Four-part request |
|---|---|---|
| What RAID means | Risks, Assumptions, Issues, Dependencies | Risks, Actions, Issues, Decisions |
| Rows | 13, many from the discussion | 3, one per note |
| N1's decision | Missing | Decision row, quoted |
| N2's owner | "Owner to be confirmed" (as an Issue) | Unconfirmed |
| Checkable against the notes | Partly: sources point to sections, not notes | Yes: every row quotes its note |

Your vague draft may be shorter or longer and use other row types. It is right to call it weak if you can name at least one decision it made that the notes did not make.

Before you move on, write your role's document in your notes, with the note each line came from beside it: you use it in Lab 6's challenge. If you are working with others in a breakout room, compare documents from two different cards and look for a fact that only one of them picked.

## Challenge

1. Remove the **Context** sentence from your Four-part request and run it again. Expect the model to choose its own meaning for RAID once more.
2. Turn the headline example into a passenger notice. Keep the two input widgets as they are, and change the **Generated Headline** prompt to: "Write a two-sentence notice to passengers about this change: [Product Name]. The readers are: [Target Audience]. Do not promise a date or a refund." Put a change in **Product Name**, for example `The rebooking link now shows the replacement flight`, and press **Play**. Expect a notice with no date and no refund; read it for any other promise.
3. Write your role's document from a second card. Which facts did both documents pick, and which did only one pick? If neither card is the project manager's, expect both to say one of four links showed the cancelled flight and neither to give a cause. If one is the project manager's card, expect only that one to mention N1 and N2, with N2's owner Unconfirmed.

## What you can apply at work

When drafting from meeting notes, define the document, explain your team's terminology, identify the permitted sources and say how missing information should appear. Keep the original notes beside you when you review the draft. A four-part request to copy and adapt for your own role:

```text
Goal
<The document to produce, and from which input.>

Context
<What your team's terms mean. Who reads the result, and what they need from it.>

Source
<Which notes or sections to use.>
Quote the words from the source that support each entry.

Expectations
<The format: columns, lines or sections, and the length.>
If a fact is missing, write <your permitted answer, for example Unconfirmed>.
Do not add <a deadline, an owner, a cause> unless the source gives one.
```

## Finish the lab

You do not need to press **Submit**. If you do, the canvas locks: no more Edit or Whiskers. Lab 6 starts in a new canvas, so it does not need this one. If the header shows **+** and an exit arrow, press **Leave edit**. Press the **Event** icon in the left panel to go back to the list of challenges.

## Resources

- [Anthropic: Prompt engineering overview](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview)
- [Anthropic: Reduce hallucinations](https://docs.claude.com/en/docs/test-and-evaluate/strengthen-guardrails/reduce-hallucinations)
- [Brown et al., Language Models are Few-Shot Learners (2020)](https://arxiv.org/abs/2005.14165)
