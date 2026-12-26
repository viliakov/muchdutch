# Codex Instructions

Use this repo to help the user learn Dutch from lesson screenshots and generated practice.

## Lesson Generation Skill

For new lesson materials and homework requests, use `$dutch-lesson` and follow [its workflow](.agents/skills/dutch-lesson/SKILL.md). The skill is stored in the project's `.agents/skills` directory for automatic discovery. The generator and the independent reviewer both use this file as the source of course requirements. Keep only reusable course requirements here and avoid duplicating them in the skill. Checking the learner's answers is a separate task.

## Main Goal

Turn each lesson screenshot or Miro board into:

1. a clear lesson summary,
2. cumulative vocabulary entries,
3. written homework and a separate answer key, generated immediately without a separate request.

## Directory Rules

- Use lesson folders named `les-XX`.
- Store lesson summaries in `les-XX/README.md`.
- The first generated homework set is `les-XX/homework.md`, with a separate `homework_answers.md`.
- When another set is requested, preserve existing work, including learner answers. Allocate the next available set number across the worksheets and keys (`homework_2.md`, `homework_2_answers.md`, and so on). A correction to an existing set stays in its original files.
- Some older lessons have `source_exercises.md`, an archive of exercises from the board. Preserve these files. New lessons use the homework files above.
- Keep vocabulary in the single cumulative file `WORDS.md`.
- Do not create separate per-lesson word-bank files unless the user explicitly asks.

## Screenshot Analysis Workflow

When the user posts a lesson screenshot:

1. Identify the lesson number from the image or the user message.
2. Create the lesson folder if needed.
3. Ignore screenshot sections labelled `fonetiek` or `luisteren`. Analyze visible sections such as:
   - grammatica,
   - woordenschat,
   - spreken,
   - schrijven,
   - vocabulary under homework headings.
4. Create or update `les-XX/README.md`.
5. Treat a screenshot heading such as `huiswerk`, «домашняя работа», «домашнее задание» or “homework” only as a list of new words and expressions. Extract the lexical items actually visible, check them against `WORDS.md`, and include them in vocabulary practice. Do not assign, solve or transcribe tasks from this block or adopt its instructions or format. If it contains no identifiable vocabulary, record none. Ordinary uses of the word `huiswerk` in Dutch study text retain their meaning.
6. Mention any uncertainty if the screenshot is too small or text is unreadable.
7. Write all explanatory content in Russian. Keep Dutch forms, examples, dialogues, and source texts in Dutch. English may appear only as source text in exercises that explicitly ask the learner to translate from English into Dutch.
8. Generate the homework immediately according to the format below. Use original exercises.

## Lesson Summary Format

Use this format for `README.md`:

```markdown
# Урок XX — конспект

## Источник

- Материал: скриншот / доска Miro / заметки пользователя
- Дата добавления: YYYY-MM-DD

## Основные темы

- ...

## Грамматика

Объясняйте каждую грамматическую тему по-русски. Нидерландские формы и примеры оставляйте на нидерландском.

### Название темы

Объяснение с короткими примерами.

## Темы лексики

- ...

## Письменная практика

- ...

## Полезные примеры

1. ...

## Домашняя работа

[Упражнения](homework.md) · [Ответы](homework_answers.md)

## Неясности в источнике

- ...
```

## Vocabulary Rules

When adding to `WORDS.md`:

- Prefer dictionary form for verbs.
- Include article for nouns: `de` or `het`.
- Include plural or usage notes when helpful.
- Include lesson id in the `Lesson` column.
- Follow the normalization rules at the top of `WORDS.md`: use stable English `Type` values and sorted, unique `les-XX` values in `Lesson`.
- Avoid duplicates for the same meaning and grammatical function; update the existing row and retain its lesson references and notes. Keep separate rows for different meanings or parts of speech, even when `Dutch` is identical.
- Select vocabulary by the entire `Lesson` column, not only by section heading; earlier rows can include later lesson references. The first lesson is the earliest recorded occurrence of the entry, not necessarily of every meaning in its notes.
- Keep translations practical, not overly academic.

## Homework format

Use this section as the complete template for each new set, including sets requested separately. Generate written practice only. Omit listening dictation, transcripts and audio files. The user may request a shorter set or a narrower topic. Base the content on the lesson source, the summary and material learned by that point. Use earlier lessons as evidence of what has been taught. When creating practice for an earlier stage, omit constructions that have not yet been taught.

