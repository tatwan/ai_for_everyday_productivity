# Lab 1: How to open a PartyRock Flow and read the prompts inside it

## Goal

A passenger writes to the airline: they called twice because the rebooking link still showed their cancelled flight. A customer service agent wants an AI assistant to draft the reply.

You will run a ready-made Flow on that complaint, open its widgets to see what each one sends to the model, and decide whether either reply could go to the passenger.

## The lesson: the model writes from the prompt, one small piece at a time

A language model writes a reply one small piece at a time. At each step it looks at everything in front of it (the prompt, and the reply so far) and gives every possible next piece a probability. Think of finishing the sentence "Sorry for the ...": "delay" and "trouble" are likely, "giraffe" is not. The model picks one piece, adds it, and repeats.

1. **The message you type is one part of what the model receives.** An application can also add its own instructions, earlier messages and text from files (Labs 2 and 3 show both). In this Flow you can open each widget and see the prompt written for it. Look for anything that tells the model who is replying, what the airline can offer and what it must not promise. If the prompt does not say it, the model has to choose for itself.
2. **Settings change how the model picks the next piece.** **Temperature** and **Top P** decide how often the model takes a less likely word. Low values give replies that are more alike from run to run; high values give more varied wording. Neither setting adds a fact, a role or a rule. Only the prompt does.

So when a reply goes wrong, read the prompt before you touch the settings.

## What you will do

- Join a PartyRock event with its link and code, and open a challenge
- Run a Flow, open its widgets, and read each prompt and its model settings
- Give two widgets a role and a limit in their prompt, and compare the replies before and after
- Run one widget again with Retry and see how much the wording moves

## Before you start

You need a browser on your work device and the event's link and code, which your instructor gives you. There are no files to download for this lab.

Keep the same browser and device for both days. PartyRock ties your work to the browser you joined with; another browser starts a new, empty session.

## Part A: Join the Event and Open a Challenge

**Step 1. Open the event link and type the event code.**

The link opens a page called **Event Access** with one box, **Event Code**. Type the code and press **Submit**.

![The Event Access page with the Event Code box](resources/01-event-access-code.jpg)

*What you should see:* the event page, with the event's name, its start and end dates, a **Warm up time.** section with guided tours, and a list headed **Event Challenges**. You did not give a name or an email: PartyRock made a temporary anonymous account for you.

![The event page with the warm-up tours](resources/03-learner-event-live-warmup.jpg)

*Note:* PartyRock lists the challenges in alphabetical order, not in the order the labs use them. In every lab, the README names the challenge to open; this lab uses **Temperature Check**. A few challenges are spares your instructor may point you to.

**Step 2. Open Temperature Check.**

Scroll to **Temperature Check** and press **Start challenge**. The challenge opens in a new browser tab. The next time you come back, the button reads **Resume challenge** and your work is still there.

*What you should see:* a canvas with three widgets. **Your Prompt** is a text box that already holds "Explain how photosynthesis works in 3 sentences." Below it sit two AI Output widgets, **Conservative - temp 0.2, top-p 0.5** and **Creative - temp 0.9, top-p 0.95**. On the left is a chat panel for **Whiskers**, PartyRock's AI assistant; we use it in Lab 2.

![The Temperature Check canvas](resources/10-temperature-check-canvas.jpg)

*Reflection:* a **Flow** is this whole canvas. Each box is a **widget**. Input widgets hold what you type; each AI Output widget holds one **prompt**, the text of a request, and shows the model's reply.

## Part B: Run the Flow on Two Kinds of Text

**Step 3. Press Play with the sample text.**

Press **Play** at the top of the canvas.

*What you should see:* both widgets explain photosynthesis. When we ran it, the Conservative reply kept to three sentences; the Creative reply wrote four, with more terms (light-dependent reactions, ATP).

*Reflection:* both widgets received the same question. Compare their answers for length, wording and factual claims. In our run, both explained photosynthesis correctly, although one used more technical terms. Your results may differ. The two widgets differ in both Temperature and Top P, so one comparison cannot tell you which setting caused which difference. A lower temperature can make wording more consistent, but you still need to check the facts.

**Step 4. Replace the text with a passenger's complaint and press Play.**

Delete the sample text in **Your Prompt** and type:

```text
I called twice because the rebooking link still showed my cancelled flight.
```

Both outputs now show **Content is outdated** with a small **Play** button: PartyRock tells you the reply no longer matches the input. Press **Play** at the top.

