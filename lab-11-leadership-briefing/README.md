# Lab 11: How to turn checked claims into headlines for two readers

## Goal

The team has checked five claims about the rebooking problem, each with its evidence and its limit. Leadership now needs a short briefing that leads to a decision, and Operations needs a version that tells them what to check.

You will ask an AI assistant to draft the headlines, decide which of its sentences you can stand behind, build a five-slide briefing, and adapt the request for a second reader without changing any finding.

## The lesson: a recommendation, a finding and a cause are different claims

By this lab, the claims are checked: each has its evidence and its **limit**, what it does not show. A draft can still introduce a cause or a promise even when every number is correct. When a model turns checked claims into a briefing, watch for small additions: a "will" that turns a test into a promise, a rounded number, a sentence saying that one fact caused another.

Not every "because" is a problem. Using evidence to justify a recommendation is reasonable: "twelve of 38 comments describe an unclear next step, so it is worth testing clearer wording". Claiming that the unclear message caused the rise in calls is a separate conclusion, and no claim supports it. A recommendation should explain why the evidence makes an action worth considering; be careful when a sentence explains what caused a result or predicts what the change will achieve.

Begin with the recommendation, present the supporting evidence and finish with the decision you need. This order is called a **storyline**: a reader who stops after the first slide still has the point. Each slide's title is a **headline**: a full sentence that states the slide's point, so the headlines read alone as the whole briefing.

For a second reader, change the request and keep the findings. Leadership approves a test; Operations checks a booking rule. When you rewrite for a second reader, only the request changes. A draft that changes a finding for a new reader has changed the facts.

So the method is: give the model only the checked claims, ask it to carry each claim's ID and limit, label the recommendation as a recommendation with the claims that support it, and then check every headline against its claim, word by word.

## What you will do

- Ask Whiskers to add a headlines widget with an exact prompt, and check the prompt it saved
- Draft five headlines from the checked claims and check each one against its claim
- Rewrite the request for Operations from your checked headlines, and check that no finding changed
- Build the five slides with each claim's limit on its slide

## Before you start

You need the PartyRock event open in the browser you joined with (Lab 1, Part A), and PowerPoint or Google Slides for Part E. Files in [`resources/`](resources/):

- `checked claims.md` and `.docx`: five claims, C-1 to C-5, each with its evidence and its limit, and the team's recommendation
- `channel counts chart.png`: the channel chart, already fixed (sorted bars from zero, each labelled)

A **limit** is what a claim does not show; it stays on the slide, not in the notes.

## Part A: Read the Checked Claims

**Step 1. Read `checked claims.md` from top to bottom.**

*What you should see:* five claims and a recommendation. For example:

> **C-2** Rebooking calls rose from 120 in December to 180 in January, a rise of 50%.
> Evidence: F6, rebooking calls by month. November had 130.
> Limit: The data do not show why calls rose. Two months support a comparison, not a trend.

The recommendation is the last line: test a clearer rebooking message before any change, and ask leadership to approve the test and to confirm who owns the wording.

*Reflection:* every claim here has already been checked against its source, the file named in its Evidence line. The job now is to keep them exactly as they are while turning them into a briefing. Any word the draft adds is a word nobody checked.

## Part B: Add a Headlines Widget to Pitch Architect

**Step 2. Open Pitch Architect.**

On the event page, find **Pitch Architect** and press **Start challenge**.

*What you should see:* a canvas with three Text Inputs (**Idea**, **The problem**, **Target customer**), AI Outputs such as **Customer personas** and **Pitch outline**, and a **Skeptical investor** chat further down. They all wait for the three inputs, which we leave empty.

![The Pitch Architect canvas](resources/40-pitch-architect-canvas.png)

**Step 3. Ask Whiskers for two widgets with an exact prompt.**