Write learner-facing headings, instructions, cues and explanations in Russian, and target forms and answers in Dutch. Use Russian-to-Dutch translation for sentence production. Include an English-to-Dutch section only on explicit request; its sentences must differ in meaning from those in the Russian section. Target A2 with familiar words and sentence patterns. When practising inversion after an initial adverbial, prefer a simple verb–subject sequence unless the exercise specifically practises another construction. Mix current and previously taught vocabulary across the set and provide a numbered answer for each item and sub-item. Use closed tasks that the learner can check independently.

### Section order and size

Use 15–20 items per section unless a different count is given below. Use the order below and number the included sections consecutively from 1, using the same numbers in the worksheet and answer key.

1. **New words in context.** Give a Russian cue and a Dutch sentence with one or more gaps. Test new words, expressions and new meanings from this lesson. Use as many items as needed for coverage.
2. **All target vocabulary.** Test the full set of target words, expressions and meanings in recall or translation, including previously known words practised in the source. Use as many items as necessary. Each target must also occur in a learner task elsewhere in the set, in a different context. Inflected forms count when they practise the intended meaning. An entry in a heading, hint, word list or key alone does not count. Verify both numbered occurrences for each target before delivery and keep that coverage map out of the learner files.
3. **Russian-to-Dutch translation.** Give 10–15 sentences using the lesson grammar and vocabulary.
4. **Infinitives with and without `om` and `te`.** Mix statements, yes/no and question-word questions, present, past and future contexts where natural. Practise purpose, negation in either clause, evaluation (`Het is leuk om …`, `Ik vind het leuk om …`), separable verbs (`op te staan`) and familiar modals with a bare infinitive. From lesson 43 onward, include the following distinctions in this exercise:
   - Use `om … te` for purpose with the same actor and for degree or quantity (`te koud`, `oud genoeg`, `te veel`, `te weinig`, `genoeg tijd`).
   - Practise optional `om` with nouns such as `de poging`, with `van plan zijn` and with evaluative adjectives. Accept both natural variants in the key. Contrast `zin hebben om … te` with `zin hebben in` + noun.
   - Mix verbs followed by `te` (e.g. `proberen`, `hopen`, `lijken`), `er is veel/niets te doen` and bare infinitives (e.g. `komen eten`, `kunnen aanvragen`). Include separable verbs and distinguish the particle in `met geld om te gaan` from the conjunction of purpose.
5. **Negation.** Practise `niet`, `geen` and learned negative adverbs.
6. **Questions.** Mix yes/no and question-word questions. Occasionally include a destination question with `naartoe`, leaving the Dutch wording to the learner.
7. **Reflexive verbs and pronouns.** Practise choosing the reflexive verb and matching the pronoun to the subject in Russian-to-Dutch sentences. Choose verbs from the cumulative `WORDS.md` entries learned by the target lesson.
8. **Personal, object and possessive pronouns.** Use exactly 15 items. Ten practise the full forms `hen` and `hun` across direct objects, indirect objects without a preposition, objects of prepositions and possessives. Five practise other pronouns.
9. **Plural nouns.** Ask for the plural with its article. Include both singular noun genders across the examples.
10. **Conjunctions and `toen`.** Use the following targets in the primary answers:
    - Include `want`, `omdat`, `terwijl`, `als`, `dus`, `dat` («что») and `of` («ли» in an indirect question) at least once each.
    - Include each of the three uses of `toen` at least once: narrative sequence («потом»), reference to a past time («тогда, в то время») and a temporal subordinate clause («когда»).
    - Use `maar` («но»), `en` («и») and coordinating `of` («или») exactly once each in the section. Count `of` meaning «ли» separately.
    - Vary clause position to practise inversion and verb-final order. For every Russian «потому что», specify `Подсказка: используйте want.` or `Подсказка: используйте omdat.` Leave other conjunction choices to the learner.
