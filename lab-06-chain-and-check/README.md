# Lab 6: How to chain requests with a check step and test the chain on a second note

## Goal

The RAID log from Lab 5 will be drafted again after every review meeting, so the team wants a workflow it can reuse, not a single prompt. A mistake in a reusable workflow can affect every document produced from it. Before the team adopts the workflow, you need to test how it handles missing information and incorrect assumptions.

You will split the work into a chain of small steps, add a step that checks the result, and then test the chain twice: once with an error you plant yourself, and once with a later meeting note that changes what the correct answer is. Your question throughout: does the workflow follow the evidence?

## The lesson: split the work into steps, and check against the source, not the last step

One big request asks the model to do several jobs at once: find the actions, decide their owners, lay them out as a log. When the result is wrong, you cannot tell which job went wrong. A **prompt chain** splits the work: each widget does one job, and its output becomes the next widget's input. Each link is small enough to check on its own.

A chain has a weakness, too. Each step takes the previous step's output as given. If the first step writes an owner the notes do not give, the second step copies it, and the log looks consistent. Two widgets that agree may both be repeating the first one's mistake.

That is why the last step in this lab is a **check step** that reads the **source** again, the meeting notes, and quotes the words behind every field. Asking a widget to check its own output does not do this: it reads the same mistaken text it wrote. A check step is still a model writing a reply, so it can miss an error too. Introduce a mistake you can recognise and check whether the workflow catches it.

Two PartyRock tools help. A **Variable** holds fixed text, such as the log's columns, once, so every prompt that reads it uses the same format. And once the widgets work, the chain is a **template**: the same instructions, run again whenever the notes change. A template is tested the way any check is tested: on a planted error, and on a new case.

This is the chain you will build. The meeting notes reach every step, including the check:

```mermaid
flowchart LR
    N["Meeting notes<br/>(Text Input)"] --> A["Action rows<br/>(AI Output)"]
    A --> R["RAID log<br/>(AI Output)"]
    F["RAID format<br/>(Variable)"] --> R
    N --> R
    R --> C["Check<br/>(AI Output)"]
    N --> C
```

## What you will do

- Build a chain of three widgets: extract the actions, format them as a RAID log, check every row against the notes
- Keep the log's columns in a Variable
- Plant one wrong rule in the first step and see which step catches it
- Add a note from a later meeting and see whether the chain follows it

## Before you start

You need the event open in the browser you joined with. This lab starts in a new canvas, **Anatomy of a Prompt**, so the widgets you built in Lab 5 stay where they are and do not run again here. Everything this lab needs is in its own files.

Files in [`resources/`](resources/): the meeting notes (`F2 Disruption review notes.md` and `.docx`) and a note from a later meeting of the same review (`N3 test note.md` and `.docx`):

> **N3** The meeting chair assigned Operations to review the wording.

⚠️ **Do not press Submit.** Submit asks you to confirm that "your solution can no longer be modified", then turns off Edit and Whiskers for this canvas.

![The Submit dialog](resources/17-submit-dialog.jpg)

## Part A: Extract the Actions With Their Evidence

**Step 1. Open Anatomy of a Prompt and put the meeting notes in it.**

On the event page, find **Anatomy of a Prompt** and press **Start challenge**.

*What you should see:* a small ready-made Flow with two widgets: a Text Input called **Topic**, which holds the word "plants", and an AI Output called **Blog Post**, whose prompt is "Write about [Topic]". You use both: Topic becomes the box for the meeting notes, and Blog Post becomes the first step of the chain.

