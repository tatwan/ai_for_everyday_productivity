# Lab 8: How to compare two sources by theme with a quote in every cell

## Goal

You label five passenger feedback notes and six survey comments with one rule, then build a synthesis matrix: the themes down the side, the two sources across the top, and in every cell a count, the IDs and one exact quote. The quote in each cell lets a reader check the label. Note C4, the one passenger who knew what to do next, stays visible in its own cell, and a keyword grouping shows how easily it would be lost.

## What you will learn

- What a **theme** is, and how one written rule gives each comment exactly one label
- How to label with evidence: every label carries the ID and the exact words behind it
- What a **synthesis matrix** is, and why its two source columns are never added together
- Why a **dissent**, the comment that disagrees with the rest, belongs beside the summary
- How to read and fix a prompt an agent wrote when PartyRock shows an alert

## Before you start

Files in [`resources/`](resources/):

- `F4 Customer feedback notes.md` and `.docx`: five notes passengers left after a call or a chat, C1 to C5
- `F5 six comments.csv`: the first six rows of the customer survey, S01 to S06, with channel, score and comment

**Terms first.** A **theme** is an idea that recurs across comments. Here a rule sets the label, so two people labelling the same comment get the same answer:

| Label | When |
|---|---|
| Unclear next step | The comment asks, or doubts, what to do |
| Clear next step | The comment states confidence about what to do |
| Other | Anything else |

Label the eleven comments yourself first, on paper or in your notes, before Step 5. You will compare your labels with the Flow's.

## Part A: Ask Whiskers for a Labelling Flow

**Step 1. Open Primary Source Analyzer.**

On the event page, find **Primary Source Analyzer** and press **Start challenge**.

*What you should see:* an empty canvas with only Whiskers, as in Lab 7: a welcome line, three quick suggestions and the **Ask Whiskers** box.

**Step 2. Ask Whiskers for four named widgets.**

Type this in **Ask Whiskers** and press Enter:

```text
Build a Flow that compares two primary sources about one event, passengers' accounts of a cancelled flight, by theme. Add these widgets and nothing else: a Text Input called Feedback notes; a Text Input called Survey comments; an AI Output called Labels that gives every note and comment, by its ID, exactly one theme using this rule: "Unclear next step" for a question or doubt about what to do, "Clear next step" for a stated confidence about what to do, "Other" for the rest, with the exact words that support the label; and an AI Output called Matrix that turns Labels into a table with the three themes as rows and the two sources as columns, where each cell gives the count, the IDs and one exact quote, and the two columns are never added together.
```

*What you should see:* when we ran it, Whiskers did not build at once. The challenge is about reading sources critically, and Whiskers first raised three points: are the two sources the same passengers or different ones, how should an ambiguous comment be labelled, and should silence count? It also asked who collected each source. If Whiskers builds at once, skip Step 3.

**Step 3. Answer its questions, then ask it to build.**

```text
Feedback notes are five notes passengers left after a call or chat with the airline (IDs C1 to C5). Survey comments are six comments from the airline's post-trip survey (IDs S01 to S06). We cannot tell whether the same people wrote both, which is why the columns are never added. For a mixed comment, label the part about what to do next. Silence is out of scope. Please build the four widgets now.
```

*What you should see:* "Widgets updated" and four widgets with **Added** badges. When we ran it, Whiskers also said it had told **Labels** to "pick the dominant, final stance" for an ambiguous comment, a choice we had not asked for.

*Reflection:* Whiskers' first question is the reason for the matrix's rule: if we cannot tell whether the same passengers wrote both sources, adding the columns would count some people twice. Asking before acting is the agent loop (Lab 2): read the goal, ask, then act.

## Part B: Fix the Prompts and Label the Comments

**Step 4. Read the alerts and ask Whiskers to fix them.**

If **Labels** and **Matrix** both show "You're all set to Play", there is nothing to fix: open **Edit widget** on **Labels**, check that the only green chips are **Feedback notes** and **Survey comments**, and go to Step 5.

*What you should see:* when we ran it, **Labels** and **Matrix** each showed an alert instead of "You're all set to Play", for example: "The prompt references "ID, which does not exist. The prompt references "theme, which does not exist."

Whiskers had written placeholders such as [ID] and [theme] in square brackets inside the prompts. When you insert a widget with @, PartyRock stores it in the prompt as its name in square brackets and shows it as a green chip. So any [word] in a prompt is read as a widget name, and PartyRock looked for widgets called ID and theme. Ask:

```text
Labels and Matrix both show an alert: "The prompt references "ID, which does not exist" and similar. Please fix both prompts so that square brackets are used only for the widgets they read.
```

*What you should see:* when we ran it, Whiskers explained the cause, failed once ("Failed to update widgets"), tried again, and reported "Widgets updated". The badges changed from **Added** to **Updated** and the alerts were gone. Open **Edit widget** on **Labels** and check that the only green chips are **Feedback notes** and **Survey comments**.