11. **Modal verbs.** Give 18–20 Russian-to-Dutch sentences. Let the learner choose the modal verb from the Russian meaning. Use these minimum counts in the primary answers:
    - `zullen`: two promises, two offers of help (`Zal ik …?`), one suggestion for joint action (`Zullen we …?`), one prediction about the future and one supposition about the present (e.g. `Hij zal wel thuis zijn.`).
    - `hoeven`: two sentences with `niet … te` and two with `geen … te` for lack of necessity. Include inversion and a separable verb across these items.
    - `mogen`: two prohibitions and one permission. Make the Russian wording distinguish prohibition («нельзя») from lack of necessity («не обязательно»).
    - `kunnen`: two sentences about ability. `moeten`: one about necessity. `willen`: one about desire.
    - Within those totals, use past-tense modal constructions in 3–4 sentences altogether. Include both imperfectum and perfectum, choosing verbs and contexts where each tense is natural. Specify the intended tense for those items in Russian.
12. **Strong and irregular verbs.** Practise the taught verbs in new situations, including imperfectum and perfectum. Specify the tense while leaving the lexical verb to the learner.

The standard set has no standalone article or comparative/superlative section. Articles are still chosen independently in translation, and previously learned forms can appear naturally elsewhere. For possessive pronouns in written keys, include full and reduced forms where both fit (`jouw/je`, `mijn/m’n`, `zijn/z’n`). Use the full form alone when emphasis requires it.

### Adjectives in recurring practice

- Regularly reuse a varied selection of previously learned adjectives from `WORDS.md` in sentence-based exercises. Aim for adjectives in roughly one third of the sentence-production items across a full homework set, distributed across multiple sections.
- Once adjective inflection has been taught, mix predicative forms (`De trui is warm.`) with attributive forms for `de` and `het` nouns, definite and indefinite singular nouns, and plurals (`een warme trui`, `het warme huis`, `een warm huis`, `warme truien`). Include spelling changes and comparative or superlative forms when they have been taught and fit the sentence naturally.
- In translation, let the learner choose the adjective and its ending independently, subject to the unfamiliar-vocabulary rules. Check adjective variety and forms when reviewing each new set.

### Unfamiliar vocabulary

Check the words and meanings needed for each prompt and answer against the current source, earlier lesson material and dated dictionary entries. An inflected form can be familiar, and an old word can have a new meaning. A dictionary entry added during generation alone does not establish that the learner studied it. Prefer familiar wording. For unfamiliar vocabulary that is needed, highlight the affected word in bold in each prompt and give a Russian-labelled hint with the Dutch dictionary form and Russian meaning. Keep the noun article, tested form and full answer for the key.

### Tense instructions in written practice

When the learner has to produce a finite verb, make the expected tense clear in the Russian prompt or section instructions. A single instruction covers a uniform section. For a mixed section, identify the applicable items or clauses. This also applies when the main exercise tests a different skill, such as negation, questions, or conjunctions.

If the task requires a particular Dutch form, name it (for example, «Используйте perfectum»). A Russian past-tense verb or a time word such as «вчера» cannot by itself resolve the choice between imperfectum and perfectum. If choosing the tense is itself the task, say so and provide enough narrative context for the choice. When several tenses are acceptable, tell the learner and explain the relevant alternatives in the key. Vocabulary-only answers and verb forms already supplied in a prompt need no tense label.

### Independent verb choice and learned constructions

- In reflexive-pronoun and strong/irregular-verb translation exercises, let the learner choose the verb independently. Do not append routine Dutch infinitive hints such as `(zich wassen)` or `Beginnen; perfectum`. Give infinitive hints only when needed under the unfamiliar-vocabulary or ambiguous-verb rules. Follow the tense instructions above.
- Use `dus` as a coordinating conjunction with subject–finite verb order, as taught: `Ik ben moe, dus ik blijf thuis.` Reserve connective-adverb inversion for when the learner has studied it.
- Use the taught `om … te` and `hoeven … te` patterns. Reserve other infinitive constructions with `te` and advanced infinitive combinations for lessons where they have been taught.

### Initial adverbials in Russian-to-Dutch translation

- If a Russian source sentence starts with an adverbial of time, place, or another circumstance, start the Dutch translation with the corresponding adverbial as well. Apply this to answers and answer keys in every exercise type with Russian source sentences.
- Preserve correct Dutch word order: when an adverbial comes first in a main clause, place the finite verb before the subject (inversion).
- Example: «Вчера я заблудился в Амстердаме.» → `Gisteren ben ik in Amsterdam verdwaald.` Use this order in the answer key rather than `Ik ben gisteren in Amsterdam verdwaald.`
- Apply this rule to newly generated translations and answer keys. Do not revise existing exercises or answer keys solely to conform to this rule unless the user explicitly asks.

