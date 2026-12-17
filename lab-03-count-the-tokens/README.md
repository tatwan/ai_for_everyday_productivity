# Lab 3: How to count what a request sends to the model

## Goal

Your team is choosing an AI service and has to estimate what it will cost to send it a thousand shift reports a month. Services charge by the token, not by the word, so a word count will not give you the answer.

You will paste short texts into a public tokenizer and count their tokens: a passenger complaint, three versions of the same question, names, IDs, a table in two formats and the complaint in two other languages. Then you will compare the counts from several models' tokenizers and turn a count into a cost.

## The lesson: what a tokenizer is and why every model needs one

A model computes with numbers, not letters. Before your request reaches it, a **tokenizer** cuts the text into pieces called **tokens** and replaces each piece with its number in a fixed list, the model's **vocabulary**. The numbers are **token IDs**. The model reads the IDs, writes new IDs, and the tokenizer turns them back into text.

Why pieces, and not whole words or single letters? A list of every word would be endless (names, typos, new product codes), and single letters would make every text very long. So the vocabulary is built from text the model's makers collected: pieces that appear often, such as " the" or " flight", get a token of their own; rare words are cut into smaller pieces the vocabulary does have. " rebooking" becomes " re" + "book" + "ing".

1. **A token is not a word.** A piece might be a word, part of a word, punctuation or even a space. Text the vocabulary saw often tends to need fewer pieces; rare names, long codes and some languages tend to need more. How many more depends on the tokenizer.
2. **Different tokenizers can divide the same sentence in different ways.** Some models share a tokenizer, others have their own, so the same text can get a different count in each. That is why a word count alone cannot tell you how much space a document will take up in a model's context window.
3. **Cost and limits are counted in tokens.** Providers charge per token, and a model's limit on how much it can read at once (its **context window**) is counted in tokens. Every token in the request counts, including text you did not type: an AI assistant's own instructions, the earlier messages in a chat, and the text of any file a tool puts in.

You will use an older tokenizer first to see how this works, then compare its results with several newer ones.

## What you will do

- Count the tokens of a sentence and read its token IDs
- Compare three requests that ask the same question, one of which names a file
- Count names, IDs, layout and a table, and find what makes text expensive
- Count the same text in other languages and in other models' tokenizers
- Estimate the tokens of a whole document, and what sending it many times would cost

## Before you start