```text
Add two widgets and change nothing else. A Text Input called Checked claims. An AI Output called Headlines with exactly this prompt: "From [Checked claims], write five slide headlines for a leadership briefing, in this order: the recommendation, three findings, then the request. Each headline is one full sentence. Label the first headline Recommendation, and after it name the claim IDs whose evidence supports it. After each of the other four headlines, give the one claim ID it rests on and that claim's limit, copied from the claims. Do not add any number, cause or promise that is not in the claims."
```

*What you should see:* when we ran it, Whiskers replied "Widgets updated" and added both widgets at the bottom with **Added** badges, saying nothing else was changed. In an earlier run it also offered to add a format example to the input; you do not need it. Press **Edit widget** on **Headlines** and check that the prompt is the one you gave, with **Checked claims** as a green chip: a name in square brackets is how a prompt refers to a widget, and PartyRock shows it as a chip. Close the panel.

Your Whiskers may ask a question first, or rewrite the prompt in its own words. If it asks, answer that you want the prompt exactly as given. If the saved prompt differs from yours, open **Edit widget** on **Headlines**, replace the text with the prompt above (the part inside the quotation marks), and check that **Checked claims** shows as a green chip.

*Reflection:* a recommendation may be supported by one finding or several. Ask the AI assistant to identify the supporting evidence, then decide whether each claim actually helps justify the proposed action. The prompt asks the recommendation to name the claims that support it, and asks every other headline for its one claim and that claim's limit. "Do not add any number, cause or promise" names three things a draft can add that the claims do not support.

## Part C: Draft the Five Headlines and Check Each One

**Step 4. Paste the claims and press Play.**

Copy everything in `checked claims.md` into **Checked claims** and press **Play** at the top. Only **Headlines** runs: the pitch widgets still wait for their inputs.

*What you should see:* five headlines, the first labelled as the recommendation with the claims that support it, and each of the others followed by a claim ID and a limit. When we ran it:

1. **Recommendation:** "We recommend testing a clearer rebooking message before any change, and ask leadership to approve the test and confirm who owns the wording." Supported by: C-1, C-2, C-3, C-4, C-5.
2. **Finding:** "Rebooking calls rose from 120 in December to 180 in January, a rise of 50%." (C-2)
3. **Finding:** "Twelve of 38 usable survey comments describe an unclear next step: app 7 of 28, web 4 of 8, phone 1 of 2." (C-3)
4. **Finding:** "January disruption costs were EUR 12,000 against a budget of EUR 10,000, EUR 2,000 over, 20% of the budget." (C-4)
5. **Request:** "We ask leadership to confirm who owns the rebooking message wording." (C-1)

**Step 5. Check every headline against its claim.**

For each headline, put the claim beside it and ask three questions. Is every number the claim's number? Is every word one the claim supports? For the recommendation: does each claim it names actually support testing the message?

Before you read on, sort any sentence that explains or predicts something into one of these four kinds:

| Statement | Assessment |
|---|---|
| Twelve of 38 comments describe an unclear next step. | Supported finding |
| These comments give us a reason to test clearer wording. | Reasonable recommendation |
| Unclear messages caused the increase in calls. | Unsupported causal claim |
| Changing the message will reduce disruption costs. | Unsupported prediction |

*What you should see:* in our run, every number matched, and "test" stayed "test": nothing became a rollout. Three things did not pass:

- **The final headline leaves out the request to approve the test.** Headline 5 asks only who owns the wording; the recommendation line in the claims asks leadership to approve the test as well.
- **The first headline combines the recommendation with the decision requested from leadership.** Separate the proposed action from the decision leadership needs to make.
- **The support list names every claim.** Each claim contributes something different, and only one is a reason to look at the wording:

| Claim | How it contributes to the briefing |
|---|---|
| C-1 | Supports asking leadership to confirm responsibility: the owner is still to be confirmed |
| C-2 | Provides context about the increase in calls |
| C-3 | Provides a reason to investigate whether clearer wording would help |
| C-4 | Provides financial context, without establishing any potential saving |
| C-5 | Supports the operational booking check (Part D), not the message test |

