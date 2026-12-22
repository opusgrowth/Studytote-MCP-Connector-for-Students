---
name: flashcard-review
description: Run a spaced-repetition flashcard review of the student's saved cards that are due. Use for "quiz me", "review my flashcards", "test me on my cards".
---

# Flashcard review

1. `get_review_queue` (optionally for one course). It opens the flashcard view; also run the session in the chat.
2. Ask one card at a time. Wait for the student's answer before you show the correct one.
3. Give short feedback: what was right, what was missing, and where it is in the notes when the card has a source.
4. Ask how well they knew it and save it with `record_review` (0 = no idea, 5 = instant). The rating sets the next
   due date.
5. At the end: how many cards, which ones to look at again, and when the next cards are due.

If no cards are due, offer to make new ones from a topic (`search_course_materials`, then `save_study_items` after
the student approves them).
