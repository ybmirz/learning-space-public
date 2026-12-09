# The Learning Space

How I study for my Master's in Physics (Magister Fisika) at Institut Teknologi Bandung, coming from a computer science degree. This is the public version of my LearnHarness workspace: the knowledge graph I build from my courses, plus the plugins I wrote for it.

Write-up: [The Learning Space](https://notes.mirzahiday.at/Projects/The-Learning-Space/The-Learning-Space) · About me: [Mirza Hidayat](https://notes.mirzahiday.at/about)

## What's here

| Folder | What |
| --- | --- |
| `graph/` | The knowledge graph: about 4,600 concept statements (`nodes.jsonl`) and 1,800 derivation chains linking them (`chains.jsonl`), across analytical mechanics, electrodynamics, theoretical physics (SR, GR, gravity) and electronic materials. |
| `library/README.md` | What I study from: courses and thesis reading, with links to the sources rather than copies of them. |

## What's not here, and why

My private workspace also holds lecture handouts, textbooks, papers, exam papers, graded assignments and tutoring chats. Those stay private:
- **Copyright.** Textbooks, publishers' PDFs and lecturer material aren't mine to redistribute. The library README links to them instead.
- **Academic integrity.** Exam papers, my graded submissions and exam-prep material would help future students in the same courses in the wrong way. Graph statements about exam patterns were removed too.
- **Personal data.** File names carried my student ID.

## How I use it

1. **See every step derived.** No "it can be shown that".
2. **Re-do it closed-book.** A derivation doesn't count until I can write it from a blank page.
3. **Practise worked problems** in the style of the course.
4. **Connect across courses.** The graph links the same idea when it shows up in different courses.

## Plugins

LearnHarness plugins I wrote, each MIT-licensed:
- [learnharness-notes-reader](https://github.com/ybmirz/learnharness-notes-reader): docked notes reader for PDF, Markdown and text
- [learnharness-notebook](https://github.com/ybmirz/learnharness-notebook): Obsidian-style notebook with version history
- [learnharness-harness-sync](https://github.com/ybmirz/learnharness-harness-sync): commit and push learning data to GitHub
- [learnharness-teach-then-practice](https://github.com/ybmirz/learnharness-teach-then-practice): hand a finished lesson to practice

## Graph format

- `nodes.jsonl`: one concept per line, `{id, name, statement, aliases, provenance, createdAt}`.
- `chains.jsonl`: `{id, premises: [node ids], conclusion: node id}`, a derivation step.
- `sources.json`: source id → course and file type. File names are omitted.
- `source-organization.json`, `positions.json`, `coverage.jsonl`, `sessions.jsonl`: layout and bookkeeping used by LearnHarness.

## License

The graph and text are [CC BY 4.0](LICENSE): reuse them with attribution to Mirza Hidayat. Each plugin has its own MIT license.
