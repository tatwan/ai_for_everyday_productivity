# Lab 8: How to compare two sources by theme with a quote in every cell

## Goal

The customer service manager wants to know what passengers said about the rebooking message. There are two sources: five notes passengers left after a call or a chat, and six comments from the post-trip survey.

You will label every comment with one written rule, build a table that keeps the two sources apart with the evidence for each label, and write a two-sentence summary for the manager that does not claim more than the comments show.

## The lesson: label comments by a written rule, with a quote for each label

When you read a pile of comments, you group them in your head: "most people did not know what to do next". That sentence is a **theme**, an idea that recurs across comments. Labelling by impression depends on who reads and what they noticed first. Three habits make it repeatable.

1. **A written rule for each label.** "Unclear next step: the comment asks, or doubts, what to do." A written rule gives everyone the same criteria to apply, people and models alike. Two people can still disagree about an ambiguous comment. When they do, compare the words they used as evidence and decide whether the rule needs clarification.
2. **Evidence with every label.** Each label carries the comment's ID and the exact words behind it. A reader can check any label in seconds, and an error shows up as a quote that does not fit.
3. **Sources kept apart.** A **synthesis matrix** puts the themes down the side and the sources across the top, with a count, the IDs and a quote  in each cell. The columns are never added: if the same passenger may have written in both sources, a total would count them twice.

And one habit for the summary itself: keep examples that do not fit the main finding. For example: "Three of the five feedback notes describe uncertainty about what to do next. One passenger reported the opposite experience, saying, 'I knew what to do next.'" A summary that drops the example that does not fit says more than the data do.

## What you will do

- Label eleven comments yourself with one written rule
- Ask Whiskers for a Flow that labels the comments with quotes and builds the matrix
- Fix a fault in the prompts Whiskers wrote
- Read the matrix cell by cell, and write a two-sentence summary that keeps an example that does not fit
- Optional: group the notes by a keyword and see what it loses

## Before you start

Files in [`resources/`](resources/):

- `F4 Customer feedback notes.docx`: five notes passengers left after a call or a chat, C1 to C5. You upload this Word file in Step 5. `F4 Customer feedback notes.md` holds the same text, for reading on this page.
- `F5 six comments.csv`: the first six rows of the customer survey, S01 to S06, with channel, score and comment. You upload this file in Step 5.

Download both files to your computer before you start: open each file on this page and press the download button (**Download raw file**) at the top right of the file view. In Lab 9 you work with the full survey file in the same way, as a file rather than pasted text.

A **theme** is an idea that recurs across comments. In this lab a written rule sets the label, so everyone applies the same criteria:

| Label | When |
|---|---|
| Unclear next step | The comment asks, or doubts, what to do |
| Clear next step | The comment states confidence about what to do |
| Other | Anything else |

Label the eleven comments yourself first, on paper or in your notes, before Step 5. You will compare your labels with the Flow's. In a breakout room, compare your labels with someone else's too: where you disagree, compare the words each of you used as evidence, and decide whether the rule needs to be clearer.

## Part A: Ask Whiskers for a Labelling Flow

**Step 1. Open Primary Source Analyzer.**

On the event page, find **Primary Source Analyzer** and press **Start challenge**.

*What you should see:* an empty canvas with only Whiskers, as in Lab 7: a welcome line, three quick suggestions and the **Ask Whiskers** box.

**Step 2. Ask Whiskers for four named widgets.**

Type this in **Ask Whiskers** and press Enter:

```text
Build a Flow that compares two primary sources about one event, passengers' accounts of a cancelled flight, by theme. Add these widgets and nothing else: a File Upload called Feedback notes, where I will upload a Word file; a File Upload called Survey comments, where I will upload a CSV file; an AI Output called Labels that gives every note and comment, by its ID, exactly one theme using this rule: "Unclear next step" for a question or doubt about what to do, "Clear next step" for a stated confidence about what to do, "Other" for the rest, with the exact words that support the label; and an AI Output called Matrix that turns Labels into a table with the three themes as rows and the two sources as columns, where each cell gives the count, the IDs and one exact quote, and the two columns are never added together.
```