Open [Tiktokenizer](https://tiktokenizer.vercel.app) in a new tab. Every text to paste is in a grey box in this README; the same texts are in [`resources/tokenizer-texts.md`](resources/tokenizer-texts.md). Copy only the text inside a box, with no blank line before or after it. The whole meeting notes are in [`resources/F2 Disruption review notes.md`](resources/F2%20Disruption%20review%20notes.md).

We start with **gpt2**, an older open tokenizer, because anyone can check its numbers. Part F switches to newer ones.

## Part A: Set the Tokenizer Up

**Step 1. Switch the tokenizer to gpt2.**

Tiktokenizer opens on **gpt-4o** with a chat already filled in: a **system** row reading "You are a helpful assistant".

![Tiktokenizer with gpt-4o and its system row](resources/50-tiktokenizer.jpg)

*What you should see:* a token count above the coloured text even though you typed nothing. That count is the chat format's own tokens plus the system row's sentence. Now open the model list at the top right and pick **gpt2** (under **OpenAI Encodings**). The chat rows disappear and you get one plain text box.

*Reflection:* an AI assistant may include additional instructions and formatting around your message: here, a system row and the markers around each message. Those tokens count too, on every request they are sent with.

## Part B: Count One Sentence

**Step 2. Paste the passenger's complaint.**

```text
I called twice because the rebooking link still showed my cancelled flight.
```

*What you should see:* **15** tokens. Each coloured chip is a token, and the numbers under the text are the token IDs, starting `40, 1444, 5403, 780, 262, 302, 2070, 278`. "rebooking" is three chips: ` re`, `book`, `ing` (IDs 302, 2070, 278).

*Reflection:* the model never sees letters. It receives these numbers. Most common words are one token; a less common word is cut into pieces the tokenizer has seen before. The space belongs to the token after it.

**Step 3. Change one letter, then one space.**

Paste each line on its own. The first two start with a space: keep it.

```text
 rebooking
```

```text
 Rebooking
```

```text
rebooking
```

| Text | Tokens | IDs |
|---|---|---|
| ` rebooking` (space in front) | 3 | 302, 2070, 278 |
| ` Rebooking` (capital R) | 3 | 797, 2070, 278 |
| `rebooking` (no space) | 3 | 260, 2070, 278 |

*Reflection:* the count did not change, but the first ID did each time. To the model, "re", " re" and " Re" are three different tokens. Text that looks the same to you can arrive differently.

## Part C: Compare Three Requests That Ask the Same Question

A shift lead wants to know what the airline offers when a passenger's connecting flight is cancelled. The answer is in the airline's rebooking policy, a Word file called `rebooking-policy.docx`. Its first rule reads: "For a cancelled connection on the same booking, offer rebooking on the next available flight."

**Step 4. Paste the three requests below, one at a time, and write down each count.**

**Request A**, the question alone:

```text
What does this airline offer after a cancelled connection?
```

**Request B**, the same question, plus a sentence that names the policy file:

```text
What does this airline offer after a cancelled connection? Follow rebooking-policy.docx.
```

**Request C**, the same question, plus the text of the policy's first rule:

```text
What does this airline offer after a cancelled connection? For a cancelled connection on the same booking, offer rebooking on the next available flight.
```

*What you should see:*

| Request | Tokens |
|---|---|
| A, the question | 10 |
| B, the question and the file's name | 20 |
| C, the question and the rule's text | 29 |

*Reflection:* B costs 10 more tokens than A: 8 for the characters `rebooking-policy.docx` and 2 for "Follow" and the full stop. Those 8 tokens are the file's **name**, nothing else: the model cannot open a file from its name, so B gives it no rule at all. Only C puts the rule in front of the model. An AI assistant that reads a file for you does it with a tool that puts the file's text into the request, and then every token of that text counts.

## Part D: Find What Makes Text Expensive

**Step 5. Why can a short customer export contain so many tokens? Count names and identifiers.**

Paste each text on its own.

```text
John Smith, Sarah Wilson, and James Brown enrolled in the university.
```

```text
Abdurrahman Al-Khatib, Aleksandr Shcherbakov, and Nguyễn Thị Phương enrolled in the university.
```

```text
Student Nguyễn Thị Phương (ID: STU-2026-VN-00847) submitted assignment A7F92B3C-4D81-4E23-9F62-8B71C0D5E493.
```

*What you should see:* **14**, **41** and **64** tokens. In the first sentence almost every word is one token, names included. In the second, the three names alone take 33 tokens: "Abdurrahman" is five pieces (`Ab`, `d`, `ur`, `rah`, `man`), and a letter with marks, such as the ễ in Nguyễn, takes three tokens on its own. In the third, the two IDs are cut into short runs of letters and digits.

*Reflection:* the tokenizer's vocabulary was built mostly from English text, so names it saw often are whole tokens, and names it rarely saw are cut into pieces. Identifiers such as a booking reference or an assignment ID often break into several smaller tokens, because their combinations of letters and digits are less common. A file full of IDs and names from many countries costs far more than its word count suggests.

**Step 6 (optional). Do spaces and line breaks affect request size? Count code laid out two ways.**

This step uses code because code shows layout most clearly. Skip it if you never paste code or formatted text into an AI assistant; the reflection at the end applies to any text with lots of indenting or line breaks.

```text
qualified = []

for student in students:
    if student["gpa"] >= 3.5:
        qualified.append(student)

qualified.sort(key=lambda s: s["gpa"], reverse=True)
```

*What you should see:* **59** tokens. Turn on **Show whitespace** under the text: the spaces at the start of each indented line are chips too.

Now paste the same rule twice, first laid out over several lines, then squeezed onto one:

```text
if (score >= 90) {
    grade = "A";
} else if (score >= 80) {
    grade = "B";
} else {
    grade = "C";
}
```

```text
if(score>=90){grade="A";}else if(score>=80){grade="B";}else{grade="C";}
```

*What you should see:* **50** tokens for the first and **32** for the second. Same rule, same result when it runs.

*Reflection:* line breaks and indenting spaces are tokens. The layout that makes code easy for a person to read costs more tokens. Most of the time readability wins. Knowing where the tokens go matters when a long file, or a document with lots of indenting and blank lines, is pasted into a request.

**Step 7. Which format should I use when sharing a table with an AI assistant? Count the same table as JSON and as CSV.**

The same five rows, first in **JSON**, a format many tools export, then in **CSV**, the format of a spreadsheet saved as text:

```text
[
  {"id": 101, "name": "Adam Smith", "age": 21, "major": "Data Science", "gpa": 3.85},
  {"id": 102, "name": "Sarah Wilson", "age": 22, "major": "Computer Science", "gpa": 3.72},
  {"id": 103, "name": "Daniel Brown", "age": 20, "major": "Engineering", "gpa": 3.45},
  {"id": 104, "name": "Emma Davis", "age": 23, "major": "Mathematics", "gpa": 3.91},
  {"id": 105, "name": "James Miller", "age": 21, "major": "Statistics", "gpa": 3.67}
]
```

```text
id,name,age,major,gpa
101,Adam Smith,21,Data Science,3.85
102,Sarah Wilson,22,Computer Science,3.72
103,Daniel Brown,20,Engineering,3.45
104,Emma Davis,23,Mathematics,3.91
105,James Miller,21,Statistics,3.67
```

*What you should see:* **174** tokens for the JSON and **81** for the CSV.

*Reflection:* the facts are identical. JSON repeats every column name on every row, with quotes, colons and braces around each value; CSV names the columns once. For a table with hundreds of rows, the format alone can double the size of a request. When you give a model a table, a plain CSV is usually the cheaper choice.

## Part E: Count Another Language

**Step 8. Does translating a document change how much the model receives? Paste the complaint in French, then in Arabic.**

```text
J'ai appelé deux fois parce que le lien de modification de réservation affichait encore mon vol annulé.
```

```text
اتصلت مرتين لأن رابط إعادة الحجز كان لا يزال يعرض رحلتي الملغاة.
```

| Language | Tokens (gpt2) |
|---|---|
| English | 15 |
| French | 33 |
| Arabic | 68 |

*Reflection:* the same meaning costs more than twice as much in French and more than four times as much in Arabic with this tokenizer, which was built from mostly English text. Part F shows how much newer tokenizers close that gap.

## Part F: Compare the Tokenizers of Different Models

**Step 9. Can I use one model's token count to estimate another model's request? Switch models and count the same texts again.**

Open the model list and pick, in turn, **Qwen/Qwen2.5-72B** (Alibaba's Qwen), **google/gemma-7b** (Google's Gemma) and **microsoft/phi-2** (Microsoft's Phi), all under **Open-Source Models**, and **o200k_base** (the tokenizer of OpenAI's GPT-4o) under **Popular**. Paste the complaint into each and look at the count and the first IDs. Then paste a few of the other texts.

*What you should see:* when we ran it:

| Text | gpt2 | GPT-4o (o200k_base) | Qwen2.5 | Gemma | Phi-2 |
|---|---|---|---|---|---|
| The complaint | 15 | 14 | 14 | 15 | 15 |
| The varied names | 41 | 27 | 25 | 25 | 41 |
| The student ID line | 64 | 52 | 62 | 63 | 64 |
| The Python code (optional step) | 59 | 40 | 40 | 51 | 51 |
| The table as JSON | 174 | 181 | 200 | 201 | 174 |
| The table as CSV | 81 | 77 | 96 | 97 | 81 |
| The complaint in French | 33 | 21 | 25 | 24 | 33 |
| The complaint in Arabic | 68 | 22 | 26 | 24 | — |

The complaint's IDs differ too: gpt2 starts `40, 1444, 5403`; Qwen2.5 starts `40, 2598, 10917`; Gemma starts `2, 235285, 3151`.

Read the table row by row:

- **Each tokenizer numbers its own vocabulary.** "I" is 40 in both gpt2 and Qwen2.5 by coincidence, and every ID after it differs. Interpret a token ID using the vocabulary of the tokenizer that produced it.
- **Newer vocabularies are larger and cover more languages and names.** The Arabic complaint drops from 68 tokens to about 25, and the varied names from 41 to about 26. That gap is why a tokenizer built mostly from English text costs more in other languages.
- **Phi-2 reuses gpt2's vocabulary.** On ordinary text its counts and IDs are the same as gpt2's. It adds tokens for runs of spaces, so the indented Python costs 51, not 59. For the Arabic line Tiktokenizer showed a count of 2 when we tried Phi-2, which cannot be right for a whole sentence, so the table leaves it out.
- **Gemma adds a token you did not type.** Its first ID, 2, is a start marker that Gemma puts before every text. Its counts in the table include it.
- **Digits are cut differently.** Qwen2.5 and Gemma give each digit its own token, so the JSON and CSV tables, full of IDs, ages and grades, cost more in those two than in gpt2.

*Reflection:* a token count holds only for the tokenizer that produced it. Before you plan a budget or check a limit, count in the tokenizer of the model you will use, or use its provider's own counter.

## Part G: Estimate a Whole Document and What It Costs

**Step 10. Paste the whole meeting notes file.**

Switch back to **gpt2**. Open `F2 Disruption review notes.md`, select all its text and paste it.

*What you should see:* about **780** tokens for about 650 words. A common rule of thumb, 100 tokens for about 75 English words, gives about 870.

*Reflection:* use the rule of thumb to plan. Bills and limits count real tokens, from the provider's own tokenizer. And a chat application may include earlier messages, or a summary of them, in the next request, so a follow-up can be much larger than the line you typed.

**Step 11. Turn the count into a cost.**

Suppose an AI service charges $2 per million input tokens. This price is made up for the exercise; real prices differ by provider and model, and change.

You have 1,000 reports, each about the size of the meeting notes: about 780 tokens. In your notes, work out how many input tokens you would send in total, and what those input tokens would cost.

*What you should see:*

- 1,000 × 780 = **780,000** input tokens
- 780,000 ÷ 1,000,000 × $2 = **$1.56**

*Reflection:* the estimate covers only the reports. It leaves out the replies the model writes (usually priced higher per token), the AI assistant's own instructions sent with every request, and any earlier messages in a chat. Count those too before you compare services.

## Compare your answer

| Text | Your count | Ours (gpt2) |
|---|---|---|
| The complaint | | 15 |
| Request A / B / C | | 10 / 20 / 29 |
| Common names / varied names / ID line | | 14 / 41 / 64 |
| Python code | | 59 |
| The rule laid out / squeezed | | 50 / 32 |
| Table as JSON / CSV | | 174 / 81 |
| French / Arabic | | 33 / 68 |
| Meeting notes | | about 780 |
| 1,000 reports at $2 per million input tokens (made-up price) | | 780,000 tokens, $1.56 |

If your counts differ by one or two, check for a blank line or a space you copied with the text. If they differ by a lot, check which model is selected at the top right.

## Challenge

1. Write the shortest request you can that still gives the model both the policy rule and the question. Count it in gpt2. Expect about 29 tokens: most of them are the rule's own words, and you cannot leave those out.
2. Take the JSON table and delete the space after every colon and comma. Count it again in gpt2. When we tried it, the count fell from 174 to 144, still well above the CSV's 81, because JSON still repeats every column name.
3. Write a made-up sentence about a delayed flight in another language you speak. Use no passenger details and no information from your employer. Count it in gpt2 and in Qwen2.5. Compare the two counts: did you see a similar difference for your sentence?

## What you can apply at work

A short guide to keep, for estimating the size or cost of an AI request:

```text
1. Count the actual text the application sends: your text, plus its instructions,
   earlier messages and any file text a tool adds.
2. Count it with the tokenizer of the model you will use (or the provider's counter).
3. Multiply by how many times you will send it.
4. Apply the provider's current price, for input and for output separately.
```

## Finish the lab

There is nothing to save. Close the Tiktokenizer tab when you are done.

## Resources

- [Tiktokenizer](https://tiktokenizer.vercel.app)
- [OpenAI Tokenizer](https://platform.openai.com/tokenizer)
- [OpenAI help: What are tokens and how to count them](https://help.openai.com/en/articles/4936856-what-are-tokens-and-how-to-count-them)
