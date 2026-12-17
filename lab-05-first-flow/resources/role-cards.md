# Role cards

Pick the card closest to your own job. Each card names the document you will draft, the notes for the record it draws on, its format, and examples of that format. The complete prompt for each card is in the Lab 5 README, ready to paste.

The examples are about other topics on purpose. They show the model the format; the facts must still come from the notes.

## Project manager

**Your document:** A status report for the project's sponsor.

**Draw on:** N1, N2 and N4 in the meeting notes.

**Format:** Three lines, labelled Decision, Open action and Issue, each ending with the note it comes from.

**Three examples of the format**, one for each label:

```text
Example 1: Decision: Keep the paper boarding-pass printers at the gate until the app update is live. (Note 3)
Example 2: Open action: Ground staff offered to update the gate signs. Owner: Unconfirmed. (Note 5)
Example 3: Issue: Two of five kiosks printed the old gate number. No cause was recorded. (Note 2)
```

## Agile project manager or Scrum Master

**Your document:** A backlog item for the team's board.

**Draw on:** N4 in the meeting notes.

**Format:** A user story, then one acceptance test written as Given, When, Then, then a Status line.

**Two examples of the format:**

```text
Example 1: As a passenger, I want my boarding pass in the app, so that I do not print it. Given a checked-in passenger, when they open the app, then the boarding pass is shown. Status: Ready for sprint planning.
Example 2: As a customer service agent, I want a passenger's previous calls on screen, so that I do not ask again. Given a returning caller, when the customer service agent opens the case, then earlier calls are listed. Status: Proposed.
```

## Business analyst

**Your document:** A requirement for the change, with the question it leaves open.

**Draw on:** N4 in the meeting notes.

**Format:** Three lines, labelled Observation, Requirement and Open question.

**Two examples of the format:**

```text
Example 1: Observation: Two of five self-service kiosks printed the old gate number. (Note 2) Requirement: The kiosk prints the gate shown on the departures board. Open question: What should the kiosk print when the gate is not yet assigned?
Example 2: Observation: Agents re-type the passenger's phone number on each call. (Note 4) Requirement: The case screen shows the phone number already on the booking. Open question: Which number wins when the booking has two?
```

## Data analyst

**Your document:** A checked count, with what it does and does not cover.

**Draw on:** N4 in the meeting notes.

**Format:** Four lines, labelled Count, Out of, Share and Does not cover.

**Two examples of the format:**

```text
Example 1: Count: 3 kiosks printed the wrong gate. Out of: 12 kiosks checked. Share: 25% of kiosks checked. Does not cover: how many passengers went to the wrong gate. (Note 6)
Example 2: Count: 9 calls mentioned a missing bag tag. Out of: 60 calls sampled. Share: 15% of sampled calls. Does not cover: calls outside the sample. (Note 1)
```
