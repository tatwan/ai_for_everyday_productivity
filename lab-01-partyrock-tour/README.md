# Lab 1: How to open a PartyRock Flow and read the prompts inside it

## Goal

You join the class event, run a ready-made Flow on one passenger complaint, and open its widgets to read what each one actually sends to the model. Two replies to the same complaint take the passenger's side, and one guesses a cause that nobody recorded, because the prompt behind them holds nothing but the complaint.

## What you will learn

- How to join a PartyRock event with its link and code, and open a challenge
- What a Flow is made of: input widgets, and AI Output widgets that each hold one prompt
- How to read a widget's prompt and its model settings (model, Temperature, Top P)
- Why the same complaint gets a different reply when the prompt names who is replying and what it may promise
- What temperature changes in a reply, and what it does not

## Before you start

You need a browser on your work device and the event's link and code, which your instructor gives you in the chat. There are no files to download for this lab.

Keep the same browser and device for both days. PartyRock ties your work to the browser you joined with; another browser starts a new, empty session.

## Part A: Join the Event and Open a Challenge

**Step 1. Open the event link and type the event code.**

The link opens a page called **Event Access** with one box, **Event Code**. Type the code and press **Submit**.

![The Event Access page with the Event Code box](resources/01-event-access-code.jpg)

*What you should see:* the event page, with the event's name, its start and end dates, a **Warm up time.** section with guided tours, and a list headed **Event Challenges**. You did not give a name or an email: PartyRock made a temporary anonymous account for you.

![The event page with the warm-up tours](resources/03-learner-event-live-warmup.jpg)

*Note:* the challenges are listed in alphabetical order, not in the order we use them. In every lab, find the challenge by its name.

**Step 2. Open Temperature Check.**

Scroll to **Temperature Check** and press **Start challenge**. The challenge opens in a new browser tab. The next time you come back, the button reads **Resume challenge** and your work is still there.

*What you should see:* a canvas with three widgets. **Your Prompt** is a text box that already holds "Explain how photosynthesis works in 3 sentences." Below it sit two AI Output widgets, **Conservative - temp 0.2, top-p 0.5** and **Creative - temp 0.9, top-p 0.95**. On the left is a chat panel for **Whiskers**, PartyRock's assistant; we use it in Lab 2.

![The Temperature Check canvas](resources/10-temperature-check-canvas.jpg)

*Reflection:* a **Flow** is this whole canvas. Each box is a **widget**. Input widgets hold what you type; each AI Output widget holds one **prompt**, the text of a request, and shows the model's reply.

## Part B: Run the Flow on Two Kinds of Text

**Step 3. Press Play with the sample text.**

Press **Play** at the top of the canvas.

*What you should see:* both widgets explain photosynthesis. When we ran it, the Conservative reply kept to three sentences; the Creative reply wrote four, with more terms (light-dependent reactions, ATP).

*Reflection:* on a plain fact both settings give a correct answer. The difference is in how many words and which words, not in the facts.

**Step 4. Replace the text with a passenger's complaint and press Play.**

Delete the sample text in **Your Prompt** and type:

```text
I called twice because the rebooking link still showed my cancelled flight.
```

Both outputs now show **Content is outdated** with a small **Play** button: PartyRock tells you the reply no longer matches the input. Press **Play** at the top.

*What you should see:* each output first shows **Thinking...**, then **Thinking complete**, then a reply. When we ran it, neither reply answered for the airline. Both spoke to the passenger as an adviser: the Conservative reply offered four kinds of help (rebooking, escalating, compensation, a complaint letter); the Creative reply listed five things to try, from checking "Manage trip" to filing a complaint with a regulator. The Creative reply also opened with a cause: the link "usually means the system hasn't updated your booking yet".

*Reflection:* the prompt held only the complaint. Nothing said who is replying, for whom, or what may be promised, so the model chose a role itself. Notice the guessed cause: the complaint says nothing about why the link showed the old flight, yet the reply states a reason. A reply can sound sure about something nobody told it.

## Part C: Read the Prompt and the Model Settings

**Step 5. Open the Conservative widget's settings.**

Press the pencil icon on the **Conservative** widget's header (its tooltip reads **Edit widget**). A panel opens with the widget's name and two tabs, **Prompt** and **AI model**. Opening a widget's settings also puts the canvas in **edit mode**: the header now shows **+** and an exit arrow where **Edit** and **Submit** were.

*What you should see:* on the **Prompt** tab, under **What should AI generate?**, the prompt is a single green chip: **Your Prompt**. That chip is an **@ reference**: on every run PartyRock replaces it with whatever is in the Your Prompt box.

![The Prompt tab of an AI Output widget](resources/12-widget-prompt-tab.jpg)

