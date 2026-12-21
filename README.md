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
- Older lessons may include a `dictation.txt` transcript and a `dictation/` folder with recordings and a manifest.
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
5. Starting with the lesson of 2 December 2026, exercise 7 practises reflexive verbs and pronouns. That lesson uses its own source verbs; subsequent lessons draw on the verbs already learned in `WORDS.md`. A screenshot heading such as `huiswerk` or «домашняя работа» supplies only new words and expressions. The homework format is defined in `CODEX.md`.
6. From lesson 43 onward, exercise 4 covers `om … te`, optional `om`, `te` and bare infinitives. New homework sets contain 12 written sections and omit audio dictation.

## Working with archived dictations

With `mise` in `PATH`, run from the repository root:

```bash
mise exec uv@0.13.5 -- uv run --script scripts/generate_dictation.py les-30/dictation.txt
```

Use the path to the archived transcript. Each nonempty line supplies one Dutch sentence.

The command installs the declared edge-tts dependency through uv automatically. An internet connection is required: text is sent to Microsoft Edge's online speech service. No API key is needed. Each new sentence gets one of `nl-NL-ColetteNeural`, `nl-NL-FennaNeural`, and `nl-NL-MaartenNeural` at `-10%` speech rate. The distribution is randomized and balanced, with counts differing by at most one. Existing sets resume with their saved voices and rate.

The output folder defaults to the source filename without `.txt`, for example `les-30/dictation/`, containing `01.mp3` through `15.mp3`–`20.mp3` and `manifest.json`. There is one recording per sentence; no combined track is generated.

To inspect the plan without generating audio or writing output files:

```bash
mise exec uv@0.13.5 -- uv run --script scripts/generate_dictation.py les-30/dictation.txt --seed 42 --dry-run
```

Use the same `--seed 42` when generating to keep that preview's voice assignments. Without a seed, a fresh set uses a new random assignment. Repeating a command resumes missing or empty recordings and keeps existing nonempty MP3 files and saved voice assignments. Failed requests are retried up to three times; incomplete temporary audio is not saved as a finished MP3.

For a changed transcript, use a new source name (for example `dictation_2.txt`) or a new `--output` folder. The script refuses to mix changed text or settings with an existing set.

See `CODEX.md` for the detailed instructions Codex should follow.