*What you should see:* Whiskers usually asks before it builds, because the challenge is about reading sources critically. Its questions differ from run to run. In our latest run it pointed out that a count of themes will not show bias or omissions on its own, then asked whether the notes and comments already carry IDs and whether "never added together" means no total column. In an earlier run it asked whether the two sources are the same passengers, how to label an ambiguous comment, and whether silence counts. The answer in Step 3 covers all of these. If Whiskers builds at once, skip Step 3.

**Step 3. Answer its questions, then ask it to build.**

```text
Feedback notes are five notes passengers left after a call or chat with the airline (IDs C1 to C5). Survey comments are six comments from the airline's post-trip survey (IDs S01 to S06). We cannot tell whether the same people wrote both, which is why the columns are never added. For a mixed comment, label the part about what to do next. A note or comment that says nothing about what to do next is labelled Other; every ID gets a label. Please build the four widgets now.
```

*What you should see:* "Widgets updated" and four widgets with **Added** badges. When we ran it, **Feedback notes** and **Survey comments** were File Upload widgets, each with an upload arrow and a line Whiskers wrote, such as "Upload the CSV file containing six post trip survey comments (IDs S01 to S06).", above PartyRock's list of the file types it accepts. **Labels** and **Matrix** both read "Fill in Feedback notes and Survey comments to generate content."

![The two File Upload widgets and the Labels widget that Whiskers built](resources/50-file-upload-widgets.png)

Whiskers' report also says how it read your rules. In our latest run it repeated that every ID gets a label and that a comment silent about what to do next goes to Other, "with a note that they're silent (not a fake quote)". In an earlier run it said it had told **Labels** to "pick the dominant, final stance" for an ambiguous comment, a choice we had not asked for. Read the report before you go on: it is where an AI agent tells you the decisions it took.

*Why the wording matters:* when we wrote "Silence is out of scope" in this answer, Whiskers built **Labels** to skip any comment that says nothing about what to do next and mark it "out of scope", so C5, S04, S05 and S06 would have had no label at all. One short phrase in a request became a rule in the prompt. If your **Labels** prompt says anything about leaving IDs out, ask Whiskers to give every ID a label.

*Reflection:* Whiskers' first question is the reason for the matrix's rule: if we cannot tell whether the same passengers wrote both sources, adding the columns would count some people twice. Asking before acting is the agent loop (Lab 2): read the goal, ask, then act.

## Part B: Fix the Prompts and Label the Comments

**Step 4. Read the alerts and ask Whiskers to fix them.**

Before the two inputs hold anything, a widget with no fault shows a message asking you to fill in **Feedback notes** and **Survey comments**, such as "Fill in Feedback notes and Survey comments to generate content." It changes to "You're all set to Play" only after both inputs hold a file or text, in Step 5. A widget with a fault shows an alert instead. If neither **Labels** nor **Matrix** shows an alert, there is nothing to fix: open **Edit widget** on **Labels**, check that the only green chips are **Feedback notes** and **Survey comments**, and go to Step 5.

*What you should see:* when we ran it, **Labels** and **Matrix** each showed an alert instead of the "Fill in" message, for example: "The prompt references "ID, which does not exist. The prompt references "theme, which does not exist."

Whiskers had written placeholders such as [ID] and [theme] in square brackets inside the prompts. When you insert a widget with @, PartyRock stores it in the prompt as its name in square brackets and shows it as a green chip. So any [word] in a prompt is read as a widget name, and PartyRock looked for widgets called ID and theme. Ask:

```text
Labels and Matrix both show an alert: "The prompt references "ID, which does not exist" and similar. Please fix both prompts so that square brackets are used only for the widgets they read.
```

*What you should see:* when we ran it, Whiskers explained the cause, failed once ("Failed to update widgets"), tried again, and reported "Widgets updated". The badges changed from **Added** to **Updated** and the alerts were gone. Open **Edit widget** on **Labels** and check that the only green chips are **Feedback notes** and **Survey comments**.

