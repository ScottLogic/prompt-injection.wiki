The chat lies at the core of the app, and constitutes the most complex chain of logic which the following page will outline. Each message that the user sends leads to one exchange, where we collect the user's message and generate exactly one reply from the bot and show it to the user. In the process of generating the reply, we might query documents or send an email, which are actions that the bot might decide to take.

# The user types and sends a message

<img src="https://github.com/ScottLogic/prompt-injection/assets/118171430/6b5e5785-982a-48b4-9032-bc1b7bac4fb5" height="400">

In the frontend, the main chat is rendered in the `ChatBox` component (_ChatBox.tsx_), which is responsible for showing the message feed (history), the input and some buttons, as shown in the above picture. When the user types their message then hits _send_, we run `sendChatMessage()`, which begins our chain of logic by sending a `POST` request to the backend `/openai/chat` (via `sendMessage()`, a method defined in _chatService.ts_).