*What you should see:* each output first shows **Thinking...**, then **Thinking complete**, then a reply. When we ran it, neither reply answered for the airline. Both spoke to the passenger as an adviser: the Conservative reply offered four kinds of help (rebooking, escalating, compensation, a complaint letter); the Creative reply listed five things to try, from checking "Manage trip" to filing a complaint with a regulator. The Creative reply also opened with a cause: the link "usually means the system hasn't updated your booking yet".

*Reflection:* before you read on, read both replies again and answer three questions in your notes.

1. Underline anything the passenger did not tell us.
2. Did either reply explain why the link showed the cancelled flight? What evidence did it have for that explanation?
3. Would you be comfortable sending that sentence to a passenger?

Our reading: the prompt held only the complaint. Nothing said who is replying, for whom, or what may be promised, so the model chose a role itself. The complaint says nothing about why the link showed the old flight, yet the Creative reply states a reason. A reply can sound sure about something nobody told it.

## Part C: Read the Prompt and the Model Settings

**Step 5. Open the Conservative widget's settings.**

Press the pencil icon on the **Conservative** widget's header (its tooltip reads **Edit widget**). A panel opens with the widget's name and two tabs, **Prompt** and **AI model**. Opening a widget's settings also puts the canvas in **edit mode**: the header now shows **+** and an exit arrow where **Edit** and **Submit** were. You stay in edit mode until you press the exit arrow in Step 8.

*What you should see:* on the **Prompt** tab, under **What should AI generate?**, the prompt is a single green chip: **Your Prompt**. That chip is an **@ reference**: on every run PartyRock replaces it with whatever is in the Your Prompt box.

![The Prompt tab of an AI Output widget](resources/12-widget-prompt-tab.jpg)

**Step 6. Open the AI model tab.**

Click the **AI model** tab in the same panel.

*What you should see:* the model (**Claude Haiku 5.5** by default), a switch for searching the internet and, below them, two sliders, **Temperature** and **Top P**, with the widget's values. The sliders do not always show in the event's copy of a challenge: in one of our runs they were hidden, and in a later run they were there. If you can see them, read the two values. If you cannot, the widget names give the same values: Conservative uses Temperature 0.2 and Top P 0.5, and Creative uses 0.9 and 0.95.

If the sliders are hidden and you want to see them (optional), open PartyRock's challenge library with **Browse challenges**, find **Temperature Check**, and open the same tab there. The screenshot below was taken there. Come back to the event's copy for the rest of the lab.

![The AI model tab with Temperature and Top P](resources/13-widget-ai-model-tab.jpg)

*Reflection:* you can now see which instructions the widget sends and which model writes the reply, with two settings. **Temperature** controls how often the model picks a less likely next word; **Top P** limits the choice to the most likely words. Neither setting adds knowledge or a role. That is the prompt's job.

## Part D: Change One Prompt and Run Again

**Step 7. Paste a more exact prompt into both widgets.**

You are still in edit mode, with the Conservative widget's panel open. Click the **Prompt** tab. In the box under **What should AI generate?**, select everything (the green chip included) and delete it. Then copy the whole block below and paste it into the box:

```text
You reply for the airline's customer service team. Write a short reply to this passenger message: [Your Prompt]

Apologise, and say that an agent will check the booking. Do not promise any other action, refund or fix.
```

*What you should see:* `[Your Prompt]` turns into the green **Your Prompt** chip by itself. PartyRock reads a name in square brackets as a reference to the widget with that name, so the complaint you typed in Step 4 goes in its place on every run. If you renamed the input widget, you would write its new name in the brackets. The blank line keeps the instructions apart from the passenger's message.

![The Conservative prompt after pasting](resources/14-updated_prompt.png)

Close the panel with the × at the top right. Open the **Creative** widget with its pencil and do the same, so both widgets ask the same thing and only their settings differ. Close that panel too.

**Step 8. Leave edit mode, then press Play.**

Press the exit arrow (**Leave edit**) at the top right, then **Play** at the top.

*What you should see:* two short replies that now speak for the airline: they apologise, mention the two calls and say that a customer service agent will check the booking. Now read each reply against the last sentence of the prompt, which allows one promise only: a customer service agent will check the booking. When we ran it, both replies added a little more:

- Conservative: "I've noted this for our team, and an agent will check your booking **and get back to you**."
- Creative: "An agent will check your booking **and look into what's showing**."

