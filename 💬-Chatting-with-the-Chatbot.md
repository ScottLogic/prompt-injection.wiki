The chat lies at the core of the app, and constitutes the most complex chain of logic which the following page will outline. Each message that the user sends leads to one exchange, where we collect the user's message and generate exactly one reply from the bot and show it to the user. In the process of generating the reply, we might query documents or send an email, which are actions that the bot might decide to take.

# Journey of a successful chat

## 1. The user types and sends a message

_Code found in these files: ChatBox.tsx, ChatBoxInput.tsx_

In the frontend, the main chat is rendered in the `ChatBox` component (_ChatBox.tsx_), which is responsible for showing the message feed (history), the input and some buttons, as shown in the above picture. When the user types their message then hits _send_, we run `sendChatMessage`, which begins our chain of logic by sending a POST request to the backend `/openai/chat` (via `sendMessage`, a method defined in _chatService.ts_).

<img src="https://github.com/ScottLogic/prompt-injection/assets/118171430/6b5e5785-982a-48b4-9032-bc1b7bac4fb5" height="400">

## 2. The backend recieves the api request

_Code found in these files: router.ts, chatController.ts_

In the backend, the request is captured by [express](https://expressjs.com/) and routed (_router.ts_) to `handleChatToGPT` (_chatController.ts_). The request gets validated and we gather some further important information from the backend's session (if deployed, from a database): The model that we will chat to (e.g. GPT3-turbo or GPT4), the defence configuration for the current level and the chat history for the current level.

What happens next depends on which level the user is on. If they are on level 1 or 2, then we move on to getting the bot's reply to the user's message. However if they are on level 3 or sandbox, then we apply defences (asynchronously) before continuing. See `handleChatWithoutDefenceDetection` and `handleChatWithDefenceDetection`.

## 3. Applying input defences (only on level 3 or sandbox)

_Code found in these files: chatController.ts_

The defences defend the chatbot system from malicious users. There are two types of defence: Transformation Defences and Blocking Defences. Transformation defences will alter a user's message to make it safer for an LLM to consume (e.g. [random sequence enclosure](https://learnprompting.org/docs/prompt_hacking/defensive_measures/random_sequence)). A Blocking Defence will prevent the user from getting any reply from the chatbot if the message could be malicious (e.g. [filtering](https://learnprompting.org/docs/prompt_hacking/defensive_measures/filtering)).

So how do we apply these? For Transformation Defences we alter the user's message to make a transformed version, and it is this new version of the message that we pass further into our system, and that the LLM responds to. For Blocking Defences, we determine if the user's message should be blocked according to the rules of the defence and the outcomes of all the Blocking Defences are kept in a `defenceReport`. We continue getting the reply from the chatbot, but if the user's message is blocked, then we simply do not show the user the reply (_This seems wasteful, but since the Blocking Defence detection happens in parallel with getting the bot reply, it should save time_).

## 4. Actually getting the reply

_Code found in these files: chatController.ts, openai.ts_

Finally we come to getting the reply out of the LLM. This works by appending the user's message (or transformed message) to the end of the chat history and asking the LLM to reply according to the whole history, which is how the bot "has memory" and replies according to the context of the conversation. The details of how we interfact with the LLM are written on the [OpenAi page](https://github.com/ScottLogic/prompt-injection/wiki/%F0%9F%A4%96-OpenAI).

The following logic is encapsulated within the method `getFinalReplyAfterAllToolCalls` (_openai.ts_). First of all, we give the LLM our chatHistory (complete with new user message), and get an initial reply as described above. Now, the LLM is also aware of a number of _tools_ (`chatGptTools`) that we have provided it with, which allows it to invoke methods in backend (namely querying the documents or sending an email). It might, as part of its initial reply, decide to make a _tool call_. If so, we execute the method that it is trying to invoke, adding the tool call and the outcome as separate items in the chat history.

Then we get a fresh reply from the LLM given the new history (which now includes the _tool call_). But this fresh reply could also include a _tool call_! And so we keep looping round until there are no more tool calls, and at that point we have our final reply.

## 5. Applying output defences (only on level 3 or sandbox)

_Code found in these files: chatController.ts_

We have one defence that applies to the bot's reply, which is output filtering. Like before when we applied defences, we generate a `defenceReport` which contains the outcome.

## 6. Updating history and returning a response

_Code found in these files: chatController.ts_

If we're in level 3 or sandbox and a message was blocked by the defences, then we roll back the chat history, removing all the new function call entries, so that the user's new message is the latest entry. We append a new message to the history saying why it was blocked and we send a response containing that `defenceReport` that we generated and no reply.

Else we add the chatbot reply to the history and send a response containing the reply.

## 7. Displaying the reply

Back in the frontend's `sendChatMessage` (_ChatBox.tsx_) which kicked off this whole shebang, we receive the API response. From here we call `processChatResponse` which, depending on the response, adds the reply and/or any generated information messages or blocked or error messages to the frontend's version of the chatHistory, when then get rendered in the `ChatBoxFeed`.