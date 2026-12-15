# Lab 6: How to chain requests with a check step and test the chain on a second note

## Goal

You split one big request into a chain of small ones (extract the actions, format them as a RAID log, check every row against the notes), plant one wrong rule in the first step, and then add a note from a later meeting. The check step reads the notes again, so it catches an owner that both earlier steps agree on and the notes do not support. The later note tests whether the Owner column changes when the notes change, and whether the Check shows which note each owner comes from.

## What you will learn

- What a **prompt chain** is: one widget's output becomes the next widget's input
- How to keep a format fixed in a **Variable**, so every run uses the same columns
- What a **check step** does that asking the same widget to check its own output does not: it reads the source again
- How to test a chain, kept as a **template**, on a planted error and on a later note

## Before you start

You continue in the **Prompting Techniques** canvas from Lab 5, with its **Meeting notes** input. If that canvas is locked or missing, open **Anatomy of a Prompt** instead. It opens with two widgets: a **Topic** input that holds "plants" and a **Blog Post** AI Output whose prompt is "Write about [Topic]". Press **Edit widget** (the pencil on the Topic widget's header), rename it `Meeting notes`, clear its pre-fill value, close the panel and paste the notes into it. You can turn **Blog Post** into the Action rows widget in Step 1 instead of adding a new one. We ran Parts B to D in this canvas.

Files in [`resources/`](resources/): the meeting notes (`F2 Disruption review notes.md` and `.docx`) and a note from a later meeting of the same review (`N3 test note.md` and `.docx`):

> **N3** The meeting chair assigned Operations to review the wording.

⚠️ **Do not press Submit.** Submit asks you to confirm that "your solution can no longer be modified", then turns off Edit and Whiskers for this canvas.

![The Submit dialog](resources/17-submit-dialog.jpg)

## Part A: Extract the Actions With Their Evidence

**Step 1. Add an AI Output called Action rows.**

Press **Edit** (the pencil with the word Edit, top right), then **+** → **Widget** → **AI Output**. Name it `Action rows`, clear the default prompt and type the prompt below. Where the chip goes, type `@Meet` and pick **Meeting notes** from the list.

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

**Step 2. Add a Variable called RAID format.**

In edit mode, press **Edit widget** on any widget. The panel's left column has two tabs, **Widgets** and **Variables**. Open **Variables**, press **+**, type `RAID format` in **Variable name** and this in **Content**:

```text
Type (Risk, Action, Issue or Decision), Entry with any due date, Owner, Source
```

Close the panel. The **+** at the top right also lists **Variable**.

*What you should see:* the Variables tab lists **RAID format**. A Variable has no box on the canvas.

*Reflection:* a Variable holds fixed text once. Every prompt that reads `[RAID format]` gets the same four columns on every run, so a change of format is made in one place.

**Step 3. Add an AI Output called RAID log.**

Add an AI Output named `RAID log` with this prompt. It holds three chips. Type `@Action` and pick **Action rows**; type `@RAID` and pick **RAID format**, which the list shows under **Variables**; type `@Meet` and pick **Meeting notes**. When two names match what you typed, click the one you want in the list.

```text
Turn [Action rows] into a RAID log using [RAID format]. Add N4 from [Meeting notes] as an Issue. Keep each Owner exactly as given.
```

Close the panel, press **Leave edit** (the exit arrow), then **Play** at the top.

*What you should see:* RAID log first shows "Waiting on Action rows to generate first...", then a table. When we ran it, three rows:

| Type | Entry | Owner |
|---|---|---|
| Decision | N1: Customer Service agreed to keep using the current rebooking message. | Customer Service |
| Action | N2: Operations offered to review the wording of the rebooking message. Owner to be confirmed. | Unconfirmed |
| Issue | N4, in the note's words | Not stated in source |

Each row's Source column quoted its note. Read the Action row against N2 word by word: it keeps "review" and gives no date. It does add "of the rebooking message", which N2 does not say.

## Part C: Add the Check Step and Plant an Error

**Step 4. Add an AI Output called Check.**

Press **Edit**, then add an AI Output named `Check` (chips: **RAID log** and **Meeting notes**):

```text
Compare [RAID log] with [Meeting notes]. For each row, quote the words in the notes that support it, or write Not supported.
```

Leave edit and press **Play** at the top.

*What you should see:* a section per row with a quote for each field. When we ran it, every row was supported except one phrase: the check marked "of the rebooking message" in the Action row **Not supported**, because N2 says only "the wording". Both earlier widgets had written that phrase.

*Reflection:* the check reads the notes, not only the row before it. Action rows and RAID log agreed on "of the rebooking message"; only a quote from the notes showed that N2 does not say it. The second widget wrote the phrase because it read the first; only the Check, which reads the notes, found that N2 does not say it.

**Step 5. Plant a wrong rule and watch the chain run in order.**

Press **Edit**, then **Edit widget** (the pencil on **Action rows**' header), and change one word in its owner rule: "If no owner is assigned, write **Unconfirmed**" becomes "write **Operations**". Close the panel and leave edit.

*What you should see:* Action rows shows **Content is outdated** because its prompt changed; RAID log and Check show it because they read Action rows. Press **Play** at the top. RAID log and Check show "Waiting on ... to generate first..." and run after the widget they read. When we ran it, Action rows put **Operations** as owner on N2 and on N4, and RAID log copied both. The Check marked N2's owner "Partially supported / worth flagging" because N2 says "Owner to be confirmed". It marked N4's owner **Not supported**, saying the notes attribute the checks to "the team" and that a representative from Operations "was merely present".

*Reflection:* the error started in the first widget and both later widgets repeated it. The Check caught it because it read the notes. Put the word back to **Unconfirmed**, close the panel and press **Leave edit** before you go on.

## Part D: Test the Template on a Later Note

The widgets you built are now a **template**: fixed instructions, with only the notes changing from run to run.

**Step 6. Add the later note and run the chain.**

Open `N3 test note.md`, copy its two lines and paste them at the very end of the **Meeting notes** box, after its last line ("...shared with those details removed."). Press **Play** at the top.

*What you should see:* when we ran it, Action rows and RAID log merged N2 and N3 into one Action row, "Review the wording of the rebooking message", with Owner **Operations** and both notes quoted as evidence. N1 and N4 did not change. The Check called the Operations owner "partially supported": N2 says the owner is to be confirmed, and N3 assigns Operations. It added that the merged row "masks a change in ownership status over time".

*Reflection:* this time Operations is right, because N3 says so, and the action stays a **review**. Compare it with Step 5, where the same owner came from a wrong rule. The two Owner columns look alike, and only the Check's quotes show where each came from. Delete the two N3 lines when you are done.

## Compare your answer

| Step | What a correct output has |
|---|---|
| Action rows | N1 and N2, each quoting its note; owner Unconfirmed for N2; N4 left out or marked as no action |
| RAID log | Decision (N1), Action (N2, Unconfirmed), Issue (N4); no date anywhere |
| Check | A quote for every field, or Not supported where the row says more than the notes |
| Planted error | Operations on N2 (and perhaps N4) in both earlier widgets; the Check flags it with N2's "Owner to be confirmed" |
| Later note | Owner Operations for the wording review, supported by N3; the action still a review |

**Post in the class chat:** your Check output for the planted error, and one prompt you edited after reading an output. Working alone, write both in your notes.

## What you can do now

- Split a task into a chain of widgets, each doing one job you can check
- Keep a format in a Variable
- Add a check step that reads the source again, and test it with a planted error
- Test a template on a later case

## Challenge

1. Check a role document against the notes. With a partner, swap your Lab 5 documents. Alone, use your own. Mark each sentence with the note behind it, or with "no note". Expect a line like the project manager's "Finding" for N4 to pass, and any added cause or date to fail.
2. Add an AI Output called `Staff update` that drafts a two-sentence staff update from `[RAID log]`. Run it, then ask: would the Check have caught a mistake in the update? Expect no: it checks the log, not the update. Every output that leaves the team needs its own check against the notes.

## Resources

- [Anthropic: Chain complex prompts](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/chain-prompts)
- [PartyRock FAQ](https://partyrock.aws/faq)
