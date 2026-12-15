# Lab 3: How to count what a request sends to the model

## Goal

You paste the course's texts into a public tokenizer and count their tokens. A request that names a policy file costs 10 more tokens than the question alone: 8 for the file's name, 2 for "Follow" and the full stop. The request that carries the rule's text costs 19 more, and only that one gives the model the rule.

## What you will learn

- What a **token** and a **token ID** are, on a sentence you know
- Why a file name in a request is not the file's content
- How capitals, spaces and other languages change what is counted
- How the length of a whole document compares with the usual rule of thumb (100 tokens is about 75 English words)
- Why a tool can add tokens you never typed

## Before you start

Open [Tiktokenizer](https://tiktokenizer.vercel.app) in a new tab. All the texts to paste are in [`resources/tokenizer-texts.md`](resources/tokenizer-texts.md); the whole meeting notes are in [`resources/F2 Disruption review notes.md`](resources/F2%20Disruption%20review%20notes.md).

A tokenizer is the part of a model's software that cuts text into tokens and numbers them. Each model family has its own. We use **gpt2**, an older open tokenizer, because anyone can check its numbers; the counts from today's models differ a little, not in kind.

## Part A: Set the Tokenizer Up

**Step 1. Switch the tokenizer to gpt2.**

Tiktokenizer opens on **gpt-4o** with a chat already filled in: a **system** row reading "You are a helpful assistant".

![Tiktokenizer with gpt-4o and its system row](resources/50-tiktokenizer.jpg)

*What you should see:* a token count above the coloured text even though you typed nothing. That count is the chat format's own tokens plus the system sentence. Now pick **gpt2** in the model list at the top right. The chat rows disappear and you get one plain text box.

*Reflection:* an assistant always sends text you did not type: its maker's instructions and the markers around each message. You pay for those tokens too, on every request.

## Part B: Count One Sentence

**Step 2. Paste the passenger's complaint.**

```text
I called twice because the rebooking link still showed my cancelled flight.
```

*What you should see:* **15** tokens. Each coloured chip is a token, and the numbers under the text are the token IDs, starting `40, 1444, 5403, 780, 262, 302, 2070, 278`. "rebooking" is three chips: ` re`, `book`, `ing` (IDs 302, 2070, 278).

*Reflection:* the model never sees letters. It receives these numbers. Most common words are one token; a less common word is cut into pieces the tokenizer has seen before. The space belongs to the token after it.

**Step 3. Change one letter, then one space.**

Paste the three lines under "5. One word, three ways" in the texts file, one at a time:

| Text | Tokens | IDs |
|---|---|---|
| ` rebooking` (space in front) | 3 | 302, 2070, 278 |
| ` Rebooking` (capital R) | 3 | 797, 2070, 278 |
| `rebooking` (no space) | 3 | 260, 2070, 278 |

*Reflection:* the count did not change, but the first ID did each time. To the model, "re", " re" and " Re" are three different tokens. Text that looks the same to you can arrive differently.

## Part C: Compare Three Requests That Ask the Same Question

**Step 4. Paste Requests A, B and C from "3. Three requests that ask the same question", one at a time.**

| Request | What it holds | Tokens |
|---|---|---|
| A | "What does this airline offer after a cancelled connection?" | 10 |
| B | A, plus "Follow rebooking-policy.docx." | 20 |
| C | A, plus the text of rule R1 | 29 |

*Reflection:* B costs 10 more tokens than A: 8 for the file name and 2 for "Follow" and the full stop. The 8 are the characters `rebooking-policy.docx`, nothing else: the model does not open the file. Only C puts the rule in the request. An assistant that reads a file for you does it with a tool that puts the file's text into the request, and then you pay for every token of that text.

## Part D: Count a Follow-up, Another Language and a Whole Document

**Step 5. Paste the follow-up request ("4. A follow-up request").** *What you should see:* **50** tokens. A follow-up in a chat also resends everything before it, so its real cost is these 50 plus the whole earlier conversation.

**Step 6. Paste the complaint in French and in Arabic ("6. The complaint in two other languages").**

| Language | Tokens |
|---|---|
| English | 15 |
| French | 33 |
| Arabic | 68 |

*Reflection:* the same meaning costs more than twice as much in French and more than four times in Arabic with this tokenizer, which was built from mostly English text. Newer tokenizers close part of this gap; check yours before you plan a budget for another language.

**Step 7. Paste the whole meeting notes file.** Open `F2 Disruption review notes.md`, select all its text and paste it.

*What you should see:* about **780** tokens for about 650 words. The rule of thumb, 100 tokens for about 75 words, gives about 870.

*Reflection:* use the rule of thumb to plan. Bills count real tokens, from the provider's own tokenizer.

## Compare your answer

| Text | Your count | Ours (gpt2) |
|---|---|---|
| The complaint | | 15 |
| Request A / B / C | | 10 / 20 / 29 |
| Follow-up | | 50 |
| French / Arabic | | 33 / 68 |
| Meeting notes | | about 780 |

If your counts differ by one or two, check for a blank line or a space you copied with the text. If they differ by a lot, check that **gpt2** is selected.

## What you can do now

- Count the tokens of any text and read its token IDs
- Explain why naming a file sends only its name
- Estimate a document's tokens and say why the estimate is not the bill

## Challenge

1. Write the shortest request you can that still gives the model both R1 and the question. Count it. Expect about 29 tokens: most of them are the rule's own words, and you cannot leave those out.
2. Optional: paste the complaint into [OpenAI's Tokenizer](https://platform.openai.com/tokenizer). When we checked, it counted 14, one fewer than gpt2. Newer tokenizers have larger vocabularies, so common words split less.

## Resources

- [Tiktokenizer](https://tiktokenizer.vercel.app)
- [OpenAI Tokenizer](https://platform.openai.com/tokenizer)
- [OpenAI help: What are tokens and how to count them](https://help.openai.com/en/articles/4936856-what-are-tokens-and-how-to-count-them)
