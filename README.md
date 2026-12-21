# MuchDutch A2

Personal Dutch learning repo for turning lesson screenshots into structured notes, vocabulary, and homework.

## Structure

```text
.
├── README.md
├── WORDS.md
├── CODEX.md
├── les-01
│   └── README.md
├── les-02
│   └── README.md
├── les-03
│   └── README.md
├── les-04
│   └── README.md
├── les-05
│   └── README.md
├── les-06
│   ├── README.md
│   └── homework.md
└── les-07
    ├── README.md
    └── homework.md
```

Each lesson folder should be named `les-XX`, for example `les-01`, `les-02`, `les-06`.

## Lesson Files

Each `les-XX` folder can contain:

- `README.md`: lesson summary generated from screenshots or notes.
- `homework.md` and `homework_answers.md`: generated homework and its key. Further sets use `homework_2.md`, `homework_2_answers.md`, and so on. Some historical sets contain their key in the same file.
- `source_exercises.md`: archived exercises from the board in older lessons.
- `materials.md`: optional manual notes, links, or transcript fragments.
- `screenshots/`: optional source images if they are added to the repo later.

The most important file is `README.md`. It should capture what was learned in the lesson, especially grammar, vocabulary themes, written practice, and useful example sentences.

## Vocabulary

`WORDS.md` is the cumulative word bank for the whole course. New words from every lesson should be added there instead of keeping separate vocabulary lists per lesson.

This makes later exercises richer: homework for `les-06` can use words from earlier lessons, while still prioritizing the new material from the current lesson.

## Workflow

1. Post a screenshot of a Miro board or lesson material to Codex.
2. Codex analyzes the screenshot and creates or updates `les-XX/README.md`.
3. Codex adds new vocabulary to `WORDS.md`.
4. Codex generates `les-XX/homework.md` and `les-XX/homework_answers.md` together using:
   - the current lesson summary,
   - grammar learned so far,
   - the cumulative vocabulary in `WORDS.md`.

A screenshot section headed `huiswerk` or «домашняя работа» supplies only new words and expressions.

The standard homework set has 12 written sections. Exercise 4 covers `om … te`, optional `om`, `te` and bare infinitives. Exercise 7 practises reflexive verbs and pronouns from `WORDS.md`. See [CODEX.md](CODEX.md#homework-format) for the full homework format.
