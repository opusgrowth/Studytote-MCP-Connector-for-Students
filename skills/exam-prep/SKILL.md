---
name: exam-prep
description: Build an exam revision plan and practice questions from the student's own syllabus, lecture notes and weak topics. Use when a student mentions an upcoming exam, midterm, final or quiz.
---

# Exam prep

1. Find the course with `list_courses`. Read the exam date, topics and grade weight with `get_syllabus`; ask the
   student only when the syllabus has no date.
2. See weak topics with `get_progress` (review results and saved items per topic).
3. Propose a day-by-day plan up to the exam: short sessions, the weakest topics first, a mixed review the day before.
   Show it, adjust it with the student, and save it with `save_study_plan` only after they agree. The plan opens in
   the weekly plan view.
4. Quiz one question at a time on the first topic. Write the questions from `search_course_materials` results so they
   match the lecture notes, and cite file and page in the feedback.
5. Offer to save good questions or missed concepts as flashcards with `save_study_items`.

Never invent exam content that is not in the materials; say when the materials don't cover a topic.
