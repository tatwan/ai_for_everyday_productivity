# Lab 9: How to check a figure from PartyRock's Agent against the rows

## Goal

A manager asks how many app users were unsure what to do after receiving the rebooking message.

You have a survey file and an AI assistant that can analyse it. Before answering the manager, you need to establish what one row represents and whether the file contains enough information to count individual users. You will ask PartyRock's Agent counting questions, look at how it says it worked each one out, and then settle the figure yourself from the rows in a spreadsheet.

## The lesson: how to check what an AI assistant counted

When you ask a data agent "how many?", it does not count by reading. It writes a query, a short program in **SQL**, the language for asking questions of a table, runs it on the file, and then describes the result in a sentence. The sentence sounds the same whether the query counted the right thing or not. So the figure is right only if the query counted the right thing, and the query is hidden until you ask for it.

Start with what one row is. Look at this small table:

| response_id | channel |
|---|---|
| S01 | App |
| S01 | App |
| S02 | App |

How many rows do you see? How many different responses? Answer before you read on.

Three rows, two responses: S01 appears twice. A query counts these two things with different expressions:

| SQL expression | What it counts | Result for the table above |
|---|---|---:|
| `COUNT(*)` | Every row | 3 |
| `COUNT(DISTINCT response_id)` | Each response ID once | 2 |

And neither one counts **people**. A response ID identifies a response, not the person who wrote it. Unless the file has a passenger or customer ID, it cannot tell you how many different people answered.

Most counting mistakes come from two lines of the query:

- **What is counted.** `COUNT(*)` counts rows; `COUNT(DISTINCT response_id)` counts each response once, however many rows carry it.
- **Which rows are kept.** The `WHERE` line filters the rows. A filter that looks right can still let a repeated row or an empty comment through.

A count tells you how many times something occurred. A share tells you how common it was within a group. To calculate the share, you also need the total number of relevant observations, called the **denominator**. "12 comments" means little alone; "12 of 38 usable comments" tells the reader how big the problem is. The question decides the denominator: for "how many comments say X", it is the comments that say anything at all.

You can ask the agent to show its query, and you should: it tells you how the AI assistant says it calculated the figure. But an AI assistant can display a query; that does not establish that the displayed query is exactly the one it ran. The reliable check is the one you can do yourself: open the rows, filter them, and read the IDs as well as the total. If the two disagree, investigate before you use the number.

## What you will do

- Ask the Agent counting questions and ask for the SQL behind each answer
- Read the COUNT and WHERE lines of a query
- Ask the Agent about the class survey file, if you can upload it
- Settle the same figure yourself in a spreadsheet, and give it with its denominator

## Before you start

You need the event open, and Excel or Google Sheets. File in [`resources/`](resources/): `F5 Customer survey.csv`, the airline's survey. Each row records a survey response; the same response may appear more than once, so check the response IDs before counting. The columns are `response_id`, `channel`, `score`, `comment` and `theme`. The theme was set by the team with the rule from Lab 8.

**If you did not do Lab 8:** the `theme` column puts each comment under one label, set by a written rule:

| Theme | When |
|---|---|
| Unclear next step | The comment asks, or doubts, what to do |
| Clear next step | The comment states confidence about what to do |
| Other | Anything else |

The rule reads what a comment means, not which words it uses. "What do I do next?" is Unclear next step; "I knew what to do next" is Clear next step, although both contain the word "next". In this lab you count with the `theme` column as it stands. Remember that a person or an AI applied the rule to every row: if a count looks odd, read a few of the comments behind it.

Your Agent's replies will not match ours word for word, and it may give other figures alongside the ones you asked for. The steps tell you what to look for in any reply: the figure, and the query behind it.

Everyone can do Parts A and C. Part B needs a file upload, which may not work on every device; the steps say what to do if it does not.

**Terms.**

- In this challenge, **Whiskers is the Agent**: the same PartyRock AI assistant, now able to query the files. Its replies appear as Whiskers.
- **SQL** is a language for asking questions of a table. You do not write it in this lab; you read the query the Agent says it ran.
- `WHERE` is the line of a query that keeps some rows and drops the rest, for example `WHERE channel = 'App'`.
- A **join** matches the rows of two tables that share a value, here `booking_id`.
- **Raw rows** are every line of the file. **Distinct responses** count each ID once. **Usable comments** are distinct responses whose comment is not empty.

## Part A: Ask the Agent a Count, Then Ask for Its Query

**Step 1. Open Holiday Satisfaction Deep Dive.**

