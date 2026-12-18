# Lab 10: How to get a chart you can trust from an AI assistant

## Goal

Your manager asks: which kinds of seller cause the most complaints? You have four data files and an AI data assistant that can query them and draw charts in seconds. The chart will go in front of people who make decisions from it.

You will ask for the chart four times, each time with a better request, and check every chart the assistant draws before you would show it to anyone.

## The lesson: the assistant draws the chart, you decide what it should say

An AI assistant can query the data, pick a chart and draw it faster than you can open a spreadsheet. But every choice you leave out of the request, it makes for you: which question the chart answers, what is counted, what happens to rows that do not fit, the chart type, the order of the bars, where the axis starts, and what the title claims. A chart can be drawn correctly from correct numbers and still mislead.

A good chart request has five parts:

| Part | What you say | Example |
|---|---|---|
| **The question** | What the reader wants to know, and who the reader is | "For my manager: which categories get the most complaints for the orders they handle?" |
| **The measure** | A count or a rate, and the base for a rate | "Complaints per 1,000 orders, not raw counts" |
| **The data rules** | What to leave out, and that it must say how much it left out | "Leave out complaints with no category, and say how many" |
| **The chart** | Type, order, axis and labels | "Horizontal bars, sorted, axis from zero, each bar labelled" |
| **The proof** | The numbers behind the chart, so you can check them | "List complaints and orders for each category under the chart" |

Then you **audit** the chart against your request, line by line, and **fix by naming** what is wrong: one clear instruction for each fault, not "make it better". Some faults the tool cannot fix. Then you finish the job yourself, in the report or in a spreadsheet.

## What you will do

- Ask for "a chart of the sellers" and see what the assistant does with a request that has no question
- Ask for a chart type instead of a question, and find the number that changes the story
- Write a five-part chart request and audit the chart it produces
- Fix the chart by naming each fault, and decide what to do about the faults the tool cannot fix
- Keep a chart request template and an audit checklist for work

## Before you start

You need the event open in the browser you joined with. There are no files to download: the challenge comes with its own data.

This lab uses the **Marketplace Seller Health** challenge, a PartyRock **Agent**: you type requests to Whiskers on the left, and a report canvas sits on the right. The challenge has four files: seller profiles, quarterly transactions, customer complaints and review scores.

Agent replies vary from run to run. The steps say what we got when we ran them; your numbers should match ours, because the data is the same, but the wording, the order of steps and the charts can differ.

⚠️ Do not press **Submit**. Submit locks the report. This lab does not need it.

## Part A: A Request With No Question

**Step 1. Open the challenge and ask the vague way.**

On the event page, press **Start challenge** on **Marketplace Seller Health**. Wait for "Loading challenge data..." to finish. Type this in the **Ask Whiskers** box at the bottom and press Enter:

```text
Make a chart of the sellers.
```

*What you should see:* when we ran it, the assistant did **not** draw a chart. It set up a report on the right, one section per challenge task, and asked a question back: "the sellers" could mean sellers "by category, by country, by verification level, by join date over time, by number of listings... What angle are you curious about first?"

![The assistant asks for an angle](resources/01-vague-request.jpg)

*Reflection:* the assistant could not draw a useful chart without a question, so it asked for one. Many tools will not ask. They pick an angle for you and draw it, and the chart looks just as finished as one that answers your real question. What question did your manager actually ask?

*If your result is different:* the assistant may draw a chart straight away. If so, ask yourself which question that chart answers, and whether it is your manager's.

## Part B: A Chart Type Instead of a Question

**Step 2. Ask for a pie chart.**

```text
Make a pie chart of the number of complaints by seller category.
```

*What you should see:* when we ran it, the assistant explained that it had to link complaints to sellers through the transactions file, then produced a chart, **Number of complaints by seller category**. It added straight away: "814 complaints came back with no category at all, which is more than all the named categories combined."

Click the chart to open it. In our run it showed **"Error loading chart"**. If yours does too, ask:

```text
The chart shows "Error loading chart". Show the same counts as a table.
```

![The counts as a table, with the blank category at the top](resources/02-table-null-bucket.jpg)

*What you should see:* a table with a **blank category of 814 complaints** at the top, then Automotive 62, Home & Garden 57, Books 54, Fashion 48, Beauty 46, Electronics 44, Sports 39 and Toys 36.

*Reflection:* before you look at any slice, look at the biggest number. 814 complaints have no category, and only 386 have one. A pie of the categories would have hidden that more than two thirds of the complaints are missing from it. And a raw count makes big categories look worse just for being big: Automotive has the most complaints, but does it also have the most orders? You asked for a chart type. You needed a question, a fair measure and a rule for the missing rows.

## Part C: A Five-Part Request

**Step 3. Ask the question, with a measure, data rules, a chart and proof.**

```text
Question for my manager: which seller categories get the most complaints for the number of orders they handle?

Leave out complaints with no matching category, and say how many you left out. Use complaints per 1,000 orders, not raw counts, so big categories do not look worse just for being big. Show a horizontal bar chart, sorted from highest to lowest, with the axis starting at zero and each bar labelled with its value. Give it a title that states the finding in one sentence. Under the chart, list the numbers you used for each category (complaints and orders), so I can check them.
```

*What you should see:* when we ran it, the assistant counted the complaints it left out (814), drew a bar chart, and listed the numbers behind it:

| Category | Orders | Complaints | Per 1,000 orders |
|---|---:|---:|---:|
| Home & Garden | 626 | 57 | 91.1 |
| Electronics | 521 | 44 | 84.5 |
| Books | 647 | 54 | 83.5 |
| Automotive | 815 | 62 | 76.1 |
| Fashion | 642 | 48 | 74.8 |
| Sports | 527 | 39 | 74.0 |
| Toys | 524 | 36 | 68.7 |
| Beauty | 698 | 46 | 65.9 |

It did not write the title. It asked you to: "this is the kind of claim your manager will scrutinize, so it should be your read of the data, not mine."

**Step 4. Audit the chart before you read ours.**

Open the chart. Check it against your request, one line at a time, and write down every fault:

1. Does it answer the question you asked?
2. Is the measure the one you asked for (a rate, with its base)?
3. Does the chart say what was left out, and how much?
4. Are the bars sorted?
5. Does the axis start at zero?
6. Is every bar labelled?
7. Does the title state the finding?
8. Pick one row and check its rate yourself: complaints ÷ orders × 1,000.

![The first bar chart](resources/03-first-bar-chart-unsorted.jpg)

*Our audit:* the rates are right (57 ÷ 626 × 1,000 = 91.1), the axis starts at zero and every bar is labelled. But:

- **The bars are in alphabetical order**, Automotive at the top and Toys at the bottom, although the assistant said it had sorted them "highest to lowest".
- **Nothing on the chart says that 814 of the complaints were left out.** It said so in the chat, not on the chart.
- **The title is a label, not a finding:** "Home & Garden has the highest complaint rate per 1,000 orders among seller categories" says who is first, but not by how much.

*Reflection:* the rate changed the story. Automotive has the most complaints (62) but the most orders too (815), so it is fourth by rate. Home & Garden is first. And the assistant's description of its own chart ("sorted highest to lowest") was not what it drew. Check the chart, not the sentence about the chart.

## Part D: Fix It by Naming the Faults

**Step 5. Ask for each fix, and keep the rest.**

```text
I checked the chart against my request. Two things to fix, and keep everything else the same:
1. The bars are in alphabetical order, not sorted. Sort them from the highest rate at the top to the lowest at the bottom.
2. The chart hides that most complaints were left out. Add a subtitle or note: how many complaints the chart uses, out of how many in total.
Use this title: Home & Garden gets the most complaints per order: 91 per 1,000, against 66 for Beauty.
```