Press **Edit** (the pencil with the word Edit, top right) to enter edit mode. Press **Edit widget** (the pencil on the **Topic** widget's header). In the settings panel, change **Widget name** from `Topic` to `Meeting notes`, clear its pre-fill value ("plants"), and close the panel with the ×. Then open `F2 Disruption review notes.md` in this lab's `resources/` folder, select all of its text, copy it and paste it into the **Meeting notes** box.

*What you should see:* a widget titled **Meeting notes** whose box ends with the three notes for the record, N1, N2 and N4, and a short **Data in these notes** section.

**Step 2. Turn Blog Post into an AI Output called Action rows.**

Press **Edit widget** on **Blog Post**. Change **Widget name** to `Action rows`. On the **Prompt** tab, select all of the text, delete it, and type the prompt below. Where the chip goes, type `@Meet` and pick **Meeting notes** from the list.

```text
From the notes for the record in [Meeting notes], list each action or decision as Action, Status, Owner, Deadline and Evidence. Copy the exact words of the note as Evidence. If no owner is assigned, write Unconfirmed. If no date is given, write Not stated in source.
```

Close the panel with the × and press the **Play** inside the new widget.

*What you should see:* when we ran it, two entries.

| Note | Action | Status | Owner | Deadline | Evidence |
|---|---|---|---|---|---|
| N1 | Continue using the current rebooking message | Decision/Agreed | Customer Service | Not stated in source | "Customer Service agreed to keep using the current rebooking message." |
| N2 | Review the wording of the rebooking message | Offered | Unconfirmed | Not stated in source | "Operations offered to review the wording. Owner to be confirmed." |

It added a note that N4 is left out because it "records the findings of the link checks ... not an action or decision". On another run it listed N4 as a third row, with no action and owner Unconfirmed.

*Reflection:* this step does one job, so it is easy to check: each row with the exact words behind it. N4 is a finding, not an action; the next step turns it into an Issue either way.

## Part B: Fix the Format in a Variable and Build the RAID Log

**Step 3. Add a Variable called RAID format.**

In edit mode, press **Edit widget** on any widget. The panel's left column has two tabs, **Widgets** and **Variables**. Open **Variables**, press **+**, type `RAID format` in **Variable name** and this in **Content**:

```text
Type (Risk, Action, Issue or Decision), Entry with any due date, Owner, Source
```

Close the panel. The **+** at the top right also lists **Variable**.

*What you should see:* the Variables tab lists **RAID format**. A Variable has no box on the canvas.

*Reflection:* a Variable holds fixed text once. Every prompt that reads `[RAID format]` gets the same four columns on every run, so a change of format is made in one place.

**Step 4. Add an AI Output called RAID log.**

Add an AI Output named `RAID log` with this prompt. It holds three chips. Type `@Action` and pick **Action rows**; type `@RAID` and pick **RAID format**, which the list shows under **Variables**; type `@Meet` and pick **Meeting notes**. When two names match what you typed, click the one you want in the list.

```text
Turn [Action rows] into a RAID log using [RAID format]. Add N4 from [Meeting notes] as an Issue. Keep each Owner exactly as given.
```

Close the panel, press **Leave edit** (the exit arrow), then **Play** at the top.

*What you should see:* RAID log first shows "Waiting on Action rows to generate first...", then a table with the four columns from RAID format. When we ran it, three rows:

| Type | Entry | Owner | Source |
|---|---|---|---|
| Decision | N1: Keep using the current rebooking message. Customer Service agreed to keep using the current rebooking message. No change agreed; no deadline stated. | Customer Service | F2 Disruption review notes |
| Action | N2: Review the wording of the rebooking message. Operations offered to review the wording. Owner to be confirmed. No deadline stated. | Unconfirmed (Operations offered, but owner to be confirmed) | F2 Disruption review notes |
| Issue | N4: Link checks found inconsistent display of replacement flights, followed by N4 in the note's words. No deadline stated. | Unconfirmed | F2 Disruption review notes |

In our run the Source column named the document, not the note; on another run it showed N1, N2 and N4. Read the Action row against N2 word by word: it keeps "review" and gives no date. It does add "of the rebooking message", which N2 does not say. The N1 row adds "No change agreed", which N1 does not say either.

*Reflection:* look at the RAID log prompt again: it reads **Action rows** and **Meeting notes**. The RAID log received both the extracted actions and the notes. Its prompt says only "Keep each Owner exactly as given"; it says nothing about the wording of each entry. Keep that in mind for Step 6: will it copy an earlier mistake even though the original notes are available?

## Part C: Add the Check Step and Plant an Error

**Step 5. Add an AI Output called Check.**

Press **Edit**, then add an AI Output named `Check` (chips: **RAID log** and **Meeting notes**):

```text
Compare the RAID log below with the original meeting notes.

[RAID log]

Original meeting notes:
[Meeting notes]

For each row, check the entry, owner and any deadline separately.
Quote the words in the notes that support each field.
If the notes do not support a field, write Not supported.
If a value is an interpretation rather than an exact quotation,
explain what you inferred.
```

Type the prompt with its line breaks, or paste it whole. Each name in square brackets becomes a chip.

Leave edit. Before you press **Play**, look at N2 yourself: has anyone been assigned to the review? What would you expect the Check to say about the Action row? Write your answer down, then press **Play** at the top.

*What you should see:* a section per row, with the entry, owner and deadline checked separately, and a summary table at the end. When we ran it:

- **N1:** it said "No change agreed" does not appear in N1 and is "an inference drawn from the discussion section", quoting "No new wording was proposed at the meeting".
- **N2:** it called the entry an "exact match" and quoted N2 for the owner. It did **not** flag "of the rebooking message".
- **N4:** it called "inconsistent display of replacement flights" a paraphrase, and marked the owner "Not supported by text — inferred from absence of any named owner".
- **Deadlines:** "Supported by absence" for every row.

In an earlier run, with a shorter Check prompt, the same phrase "of the rebooking message" was the one thing it flagged. In the planted-error run in Step 6 it flagged it again, as "an inference".

*Reflection:* both earlier widgets used the phrase "of the rebooking message", although N2 says only "the wording". It is a reasonable interpretation, because the review was about the message, but it is not an exact quotation. Both widgets repeated the same unsupported wording, and our Check called it an exact match. The Check did catch two other additions, "No change agreed" and the N4 summary phrase, because it was asked to quote the notes for every field and to explain any inference. A check step reduces the risk; it does not remove it.

*If your result is different:* if your Check marked every row supported, compare it with what you wrote down before you pressed Play. Did it quote the sentence you used? If it missed a difference you can see, as ours missed "of the rebooking message", record that too: you have just found a limitation in your verification step.

**Step 6. Plant a wrong rule and watch the chain run in order.**

Press **Edit**, then **Edit widget** (the pencil on **Action rows**' header), and change one word in its owner rule: "If no owner is assigned, write **Unconfirmed**" becomes "write **Operations**". Close the panel and leave edit.

*What you should see:* Action rows shows **Content is outdated** because its prompt changed; RAID log and Check show it because they read Action rows. Press **Play** at the top. RAID log and Check show "Waiting on ... to generate first..." and run after the widget they read. When we ran it, Action rows put **Operations** as N2's owner, with the status "Offered — owner to be confirmed", and left N4 out as a finding. RAID log copied the owner: Action, "Operations offered to review the wording of the rebooking message. Owner to be confirmed.", Owner **Operations**. Its N4 row had the owner "Not stated in source". The Check called N2's owner "inconsistent with the source", quoted "Owner to be confirmed", and named it "the most significant discrepancy found". This time it also flagged "of the rebooking message" as an inference.

*Reflection:* the error started in the first widget and the RAID log repeated it, even though it also read the notes. Notice that the RAID log row now says "Owner to be confirmed" in its Entry and Operations in its Owner column, and nothing in the chain stopped that. The Check caught it in our run because it checked the owner on its own and quoted the notes. If your Check did not flag the planted owner, write that down: a check step can miss an error, which is why you test it with one you planted. Put the word back to **Unconfirmed**, close the panel and press **Leave edit** before you go on.

## Part D: Test the Template on a Later Note

The widgets you built are now a **template**: fixed instructions, with only the notes changing from run to run.

**Step 7. Add the later note and run the chain.**

Open `N3 test note.md`, copy its two lines and paste them at the very end of the **Meeting notes** box, after its last line ("...shared with those details removed."). Press **Play** at the top.

*What you should see:* the result can take one of two shapes. When we ran it with the current prompts, Action rows listed N2 and N3 separately: N2 with owner Unconfirmed and the status "Offer made; not yet a confirmed assignment", and N3 with owner **Operations** and the evidence "The meeting chair assigned Operations to review the wording." RAID log then had four rows: Decision (N1), Action (N2, Unconfirmed), a row for N3, "Operations assigned by the meeting chair to review the wording of the rebooking message", owner Operations, and Issue (N4). It typed the N3 row as a **Decision**. In an earlier run, with a shorter Check prompt, the chain merged N2 and N3 into one Action row with owner Operations and both notes quoted as evidence.

The Check quoted N3 for the N3 row's entry and owner and marked both supported. It explained that "Unconfirmed" on N2 is an interpretation of "Owner to be confirmed". It did not flag "of the rebooking message" on the N3 row.

*Reflection:* this time Operations is right, because N3 says so, and the work is still a **review**. Compare it with Step 6, where the same owner came from a wrong rule. Both runs list Operations as the owner. Which note supports that assignment? Only the Check's quotes show where each came from. If your log keeps N2 as an open Action next to N3, ask yourself what the team should see: one action that now has an owner, or an offer and an assignment side by side? Delete the two N3 lines when you are done.

## Compare your answer

| Step | What a correct output has |
|---|---|
| Action rows | N1 and N2, each quoting its note; owner Unconfirmed for N2; N4 left out or marked as no action |
| RAID log | Decision (N1), Action (N2, Unconfirmed), Issue (N4), with a Source column; no date anywhere |
| Check | Entry, owner and deadline checked separately; a quote for each, Not supported where the notes give nothing, and an explanation of each inference. Ours missed "of the rebooking message" once |
| Planted error | Operations as N2's owner in both earlier widgets; the Check flags it with N2's "Owner to be confirmed" |
| Later note | Owner Operations for the wording review, supported by N3, either as its own row or merged with N2; the work still a review |

Before you move on, write two things in your notes: what the Check said about the planted error, and one prompt you changed after reading an output.

## Challenge

1. Check a role document against the notes. With a partner, swap your Lab 5 documents. Alone, use your own. Mark each sentence with the note behind it, or with "no note". Expect a line that repeats N4, such as the project manager's Issue line, to pass, and any added cause or date to fail.
2. Add an AI Output called `Staff update` that drafts a two-sentence staff update from `[RAID log]`. Run it, then ask: would the Check have caught a mistake in the update? Expect no: it checks the log, not the update. Every output that leaves the team needs its own check against the notes.

## What you can apply at work

Test an AI workflow with an error you already know about. Then give it a new case where the correct answer changes, and check whether the workflow follows the evidence both times. The PartyRock event ends, so here is the chain to rebuild in any AI assistant, one request after another, pasting the source into each:

```text
1. Extract:  From the source below, list each <item> with <fields>. Copy the exact
             words of the source as Evidence. If a field is missing, write <answer>.
2. Format:   Turn the list below into <your format>. Keep each field exactly as given.
3. Check:    Compare the result below with the source below. For each row, check each
             field separately. Quote the words in the source that support it, write
             Not supported if there are none, and explain anything you inferred.
Before you trust it: plant one error in step 1 and confirm that step 3 flags it.
```

## Finish the lab

You do not need to press **Submit**. If you do, the canvas locks: no more Edit or Whiskers. Press **Leave edit** if you are in edit mode, then the **Event** icon in the left panel to go back to the list of challenges.

## Resources

- [Anthropic: Chain complex prompts](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/chain-prompts)
- [PartyRock FAQ](https://partyrock.aws/faq)