On the event page, find **Holiday Satisfaction Deep Dive** and press **Start challenge**.

*What you should see:* "Loading challenge data...", then "Let's tackle the Holiday Satisfaction Deep Dive challenge.", two suggestions, a bar reading **3 files uploaded**, a **+** to the left of the box, and the placeholder "Ask about this challenge's data...". Open the bar to see the three files: a survey, a customer history and a bookings file.

![The Agent challenge with its three files](resources/30-agent-files-loaded.png)

**Step 2. Ask a counting question.**

```text
How many survey responses are there, and how many different customers gave them?
```

*What you should see:* when we ran it, two small result tables, each with **Download** and **Fullscreen** buttons, and a sentence: "There are 560 survey responses, coming from 216 distinct customers." Whiskers added a third figure nobody asked for: the survey table "shows 510 unique booking_ids out of 560 rows, so there's some repetition".

*Reflection:* three numbers, and no query shown. Two came with result tables. The third, 510, came with no table; Step 4 asks where it came from.

**Step 3. Ask for the queries.**

```text
Show me the exact SQL query you ran for each of those two numbers.
```

*What you should see:* when we ran it, two queries. The first was `SELECT COUNT(*) AS "total_survey_responses" FROM "holiday_survey_summer2025_csv"`: it counts every row. The second used `COUNT(DISTINCT b.customer_id)` after joining the survey to the bookings on `booking_id`: it counts each customer once. Whiskers pointed out the kind of join it used and offered to check for rows that did not match.

*Reflection:* the two lines to read in any counting query are the **COUNT** line (rows, or distinct IDs?) and the **WHERE** line, if there is one (which rows are kept?). "560 responses" is a count of rows. "216 customers" is a count of distinct IDs. Reading the query tells you how the AI assistant says it got the figure; Part C shows how to check the figure itself.

![A query printed on request](resources/32-agent-sql-printed.png)

**Step 4. Check a figure that came without a query.**

Ask Whiskers how many different booking IDs appear in the survey, and ask it to show the query it used:

```text
Count the distinct booking_id values in the survey table with a query, and show me the query.
```

Compare that number with the total number of survey rows from Step 2. Does every row have a different booking ID?

If an earlier reply gave a figure with no query behind it (ours did: 510), say so in the same message, for example: `You said the survey table has 510 unique booking_ids.` If your first answers already came with their queries, compare the queries and write down how you verified each figure.

*What you should see:* a result table and the query. When we ran this prompt in a new conversation, the table showed **560** under `distinct_booking_ids`, with the query:

```sql
SELECT COUNT(DISTINCT booking_id) AS distinct_booking_ids
FROM holiday_survey_summer2025_csv
```

Whiskers wrote that this was 560 distinct values "out of 560 total rows", and that the file summary had shown "approx unique: 510" because the summary estimates; it does not count exactly. In an earlier run, Whiskers had first reported 510 as fact; when we asked for the calculation, it gave 560 and wrote "I shouldn't have repeated it as fact."

*Reflection:* the 510 had no query behind it. Asking for a calculation replaced an approximation with a count. Before a figure goes into a report, ask how it was produced, and check it against the rows when you can.

## Part B: Ask the Agent About F5

**Step 5. Get F5 into the Agent.**

The Agent answers from files it holds as tables. Pasting the rows into the chat does not work: when we tried, Whiskers replied that the data was "only in our conversation as text, not uploaded as a file" and asked for a CSV upload.

- **If you can upload files:** press **+** beside the box and choose `F5 Customer survey.csv`. Then begin your question with "Use only F5", so Whiskers does not answer from the holiday files.
- **If you cannot:** if someone in your breakout room can upload the file, watch them run Step 6 on their screen. Otherwise, read Step 6 and go to Part C: you settle the figure the Agent would have to give, and Step 6 tells you what to look for in its query.

**Step 6. Ask the three questions.**

```text
Use only F5. How many app comments have the theme Unclear next step?
```

```text
Show me the exact SQL query you ran.
```

```text
Does a response ID that appears twice count once or twice in that figure?
```

*What to look for:* the COUNT line of the printed query. If it reads `COUNT(*)`, every row counts, so a response that appears twice counts twice. If it reads `COUNT(DISTINCT response_id)`, each response counts once. Write down the figure, the query and the answer to the third question. Part C tells you which figure is right.

## Part C: Count the Figure Yourself From the Rows

**Step 7. Open F5 in a spreadsheet and count its rows.**

Open `F5 Customer survey.csv` in Excel, or import it in Google Sheets (**File** → **Import** → **Upload**).

