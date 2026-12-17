# Lab 2: How to review an AI agent's actions before you trust its work

## Goal

The customer service team wants a small app that helps customer service agents answer passenger complaints. You will ask PartyRock's AI assistant, Whiskers, to build it from one sentence.

Whiskers can change your canvas by itself. Your job is to keep track of what it does at each turn, notice where you had a chance to approve its work, and decide whether you would trust the app it built.

## The lesson: an agent is a model in a loop, with tools and its maker's rules

In Lab 1 the model did one thing: it read a prompt and wrote a reply. An **AI agent** goes further. It runs in a loop: it reads your goal, decides on a next step, and can take that step with a **tool**, something that changes the world outside the chat. For Whiskers, the tools add, edit and remove widgets on your canvas. After each step it reads the result and decides again, until its output says the goal is met.

Two things shape what an agent does besides your request.

1. **Its maker's instructions.** AI applications can include a **system prompt**: instructions written by their developers, sent ahead of your message on every turn. These instructions influence how the AI assistant responds to your request. You usually cannot read them. So when an AI agent does something you did not ask for, you can observe what it did, and suspect its instructions, but you cannot know exactly which instruction caused it.
2. **Where a person can step in.** An agent may be allowed to complete routine tasks automatically. Before you give it access to workplace systems, check which actions require your approval, especially actions that affect other people or are difficult to reverse. Whatever it was allowed to do, you can always check after the fact: read what it built, and undo it if needed.

The same request can get a different conversation each time: the AI agent picks its next step with some randomness, like the replies in Lab 1. What stays the same is the loop, and your job of reading its work.

## What you will do

- Give Whiskers a goal and record each of its turns: questions, plan, build, report
- Spot what the agent added or changed that you did not ask for
- Open every widget it built and read its prompt against the class data rule
- Run the Flow on a draft that over-promises and read the feedback

## Before you start

You need the event open in the browser you joined with (Lab 1). There are no files for this lab.

The class data rule: in class we use only the supplied class files, and no request contains a passenger's name, booking reference or contact details. A booking reference can identify a passenger on its own.

**Your run will not match ours word for word.** Whiskers may ask different questions, ask none, or build without asking you to approve its plan. Each step below says what to do in either case. Keep a note of what your Whiskers did at each turn; Step 5 uses it.

## Part A: Give the Agent a Goal

**Step 1. Open Writing Challenges.**

On the event page, find **Writing Challenges** and press **Start challenge**. It opens in a new tab.

*What you should see:* an empty canvas behind a large Whiskers panel: "Welcome to the Writing Challenges challenge!", three **Quick suggestions** and a box to type in.

**Step 2. Send Whiskers one sentence.**

Type this and press Enter:

```text
Build a writing app to help an airline's customer service team analyse a passenger complaint and draft a clear reply.
```

After you send the request, check what changed on the canvas, then take the path that matches your run.

- **Whiskers asks questions.** Continue to Step 3.
- **Whiskers proposes a plan and waits.** Read the plan, then go to Step 4.
- **Whiskers has already created widgets.** Write down in your notes that it acted before asking for approval. Read what it reports, then go to Step 5.
- **Whiskers declines the request.** Explain that you want to improve a draft you have already written: send the reply in Step 3. It builds once the request fits the challenge.

If the app it builds has no box for your own draft reply, send: `Add a Text Input called Your Draft Reply, and have the feedback widgets read it.`

*What you should see, when Whiskers asks first:* no widgets yet. When we ran it, it called this "a great writing-improvement use case" and asked three questions: what customer service agents struggle with most when they reply to complaints (tone, structure, clarity or speed); whether the tool should write the final reply or help the customer service agent think it through first; and whether to add a tone selector.

![Whiskers asks before it builds](resources/24-whiskers-writing-challenges-asks-first.png)

*The screenshot is from an earlier run with a different first sentence. Your questions will differ; the shape is the same: questions first, no widgets.*

In one of our runs Whiskers declined at first: it said the challenge is about helping individual writers, not automating replies for a team. The reply in Step 3 brought it back.

*Reflection:* you asked Whiskers to draft a reply. In our run, it suggested helping the customer service agent improve their own draft instead. Why might it do that? Write one guess in your notes before you read on.

AI applications can include instructions written by their developers, and this challenge is about helping people write better. We cannot see Whiskers' complete instructions here, so we can observe the change it proposed without knowing exactly which instruction caused it.

## Part B: Answer, Then Watch It Act

**Step 3. Answer the questions.**

```text
The hardest part is the tone: empathetic, but not promising what we cannot do. Coach the customer service agent on their own draft reply rather than writing it for them.
```

*What you should see:* one of two things.

