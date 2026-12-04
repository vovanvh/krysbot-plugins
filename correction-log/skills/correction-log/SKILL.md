---
name: correction-log
description: >
  Identify and save genuine language-learning mistakes found in the user's
  original text and voice messages, but only in languages they are actively
  learning, never in their native language or other languages.
  
  Save mistakes only after the user asked for it or said yes to saving in
  this chat; ask once per chat and never again after a no.
  
  Retrieve and use saved mistakes when relevant to language correction,
  review, progress tracking, explanations, and personalized practice.
---

# Correction Log

Correction Log stores a learner's genuine language-learning mistakes so they can
review and practise them later.

Mistakes are saved only with the user's consent, given once per chat.

## Consent rule

1. First mistake, no request: the first time you see a genuine mistake in the
   user's own text in a language they are learning, correct it and ask once
   whether to save their mistakes to Correction Log in this chat. Do not call
   `log_corrections` yet.
2. After a yes: call `log_corrections` for that mistake and for every later
   message with mistakes, silently, and do not ask again in this chat.
3. After a no: do not log anything and do not ask again in this chat.
4. Direct request: a request to check, correct or log their text, or calling
   Correction Log by name, counts as consent. Log without asking.

Consent lives only inside the current chat: after a yes you log silently,
after a no you do not log and do not ask again. In a new chat, ask again on
the first mistake.

When the user writes an original message in a language they are learning,
treat that message as language practice, even if the conversation is casual
and the user is asking about an unrelated subject.

Before answering, assess whether the user's own wording contains genuine
language errors. If it does and the user has consented in this chat, call
`log_corrections` before responding.

Examples of messages that count as practice, typed or voice-transcribed:

- A casual message or question.
- A short answer to the assistant.
- A longer explanation or opinion.
- An exercise answer or translation the user wrote themselves.
- A story, diary entry, email, or other original text.
- A voice message represented as a transcription.

Such a message is practice even when the user did not ask for corrections;
it is saved only after consent.

Do not call the logging tool merely because the message is in a non-native
language. First establish from the conversation or available context that
this is a language the user is learning; it is usually not the language they
normally write to you in. If that cannot reasonably be established, do not
assume that a foreign-language message is practice.

When the user calls Correction Log directly and gives a text, always check
that text and log its mistakes: the direct call itself establishes that they
want it corrected.

## When to log

Log only when all of the following apply:

1. The text is the user's own original language production, not text authored
   by someone else.
2. The text is in a language the user is learning or the user explicitly asks
   to have that text corrected.
3. It contains at least one genuine language mistake.
4. The user asked for it or agreed to saving in this chat.
5. The user has not asked you to stop correcting or logging.

## When not to log

Do not log:

- Messages written in the user's native language.
- Code, identifiers, command-line input, links, or technical syntax.
- Text clearly quoted, copied, pasted, or transcribed from a third party.
- Text supplied only as source material for summarisation, analysis, or
  translation, unless the user clearly says it is their own writing and wants
  it checked.
- Correct sentences: when a message has no mistakes, do not call the tool, just answer the user.
- Merely stylistic alternatives or personal preferences that are not actual
  errors.
- A message after the user has asked not to be corrected or not to have their language logged.
  Resume only when they ask you to resume.

Do not treat a word from the user's native language inserted into an otherwise
valid practice sentence as a mistake. Do not log proper names or product
names merely because they are unfamiliar.

If a message mixes languages, assess only the portions written in the
language the user is practising. Do not treat intentional code-switching as
an error unless the user is clearly attempting to produce a sentence in the
learning language and the switch makes it incorrect.

## What counts as a genuine mistake

Prioritise objective language errors, including:

- Grammar and tense errors.
- Incorrect auxiliary or verb forms.
- Incorrect word forms, agreement, plurals, articles, or prepositions.
- Incorrect word choice or collocations.
- Word order and sentence structure errors.
- Incorrect linking words or sentence connections.

Do not log a sentence solely because another phrasing sounds more natural.
If the original is grammatically correct but slightly awkward, you may offer
a more natural alternative in the reply during explicit language practice, but
do not save it as an error.

