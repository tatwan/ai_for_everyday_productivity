# Lab 10: How to fix a chart that misleads with correct numbers

## Goal

A colleague has drafted two charts for the leadership briefing: one about the survey comments by channel, one about rebooking calls by month. Every number in them is correct.

You will read each chart, decide what it would make a reader believe, and rebuild it so that it answers the question the briefing asks. Then a manager asks which channel needs attention first, and you will find that two reasonable ways of reading the same numbers point to different answers.

## The lesson: what a reader compares in a chart, and how that can mislead

A chart turns numbers into lengths, heights or angles, and the reader's eye compares those shapes before it reads any label. In a bar chart, readers compare the lengths of the bars; changing where the axis starts changes how large the difference appears. So a chart can mislead while every number on it is correct, in three common ways.

1. **The wrong chart for the question.** A pie shows how one whole splits into parts, and that is a legitimate question. Comparing channels with each other is a different question, and the eye compares slices badly. Bars sorted by length answer a comparison directly.
2. **An axis that does not start at zero.** The eye reads a bar's length as its size. If the axis starts at 100, a bar for 180 looks four times as long as a bar for 120, although 180 is only 50% more.
3. **A title that claims more than the data.** The title is the sentence most readers remember. "App users struggle most" is a conclusion about people; the data are counts of comments. A good title names what was counted, and out of what.

Tools choose the chart type, the axis start and sometimes the title for you, and an AI assistant that drafts a chart does the same. Check all three every time you make or receive a chart.

## What you will do

- Read two charts whose numbers are correct, and say what each one makes a reader believe
- Turn a pie into sorted bars that start at zero, with each count's denominator
- Reset an axis to zero
- Write titles that name what was counted and claim no cause or trend
- Compare channels by count and by share, and see how the answer changes

## Before you start

You need Excel or Google Sheets. File in [`resources/`](resources/): `lab-10 channel chart.xlsx`. In Google Sheets, use **File** → **Import** → **Upload** and open it as a new spreadsheet.

The workbook has two sheets:

- **Channel counts**: survey comments that describe an unclear next step, by channel, each response counted once (Web 4, App 7, Phone 1), with each channel's usable comments beside them (8, 28, 2). Its chart is a pie titled "App users struggle most".
- **Rebooking calls**: calls by month (November 130, December 120, January 180). Its chart shows December and January as columns, titled "Rebooking calls soared in January".

These are the figures settled in Lab 9, and the airline's monthly rebooking call log, F6.

## Part A: Read the Two Charts Before You Change Them

**Step 1. Read the pie on Channel counts.**

*What you should see:* three slices: App about 58% of the circle, Web about 33%, Phone about 8%, and the title "App users struggle most".

Ask two questions about it, and write your answers before you read ours.

- What question does this pie answer?
- What does its title claim, and could a count of comments show that?

Our reading: the pie answers a useful question: where did the twelve unclear comments come from? The title makes a different claim, about which users struggled most. To investigate that claim, you also need the total number of comments received through each channel: the app has the most comments of any kind, 28 of 38. And for comparing channels with each other, bars are easier to read than slices.

**Step 2. Read the column chart on Rebooking calls.**

*What you should see:* two columns, December and January, and a value axis that starts at **100**. The January column looks about four times as tall as December's.

Read the axis. From 100, December's column is 20 units tall and January's is 80. The real numbers are 120 and 180: January is 50% higher, not four times. The truncated axis makes the word "soared" seem justified.

*Reflection:* every number in both charts is correct. The pie answers the wrong question, and the column chart shows the right comparison on the wrong scale. Both titles say more than the data.

## Part B: Turn the Pie Into Sorted Bars From Zero

**Step 3. Sort the counts.**

Select the three channel rows (A2 to C4) and sort them by column B, **Unclear next step comments**, largest first (Excel: **Data** → **Sort**; Google Sheets: **Data** → **Sort range**).

*What you should see:* App 7, Web 4, Phone 1. The pie updates to the new order.

**Step 4. Change the pie to a bar chart.**

Select the chart. In Excel, **Chart Design** → **Change Chart Type** → **Bar** → **Clustered Bar**. In Google Sheets, double-click the chart, and in the **Chart editor**, **Setup** → **Chart type** → **Bar chart**.

*What you should see:* three horizontal bars that start at zero. In Excel the first row is drawn at the bottom, so the longest bar starts at the bottom: format the vertical axis and tick **Categories in reverse order**. In Google Sheets the bars keep the order of the rows.

**Step 5. Label each bar with its count and its base.**

Turn on data labels (Excel: the **+** beside the chart → **Data Labels**; Google Sheets: **Customize** → **Series** → **Data labels**). Then add each base: the easiest way is to change the names in column A to `App (of 28)`, `Web (of 8)` and `Phone (of 2)`, and the axis labels update.

*What you should see:* bars labelled 7, 4 and 1, with each base on the axis.

**Step 6. Write a title that names what was counted.**

