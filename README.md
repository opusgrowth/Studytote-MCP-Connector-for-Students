# Studytote plugin for Claude

Study help for university and college students, from your own courses in Claude. The plugin connects the Studytote MCP server and adds five study-coaching
skills, so Claude can keep every course's homework in one list, show what is due or late, work through an assignment
with you, mark it done when you finish, quiz you on your flashcards and build an exam plan from your syllabus and
lecture notes. What you save is still there in next week's chat.

Studytote is for adults only: university, college and adult learners aged 18 and older. It does not collect data from
children.

## What it includes

| Part | What it does |
|---|---|
| MCP server `studytote` (`https://studytote.com/mcp`) | 24 tools over your Studytote account. 13 only read: courses, homework with due dates and status, syllabus dates and grade weights, search and whole pages from your course files, flashcards due for review, progress, study plans. 8 save or change: homework, syllabuses, cards, review results and plans. 3 delete what you ask to delete. Four views: what is due, flashcards, weekly plan, and your sources with connect buttons. |
| Skill `study-coach` | Ground rules for tutoring: use your materials, cite file and page, teach rather than write your work, and what to save when. |
| Skill `whats-due` | What is overdue or due soon across all courses, what to start first, and marking things done. |
| Skill `assignment-coach` | Add homework, understand what it asks for and how the rubric grades it, plan it, get feedback on your own draft, mark it done. |
| Skill `exam-prep` | Save your syllabus with its exam dates, then a day-by-day revision plan and practice questions from your notes. |
| Skill `flashcard-review` | A spaced-repetition review of the cards that are due. |

## Requirements

- A Studytote account (free plan available) at https://studytote.com. Accounts are for adults aged 18 and older:
  sign-up asks for your birth year, and the month and day when needed,
  and refuses anyone under 18.
- Connecting your courses is optional. You can tell Claude your homework or paste a syllabus, and flashcards,
  practice questions and study plans work without a course too. To see your own courses, deadlines and lecture notes, add a source in Studytote: a course
  calendar (ICS) link or uploaded files (PDF, Word, PowerPoint, text). On the Pro plan you can also connect Google
  Classroom or Moodle with your own account, and Canvas, Blackboard Learn or D2L Brightspace once your college or
  university has enabled Studytote.

## Install

In Claude, open https://claude.com/marketplace/plugins/studytote and choose "Add to Claude".

In Claude Code you can also run:

```
/plugin install studytote --marketplace opusgrowth/Studytote-MCP-Connector-for-Students
```

The first time a Studytote tool runs, Claude opens studytote.com to sign in and asks you to approve access (OAuth).
You can revoke it from your Studytote account page.

Studytote also works with ChatGPT, as a custom MCP server without these skills: https://studytote.com/docs/connect-chatgpt/.

## Data and privacy

- Studytote is read-only toward your institution: no tool submits, edits or deletes anything in an LMS.
- Studytote never receives your conversation, only the tool requests Claude sends. It uses two models: open-source
  OCR (Tesseract) on its own servers to read the printed text on scanned PDF pages, without sending the pages to any
  other service for this, and a text-embedding model for search by meaning (Google Vertex AI, Frankfurt). Neither writes text of its own or
  generates images, audio or video.
- Write tools change only your own Studytote study data (homework, your status and notes on it, syllabuses,
  flashcards, review results, study plans); delete tools remove only what you ask to remove. Marking homework done doesn't
  hand it in.
- Privacy policy: https://studytote.com/privacy/

## Support

support@studytote.com, https://studytote.com/contact/. Documentation: https://studytote.com/docs/connect-claude/
and the tools reference https://studytote.com/docs/tools/.

## Source

https://github.com/opusgrowth/Studytote-MCP-Connector-for-Students

## License

MIT, see `LICENSE`. The Studytote service itself is governed by https://studytote.com/terms/.