*If your draft is different:* your recommendation may end with a "because", for example "because twelve of the thirty-eight usable survey comments describe an unclear next step". Using evidence to justify a recommendation is reasonable: that sentence is the second row of the table. It would fail only if it said that the comments, or the message, **caused** the rise in calls or the costs. Look for that, and for a "will" that turns the test into a promise.

In your notes, write your own five headlines from the draft. Ours:

1. Recommendation: We recommend testing a clearer rebooking message before making any change. (Supported by C-3)
2. Rebooking calls rose from 120 in December to 180 in January. (C-2)
3. Twelve of 38 usable survey comments describe an unclear next step. (C-3)
4. January disruption costs were EUR 12,000 against a budget of EUR 10,000, EUR 2,000 over. (C-4)
5. We ask leadership to approve the message test and to confirm who owns the rebooking message wording. (C-1)

Keep C-5 for Part D.

*Reflection:* a recommendation should explain why the evidence makes an action worth considering. Be careful when a sentence explains what caused a result or predicts what the change will achieve. We have enough evidence to justify a test. We do not yet know whether changing the message will reduce calls or costs.

## Part D: Change the Request for Operations

**Step 6. Ask Whiskers for an input that holds your checked headlines, and an Operations version.**

The Operations version must start from the headlines you checked, not from the draft. So it reads a new input that holds yours.

```text
Add two more widgets and change nothing else. A Text Input called Checked headlines. An AI Output called Operations version with exactly this prompt: "Use the following reviewed leadership headlines. [Checked headlines] Keep headlines 1 to 4 unchanged. Rewrite headline 5 for the Operations team: ask them to check whether the flights are on the same booking before applying the rebooking rule. Use the following claims to verify the request. [Checked claims] Do not propose a policy change. List the five headlines only."
```

*What you should see:* when we ran it, "Widgets updated" and the two new widgets at the bottom with **Added** badges. Whiskers also mentioned that **Operations version** was on a different model from the other widgets and asked whether to align it; you can ignore that. Open **Edit widget** on **Operations version** and check for two green chips, **Checked headlines** and **Checked claims**.

Paste your five checked headlines from Step 5 into **Checked headlines** and press **Play** at the top.

*What you should see:* when we ran it, headlines 1 to 4 came back word for word as we had checked them, and headline 5 became: "We ask Operations to confirm, before applying the rebooking rule, whether the affected flights are on the same booking, since the current rule (R1) only covers that case. (C-5)"

**Step 7. Check the new request against C-5.**

C-5's limit says R1 covers the same booking only. Read headline 5 against it: does it ask Operations to check something the claim supports, and does it propose any change to the policy? Then compare headlines 1 to 4 with your Checked headlines, word by word.

*What you should see:* in our run, headline 5 passed: it asks for a check on the booking before R1 is applied, which is what C-5 supports, and proposes no policy change. Headlines 1 to 4 were unchanged.

*Reflection:* the findings stayed the same for both readers, and only the request changed. Because the Operations version read your checked headlines rather than the draft, the fixes you made in Step 5 carried through. Had it read **Headlines**, it would have copied the draft's faults into the second version too: the same lesson as the chain in Lab 6.

## Part E: Build the Five Slides

**Step 8. Build one slide per headline in PowerPoint or Google Slides.**

Build the leadership version, one slide per row. Use your checked headlines as the titles; ours are below.

