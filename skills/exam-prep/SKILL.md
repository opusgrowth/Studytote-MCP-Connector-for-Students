---
name: exam-prep
description: Save a syllabus with its exam dates, build a day-by-day revision plan and write practice questions from the student's own syllabus, lecture notes and weak topics. Use when a student shares a syllabus or mentions an upcoming exam, midterm, final or quiz.
---

# Exam prep

1. Find the course with `list_courses` and read the exam date, topics and grade weights with `get_syllabus`.
2. Nothing saved? If the result names `syllabus_files`, read them with `read_course_file`; otherwise ask the student to
   paste the syllabus. Show the exam dates, weekly topics and weights you found, and save them with `save_syllabus` after
   a yes. Put the text in `raw_text` too, so rules such as the late policy can be looked up later. Each part you send
   replaces that part, so send the complete list. Exams then show up in the list of what is due.
3. See weak topics with `get_progress`. It covers saved cards only; with few or no cards, ask which topics feel shaky.
4. Look at the period up to the exam with `get_study_plan`: it shows other deadlines and sessions. Propose a day-by-day
   plan around them: short sessions, the weakest topics first, a mixed review the day before. Adjust it with the student,
   and save it with `save_study_plan` only after they agree.
5. Read the material for the first topic. `list_course_files` shows the files; `read_course_file` returns whole pages, and
   `next_page` tells you where to go on. Read a chapter to the end before you write questions about it. Use
   `search_course_materials` to find one passage.
6. Ask one question at a time and wait for the answer. In the feedback, cite file and page.
7. Offer to save good questions and missed ideas with `save_study_items`: with a topic, the file and page as source, and
   `exam_on` set to the exam date so they come up in time.

Never invent exam content that isn't in the materials; say when they don't cover a topic.
