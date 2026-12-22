# Studytote plugin for Claude

Study help for university and college students, from your own courses in Claude. The plugin connects the Studytote MCP server and adds five study-coaching
skills, so Claude can show what homework is due, explain an assignment and its rubric, quiz you on your flashcards
and build an exam plan from your syllabus and lecture notes.

Studytote is for adults only: university, college and adult learners aged 18 and older. It does not collect data from
children.

## What it includes

| Part | What it does |
|---|---|
| MCP server `studytote` (`https://studytote.com/mcp`) | 18 tools over your Studytote account: courses, assignments with rubrics and due dates, syllabus dates and grade weights, search across your lecture notes and readings, flashcards with spaced repetition, study plans. Three views: flashcards, weekly plan, and your sources with connect buttons. |
| Skill `study-coach` | Ground rules for tutoring: use your materials, cite file and page, teach rather than write your work, save only with your approval. |
| Skill `whats-due` | What is due soon across all courses and what to start first. |
| Skill `assignment-coach` | What an assignment asks for, how the rubric grades it, and a plan to do it yourself. |
| Skill `exam-prep` | A day-by-day revision plan and practice questions from your syllabus and notes. |
| Skill `flashcard-review` | A spaced-repetition review of the cards that are due. |

## Requirements

- A Studytote account (free plan available) at https://studytote.com. Accounts are for adults aged 18 and older:
  sign-up asks for your birth year, and the month and day when needed,
  and refuses anyone under 18.
- Connecting your courses is optional. Homework you bring into the chat, flashcards, practice questions and study plans
  work without a course. To see your own courses, deadlines and lecture notes, add a source in Studytote: a course
  calendar (ICS) link or uploaded files (PDF, Word, PowerPoint, text). On the Pro plan you can also connect Google
  Classroom or Moodle with your own account, and Canvas, Blackboard Learn or D2L Brightspace once your college or
  university has enabled Studytote.

## Install

```
/plugin install studytote --marketplace opusgrowth/Studytote-MCP-Connector-for-Students
```

On claude.ai or the desktop app, add Studytote from the directory instead (Settings, Connectors).

The first time a Studytote tool runs, Claude opens studytote.com to sign in and asks you to approve access (OAuth).
You can revoke it from your Studytote account page.

## Data and privacy

- Studytote is read-only toward your institution: no tool submits, edits or deletes anything in an LMS.
- Studytote never receives your conversation, only the tool requests Claude sends. It uses two models: open-source
  OCR (Tesseract) on its own servers to read the printed text on scanned PDF pages, without sending the pages to any
  other service for this, and a text-embedding model for search by meaning (Google Vertex AI, Frankfurt). Neither writes text of its own or
  generates images, audio or video.
- Write tools change only your own Studytote study data (flashcards, review results, study plans); delete tools
  remove only items you ask to remove.
- Privacy policy: https://studytote.com/privacy/

## Support

support@studytote.com, https://studytote.com/contact/. Documentation: https://studytote.com/docs/connect-claude/
and the tools reference https://studytote.com/docs/tools/.

## Source

https://github.com/opusgrowth/Studytote-MCP-Connector-for-Students

## License

MIT, see `LICENSE`. The Studytote service itself is governed by https://studytote.com/terms/.