*Reflection:* the agent's build had a fault: it wrote placeholders that PartyRock reads as widget names. The alerts show it, if you read them before you press Play. If the alerts stay after Whiskers' fix, open the prompt and delete the square brackets around any word that is not a widget name.

**Step 5. Paste the two sources and press Play.**

Paste these five lines into **Feedback notes** (the same notes as `F4 Customer feedback notes.md`, one per line with its ID):

```text
C1 I could see the cancellation. What do I do next?
C2 Should I wait or call?
C3 Do I need to book again?
C4 I knew what to do next.
C5 My meal voucher was missing.
```

Open `F5 six comments.csv`, copy all seven lines (the header and S01 to S06) and paste them into **Survey comments**. Press **Play**.

*What you should see:* **Labels** runs first, then **Matrix**, which shows "Waiting on Labels to generate first..." until then. When we ran it, **Labels** opened with a line that repeated its own format ("ID (Feedback notes) - Theme: theme name - Quote: ..."), then gave one line per ID: C1, C2, C3, S01 and S03 Unclear next step; C4 and S02 Clear next step; C5, S04, S05 and S06 Other. Each line quoted the words behind its label, for example C1 "What do I do next?".

*Reflection:* compare these labels with yours, by ID. The first line is the model copying the format it was given, not a label; read past it. Each quote lets you check one label in a few seconds.

## Part C: Read the Matrix and Keep the Dissent

**Step 6. Read the matrix cell by cell.**

*What you should see:* when we ran it, this table, followed by a note that the two columns "represent separate, unverified populations" and must not be added together:

| Theme | Feedback notes (F4) | Survey comments (F5) |
|---|---|---|
| Unclear next step | 3: C1, C2, C3. C1: "What do I do next?" | 2: S01, S03. S01: "Where do I go from here?" |
| Clear next step | 1: C4. "I knew what to do next." | 1: S02. "I knew exactly who to call." |
| Other | 1: C5. "My meal voucher was missing." | 3: S04, S05, S06. S04: "My bag arrived damaged." |

PartyRock may show the table as text with | marks between the cells. Read it the same way.

*Reflection:* a summary sentence such as "passengers found the next step unclear" would be true for most rows and would lose C4 and S02. Keep the dissent beside the summary: "Three of five notes describe an unclear next step. C4 knew what to do next."

**Step 7 (optional). Group the notes by keyword instead.**

Press **+** (**Add widget or variable**), then **Widget**, then **AI Output**. A new widget called "widget0" opens with a default prompt that already holds a **Feedback notes** chip. In its settings, replace "widget0" in the **Widget name** box with `Keyword groups`. In the prompt box, select the text before the chip, type this in its place, and keep the chip at the end:

```text
Put every note that contains the word next in one group and every other note in a second group. List only the IDs in each group. Notes:
```

Close the panel and press the **Play** inside the new widget.

*What you should see:* when we ran it, "Group 1 (contains "next"): C1, C4" and "Group 2 (other notes): C2, C3, C5".

*Reflection:* the keyword put C1, the clearest question, and C4, the dissent, in one group. The rule in Part A reads what each note means; a keyword reads only the word. A count of "next" would have said two passengers had the same problem.

## Compare your answer

| What you looked at | What a correct result has |
|---|---|
| Labels | C1, C2, C3, S01, S03 unclear; C4, S02 clear; C5, S04, S05, S06 other; each with its quote |
| Matrix | Counts 3, 1, 1 for F4 and 2, 1, 3 for F5; IDs and one quote per cell; no total across the columns |
| The dissent | C4's quote in its own cell, and in your summary sentence |
| Keyword groups (optional) | C1 and C4 together |

If two of your labels differ from ours but the totals match, check by ID: swapping the labels on C1 and C4 keeps the totals at 3, 1 and 1 and makes both labels wrong.

**Post in the class chat:** your matrix with its counts, and C4's quote. Working alone, write both in your notes.

## What you can do now

- Label comments with a written rule, one label per ID, each with its quote
- Build a matrix with a count, the IDs and a quote in every cell
- Explain why two sources' counts stay in separate columns
- Keep the dissent beside a summary

## Challenge

1. Swap the labels on C1 and C4 in your own copy of the matrix. Do the totals change? Expect no: the totals stay 3, 1 and 1. Only the IDs show the error, which is why every cell keeps them.
2. Add a sixth note, C6, to **Feedback notes**: `C6 Staff were rude, but I know I just need to call back tomorrow.` and press **Play**. With the rule "label the part about what to do next", expect C6 under Clear next step. If the Flow labels it Other or Unclear, read its quote: it shows which part of the note the label rests on.

## Resources

- [PartyRock FAQ](https://partyrock.aws/faq)
- [Nielsen Norman Group: Affinity diagramming](https://www.nngroup.com/articles/affinity-diagram/)