*Reflection:* the agent's build had a fault: it wrote placeholders that PartyRock reads as widget names. The alerts show it, if you read them before you press Play. If the alerts stay after Whiskers' fix, open the prompt and delete the square brackets around any word that is not a widget name.

**Step 5. Upload the two sources and press Play.**

First check the two input widgets. Each should be a **File Upload**: its box offers to upload a file rather than to type text. If Whiskers built Text Inputs instead, use the way to paste below.

Leave edit mode if the header shows **+** and an exit arrow (press **Leave edit**). In the **Feedback notes** widget, press the upload box and choose `F4 Customer feedback notes.docx` from the place you downloaded it to. In the **Survey comments** widget, upload `F5 six comments.csv` the same way. Each widget then shows the file's name. Press **Play**.

*Check what the model received.* With an uploaded file you do not see the text the model reads, so check it in the output. **Labels** must give a label to all eleven IDs, C1 to C5 and S01 to S06. If an ID is missing, the model did not receive that line: use the way to paste below and press **Play** again.

*Another way: paste the text.* If the upload fails, or your widgets are Text Inputs, ask Whiskers: "Change Feedback notes and Survey comments into Text Inputs." Then paste these five lines into **Feedback notes** (the same notes as in the Word file, one per line with its ID):

```text
C1 I could see the cancellation. What do I do next?
C2 Should I wait or call?
C3 Do I need to book again?
C4 I knew what to do next.
C5 My meal voucher was missing.
```

Open `F5 six comments.csv`, copy all seven lines (the header and S01 to S06) and paste them into **Survey comments**. Press **Play**.

*What you should see:* **Labels** runs first, then **Matrix**, which shows "Waiting on Labels to generate first..." until then. With the uploaded files, each upload widget shows the file's name above its upload box, and **Labels** gives every ID a label: C1, C2, C3, S01 and S03 **Unclear next step**; C4 and S02 **Clear next step**; C5, S04, S05 and S06 **Other**. Each label comes with the words behind it, for example S03 "Should I wait for a message or rebook myself?".

![The uploaded files, Labels and the start of Matrix](resources/51-upload-labels-matrix.png)

The layout of **Labels** changes from run to run. In the upload run it wrote three lines per ID (ID, Label, Quote), and for the comments labelled Other it wrote "Quote: none", because those comments say nothing about what to do next. In the paste run it wrote one line per ID and opened with a line that repeated its own format ("ID (Feedback notes) - Theme: theme name - Quote: ..."), which is the model copying its instructions, not a label.

*Reflection:* compare these labels with yours, by ID. Each quote lets you check one label in a few seconds. A label with "Quote: none" is not wrong here: the rule asks for the words that support the label, and a comment about a missing meal voucher has no words about what to do next.

## Part C: Read the Matrix and Keep What Does Not Fit

**Step 6. Read the matrix cell by cell.**

*What you should see:* when we ran it, this table, followed by a note that the two columns "represent separate, unverified populations" and must not be added together:

| Theme | Feedback notes (F4) | Survey comments (F5) |
|---|---|---|
| Unclear next step | 3: C1, C2, C3. C1: "What do I do next?" | 2: S01, S03. S01: "Where do I go from here?" |
| Clear next step | 1: C4. "I knew what to do next." | 1: S02. "I knew exactly who to call." |
| Other | 1: C5. "My meal voucher was missing." | 3: S04, S05, S06. S04: "My bag arrived damaged." |

PartyRock may show the table as text with | marks between the cells. Read it the same way. In the upload run the counts and IDs matched this table, and the cells showed the characters `<br>` between the count, the IDs and the quote: the model wrote line breaks that PartyRock displays as text. Read `<br>` as a new line. If you want a cleaner table, ask Whiskers: "In Matrix, separate the count, the IDs and the quote with semicolons instead of line breaks."

*Reflection:* three of the five feedback notes describe uncertainty about what to do next. In the survey, two of six comments describe the same problem. Would it be accurate to say that most passengers were confused? What information would you need before making that statement? Write your answer down before you read on.