*What you should see:* when we ran it, the assistant first counted the total: **1,200 complaints, 386 matched to a category, 814 left out**. It redrew the chart with the title and the note as its caption: "Based on 386 of 1,200 total complaints that matched a seller category (814 excluded for no match)." But **the bars were still alphabetical.** It said so itself: "If the tool isn't respecting the sort order directly, that's a rendering constraint I can't fully override from here." It also said it cannot place a note inside the chart, only in the caption or in the report.

![The revised chart, with the title and note as its caption](resources/05-revised-chart-caption.jpg)

*Reflection:* naming each fault worked for two of the three: the title and the note are now there, with numbers you can check (386 + 814 = 1,200). The sort did not. Some faults are limits of the tool, not of your prompt, and asking a fourth time will not fix them. That is the point to stop prompting and finish the job yourself: put the note in the report beside the chart, or take the numbers into Excel or Google Sheets and draw the sorted chart there. The assistant did the slow part, the query and the arithmetic. You did the part it cannot be trusted with: deciding what the chart claims, and checking that it shows it.

*Bigger reflection:* look at the note again. The chart rests on 386 of 1,200 complaints, less than a third. Before anyone acts on the ranking, someone should ask why 814 complaints have no category. That may be the real finding for your manager.

## Compare your answer

**Step 1:** a request with no question gets either a question back (our run) or a chart that answers a question you did not ask.

**Step 2:** the number that changes the story is the blank category: 814 of 1,200 complaints. A pie of the named categories would show only 386 of them.

**Step 4, the faults in our first chart:** alphabetical bars despite the request; no sign on the chart of the 814 left out; a title that names the leader without the size of the gap. What was right: the rates, an axis from zero, a label on every bar.

**Step 5:** fixed by naming: the title and the note. Not fixed: the sort order, a limit the assistant stated itself.

**The ranking:** by count, Automotive is first (62 complaints). By rate, Home & Garden is first (91.1 per 1,000 orders) and Automotive is fourth (76.1). Beauty is last by rate (65.9).

## Challenge

1. Ask the assistant to add the chart and its note to the report on the right, under the section that fits best. Does it agree with your choice of section? (In our run it questioned an earlier choice: it said a data-quality table did not belong under "Defining a Healthy Seller".)
2. Ask a question of your own about the sellers, written with the five parts, and audit the chart it draws with the eight checks from Step 4.
3. Ask: "Why might 814 complaints have no matching category? List what you would check in the data." Then decide which of its ideas you could check yourself.

We did not run the Challenge.

## What you can apply at work

The same request and checks work with Copilot in Excel, ChatGPT, Claude, Gemini or any assistant that draws charts.

```text
CHART REQUEST
Question:   For [reader]: [what they want to know]?
Measure:    [count / rate per ___ / share of ___], because [why]
Data rules: Leave out [what]. Say how many you left out, out of how many in total.
Chart:      [type], sorted [how], axis from zero, label each bar with its value.
Title:      A sentence that states the finding, with its numbers.
Proof:      Under the chart, list the numbers behind each bar.

CHART AUDIT (before anyone else sees it)
1. Does it answer my question?
2. Is the measure fair (a rate where sizes differ)?
3. Does the chart say what was left out, and how much?
4. Sorted? Axis from zero? Every bar labelled?
5. Does the title state the finding, with numbers?
6. Have I recomputed one value myself?
7. Did it do what it said it did? Check the chart, not the sentence about it.
8. What the tool cannot fix, I finish myself.
```

## Finish the lab

**Do not press Submit.** Leave the report as it is. To go back to the list of challenges, press the **Event** icon in the left panel.

## Resources

- Day 2 deck, Part 11 (choosing a chart for the question) and Part 10 (count against share, and the denominator)
- Knaflic, *Storytelling with Data*, 2015: one point per chart, and a title that states it
- Wilke, *Fundamentals of Data Visualization*, 2019: bars start at zero; order categories by value
