# Correction Log

Correction Log keeps the mistakes you make while you practise a language you are learning. Each mistake is saved
with the corrected sentence, a short explanation and its type, so you can see what you get wrong most often and
decide what to practise next.

The plugin bundles the Correction Log skill, which tells the assistant when to save a mistake, and connects the
Correction Log server at `https://api.krysbot.com/mcp/correction-log`. Sign in with your Correction Log account when
you connect it.

## Use it

- Write or dictate in the language you are learning, or ask to be corrected.
- On the first mistake in a chat it corrects you and asks once whether to save your mistakes in this chat.
- After you agree, mistakes in ordinary conversation are saved quietly; after a no, nothing is saved.
- Ask "Show my latest corrections" or "Which mistakes do I repeat most often?" to read your log back.
- Ask for a dialogue, a text or an exercise, and it is built around the mistakes you repeat most.
- Ask it to stop correcting you at any time.

## Data

- Only the sentence with the mistake is sent to `api.krysbot.com`, never your whole message.
- Each saved entry holds the sentence as you wrote it, the same sentence with that one mistake fixed, a short
  explanation, the kind of mistake and the language.
- Questions in your native language, code and text you pasted from elsewhere are never saved.
- Your log is also on the Correction Log website: https://correction-log.krysbot.com. Privacy policy:
  https://correction-log.krysbot.com/privacy.
