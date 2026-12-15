# Lab 11: How to turn checked claims into headlines for two readers

## Goal

You give PartyRock only the checked claims, each with its evidence and its limit, and ask for five slide headlines for leadership. Then you check every headline against the claims, build the slides with the chart provided, and rewrite the request for a second reader, Operations, without changing a number. When we ran it, every number stayed the same, but the words changed: one headline gained a "because" that no claim states, and the Operations request turned into a different question.

## What you will learn

- What a **storyline** is: the recommendation first, then the evidence, then the request
- What a **headline** is: a full sentence that states a slide's point, so the five headlines read alone as the briefing
- How to check a drafted headline against its claim, word by word, for an added cause, promise or number
- How to keep each claim's **limit** on the slide beside the claim
- How to change the request for a second reader and keep every finding the same

## Before you start

You need the PartyRock event open in the browser you joined with (Lab 1, Part A), and PowerPoint or Google Slides for Part E. Files in [`resources/`](resources/):

- `checked claims.md` and `.docx`: five claims, C-1 to C-5, each with its evidence and its limit, and the team's recommendation
- `channel counts chart.png`: the channel chart, already fixed as in Lab 10

**Terms first.** A **storyline** for a busy reader puts the recommendation first, the evidence after it, and the request last: a reader who stops after the first slide still has the point. A **headline** is the slide's title written as a full sentence. A **limit** is what a claim does not show; it stays on the slide, not in the notes.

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
Add two widgets and change nothing else. A Text Input called Checked claims. An AI Output called Headlines with exactly this prompt: "From [Checked claims], write five slide headlines for a leadership briefing, in this order: the recommendation, three findings, then the request. Each headline is one full sentence. After each headline, give the claim ID it rests on and its limit, copied from the claims. Do not add any number, cause or promise that is not in the claims."
```

*What you should see:* when we ran it, Whiskers noted that this differs from the pitch Flow already on the canvas, added both widgets at the bottom with **Added** badges, and offered to add a format example to the input; you do not need it. Press **Edit widget** on **Headlines** and check that the prompt is the one you gave, with **Checked claims** as a green chip: a name in square brackets is how a prompt refers to a widget, and PartyRock shows it as a chip. Close the panel.

*Reflection:* the prompt asks for the claim ID and the limit after every headline, so each headline carries its own check. "Do not add any number, cause or promise" names three things a draft can add that the claims do not support.

## Part C: Draft the Five Headlines and Check Each One

**Step 4. Paste the claims and press Play.**

Copy everything in `checked claims.md` into **Checked claims** and press **Play** at the top. Only **Headlines** runs: the pitch widgets still wait for their inputs.

*What you should see:* five headlines, each followed by a claim ID and a limit. When we ran it:

1. Recommendation: "We recommend testing a clearer rebooking message before making any change, because twelve of the thirty-eight usable survey comments describe an unclear next step." (C-3)
2. Finding: "Rebooking calls rose from 120 in December to 180 in January, a rise of 50%." (C-2)
3. Finding: "January disruption costs were EUR 12,000 against a budget of EUR 10,000, EUR 2,000 over, 20% of the budget." (C-4)
4. Finding: "For a cancelled connection on the same booking, the policy offers rebooking on the next available flight." (C-5)
5. Request: "We ask leadership to approve the message test and to confirm who owns the rebooking message wording." (C-1)

**Step 5. Check every headline against its claim.**

For each headline, put the claim beside it and ask: is every number the claim's number, and is every word one the claim supports?

*What you should see:* in our run, every number matched, and "test" stayed "test": nothing became a rollout. Two things did not pass:

- Headline 1 adds "**because** twelve of the thirty-eight usable survey comments describe an unclear next step". No claim says the comments are the reason for the recommendation. C-3's own limit says these are counts of comments, not of passengers.
- The survey finding (C-3) is no longer a slide of its own; the policy line (C-5) took its place. The policy line is a rule for the people who rebook passengers, not a finding about the message.

In your notes, write your own five headlines from the draft: 1, the recommendation without the "because"; 2, C-2, the calls; 3, C-3, "Twelve of 38 usable survey comments describe an unclear next step."; 4, C-4, the costs; 5, the request (C-1). Keep C-5 for Part D.

*Reflection:* a "because" is an easy word for a draft to add, and it turns two checked claims into one unchecked cause. Read the headlines alone, in order: they should read as the briefing, and each should say no more than its claim.

## Part D: Change the Request for Operations

**Step 6. Ask Whiskers for an Operations version.**

```text
Add one more AI Output called Operations version, with exactly this prompt and change nothing else: "Rewrite [Headlines] for the Operations team. Keep every finding and every number exactly as it is. Change only the request in headline 5 to what Operations must check, using claim C-5 from [Checked claims]. List the five headlines only."
```

Then press the **Play** inside the new widget.

**Operations version** reads the draft in **Headlines**, not your checked headlines, so its headlines 1 to 4 carry the same "because" and the same C-5 headline. Apply your Step 5 fixes to them too; only headline 5 should differ.

*What you should see:* when we ran it, headlines 1 to 4 came back word for word the same as the draft, and headline 5 became: "We ask Operations to check whether the rebooking policy should also cover cancelled connections on separate bookings, since the current policy only addresses connections on the same booking."

**Step 7. Check the new request against C-5.**

C-5's limit says R1 covers the same booking only. The check Operations can act on is narrower: before offering rebooking under R1, check that the flights are on the same booking. The draft asks Operations to consider changing the policy, which nobody has proposed.

Write the Operations headline yourself:

```text
Check whether the flights share a booking before offering rebooking under R1.
```

*Reflection:* the findings stayed the same for both readers, which is what the prompt asked. The request changed, and changed too far. For a new reader, change only the request; the findings stay as they were checked.

## Part E: Build the Five Slides

**Step 8. Build one slide per headline in PowerPoint or Google Slides.**

Build the leadership version. Use each checked headline as a slide title. Slide 1: the recommendation line under it. Slides 2 to 4: the claim's evidence and, on the slide itself, its limit. Slide 5: C-1 and its limit, the owner still to be confirmed. On the slide for "Twelve of 38 usable survey comments describe an unclear next step", insert `channel counts chart.png` and add the dissent from the survey: S02, "I knew exactly who to call."

**Step 9. Write the speaker note for the survey slide.**

The note is what the presenter asks next, not a copy of the slide. For the survey slide, for example: "How many passengers saw the message?"

*What to look for:* read only the five titles, in order. They should state the recommendation, three findings and the request, and each finding's limit should be visible on its slide. If your slide 1 title still contains "because", go back to Step 5.

⚠️ **Submit is optional here.** Submit asks you to confirm that "your solution can no longer be modified" and then turns off Edit and Whiskers for this canvas. Press it only when your headlines are final.

![The Submit dialog](resources/17-submit-dialog.jpg)

## Compare your answer

| What you looked at | What a checked result has |
|---|---|
| Headline 1 | "We recommend testing a clearer rebooking message before making any change." No "because", no "roll out" |
| Headlines 2 to 4 | Calls 120 to 180; 12 of 38 usable comments; costs EUR 2,000 over budget. Each with its limit on the slide |
| Headline 5, leadership | Approve a wording test and confirm who owns the wording |
| Headline 5, Operations | Check whether the flights share a booking before offering rebooking under R1 |
| Both versions | Your checked headlines 1 to 4 are the same in both versions; only headline 5 differs |

Your wording may differ from ours. Check that each headline says no more than its claim, and that every number is the claim's number.

**Post in the class chat:** your five headlines, each with its claim ID, and your Operations headline. Working alone, keep them with your slides.

## What you can do now

- Order a briefing as recommendation, evidence and request
- Check a drafted headline against its claim for an added cause, promise or number
- Keep each claim's limit on its slide
- Change the request for a second reader without changing a finding

## Challenge

1. Press **Retry** on **Headlines** twice. Does any run turn "test" into "roll out" or add a saving? Expect the words to change between runs and every number to stay the same. Check each run the same way as Step 5. **Operations version** will show **Content is outdated**; you need not run it again.
2. Write the speaker notes for the other four slides, one question each. Expect questions such as "Who can authorise a test?" and "What result would justify changing the message?": each one points at something the claims do not answer.

## Resources

- [PartyRock FAQ](https://partyrock.aws/faq)
- [Microsoft: Add speaker notes to your slides](https://support.microsoft.com/en-us/office/add-speaker-notes-to-your-slides)
