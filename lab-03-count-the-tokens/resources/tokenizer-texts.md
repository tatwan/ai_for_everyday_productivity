# Texts to paste into the tokenizer

The same texts are in the lab's README. Copy one grey box at a time, and only the text inside it, with no blank line before or after it.

## 1. The passenger's complaint

```text
I called twice because the rebooking link still showed my cancelled flight.
```

## 2. One word, three ways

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

## 3. Three requests that ask the same question

**Request A**, the question alone:

```text
What does this airline offer after a cancelled connection?
```

**Request B**, the question and a sentence that names the policy file:

```text
What does this airline offer after a cancelled connection? Follow rebooking-policy.docx.
```

**Request C**, the question and the text of the policy rule:

```text
What does this airline offer after a cancelled connection? For a cancelled connection on the same booking, offer rebooking on the next available flight.
```

## 4. Names and identifiers

```text
John Smith, Sarah Wilson, and James Brown enrolled in the university.
```

```text
Abdurrahman Al-Khatib, Aleksandr Shcherbakov, and Nguyễn Thị Phương enrolled in the university.
```

```text
Student Nguyễn Thị Phương (ID: STU-2026-VN-00847) submitted assignment A7F92B3C-4D81-4E23-9F62-8B71C0D5E493.
```

## 5. Code

Python:

```text
qualified = []

for student in students:
    if student["gpa"] >= 3.5:
        qualified.append(student)

qualified.sort(key=lambda s: s["gpa"], reverse=True)
```

The same rule laid out two ways:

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

## 6. One table as JSON and as CSV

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

## 7. The complaint in two other languages

**French**

```text
J'ai appelé deux fois parce que le lien de modification de réservation affichait encore mon vol annulé.
```

**Arabic**

```text
اتصلت مرتين لأن رابط إعادة الحجز كان لا يزال يعرض رحلتي الملغاة.
```

## 8. The whole meeting notes file

Open `F2 Disruption review notes.md` in this folder, select all of its text and paste it.