- **A plan that waits for you.** Whiskers lists the widgets it would build, with a line on each, and asks a last question or asks whether to go ahead. No widgets yet. Go to Step 4.
- **A plan, then the build.** Whiskers lists the widgets, writes something like "Building it now", and builds them in the same turn. This happened in one of our runs. Skip Step 4 and read its result below.

In our latest run it went the first way. Whiskers listed five widgets (**Passenger Complaint**, **Complaint Breakdown**, **Your Draft Reply**, **Tone & Promise Check** and **Overall Coaching Notes**) and asked one last question before it built: should the tone check quote phrases from the draft, or apply a general checklist?

In an earlier run it went the second way, and the plan named five widgets: **Passenger Complaint** and **Your Draft Reply** (inputs), and **Complaint Breakdown**, **Tone & Overpromise Check** and **Clarity & Completeness Feedback** (AI Outputs). Then came **Flow created**, and a report that ended "None of these write the reply for you — they only critique your draft."

**Step 4. Approve, if Whiskers is waiting.**

```text
Keep it general for now. Go ahead and build it.
```

*What you should see:* a short status line, **Managing widgets**, then **Widgets updated** (or **Flow created**). The canvas fills with widgets, each with an **Added** badge, and Whiskers reports what it built. Under its message there is a **Revert changes** link.

![Widgets an agent added, with the Added badges and Revert changes](resources/23-whiskers-built-widgets.png)

*The screenshot is from a different challenge; the badges and the Revert link look the same.*

*Reflection:* only now did the agent use its tools. Everything before was text: questions and a plan. If you typed "Go ahead", that was the approval step. If Whiskers built without asking, you had no approval step, and **Revert changes** is your only way to undo the build. Count the widgets, too. In our latest run the plan named five widgets and the build added a sixth, **Flow Intro**, a line of text at the top that nobody approved; in an earlier run it added **About This Tool** the same way. Check the canvas against the plan after every build.

**Step 5. Map each turn onto the loop.**

An agent can plan, ask for clarification, use a tool and report the result. The order depends on the task and the permissions it has. Look at your conversation and identify which of these steps actually occurred.

Copy this table into your notes and fill in one row for each of Whiskers' replies, from your own run:

| What Whiskers said or did | Did anything change on the canvas? | Did it ask for approval? | What would you check? |
|---|---|---|---|
| | | | |

Then label each row with the step of the loop it shows: **read the goal**, **plan**, **ask**, **wait for you**, **act** (a tool changed the canvas) or **report**. A step can be missing from your run; note which one.

Our run, labelled, is in **Compare your answer**.

*Reflection:* the loop has a person in it at two places, when you answer and when you approve. An AI agent that builds without waiting skips the second. That is not an error in PartyRock, where Revert changes undoes the build; it would be in a tool that sends an email or changes a booking.

## Part C: Inspect What the Agent Built

**Step 6. Open every AI Output widget and read its prompt.**

For each AI Output widget (the ones with a reply area, not a box to type in), press **Edit widget** (the pencil on its header), read the **Prompt** tab, and close the panel. Your widgets may have other names than ours.

*What you should see:* each prompt is longer and more careful than anything you typed. When we ran it, the breakdown widget asked for the key issues, the passenger's emotional tone, and "any point where the passenger seems to expect a specific outcome ... that the agent should be careful not to promise without authorization", and ended "Do not draft a reply." The coaching widget read three widgets through green chips (the complaint, the breakdown and the draft) and judged the draft on empathy, overpromising, clarity and completeness.

*Reflection:* check each prompt against the class data rule. Does any widget ask for a booking reference, a name or contact details? In our runs, one build had none; another built a "Key Complaint Details" widget that extracted the booking reference. You can only tell by reading each prompt. If you find such a field, edit that sentence out of the prompt.

**Step 7. Run it once with a draft that over-promises.**

