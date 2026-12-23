---
name: whats-due
description: Show a student what homework, assignments, quizzes and exams are overdue or due soon across all their courses and what to start first, and mark things done. Use for "what's due", "what homework do I have", "what did I miss", "what should I work on today", "I finished my essay".
---

# What's due

1. Call `list_assignments` with `due_within_days` 7, or the period the student names. Overdue work comes with it, in
   its own group.
2. Start with what is overdue. If `submission_known` is false, the source can't tell whether it was handed in: ask
   "Did you hand these in?" and mark the finished ones with `update_assignment`, `status` "done".
3. Then today, this week and later. If the app shows the list as a card, don't list it again in the chat.
4. Suggest what to start first, with a short reason: the date, the points, the grade weight (`get_syllabus`), or the
   size of the task (`get_assignment`, only for the ones that decide the order). Don't guess a weight you haven't read.
5. End with one question. Usually: work on the first one now, or spread the week over study sessions?

If the list is empty, look at the counts and the hint in the result. No courses or homework yet: ask the student what
they have to do and by when, and save it with `save_assignments`. All done: say so and name the next date.

When the student says they finished something, find it in the list, mark it done and say what is left this week.

Keep it short: what is late, what comes first, one question.
