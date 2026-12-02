# Already Answered: find the answer before you ask again

Private chats, groups and comments: if your question has already been answered, Telegram will let you know before you
even send it. Tap the hint to jump straight to the answer.

![A hint with one answer, and a hint with two answers and a counter](screenshots/01-screenshot.png)

## Why

Every group chat has questions that come up again and again: what time to arrive, how much to chip in, what to bring.
The answer is a few screens up, but asking again is easier than scrolling to find it. Someone answers a second time,
someone else replies "scroll up", and the chat keeps growing.

Already Answered shows the answer while the question is still being typed. There is no need to send it, and nobody has
to answer it twice.

## What it does

### 1. The hint

While you type a question, a small glass pill appears above the input field, aligned with its right edge. It shows the
author's avatar and the first line of the answer.

- The hint appears once you pause for a moment, not on every letter.
- A question is text with a question mark, or text that starts with a question word (when, where, how much, who…).
  Ukrainian, English and Polish are supported.
- As you keep typing, the hint updates: its content crossfades and its width adjusts.

### 2. Going to the answer

Tapping the pill scrolls the chat to the answer. Your unfinished text stays in the input field.

When there are several answers, the pill shows a counter. A tap opens the first one, and the pill turns into a round
button in the stack of buttons above the input field, next to the mentions and reactions buttons. The counter on the
button shows how many answers are left, and each tap takes you to the next one. A long press offers **Clear**.

If you tap the "down" button instead and go back to the end of the chat, the round button turns back into the pill, with
only the answers you have not seen yet.

### 3. When the hint goes away

- Swipe the pill left or right to dismiss it.
- After a swipe or a jump to the answer, it does not come back while you keep typing the same question. Delete any part
  of what you have typed, and it appears again.
- Answers you have opened are not suggested again until the message is sent or the field is cleared.
- There is no hint while you are replying to a message, editing, forwarding, attaching media, or when the field shows a
  link preview.

## How it works

- **On the device only.** The search runs over the messages already stored on the phone: up to the 1,000 most recent,
  from the last 14 days. Nothing is sent anywhere, and no server is needed.
- **What counts as an answer:**
  - a reply to a similar question. Similarity is measured on shared word stems, leaving out filler and question words:
    at least 50% must match;
  - a pinned message or an admin's message that contains at least half of your question's words.
- **Order:** pinned messages first, then admins' messages, then those with more replies and reactions, then the most
  recent. Up to 5 answers are shown.
- **Where it works:** groups, supergroups and forum topics.

## Applying the change

`changes.patch` is the difference from the official Telegram-iOS master at commit `24638bc69b`. From a checkout of that
commit:

```
git apply --check changes.patch
git apply changes.patch
```

Then build as described in the Telegram-iOS README. The answer search is a separate module with no UI dependencies, with
its own tests: `submodules/TelegramUI/Components/Chat/AlreadyAnsweredMatcher/`. The pill is
`submodules/TelegramUI/Sources/AlreadyAnsweredChatInputContextPanelNode.swift`. The chat side (when to search, the jump
to the answer, the round button) is `submodules/TelegramUI/Sources/Chat/ChatControllerAlreadyAnswered.swift`, and the
round button is added in `submodules/TelegramUI/Sources/ChatHistoryNavigationButtons.swift`. The rest of the patch is
small changes to the input field and the chat state.