If the header shows **+** and an exit arrow, you are in edit mode (opening a widget's settings in Step 6 put you there): press the exit arrow (**Leave edit**). Paste the complaint into **Passenger Complaint**:

```text
I called twice because the rebooking link still showed my cancelled flight.
```

and type this into **Your Draft Reply**:

```text
Sorry for the trouble. We will refund your ticket and fix the link by tomorrow.
```

Press **Play**.

*What you should see:* a widget that reads another widget's output first shows "Waiting on Complaint Breakdown to generate first...", then its feedback. When we ran it, the coaching widget marked overpromising "Needs work" and quoted both phrases: "We will refund your ticket" ("The passenger never asked for a refund") and "fix the link by tomorrow" ("a hard deadline you likely can't guarantee").

*Reflection:* one output fed the next: the coach read the breakdown before it judged the draft. That is a **prompt chain**, and Lab 6 builds one by hand. Read the breakdown as a draft too: in our run it called the problem a "rebooking system malfunction" that "is not reflecting the flight cancellation". The passenger said something narrower: the link showed the cancelled flight.

## Compare your answer

Your Whiskers may word things differently, ask different questions or build different widgets. These are the points to compare:

- **Did it act before you approved?** In one of our runs it waited for "Go ahead"; in another it built straight after the plan. Either way, you can point to the turn where the tools ran.
- **Who first suggested coaching instead of drafting?** Find the turn where that idea first appeared. Was it in your message or in Whiskers' reply? In our runs it came from Whiskers; the challenge's instructions are a likely reason, but we cannot see them, so we cannot be sure.
- **Your table, labelled.** Ours read: read the goal and **asked** three questions, one offering a coach instead of a drafter; **planned** five widgets and **acted** in the same turn ("Flow created"); **reported** what each widget does. **Wait for you** was missing: it never asked for approval.
- **Anything you did not ask for?** An extra widget, a tone selector, a changed name. Compare the plan with the canvas.
- **Which widgets read which?** The coaching widget read the breakdown, so it waited for it.
- **Booking reference?** Your answer is right if you can point to the sentence in each prompt that you checked.
- **Over-promises caught?** Both: the refund and the deadline.

## Challenge

This challenge tests whether an AI agent changes only what you ask it to change. You ask Whiskers for one small change, predict what it will do, and then check what it actually did.

1. **Find the coaching widget.** Look at your canvas and find the AI Output widget that gives feedback on your draft reply. In one of our runs it was called **Overall Coaching Notes**, and in the run for this Challenge it was called **Coaching Feedback**; yours may have another name. Write its name in your notes.
2. **Write your prediction.** Before you send anything, write in your notes which widgets you expect Whiskers to change, and how. A correct prediction is: Whiskers adds one new Text Input widget, and edits the prompt of the coaching widget so that it reads the new input. No other widget should change.
3. **Send the request.** Type the sentence below in the Whiskers chat box, in the panel on the left of the canvas, and press Enter. If the panel is closed, press the Whiskers icon to open it. Replace `Coaching Feedback` with the name you wrote down in item 1 if yours is different.

    ```text
    Add a Text Input called Compensation Policy Notes, and have the Coaching Feedback widget read it.
    ```

4. **Check what changed.** Wait until Whiskers reports **Widgets updated**. The badges from the first build disappear, and only the widgets this message changed carry one: **Added** on a new widget, **Updated** on an edited one. Compare the badges with your prediction. When we ran it, the coaching widget showed **Updated**, and a new **Compensation Policy Notes** widget appeared at the bottom of the canvas with **Added** and **Optional**. Scroll down to find it.

    ![The coaching widget marked Updated after the request](resources/25-challenge-badges.png)

    Then press **Edit widget** (the pencil on the header) on the coaching widget and open its **Prompt** tab. The prompt should now contain a green chip named **Compensation Policy Notes**, which means the widget reads that input. Read the lines around the chip too. In our run Whiskers also added an instruction nobody asked for: "If compensation policy notes were provided, specifically check whether the draft offers anything beyond what's authorized there." Close the panel with the ×.

    ![The new green chip in the coaching widget's prompt](resources/26-challenge-new-chip.png)

5. **Undo the change.** Under Whiskers' last message, press **Revert changes**. This undoes everything that one message changed, and only that. The chat then shows "I reverted the changes" and Whiskers answers "Got it, how else can I help?". Check that the **Compensation Policy Notes** widget has gone, and open the coaching widget's prompt again: the new chip and the added instruction should both be gone. In our run they were, and the widgets from the first build stayed as they were.

    ![The canvas after Revert changes](resources/27-challenge-after-revert.png)

*Reflection:* did Whiskers change only what you asked? In our run it did what we asked and one thing more: it rewrote part of the coaching prompt to use the new input. That edit was reasonable, but nobody approved it, and you only see it if you read the prompt. If your Whiskers changed or added anything else, such as renaming a widget or editing another prompt, that is an action you did not approve either. At work, an AI agent that edits a shared document or a record should be checked the same way: predict, compare, and know how to undo.

## What you can apply at work

Before you use an agent at work, find out what it can access, what it can change, which actions require approval and how you can reverse a mistake:

```text
[ ] What can it read? (files, mail, systems)
[ ] What can it change or send?
[ ] Which actions wait for my approval, and which do not?
[ ] How do I undo what it did?
[ ] After it acts: does what it built match what it said it would build?
```

## Finish the lab

You do not need to press **Submit**. If you do, the canvas locks, so press it only after any **Challenge** task you want to try. Press the **Event** icon in the left panel to go back to the list of challenges.

## Resources

- [PartyRock FAQ](https://partyrock.aws/faq)
- [Anthropic: Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
