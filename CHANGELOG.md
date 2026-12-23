# Changelog

## 1.1.0 (23 December 2026)

Works with the Studytote server's 24 tools.

- Homework: add it in the chat, change its date, keep notes on it and mark it done (`save_assignments`,
  `update_assignment`, `delete_assignments`).
- `whats-due` starts with overdue work, asks before it calls work from a calendar missing, and marks finished work done.
- `assignment-coach` saves homework that isn't in the list, links study sessions to it and finishes it with you.
- `exam-prep` saves your syllabus with exam dates, weekly topics and grade weights (`save_syllabus`), reads whole pages of
  your files (`list_course_files`, `read_course_file`) and plans around your other deadlines.
- `flashcard-review` uses the card view or the chat, never both, so a card isn't graded twice.
- `study-coach` says what to save straight away and what to show first, and answers in the language you write in.
- README: "Add to Claude" from the Claude directory comes first.

## 1.0.5 and earlier

First published versions: the Studytote MCP server and five study-coaching skills.