**Step 6. Open the AI model tab.**

Click the **AI model** tab in the same panel.

*What you should see:* the model (**Claude Haiku 5.5** by default), a switch for searching the internet, and two sliders: **Temperature** at 0.2 and **Top P** at 0.5. The Creative widget has 0.9 and 0.95.

![The AI model tab with Temperature and Top P](resources/13-widget-ai-model-tab.jpg)

*Reflection:* this is the whole recipe of the widget: one prompt, one model, two settings. **Temperature** controls how often the model picks a less likely next word; **Top P** limits the choice to the most likely words. Neither setting adds knowledge or a role. That is the prompt's job.

## Part D: Change One Prompt and Run Again

**Step 7. Give both widgets the same, more exact prompt.**

On the **Prompt** tab of the Conservative widget, click before the **Your Prompt** chip and type the first sentence below; click after the chip and type the second part, so the box reads:

```text
You reply for the airline's customer service team. Write a short reply to this passenger message: [Your Prompt] Apologise, and say that an agent will check the booking. Do not promise any other action, refund or fix.
```

`[Your Prompt]` stands for the green chip, which stays where it is. If you delete the chip by mistake, type `@Your` where it was and pick **Your Prompt** from the list that appears. Close the panel with the × at the top right. Do the same on the Creative widget, so both widgets ask the same thing and only their settings differ.

**Step 8. Leave edit mode, then press Play.**

Press the exit arrow (**Leave edit**) at the top right, then **Play** at the top.

*What you should see:* two short replies that apologise, acknowledge the two calls and say an agent will check the booking. When we ran it, they were almost word for word the same. Both also added a small promise we did not ask for: "and look into what's happening with the link" (Conservative) and "look into what is showing" (Creative).

**Step 9. Press Retry on each widget once.**

**Retry** is the circular-arrows icon on a widget's header; it runs that one widget again.

*What you should see:* a slightly different sentence each time. When we ran it, even the Conservative widget changed: its second reply added "Thank you for your patience."

*Reflection:* the prompt changed the reply far more than temperature did. Low temperature makes replies more alike, but they still differ. And a rule such as "Do not promise any other action" reduces promises without removing them: read every reply before it goes to a passenger.

*Note:* these are the PartyRock controls every later lab uses, by these names.

| Control | Where | What it does |
|---|---|---|
| **Play** | Top centre of the canvas | Runs every widget that needs a run |
| **Play** inside a widget | In a new widget ("You're all set to Play") or in a **Content is outdated** banner after you change something it reads | Runs the widgets that need a run, which can be more than that one |
| **Retry** | Circular arrows on a widget's header, after a run | Runs that one widget again |
| **Edit widget** | Pencil on a widget's header | Opens that widget's settings and enters edit mode |
| **Edit** | Pencil with the word Edit, top right | Enters edit mode for the whole canvas |
| **+** (**Add widget or variable**) | Top right, in edit mode | Adds a widget or a Variable |
| **Leave edit** | Exit arrow, top right, in edit mode | Leaves edit mode |
| **@** | Typed inside a prompt | Opens a list of widgets and Variables; pick one to insert it as a green chip |

## Compare your answer

| What you looked at | What we saw | What it means |
|---|---|---|
| The sample question, both settings | Both correct; Creative longer | Temperature changed the wording; both replies kept the facts |
| The complaint alone | Both replies took the passenger's side; Creative guessed a cause | With no role in the prompt, the model picks one |
| The widget's prompt | One chip: Your Prompt | The Flow sent the complaint and nothing else |
| The exact prompt | Near-identical replies; both added "look into the link" | The prompt sets the role and limits; read for small extra promises |
| Retry | Wording changed on both widgets | Lower temperature made replies more alike; they still changed |

If your replies differ from ours, that is expected: the model picks words with some chance at every step. Compare what kind of reply you got, not the exact words.

## What you can do now

- Join the event and open any challenge by its name
- Open a widget's settings and read its prompt, its model, Temperature and Top P
- Explain why a reply took a side or guessed a fact, by reading what its prompt held
- Change a prompt and compare the outputs before and after

## Challenge

1. Keep the Part D prompts. Put a factual question in **Your Prompt**, for example "What should a passenger do if a connecting flight is cancelled?", and press Play. Nothing in this Flow holds the airline's rules, so any rule a reply states is the model's guess. Which reply states a rule as fact? Expect both to sound like policy.
2. In the Creative widget only, move Temperature to 0.2 and press Retry twice. Do its replies now look like the Conservative ones? Expect them to become closer, not identical.

## Resources

- [PartyRock for Education, how an event works](https://partyrock.aws/education)
- [PartyRock FAQ](https://partyrock.aws/faq)