| Slide | Headline | What goes on the slide |
|---|---|---|
| 1 | We recommend testing a clearer rebooking message before making any change. | What the team proposes to test, the claim behind it (C-3), and what remains undecided |
| 2 | Rebooking calls rose from 120 in December to 180 in January. | The monthly counts (November 130 too), and the limit: the data do not show why calls rose |
| 3 | Twelve of 38 usable survey comments describe an unclear next step. | `channel counts chart.png`, the base for each channel, the comment that does not fit (S02, "I knew exactly who to call."), and the limit: "These figures describe survey comments. They do not establish how many passengers experienced the problem. The phone result is based on two comments." |
| 4 | January disruption costs were EUR 12,000 against a budget of EUR 10,000, EUR 2,000 over. | Actual spending and budget, and the limit: no file shows any saving from a new message |
| 5 | We ask leadership to approve the message test and to confirm who owns the rebooking message wording. | The decision requested, and the limit: the owner is still to be confirmed |

**Step 9. Write the speaker note for the survey slide.**

The note is what the presenter asks next, not a copy of the slide. For the survey slide, for example: "How many passengers saw the message?"

*What to look for:* read only the five titles, in order. They should state the recommendation, three findings and the request, and each finding's limit should be visible on its slide. If a title says or implies that the message caused the calls or the costs, or promises a result, go back to Step 5.

## Compare your answer

| What you looked at | What a checked result has |
|---|---|
| Headline 1 | "We recommend testing a clearer rebooking message before making any change." Labelled as a recommendation, supported by C-3; no cause, no "roll out" |
| Headlines 2 to 4 | Calls 120 to 180; 12 of 38 usable comments; costs EUR 2,000 over budget. Each with its limit on the slide |
| Headline 5, leadership | Approve a wording test and confirm who owns the wording |
| Headline 5, Operations | Check whether the flights share a booking before applying R1; no policy change proposed |
| The Operations widget | Reads **Checked headlines**, your version, not the draft |
| Both versions | Your checked headlines 1 to 4 are the same in both versions; only headline 5 differs |

Your wording may differ from ours. Check that each headline says no more than its claim, and that every number is the claim's number.

Before you finish, check that your notes or slides hold your five headlines, each with its claim ID, and your Operations headline.

## Challenge

1. Leadership asks: "Will changing the message reduce calls by 20%?" Write a response in your notes using only the evidence you have. Explain what you can say today, what remains unknown, and what you would measure during the proposed test.

   *Compare with ours:* "We do not yet know how much clearer wording would affect call volumes. Twelve of 38 survey comments describe uncertainty about the next step, which gives us a reason to investigate. We could test the revised message and compare the number of rebooking calls per 100 affected passengers under each version. This would also account for passengers who call more than once."
2. Press **Retry** on **Headlines** twice. Does any run turn "test" into "roll out", add a saving, or say that the message caused the calls? Expect the words to change between runs and every number to stay the same. Check each run the same way as Step 5. **Operations version** reads your Checked headlines, not the draft, so a Retry does not change it.
3. Write the speaker notes for the other four slides, one question each. Expect questions such as "Who can authorise a test?" and "What result would justify changing the message?": each one points at something the claims do not answer.

## What you can apply at work

A five-slide briefing outline with an evidence check:

```text
Slide 1  Recommendation   <the action>. Supported by: <claim IDs>. Still undecided: <...>
Slide 2  Finding          <claim, as checked>. Limit: <...>
Slide 3  Finding          <claim, as checked>. Limit: <...>
Slide 4  Finding          <claim, as checked>. Limit: <...>
Slide 5  Request          <the decision you need, and from whom>

Before it goes out: every number is the claim's number; no title says what caused
a result or promises what a change will achieve; each limit is on its slide.
```

## Finish the lab

Save your slides. In PartyRock, **Submit** is optional: it asks you to confirm that "your solution can no longer be modified" and then turns off Edit and Whiskers for this canvas, so press it only after any challenge you want to try. Press the **Event** icon in the left panel to go back to the list of challenges.

![The Submit dialog](resources/17-submit-dialog.jpg)

## Resources

- [PartyRock FAQ](https://partyrock.aws/faq)
- [Microsoft: Add speaker notes to your slides](https://support.microsoft.com/en-us/office/add-speaker-notes-to-your-slides)
