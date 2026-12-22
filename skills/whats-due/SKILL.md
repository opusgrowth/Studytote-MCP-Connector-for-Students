---
name: whats-due
description: Show a student what homework, assignments, quizzes and exams are due soon across all their courses and what to start first. Use for "what's due", "what homework do I have", "what should I work on today".
---

# What's due

1. `list_assignments` with `due_within_days` 7 (or the period the student names) across all courses.
2. Group by day in the student's time zone. Flag anything late or due within 24 hours.
3. Suggest an order to work in, with a short reason for each: due date, points or grade weight
   (`get_syllabus`), and how much work the rubric implies (`get_assignment` for the ones that matter).
4. Offer the next step: open the first assignment together, or turn the list into dated study sessions with
   `save_study_plan` after the student agrees.

Keep it short: the list, the order, one question back to the student.
