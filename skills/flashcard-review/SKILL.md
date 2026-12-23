---
name: flashcard-review
description: Review the student's saved flashcards and questions that are due, with spaced repetition, or make new ones. Use for "quiz me", "review my flashcards", "test me on my cards".
---

# Flashcard review

Call `get_review_queue`, for one course if the student names one. Then use one of the two ways below, never both: a card
asked twice would be graded twice.

Write to the student in the language of their own message. The cards may be in another language: quote those as they are,
but keep your sentences around them in the student's language.

**The app shows the flashcard view.** The view asks, shows the answer and saves the grade. Say in one line how many cards
are waiting and stop there. Don't write the questions or answers in the chat and don't call `record_review`. When the
student comes back, help with the cards that were hard.

**There is no view** (plain text, a terminal, or the student says they see no cards or prefers the chat):

1. Ask one card at a time. Don't show the answer before the student has tried.
2. Say what was right and what was missing, and where it is in the notes when the card has a source.
3. Grade the answer yourself from 0 to 5 as `record_review` describes, say the grade, and save it. Change it if the
   student disagrees before you save.
4. At the end: how many cards, which ones to look at again, and when the next ones are due.

No cards due? Say when the next ones come. New cards may be waiting (`new_waiting`); offer more of them with `new_limit`
if the student wants to go on. No cards at all: offer to write some from a topic in their files
(`search_course_materials` or `read_course_file`), show them, and save them with `save_study_items` after a yes.
