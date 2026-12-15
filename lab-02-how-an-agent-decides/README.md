# Lab 2: How to read an agent's turns as plan, ask, act and report

## Goal

You give PartyRock's assistant, Whiskers, one sentence asking for a complaint app, and watch what it does turn by turn before and after it changes your canvas. Whiskers does not build at once. It reads your goal against its own rules, asks questions, proposes a plan, waits for your approval, and only then uses its tools to add widgets. You then read every widget it built, because you are responsible for a Flow you did not write.

## What you will learn

- What makes Whiskers an **agent**: it chooses its next step from your goal and its last result, and it has **tools** that change your canvas
- How the maker's rules (its **system prompt**) shape what it builds, even when you did not ask
- Where the person approves in the loop, and what **Revert changes** gives you
- How to inspect a Flow an agent built, widget by widget, against the class data rule

## Before you start

You need the event open in the browser you joined with (Lab 1). There are no files for this lab.

The class data rule: in class we use only the supplied class files, and no request contains a passenger's name, booking reference or contact details. A booking reference can identify a passenger on its own.

## Part A: Give the Agent a Goal

**Step 1. Open Writing Challenges.**

On the event page, find **Writing Challenges** and press **Start challenge**. It opens in a new tab.

*What you should see:* an empty canvas behind a large Whiskers panel: "Welcome to the Writing Challenges challenge!", three **Quick suggestions** and a box to type in.

**Step 2. Send Whiskers one sentence.**

Type this and press Enter:

```text
Build me an app for an airline's customer service team that analyses a passenger complaint and drafts a clear reply.
```

*What you should see:* no widgets yet. Whiskers answers with questions. When we ran it, it said it wanted to connect the request to what the challenge is about ("making *you* a clearer thinker and writer, not just auto-generating replies"), asked three questions (the hardest part of writing replies, a draft tool or a coach, speed or quality), and said it leaned toward a coach that critiques the agent's own reply.

![Whiskers asks before it builds](resources/24-whiskers-writing-challenges-asks-first.png)

*Reflection:* you asked for a drafting app; Whiskers steered toward a coach. That steer does not come from you. It comes from the rules PartyRock gave Whiskers for this challenge, which is about helping people write better. An agent works inside its maker's instructions. In another challenge, Whiskers declined an airline request altogether because it did not fit that challenge's theme.

## Part B: Approve the Plan, Then Watch It Act

**Step 3. Answer the questions.**

```text
The hardest part is the tone: empathetic, but not promising what we cannot do. Build the coach version you suggest.
```

*What you should see:* still no widgets. Whiskers replies with a plan: four widgets, named and described (Passenger Complaint, Complaint Breakdown, Your Draft Reply, Tone & Clarity Coaching), and one more question: should it add a "Compensation Policy Notes" input?

**Step 4. Approve.**

```text
Keep it general for now. Go ahead and build it.
```

*What you should see:* a short status line, **Managing widgets**, then **Widgets updated**. The canvas fills with five widgets, each with an **Added** badge: an **About This Tool** text, **Passenger Complaint** (input), **Complaint Breakdown** (AI Output), **Your Draft Reply** (input) and **Tone and Clarity Coaching** (AI Output). Under Whiskers' message there is a **Revert changes** link.

![Widgets an agent added, with the Added badges and Revert changes](resources/23-whiskers-built-widgets.png)

*The screenshot is from a different challenge; the badges and the Revert link look the same.*

*Reflection:* only now did the agent use its tools. Everything before was text: questions and a plan. Your "Go ahead" was the approval step. **Revert changes** undoes what it added, so you can still undo the change after you approve it. Count the widgets, too: the plan named four, and the build added a fifth, **About This Tool**, that you never approved. Whiskers added a widget the plan did not name, so check the canvas against the plan after every build.

**Step 5. Map each turn onto the loop.**

An agent works in a loop: it reads the goal, plans and asks, waits for you, then acts with a tool and reports what it did. The cycle repeats until the goal is met.

Copy this table into your notes and fill in the middle column from your own run. The right-hand column names the step of the loop.

| Turn | What your Whiskers did | Step of the loop |
|---|---|---|
| Your sentence | | Read |
| Its first reply | | Plan and ask |
| Your answer | — | You decide |
| Its second reply | | Plan and ask |
| "Go ahead" | — | You approve |
| Its third reply | | Act (tool use) and report |

In our run the middle column read: read the goal against its challenge rules; asked three questions and suggested a coach; listed four widgets and asked one more question; added five widgets and showed Revert changes.

*Reflection:* the loop has a person in it twice. An agent that asked nothing and built at once would skip both places where you could stop it.

## Part C: Inspect What the Agent Built

**Step 6. Open every AI Output widget and read its prompt.**

Press **Edit widget** (the pencil on **Complaint Breakdown**'s header), read the **Prompt** tab, close it; do the same for **Tone and Clarity Coaching**.

*What you should see:* when we ran it, Complaint Breakdown asked for three things: the key issues, the passenger's emotional tone, and "any point where the passenger seems to expect a specific outcome ... that the agent should be careful not to promise without authorization", and ended "Do not draft a reply." Tone and Clarity Coaching read three widgets through green chips (**Passenger Complaint**, **Complaint Breakdown**, **Your Draft Reply**) and judged the draft on empathy, overpromising, clarity and completeness.

*Reflection:* check each prompt against the class data rule. Does any widget ask for a booking reference, a name or contact details? In our run none did. In another run, Whiskers built a "Key Complaint Details" widget that extracted the booking reference. Whatever your Whiskers built, you can only tell by reading each prompt. If you find such a field, edit that sentence out of the prompt.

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

*What you should see:* Tone and Clarity Coaching first shows "Waiting on Complaint Breakdown to generate first...", then its feedback. When we ran it, it marked Overpromising "Needs work" and quoted both phrases: "We will refund your ticket" ("The passenger never asked for a refund") and "fix the link by tomorrow" ("a hard deadline you likely can't guarantee").

*Reflection:* one output fed the next: the coach read the breakdown before it judged the draft. That is a **prompt chain**, and Lab 6 builds one by hand. Note too that the breakdown called the problem a "rebooking system malfunction" that "is not reflecting the flight cancellation". The passenger said something narrower: the link showed the cancelled flight. Read the breakdown as a draft too.

## Compare your answer

Your Whiskers may word things differently, ask different questions or build different widgets. These are the points to compare:

- **Did it act before you approved?** In our run, no: two rounds of questions and a plan came first.
- **Whose idea was the coach?** Whiskers', from the challenge's rules, not from your sentence.
- **Which widgets read which?** Coaching read Complaint Breakdown, so it waited for it.
- **Booking reference?** Not in our run. Your answer is right if you can point to the sentence in each prompt that you checked.
- **Over-promises caught?** Both: the refund and the deadline.

## What you can do now

- Say what makes an assistant an agent: it chooses steps and uses tools that change things
- Point to where you approved, and undo an agent's change with Revert changes
- Read every prompt in a Flow you did not write and check it against a data rule

## Challenge

1. Ask Whiskers to add the "Compensation Policy Notes" input it offered. Before you approve, predict which widgets it will change. Expect it to add one input and edit the coaching prompt to read it.
2. Press **Revert changes** under that reply. Check that the canvas is back to five widgets.

## Resources

- [PartyRock FAQ](https://partyrock.aws/faq)
- [Anthropic: Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