*What you should see:* 40 rows of data under the header. Scroll the `channel` column too: S02 says "app" and S04 says "APP". Excel's filter list treats them as App; check that your tool does, because the 28 usable app comments include both. Scroll the `response_id` column: **S01 appears twice**, on rows 2 and 3, with every field the same. **S39**, the last row, has no comment. So the file has 40 raw rows, 39 distinct responses and 38 usable comments.

**Step 8. Filter to app comments with an unclear next step.**

Turn on the filter (Excel: **Data** → **Filter**; Google Sheets: **Data** → **Create a filter**). In `channel` keep only **App**; in `theme` keep only **Unclear next step**.

*What you should see:* **8 rows**: S01, S01, S07, S08, S09, S10, S11 and S12.

**Step 9. Read the IDs, not only the total.**

Leave the original file unchanged. Read the eight visible response IDs and write each different ID once in your notes.

Your list should contain S01, S07, S08, S09, S10, S11 and S12: eight visible rows, but seven different responses, because S01 appears twice.

*Reflection:* the filter and a `COUNT(*)` query agree on 8, and both are wrong for the question "how many app comments". Two tools that agree can make the same mistake. Read the IDs.

**Step 10. Find the denominator.**

First, count the comments describing an unclear next step. Clear the channel filter and keep **Unclear next step**. Read the IDs and write each different one once.

*What you should see:* 13 rows and 12 different responses: 7 app, 4 web and 1 phone.

Next, count all usable comments. Clear the **theme** filter too. In the `comment` column's filter, untick **(Blanks)** (Google Sheets: **Filter by values**, untick the empty entry). Count the rows that remain, then subtract the repeat.

*What you should see:* 39 rows with a comment. S01 is still there twice, so **38** different responses have a comment: the usable comments.

A share needs a base: **12 of 38 usable comments**, about 32%. Dividing by 40 would count S01 twice and S39, which has no comment.

*Reflection:* the **denominator** is the number you divide by, and the question decides it. For "how many comments say X", it is the 38 usable comments. Write the base beside every share, as n: 12 of 38 (n = 38).

To check the app denominator yourself, keep the non-empty comments and filter the channel to App, including app and APP. You should see 29 rows. Count S01 once, leaving 28 usable app responses.

**Your answer to the manager.** We found seven distinct app responses describing an unclear next step, out of 28 usable app comments. The file contains response IDs, not passenger IDs, so we cannot establish how many different passengers submitted those comments.

## Compare your answer

| What you looked at | What a correct answer has |
|---|---|
| The holiday data | 560 rows from `COUNT(*)`; 216 customers from `COUNT(DISTINCT ...)`; the 510 corrected to 560 once a query ran |
| The Agent on F5 | A figure, the query behind it, and whether a repeated ID counted twice |
| Filter in the spreadsheet | 8 rows, with S01 twice |
| The settled figure | 7 distinct app responses with an unclear next step, out of 28 usable app comments; not a count of people |
| The share | 12 of 38 usable comments, about 32% |

Before you move on, write three things in your notes: the Agent's figure for F5 (if you ran Part B), the SQL it printed, and your count from the rows.

## Challenge

1. In the spreadsheet, compute the share of unclear comments for each channel: app 7 of 28, web 4 of 8, phone 1 of 2. Which channel has the most unclear comments, and which has the highest share? Expect the app to lead on count (7) and come last on share (25%); web and phone tie at 50%, and phone's share rests on two comments.
2. If you uploaded F5, ask the Agent: "Give me two chart options for these counts and say what each could make a reader believe." Check its chart's numbers against the counts you settled in Part C.

## What you can apply at work

Before you include an AI-generated figure in a report:

```text
[ ] What does one row represent? (a response, a customer, a booking)
[ ] Which rows were included, and which were filtered out?
[ ] Was anything counted twice?
[ ] What is the denominator, and does it match the question?
[ ] Did I reproduce the figure from the rows, or only read how the AI assistant says it got it?
```

## Finish the lab

You do not need to press **Submit** in the Agent challenge. Lab 10 has its own workbook, which already holds the figures you settled here, so you do not need to keep this spreadsheet open. Press the **Event** icon in PartyRock's left panel to go back to the list of challenges.

## Resources

- [PartyRock FAQ](https://partyrock.aws/faq)
- [Microsoft: Filter data in a range or table](https://support.microsoft.com/en-us/office/filter-data-in-a-range-or-table)
- [Google: Sort and filter your data](https://support.google.com/docs/answer/3540681)
