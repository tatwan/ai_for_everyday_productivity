# Lab 10: How to fix a chart that misleads with correct numbers

## Goal

You open a workbook with two charts whose numbers are all correct and which still mislead: a pie of three channel counts under a title that claims more than the data show, and two months of calls on an axis that starts at 100. You rebuild each one so that it answers its question, and give it a title that names what was counted. The numbers stay the same; you change only how they are drawn and described.

## What you will learn

- How to choose a chart by the question it answers: here, a comparison between channels
- Why a bar chart's value axis starts at zero
- How to write a title that names what was counted, instead of a claim the count cannot show
- Why two months support a comparison but not a trend

## Before you start

You need Excel or Google Sheets. File in [`resources/`](resources/): `lab-10 channel chart.xlsx`. In Google Sheets, use **File** → **Import** → **Upload** and open it as a new spreadsheet.

The workbook has two sheets:

- **Channel counts**: survey comments that describe an unclear next step, by channel, each response counted once (Web 4, App 7, Phone 1), with each channel's usable comments beside them (8, 28, 2). Its chart is a pie titled "App users struggle most".
- **Rebooking calls**: calls by month (November 130, December 120, January 180). Its chart shows December and January as columns, titled "Rebooking calls soared in January".

These are the figures settled in Lab 9, and the airline's monthly rebooking call log, F6.

## Part A: Read the Two Charts Before You Change Them

**Step 1. Read the pie on Channel counts.**

*What you should see:* three slices: App about 58% of the circle, Web about 33%, Phone about 8%, and the title "App users struggle most".

Ask two questions about it. **What question does a pie answer?** How a whole splits into parts: here, how the 12 unclear comments split by channel. **What question do we have?** Which channel has more unclear comments than the others: a comparison. Slices are hard to compare by eye, and the title claims something about app users that a count of comments cannot show. The app also has the most comments of any kind, 28 of 38.

**Step 2. Read the column chart on Rebooking calls.**

*What you should see:* two columns, December and January, and a value axis that starts at **100**. The January column looks about four times as tall as December's.

Read the axis. From 100, December's column is 20 units tall and January's is 80. The real numbers are 120 and 180: January is 50% higher, not four times. The title's "soared" leans on the look of the columns.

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

Select the value axis. In Excel, **Format Axis** → **Axis Options** → **Bounds**, and set **Minimum** to `0` (or press **Reset**). In Google Sheets, **Customize** → **Vertical axis** → **Min**, and type `0`.

*What you should see:* the December column at 120 and the January column at 180. January now looks one and a half times as tall, which is what 50% higher means.

**Step 8. Retitle the chart.**

```text
Rebooking calls: 120 in December, 180 in January
```

*Reflection:* bar lengths only carry a ratio when the axis starts at zero. Many tools choose the axis start for you, so check it every time you make or receive a chart. Two months give one comparison, December to January, not a trend; the title states both numbers and no direction.

## Compare your answer

| Chart | What a correct result has |
|---|---|
| Channel counts | Horizontal bars from zero, App 7, Web 4, Phone 1 in that order, each with its count and base; a title that names what was counted and gives 12 of 38 |
| Rebooking calls | Columns from zero at 120 and 180; a title with both numbers; no "soared" |

Your title words may differ. Check that your title names what was counted and that it claims no cause.

**Post in the class chat:** your fixed channel chart and its title. Working alone, save the workbook under a new name.

## What you can do now

- Choose a chart by the question it answers
- Spot and fix a value axis that does not start at zero
- Write a chart title that names what was counted and its base
- Tell a finding from a claim the count cannot support

## Challenge

1. On **Rebooking calls**, add November to the chart: extend its data range to rows 2 to 4 (Excel: **Select Data**; Google Sheets: **Setup** → **Data range**). With three months, the calls fall from 130 to 120 and then rise to 180. Does "calls are rising" hold? Expect no: two months support a comparison, and three months that fall then rise do not make a trend.
2. On **Channel counts**, add a fourth column with each channel's share (7/28, 4/8, 1/2) and chart it as bars from zero. Expect the app to drop from first to last, at 25%; web and phone tie at 50%. Phone's 50% rests on two comments: put the n in its label.

## Resources

- [Microsoft: Change the scale of the vertical (value) axis in a chart](https://support.microsoft.com/en-US/Office/change-the-scale-of-the-vertical-value-axis-in-a-chart)
- [Google: Add and edit a chart or graph](https://support.google.com/docs/answer/63824)
