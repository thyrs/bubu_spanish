# AGENTS.md

Instructions for AI agents working in this repo. Keep this file under 200 lines.

## Project profile

Answered by the owner. Keep one answer per line.

- **Name:** bubu_spanish
- **Goal, in one sentence:** Teach a Chewa and English speaker enough Spanish, quickly, to get a job in Costa Rica
- **Status:** active
- **Visibility:** public
- **Type:** personal
- **Kind:** course
- **Collaborators:** none
- **Sensitive data:** none
- **Content language:** both (lessons in Spanish with Chewa-style pronunciation and English; everything else in English)
- **Review pendings:** weekly

### What can the agent do without asking?

`yes`: go ahead. `ask`: get the owner's OK first. `no`: do not do it or offer it; only when the owner requests it.

- **Edit files for a task I requested:** yes
- **Start tasks listed in "Agent can do now":** yes
- **Fix items in `issues.md`:** ask
- **Commit:** no
- **Push:** no

Always ask before deleting files the owner made, rewriting git history, changing who can see the repo, spending money, or sending a message to someone.

## Workflow

**At the start of a session**

1. Read `pendings.md`. Read `issues.md` when the work is about improving the repo.
2. If the owner asked for something specific, do that first, and mention only pendings that are urgent or overdue.
3. Otherwise, give a short summary: what waits on the owner, what the agent can do, and dates that have arrived. Then propose one next step.

**At the end of a task**

1. Check that the result works. If something could not be checked, say so.
2. Update `pendings.md`, `issues.md` and `README.md` if the work changed them.
3. Commit or push only as the profile allows.

## Pendings and issues

| File          | Use it for                                                      | Example                       |
| ------------- | --------------------------------------------------------------- | ----------------------------- |
| `pendings.md` | Tasks, decisions, answers and dates                             | "Renew the contract in April" |
| `issues.md`   | Bugs and improvements to the repo, its code or its documents    | "The search page is broken"   |

- Each item goes in only one file. Do not create other task lists.
- One action per item. Dates are `YYYY-MM-DD`.
- A note under an item is the owner's answer: follow it.
- Under "Agent needs your OK", only the owner ticks the box. `[x]` means go ahead.
- If an issue needs a decision from the owner, add the question to `pendings.md` with a link to the issue.
- Look at the real files before adding an item, and do not add duplicates.
- Finished items go to "Done" with the date. Keep the last 10.

## Rules

- **README:** in English, unless the owner says otherwise. Other content follows the profile.
- **Secrets:** never write passwords, keys or codes in any file. If you find one, tell the owner: deleting it does not remove it from git history.
- **Private data:** do not copy it into new files or send it to outside services.
- **Public repo:** before each commit, check the changes for personal data and secrets.
- **Job project:** do not add client, company or student data.
- **Collaborators:** they can read everything in the repo, including `pendings.md` and old commits. Write with that in mind.
- **`inputs/`:** raw files to process. Git ignores them. Do not delete them.
- **Facts:** do not guess missing information. Say what is missing.

## About this project

- [000_menu.md](000_menu.md) is the correct source for lesson order and progress. It is the course index, not a task list: tasks go in `pendings.md`.
- [reading_practice.md](reading_practice.md) is reading practice (songs and texts), not a lesson.
- There is no code to run. To check a lesson, compare it with the format below and check that its links open.

### Who the student is

- A woman from Zambia who speaks **English** and **Chewa**.
- She is moving to **Costa Rica** and needs Spanish to **get a job**. Time is short.
- Pronunciation is already covered: we write the sounds the Chewa way, so she can read them correctly.
- Focus on **vocabulary** and **reading whole phrases**, not long grammar explanations.

### How we work

- The user gives a topic, Claude writes the lesson.
- Lessons are **short, simple, plain text**, in Markdown.
- **Push her to learn.** Remind her that she needs Spanish soon to work in Costa Rica. Prefer sentences she will actually use at work, in job interviews, shopping and at the doctor.
- Use Costa Rican / Latin American Spanish: **usted** and **ustedes**, never *vosotros*.

### Lesson format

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

### Pronunciation conventions (Spanish → Chewa spelling)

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

### Files and progress tracking

- Put each lesson in its folder: `sustantives/` (vocabulary by topic), `gramar1/` (basic grammar), `gramar2/` (more grammar, after the basics), `pronunciation/` (letters and sounds).
- Name lesson files in `Title_Case_With_Underscores.md` (e.g. `Present_Perfect.md`): no spaces, no typos.
- After creating a lesson, add it to [000_menu.md](000_menu.md) (the course index).
- `[>>]` marks the next lesson to share with the student. Use it in [000_menu.md](000_menu.md). `[x]` = done, `[ ]` = not yet.