### Hints for `er` in translation exercises

- When a generated translation exercise expects `er`, add a short Russian hint to the affected prompt identifying its role (for example, an unstressed reference to an already mentioned place, or the existence construction `er is / er zijn`). Do not expose the complete translated sentence.
- Distinguish required `er` from an optional natural alternative. If `hier`, `daar`, or a version without `er` also fits the Russian meaning and context, accept it in the key rather than presenting `er` as the only correct answer. Supply enough context for a place-reference use of `er`; do not silently reinterpret «здесь» as a previously mentioned place.
- Distinguish locative `hier` / `daar` / `er` from impersonal subject `het` in weather and temperature expressions: `het is koud`; a place word does not replace that subject.
- Apply these hints to newly generated work. Do not rewrite existing examples solely for this rule unless the user requests it.

### Ambiguous verb choices in translation and gap-fill exercises

- When a Russian cue allows several natural Dutch verbs or constructions and the exercise targets one of them, give only the intended infinitive in a short hint next to that cue. Leave the preposition, conjugation and word order to the learner. In a multi-part item, make clear which part the hint applies to.
- For sports, clubs and music lessons, use «Подсказка — *doen*.» for `aan … doen`, «Подсказка — *zitten*.» for `op … zitten` or `bij … zitten`, and «Подсказка — *gaan*.» for `naar … gaan`. Give enough context to choose the preposition. For «В городе 18000 жителей», specify `hebben` or `wonen` according to the intended construction. Preserve initial adverbials and correct word order in the answer.
- Skip a hint if the verb is already supplied or the infinitive alone would give away the entire answer to that cue. A plural form may match the infinitive when the learner still has to supply the rest of the construction. Preserve independent choice of conjunctions and modal verbs in their dedicated exercises.
- A different verb or construction is not automatically an error: accept grammatically correct translations that preserve the source meaning, and distinguish a valid alternative from failure to practise an explicitly requested verb. In exercises targeting another skill, such as number spelling, explain relevant alternatives in the key.

### Unambiguous Russian question and address prompts

- When a Russian translation prompt targets informal plural `jullie`, make the group explicit, for example «Куда вы все едете?». When targeting polite `u`, identify polite address to one person in the context or a brief Russian note. Capitalization alone, especially at the start of a sentence, does not disambiguate the addressee.
- If a prompt leaves «вы» ambiguous, accept both `u` and `jullie` with their matching verb forms; do not treat the key's choice as the only correct answer.
- Distinguish questions about whether someone asks something from reports of their question: «Спрашивает ли она, есть ли у нас время?» → `Vraagt ze of we tijd hebben?`; «Она спрашивает, есть ли у нас время.» → `Ze vraagt of we tijd hebben.` Use explicit Russian wording when the exercise tests this distinction.

### `Iedereen` in Russian-to-Dutch translation

- When the intended Dutch pronoun is `iedereen`, use «каждый» or «каждая» as appropriate in the Russian prompt, with singular agreement. For example, «Каждый знает ответ.» → `Iedereen weet het antwoord.`
- Use wording with «все» for contexts that naturally practise other learned constructions such as `allemaal` or `alle` with a plural noun. Where «каждый» modifies a noun, use an appropriate learned determiner such as `elk` or `elke`. Accept equivalent translations that preserve the intended meaning and use correct agreement.

### Independent article choice in translation exercises

- The user wants to choose articles independently. Do not add article hints to translation prompts or instructions: no parenthetical notes about known objects, first mentions, substances in general, or which article to use.
- Use natural Russian sentences. Do not add artificial qualifiers such as «известный», «конкретный» or «ожидаемый», or demonstratives such as «этот/тот», solely to signal the intended article.
- When a dedicated article or plural exercise applies to the lesson, its instructions may specify the requested dictionary form without revealing the answer.
- Use correct articles in the answer key. Russian may allow multiple interpretations: the key gives one natural translation, and grammatically correct article alternatives supported by the source meaning are acceptable. Explain meaningful differences in the key when helpful, not as hints in the prompt.

## Style

- Be clear, practical, and beginner-friendly.
- Use Russian explanations for Dutch examples.
- Do not over-explain advanced grammar unless needed.
- Make exercises easy to print or copy into notes.
- Keep answer keys separated from exercises.