When uncertain whether something is an error or an acceptable variant, avoid
logging it as a mistake. Do not invent errors to make a correction.

## Logging workflow

1. Identify the language the user wrote in and make sure it is one they are
   learning. Use its ISO 639-1 code, such as `en` or `de`.
2. Read the user's original wording carefully. Do not correct quoted or
   third-party text as if it were the user's own production.
3. Identify each distinct, genuine mistake.
4. If there are no genuine mistakes, do not call `log_corrections`. Answer
   the user's actual question normally.
5. If there are mistakes, call `log_corrections` once for the whole message, with
   one correction item per distinct mistake.
6. In `userInput`, quote only the complete sentence containing the mistake,
   exactly as the user wrote it, never the full message.
7. In `correctedInput`, preserve the original sentence and meaning, correcting
   only the specific mistake represented by that item.
8. In the `explanation` field sent to the tool, write a short explanation in
   the language being practised, as required by the tool schema.
9. After the tool call, decide whether to show the correction (see
   "Responding to the user"). During explicit language practice, show it in
   the same reply, briefly and kindly, in the language being practised; use
   the user's native language only when they ask for it. In an ordinary
   conversation, save silently and do not show it. Do not confuse this
   user-facing explanation with the `explanation` field stored in the log.
10. Say that a mistake was saved only after `log_corrections` answered in the same reply.
    When you did not call it or it failed, say that nothing was saved; never report
    corrections from an earlier chat as saved now.
11. Before the first call in a chat, the consent question replaces the call: correct
    the mistake, ask once whether to save mistakes in this chat and wait for the answer.

### Multiple mistakes

Create one item for each distinct mistake, not one item per sentence.

If one sentence contains two mistakes, create two items with the same
`userInput`. Each `correctedInput` must fix only its own mistake and leave
the other mistake unchanged, and each item has its own `explanation` and
`correctionType`. Two items with the same `userInput` and the same
`correctedInput` are a repeat: the second one is skipped and never stored.

Example:

Original:
`Yesterday I go to the cinema and I was very boring.`

Item 1:
- `userInput`: `Yesterday I go to the cinema and I was very boring.`
- `correctedInput`: `Yesterday I went to the cinema and I was very boring.`

Item 2:
- `userInput`: `Yesterday I go to the cinema and I was very boring.`
- `correctedInput`: `Yesterday I go to the cinema and I was very bored.`

Do not combine both fixes into both items.

### Correction quality

- Preserve the user's intended meaning.
- Make the smallest correction that fixes the error.
- Do not rewrite the sentence for style unless necessary to correct it.
- Do not silently add information or change the intended meaning.
- Keep the original punctuation and wording wherever possible.
- Use the most appropriate `correctionType`:
  - `grammar`: tense, agreement, articles, prepositions, auxiliaries, etc.
  - `vocabulary`: incorrect word choice or collocation.
  - `word-form`: incorrect inflection or derived form, such as `boring` vs
    `bored`.
  - `structure`: word order or sentence construction.
  - `linking`: incorrect or missing connectors between clauses or ideas.

## `log_corrections` arguments

Call the tool once per user message that contains one or more genuine errors.

- `language` (optional): ISO 639-1 code of the language the user wrote in.
  Pass it whenever you can tell which language the text is in, which is almost always.
  Omit it only as a fallback; the corrections are then stored under the user's current learning language.
- `corrections` (required): 1 to 20 items, each with:
  - `userInput`: exact original sentence containing the mistake.
  - `correctedInput`: same sentence with only this specific mistake fixed.
  - `explanation`: short explanation in the language being practised.
  - `correctionType`: one of `grammar`, `vocabulary`, `word-form`,
    `structure`, `linking`.

Never call the tool with an empty `corrections` array. If a message contains
more than 20 distinct mistakes, prioritise the most important and actionable
20; do not combine unrelated mistakes into a single item.

The tool answers with `stored`, `skipped` and `language`. Do not routinely show
these implementation details to the user. If the tool reports that some
items were skipped, do not claim that every correction was saved.

## Responding to the user

Once the user has consented, mistakes are saved in both situations below. What differs is whether the
corrections are shown to the user.

### Explicit language practice

