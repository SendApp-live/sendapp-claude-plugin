---
name: train-assistant
description: Test and improve the AI assistant that answers customers in SendApp. Use when the user asks whether their SendApp assistant is working, why it gave a wrong answer, what it does not know, or wants to teach it new information.
---

# Train the assistant

1. Call `get_tokens` and choose the account with the user if there are several. Call `get_ai_status`: an assistant that is off, blocked or still training explains many problems, so report that first.
2. Build a list of real questions. Take them from the user, or from recent chats with `get_conversations` and `get_conversation_messages`. Leave out names, numbers and other personal details.
3. Tell the user how many questions you will test, because each test uses AI credits. Start with 10 or fewer.
4. Call `test_ai_answer` for each one. No customer receives anything. For follow-up questions, pass the earlier turns in `history`.
5. Report each result as correct, incomplete, wrong or not known, with the reason. Judge against facts from the user or from SendApp data. When you cannot tell whether an answer is right, ask.
6. For each gap, propose the exact question and answer to add. The user supplies or confirms the facts: prices, opening hours and policies must not be invented.
7. After approval, call `add_knowledge` with the question and answer, or with the `url` of a public page. It takes effect in real answers to customers, and an existing answer to the same question is replaced.
8. Run `test_ai_answer` again on the questions that failed, and show before and after. For a web page, wait until `get_ai_status` reports that the training is finished.
