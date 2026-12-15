# Lab 9: How to check a figure from PartyRock's Agent against the rows

## Goal

You ask PartyRock's Agent counting questions, ask it for the SQL query behind each answer, and then count the same figure yourself from the rows in a spreadsheet. The Agent answers in a sentence and a table and shows no query until you ask. When we asked, it corrected a figure it had stated as fact. In the survey file, a filter that looks right counts one response twice.

## What you will learn

- What PartyRock's **Agent** does with a question: it writes a query, runs it on the file, and explains the result
- How to ask for the query, and read the two lines that decide a count
- The difference between **raw rows**, **distinct responses** and **usable comments**
- What a **denominator** is, and why "12 of 38" needs its 38
- How to settle a figure from the rows in Excel or Google Sheets

## Before you start

You need the event open, and Excel or Google Sheets. File in [`resources/`](resources/): `F5 Customer survey.csv`, the airline's survey: one row per response, with the columns `response_id`, `channel`, `score`, `comment` and `theme`. The theme was set by the team with the rule from Lab 8.

**Terms first.**

- In this challenge, **Whiskers is the Agent**: the same PartyRock assistant, now able to query the files. Its replies appear as Whiskers.
- **SQL** is a language for asking questions of a table. You do not write it in this lab; you read the query the Agent ran.
- `COUNT(*)` counts rows. `COUNT(DISTINCT response_id)` counts each response ID once, however many rows carry it.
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

*Reflection:* the two lines to read in any counting query are the **COUNT** line (rows, or distinct IDs?) and the **WHERE** line, if there is one (which rows are kept?). "560 responses" is a count of rows. "216 customers" is a count of distinct IDs.

![A query printed on request](resources/32-agent-sql-printed.png)

**Step 4. Ask for the query behind the third figure.**

```text
You said the survey table has 510 unique booking_ids. Count the distinct booking_id values in the survey table with a query, and show me the query.
```

*What you should see:* when we ran it, a table with **560** and the query `SELECT COUNT(DISTINCT booking_id) ...`. Whiskers wrote that every survey row has a unique booking_id, that 510 was "an approximation" from the file summary, and "I shouldn't have repeated it as fact."

*Reflection:* the 510 had no query behind it. Asking for the query replaced an approximation with a count. Before a figure goes into a report, ask which query produced it.

## Part B: Ask the Agent About F5

**Step 5. Get F5 into the Agent.**

The Agent answers from files it holds as tables. Pasting the rows into the chat does not work: when we tried, Whiskers replied that the data was "only in our conversation as text, not uploaded as a file" and asked for a CSV upload.

- **If you can upload files:** press **+** beside the box and choose `F5 Customer survey.csv`. Then begin your question with "Use only F5", so Whiskers does not answer from the holiday files.
- **If you cannot:** in class, your instructor may run these questions on F5 and share the screen. Working alone, skip to Part C: you settle the figure the Agent would have to give, and Step 6 tells you what to look for in its query.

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

S01 is there twice. Remove the repeat and the count is **7** responses.

*Reflection:* the filter and a `COUNT(*)` query agree on 8, and both are wrong for the question "how many app comments". Two tools that agree can make the same mistake. Read the IDs.

**Step 10. Find the denominator.**

Clear the channel filter and keep **Unclear next step**. Count the distinct IDs across all channels.

*What you should see:* 12 responses: 7 app, 4 web and 1 phone. A share needs a base: **12 of 38 usable comments**, about 32%. Dividing by 40 would count S01 twice and S39, which has no comment.

*Reflection:* the **denominator** is the number you divide by, and the question decides it. For "how many comments say X", it is the 38 usable comments. Write the base beside every share, as n: 12 of 38 (n = 38).

## Compare your answer

| What you looked at | What a correct answer has |
|---|---|
| The holiday data | 560 rows from `COUNT(*)`; 216 customers from `COUNT(DISTINCT ...)`; the 510 corrected to 560 once a query ran |
| The Agent on F5 | A figure, the query behind it, and whether a repeated ID counted twice |
| Filter in the spreadsheet | 8 rows, with S01 twice |
| The settled figure | 7 app responses with an unclear next step |
| The share | 12 of 38 usable comments, about 32% |

**Post in the class chat:** the Agent's figure for F5, the SQL it printed, and your count from the rows. Working alone, write the three in your notes.

## What you can do now

- Ask an Agent for the query behind a figure, and read its COUNT and WHERE lines
- Tell a count of rows from a count of distinct IDs
- Settle a figure from the rows, reading the IDs as well as the total
- Give a share with its denominator

## Challenge

1. In the spreadsheet, compute the share of unclear comments for each channel: app 7 of 28, web 4 of 8, phone 1 of 2. Which channel has the most unclear comments, and which has the highest share? Expect the app to lead on count (7) and come last on share (25%); web and phone tie at 50%, and phone's share rests on two comments.
2. If you uploaded F5, ask the Agent: "Give me two chart options for these counts and say what each could make a reader believe." Check its chart's numbers against the counts you settled in Part C.

## Resources

- [PartyRock FAQ](https://partyrock.aws/faq)
- [Microsoft: Filter data in a range or table](https://support.microsoft.com/en-us/office/filter-data-in-a-range-or-table)
- [Google: Sort and filter your data](https://support.google.com/docs/answer/3540681)