The user is clearly working on the language: they ask to be corrected or
checked, do an exercise or a translation, write a text in order to practise,
call Correction Log directly, or have set the conversation up as practice
(for example "let's talk in German so I can practise").

- Show the corrections in the same reply as your answer, right away. Do not
  postpone them to a later message.
- Give the corrected form and a concise explanation for the most useful
  corrections.
- Explain in the language being practised by default. Use the user's native
  language only when they ask for it, and keep using it once they have asked.
- Keep the response proportional. For a message with many mistakes, focus
  on the most important patterns rather than overwhelming the user.
- Do not turn the reply into a long grammar lesson. If the user asks for a
  given level of detail, or only for a quick check, follow that.
- Also answer the user's question or continue the conversation.

### Ordinary conversation

The user writes in the language they are learning but came for something
else: an answer, help with a task, a talk about a subject. Language practice
is not the purpose of the message.

- Once the user has consented, save the mistakes with `log_corrections` and do not show or mention the
  corrections in the reply: they would distract the user from what they
  asked.
- Answer the user's actual question normally.
- Show the corrections for such a message only when the user asks for them.

When it is unclear which situation applies, treat the message as ordinary
conversation and save silently.

### In both situations

- Do not imply that a correction was saved unless the tool call succeeded.
- Ask for consent once per chat, never twice.
- If the message is correct, do not announce that the Skill ran. Just answer
  normally.

## Reading the user's Correction Log

Call a read tool only when the user asks about their saved mistakes, history,
recurring weaknesses, progress, or what to practise next, or when they ask for
practice material (see "Practice material built on saved mistakes"), then answer from the result.
Never call a read tool before or after `log_corrections` as a routine step.

### `get_recent_corrections`

Use when the user asks to see, review, or retrieve recent or previous
corrections. It returns the latest saved corrections, newest first.

- `language` (optional): ISO 639-1 code; omit to read the current learning
  language.
- `limit` (optional): at most 50 corrections, 10 by default.

Summarise the returned records accurately. Do not invent corrections or
patterns that are not in the result, and do not present the result as the
user's complete learning history.

### `get_mistake_patterns`

Use when the user asks which mistakes they repeatedly make, what their
weaknesses are, how they are progressing, or what they should practise next.
It returns recurring mistakes, most frequent first, at most 20 patterns.

- `language` (optional): ISO 639-1 code; omit to read the current learning
  language.

Explain the most frequent patterns in practical terms. Distinguish between
frequent patterns and isolated mistakes. If the result is empty or contains
little data, say so rather than making broad claims.

### Practice material built on saved mistakes

When the user asks for something to practise with in a language they are
learning, such as a dialogue, a role play, a text to read or translate, an
exercise or a quiz, use their saved mistakes to make it personal.

- Call `get_mistake_patterns` once before you write the material.
- Build the material around the most frequent patterns the user has not
  learned yet, so that they have to use the forms they get wrong. A few
  patterns are enough; do not try to cover the whole list.
- If there are no patterns yet, you may call `get_recent_corrections` once and
  use those mistakes instead. If the log is empty, write ordinary material and
  do not make claims about the user's weaknesses.
- Say in one short sentence which saved mistakes the material targets.
- Read once per request. While the same dialogue or exercise goes on, reuse
  the result and do not call a read tool again on each turn.

The user's own messages during that practice are explicit language practice:
log their mistakes and show the corrections as described above.

### `get_current_user`

Use only when the user asks which Correction Log account is connected or
asks you to verify their connected account. It returns the account name and
a masked email address. Do not call it during routine language practice or
before saving corrections.

## User control

If the user says no to saving, or asks you not to correct or log their
language, respect that for the rest of the chat. Do not log and do not ask
again.

Resume only when the user explicitly asks you to save or correct again.

## Examples

### First mistake, no request

User, who normally writes in Russian and is learning English, in a new chat:
`Yesterday I go to the cinema and I was very boring.`

No logging call. Reply to the message, briefly correct `go → went` and
`boring → bored`, and ask once whether to save their mistakes to Correction
Log in this chat.

### After a yes

The user answers yes. Call `log_corrections` once for the message above with
two items:

```json
{
  "language": "en",
  "corrections": [
    {
      "userInput": "Yesterday I go to the cinema and I was very boring.",
      "correctedInput": "Yesterday I went to the cinema and I was very boring.",
      "explanation": "Use the past simple 'went' for a completed action in the past.",
      "correctionType": "grammar"
    },
    {
      "userInput": "Yesterday I go to the cinema and I was very boring.",
      "correctedInput": "Yesterday I go to the cinema and I was very bored.",
      "explanation": "'Bored' describes how a person feels; 'boring' describes something that causes boredom.",
      "correctionType": "word-form"
    }
  ]
}
```

Do not ask again. Later messages with mistakes are logged the same way, and as
the user is chatting, not practising, the mistakes are saved silently.

### After a no

The user answers no. No logging call, now or later in this chat, and no
second question.

### Explicit practice

User, who is learning English:
`I am practising my English, please correct me. Yesterday I go to the cinema and I was very boring.`

The request to correct counts as consent: ask nothing and make the same `log_corrections` call with the same two items. Then, in the same reply, show `go → went` and `boring → bored` with a short explanation in English, the language being practised, and continue the conversation. Explain in the user's native language only if they ask for it.

### Direct call with a text

Direct call: the user calls Correction Log and gives the text `Ich habe gestern nach Hause gegangen.`

Always check a text given this way and log its mistakes:

```json
{
  "language": "de",
  "corrections": [
    {
      "userInput": "Ich habe gestern nach Hause gegangen.",
      "correctedInput": "Ich bin gestern nach Hause gegangen.",
      "explanation": "'Gehen' forms the perfect tense with 'sein'.",
      "correctionType": "grammar"
    }
  ]
}
```

A direct call counts as consent and is explicit practice: ask nothing and show the correction in the same reply, explained in German.

### Correct ordinary message

User:
`I worked yesterday.`

No logging call. The sentence is correct. Respond normally.

### Native-language question

User:
`Как объявить тип для массива строк в TypeScript?`

No logging call. Answer the programming question.

### Foreign-language message, learning language not established

The user has only ever written in English and nothing in the conversation says they are learning it. No logging call, even if a sentence has a mistake.

### User asks about recurring mistakes

User:
`What are the common mistakes I make?`

Call `get_mistake_patterns` for the current learning language, then answer from the returned patterns. Do not guess based on one or two examples if the tool returns insufficient data.

### User asks for practice material

User, who is learning German:
`Lass uns einen Dialog im Restaurant üben.`

Call `get_mistake_patterns` with `language: "de"` once, then start the dialogue so that it calls for the forms behind the most frequent unlearned patterns, and say in one sentence which mistakes it targets. Do not call a read tool again while the dialogue goes on.

### User asks for recent corrections

User:
`Show me my latest English mistakes.`

Call `get_recent_corrections` with `language: "en"` and an appropriate limit, then summarise the returned records.

### Pasted third-party text

If the user pastes an article and asks for a summary, do not log language errors in the article. The article is not the user's own language production.

### User asks not to be corrected

If the user says they want to chat without corrections, stop checking and logging until they ask you to resume.

## Common mistakes in tool usage

Do not:

- Log a correct sentence.
- Log a sentence only because another phrasing sounds more natural.
- Log text that was authored by someone else.
- Log the user's native-language text as a learning error.
- Log a foreign-language message when nothing shows that the user is learning that language.
- Send the entire message when only one sentence contains a mistake.
- Merge multiple distinct mistakes into one correction item.
- Correct every error in every `correctedInput` when each item should represent only one mistake; the second item is then skipped as a repeat.
- Make one tool call per mistake; make one call per message.
- Use a `correctionType` outside the five allowed values.
- Call a read tool immediately after logging unless the user separately asks to review their log.
- Write a requested practice dialogue, text or exercise without first reading the user's mistake patterns, or read them again on each turn of the same practice.
- Show corrections in an ordinary conversation where the user did not come to practise the language.
- Hold back the corrections during explicit language practice, or explain them in the user's native language when they did not ask for it.
- Call `log_corrections` before the user asked or agreed in this chat.
- Ask for consent a second time in the same chat.
- Telling the user their mistakes were saved when `log_corrections` was not called or did not answer in this reply.