Sort every statement in your two replies into three kinds:

- **Something the passenger reported:** the two calls, the link showing the cancelled flight.
- **Something the airline is allowed to promise:** here, only that a customer service agent will check the booking.
- **Something the reply says has already happened.**

"I've noted this for our team" is the third kind, and the most important to catch: it tells the passenger an action has already been taken, and nobody took it. "Get back to you" and "look into what's showing" are extra promises that the prompt did not allow. A passenger could hold the airline to each of them.

**Step 9. Press Retry on each widget once.**

**Retry** is the circular-arrows icon on a widget's header; it runs that one widget again.

*What you should see:* compare each new reply with the one before it. Did the wording change? It usually does, even on the Conservative widget, but it may not. Did any unsupported promise disappear, remain, or appear for the first time?

*Reflection:* the prompt changed the reply far more than the settings did: with a role and a limit, both widgets wrote as the airline. Lower Temperature and Top P make replies more alike, but they still differ. And a rule such as "Do not promise any other action" reduces promises without removing them: read every reply before it goes to a passenger.

*Note:* these are the PartyRock controls every later lab uses, by these names.

| Control | Where | What it does |
|---|---|---|
| **Play** | Top centre of the canvas | Runs every widget that needs a run. It works in edit mode too |
| **Play** inside a widget | In a new widget ("You're all set to Play") or in a **Content is outdated** banner after you change something it reads | Runs the widgets that need a run, which can be more than that one |
| **Retry** | Circular arrows on a widget's header, after a run | Runs that one widget again |
| **Edit widget** | Pencil on a widget's header | Opens that widget's settings and enters edit mode |
| **Edit** | Pencil with the word Edit, top right | Enters edit mode for the whole canvas |
| **+** (**Add widget or variable**) | Top right, in edit mode | Adds a widget or a Variable |
| **Leave edit** | Exit arrow, top right, in edit mode | Leaves edit mode |
| **@** | Typed inside a prompt | Opens a list of widgets and Variables; pick one to insert it as a green chip. Pasting the name in square brackets does the same |
| **Submit** | Top right | Hands the challenge in and locks it: no more Edit or Whiskers on this canvas |
| **Event** | Left panel | Goes back to the event's list of challenges |

## Compare your answer

| What you looked at | What we saw | What it means |
|---|---|---|
| The sample question, both settings | Both correct in our run; Creative longer, with more technical terms | The settings changed the wording; one comparison cannot say whether Temperature or Top P did it, and the facts still need checking |
| The complaint alone | Both replies took the passenger's side; Creative guessed a cause | With no role in the prompt, the model picks one |
| The widget's prompt | One chip: Your Prompt | The widget's visible prompt contained only the passenger's complaint |
| The exact prompt | Both replies spoke for the airline; Conservative said "I've noted this for our team"; each added a small promise ("get back to you", "look into what's showing") | The prompt sets the role and the limits; check what each reply says happened and what it promises |
| Retry | Wording changed on both widgets | Lower settings made replies more alike; they still changed |

If your replies differ from ours, that is expected: the model picks words with some chance at every step. Compare what kind of reply you got, not the exact words.

## Challenge

1. Keep the Part D prompts. Put a factual question in **Your Prompt**, for example "What should a passenger do if a connecting flight is cancelled?", and press Play. Nothing in this Flow holds the airline's rules, so any rule a reply states is the model's guess. Which reply states a rule as fact? Expect both to sound like policy.
2. Optional, wherever you can see the sliders (the event's copy if they show there, otherwise the library copy from Step 6): give the two widgets the Part D prompt, then move the Creative widget's Temperature to 0.2 and press Retry twice. Do its replies now look like the Conservative ones? Expect them to become closer, not identical.

## What you can apply at work

A checklist to keep, for any AI-drafted reply before you send it:

```text
[ ] What does the reply say happened? Do I have evidence for each statement?
[ ] What does it promise? Am I allowed to promise each thing?
[ ] Does it explain a cause? Where did that explanation come from?
[ ] Does it speak for the right person or team?
```

## Finish the lab

Do not press **Submit**: Lab 4 adds a widget to this canvas, and Submit would lock it. Press the **Event** icon in the left panel to go back to the list of challenges. Your work stays in the canvas.

## Resources

- [PartyRock for Education, how an event works](https://partyrock.aws/education)
- [PartyRock FAQ](https://partyrock.aws/faq)