Click the chart title once and type a new one in place of "App users struggle most", such as:

```text
Comments describing an unclear next step, by channel: 12 of 38 usable survey comments
```

*Reflection:* the new title says what was counted and out of what. It makes no claim about why, or about users. Compare it with the old title: "struggle most" was a conclusion, and the app's 7 comes from the channel with the most comments overall.

## Part C: Start the Value Axis at Zero

**Step 7. Reset the axis on Rebooking calls.**

Select the value axis. In Excel, **Format Axis** → **Axis Options** → **Bounds**, and type `0` in **Minimum**. Type the value rather than pressing **Reset**: Reset hands the choice back to Excel, which may pick a non-zero start again. In Google Sheets, **Customize** → **Vertical axis** → **Min**, and type `0`.

*What you should see:* the December column at 120 and the January column at 180. January now looks one and a half times as tall, which is what 50% higher means.

**Step 8. Retitle the chart.**

```text
Rebooking calls: 120 in December, 180 in January
```

*Reflection:* bar lengths only carry a ratio when the axis starts at zero. Many tools choose the axis start for you, so check it every time you make or receive a chart. Two months give one comparison, December to January, not a trend; the title states both numbers and no direction.

## Part D: Decide Which Channel Needs Attention First

A manager asks: which channel needs attention first?

**Step 9. Start with the counts.**

Go back to **Channel counts**. Using the number of unclear comments alone, which channel would you choose? Write it down.

**Step 10. Add each channel's share.**

In **D1**, type `Share of unclear comments`. In **D2**, enter `=B2/C2`. Copy the formula down to **D4** (select D2, then drag the small square at its bottom-right corner down to D4). Format the three results as percentages (Excel: **Home** → **%**; Google Sheets: **Format** → **Number** → **Percent**).

*What you should see:*

| Channel | Unclear comments | Usable comments | Share within channel |
|---|---:|---:|---:|
| App | 7 | 28 | 25% |
| Web | 4 | 8 | 50% |
| Phone | 1 | 2 | 50% |

**Step 11. Decide again.**

Using the shares, would you make the same recommendation? What makes you cautious about the phone result? Write both answers down.

*Our reading:* the app accounts for the largest number of comments describing confusion. Web and phone have the highest proportions among the comments received.

The phone result comes from just two comments, and one describes an unclear next step. What would happen if we received one more comment? If that person also described an unclear next step, the share would rise from 50% to about 67% (2 of 3). If they knew what to do, it would fall to about 33% (1 of 3). A single additional response makes a considerable difference, which is why you show the number of responses alongside the percentage: "1 of 2", not "50%" alone.

We would investigate the app and web results further. Before deciding where to make a change, we would want to know how many passengers used each channel and how representative these survey responses are: these are comments from people who chose to answer, not a measure of all passengers.

*Reflection:* both questions are legitimate. The app has the highest count, while web and phone have the highest proportions. A chart of counts and a chart of shares can both be correct and point to different decisions. Say which question your chart answers.



## Compare your answer

| Chart | What a correct result has |
|---|---|
| Channel counts | Horizontal bars from zero, App 7, Web 4, Phone 1 in that order, each with its count and base; a title that names what was counted and gives 12 of 38 |
| Rebooking calls | Columns from zero at 120 and 180; a title with both numbers; no "soared" |
| Which channel first | By count: App (7). By share: Web and Phone (50%), with Phone resting on 2 comments (one more comment moves it to about 67% or 33%). Neither settles where to act without channel usage and response rates |

Your title words may differ. Check that your title names what was counted and that it claims no cause.

## Challenge

1. On **Rebooking calls**, add November to the chart: extend its data range to rows 2 to 4 (Excel: **Select Data**; Google Sheets: **Setup** → **Data range**). With three months, the calls fall from 130 to 120 and then rise to 180. Does "calls are rising" hold? Expect no: two months support a comparison, and three months that fall then rise do not make a trend.
2. Chart the shares from Part D as bars from zero, with each channel's n in its label (`Phone (n = 2)`). Give it a title that says it shows shares within each channel. Expect the app's bar to be the shortest, the opposite of the count chart.

## What you can apply at work

A chart review checklist, for any chart you make or receive:

```text
[ ] Which question does this chart answer? Is it the question being asked?
[ ] Does the value axis start at zero (for bars and columns)?
[ ] Does each count show its base (n)?
[ ] Would a share tell a different story from the count?
[ ] Does the title claim more than the data support (a cause, a trend, people instead of comments)?
```

## Finish the lab

Save the workbook under a new name (Excel: **File** → **Save As**; Google Sheets: **File** → **Make a copy**), so the fixed charts sit beside the originals. Lab 11 uses a channel chart fixed the same way as yours.

## Resources

- [Microsoft: Change the scale of the vertical (value) axis in a chart](https://support.microsoft.com/en-US/Office/change-the-scale-of-the-vertical-value-axis-in-a-chart)
- [Google: Add and edit a chart or graph](https://support.google.com/docs/answer/63824)
