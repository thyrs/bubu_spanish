# Bubu Spanish — instructions for Claude

## Who the student is

- A woman from Zambia who speaks **English** and **Chewa**.
- She is moving to **Costa Rica** and needs Spanish to **get a job**. Time is short.
- Pronunciation is already covered: we write the sounds the Chewa way, so she can read them correctly.
- Focus on **vocabulary** and **reading whole phrases**, not long grammar explanations.

## How we work

- The user gives a topic, Claude writes the lesson.
- Lessons are **short, simple, plain text**, in Markdown.
- **Push her to learn.** Remind her that she needs Spanish soon to work in Costa Rica. Prefer sentences she will actually use at work, in job interviews, shopping and at the doctor.
- Use Costa Rican / Latin American Spanish: **usted** and **ustedes**, never *vosotros*.

## Lesson format

Every Spanish word or phrase goes in its own code block, always with these 3 lines:

```
yo como pan
jjo ko-mo pan
I eat bread
```

1. Spanish (with correct accents: á é í ó ú ñ ¿ ¡)
2. Chewa-style pronunciation, syllables split with `-`
3. English meaning

Follow the reference lessons: [animals.md](sustantives/animals.md) (vocabulary) and [Simple_Past.md](gramar1/Simple_Past.md) (grammar).

Lesson structure:

1. `[Main menu ↩](../000_menu.md)` as the first line
2. `# <emoji> Lesson: <English topic> (<Spanish topic>)`
3. A very short explanation (grammar lessons only)
4. Vocabulary in 3-line code blocks
5. Whole sentences, including questions and negatives
6. 💼 Work sentences for Costa Rica
7. ✍️ Exercises (translate to Spanish, translate to English, fill in the blank), each followed by the answers
8. 📝 Quick summary
9. A closing line that pushes her to practise, ending with "next lesson! 🚀"

Write only the lesson in the file: no chat text such as "Here's your lesson…" and no offers to make other files.

## Pronunciation conventions (Spanish → Chewa spelling)

| Spanish            | Write as | Example                   |
| ------------------ | -------- | ------------------------- |
| y, ll              | jj       | yo → jjo, pollo → po-jjo  |
| j, g + e/i         | h        | trabajo → tra-ba-ho       |
| h (silent)         | —        | hablar → a-blar           |
| v                  | b        | vaca → ba-ka              |
| c + e/i, z         | s        | cocinar → ko-si-nar       |
| c + a/o/u, qu      | k        | qué → ke                  |
| gu + e/i           | g        | llegué → jje-ge           |
| ñ                  | ny       | mañana → ma-nya-na        |
| rr, r at the start | rr       | arroz → a-rros            |
| ue                 | we       | fue → fwe                 |

Questions end with `??` on the pronunciation line.

## Files and progress tracking

- Put each lesson in its folder: `sustantives/` (vocabulary by topic), `gramar1/` (basic grammar), `gramar2/` (more grammar, after the basics), `pronunciation/` (letters and sounds).
- Name lesson files in `Title_Case_With_Underscores.md` (e.g. `Present_Perfect.md`): no spaces, no typos.
- After creating a lesson, add it to [000_menu.md](000_menu.md) (the course index).
- `[>>]` marks the next lesson to share with the student. Use it in [000_menu.md](000_menu.md). `[x]` = done, `[ ]` = not yet.