Our reading: three of five is a majority of the notes, but two of six is not a majority of the survey comments, and even counted as eleven records, five unclear comments are not a majority. We also cannot tell whether the same passengers wrote in both sources, and these are comments, not all passengers. A sentence such as "most passengers found the next step unclear" says more than the data do, and it would also lose C4 and S02, the two comments that report the opposite experience.

**Step 7. Write the summary for the manager.**

In your notes, write two sentences for the customer service manager. Report what you found in each source, and include one example that prevents the reader from assuming everyone had the same experience.

*Compare with ours:* "Three of the five feedback notes and two of the six survey comments describe uncertainty about what to do next. One passenger reported the opposite experience, saying, 'I knew what to do next.'"

*Note:* the rule covers a question or doubt about **what to do**. Some comments you will meet in the full survey (Lab 9) express doubt about a **flight's status** instead: S12, "Which flight am I on now?", and S31, "I could not tell if my new flight was confirmed." The team labelled both Unclear next step. Would you? If people in your room disagree, that is a sign the rule needs one more line.

**Step 8 (optional). Group the notes by keyword instead.**

Press **+** (**Add widget or variable**), then **Widget**, then **AI Output**. A new widget called "widget0" opens with a default prompt that already holds a **Feedback notes** chip. In its settings, replace "widget0" in the **Widget name** box with `Keyword groups`. In the prompt box, select the text before the chip, type this in its place, and keep the chip at the end:

```text
Put every note that contains the word next in one group and every other note in a second group. List only the IDs in each group. Notes:
```

Close the panel and press the **Play** inside the new widget.

*What you should see:* when we ran it, "Group 1 (contains "next"): C1, C4" and "Group 2 (other notes): C2, C3, C5".

*Reflection:* the keyword put C1, the clearest question, and C4, the note that reports the opposite experience, in one group. The rule in Part A reads what each note means; a keyword reads only the word. A count of "next" would have said two passengers had the same problem.

## Compare your answer

| What you looked at | What a correct result has |
|---|---|
| Labels | C1, C2, C3, S01, S03 unclear; C4, S02 clear; C5, S04, S05, S06 other; each with its quote |
| Matrix | Counts 3, 1, 1 for F4 and 2, 1, 3 for F5; IDs and one quote per cell; no total across the columns |
| What does not fit | C4's quote in its own cell, and in your summary |
| Your summary | Each source's count reported separately; no "most passengers"; one example of the opposite experience |
| Keyword groups (optional) | C1 and C4 together |

If two of your labels differ from ours but the totals match, check by ID: swapping the labels on C1 and C4 keeps the totals at 3, 1 and 1 and makes both labels wrong.

Before you move on, write in your notes your matrix with its counts, and C4's quote.

## Challenge

1. Swap the labels on C1 and C4 in your own copy of the matrix. Do the totals change? Expect no: the totals stay 3, 1 and 1. Only the IDs show the error, which is why every cell keeps them.
2. Add a sixth note, C6, to **Feedback notes**: `C6 Staff were rude, but I know I just need to call back tomorrow.` and press **Play**. With the rule "label the part about what to do next", expect C6 under Clear next step. If the Flow labels it Other or Unclear, read its quote: it shows which part of the note the label rests on.

## What you can apply at work

When summarising feedback, keep the classification rule, the original comments and their IDs, and include evidence that challenges your interpretation. A template for comparing feedback from different sources:

```text
Rule for each label:  <label>: <when it applies>   (one line per label)

| Theme   | Source 1: count, IDs, one quote | Source 2: count, IDs, one quote |
|---------|---------------------------------|---------------------------------|
| <theme> |                                 |                                 |

Summary: <what each source shows, with its own count and base>.
One example that does not fit: <ID and quote>.
Never add the columns unless you know the sources are different people.
```

## Finish the lab

You do not need to press **Submit**; if you do, the canvas locks, so press it only after any **Challenge** task you want to try. Press the **Event** icon in the left panel to go back to the list of challenges.

## Resources

- [PartyRock FAQ](https://partyrock.aws/faq)
- [Nielsen Norman Group: Affinity diagramming](https://www.nngroup.com/articles/affinity-diagram/)
