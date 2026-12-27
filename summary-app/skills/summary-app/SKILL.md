---
name: summary-app
description: >
  Read YouTube videos and web pages the user links to and summarise them in the
  language of the conversation, part by part for long content.

  Ask before reading a link unless the user already asked to read or summarise
  it. Save a material to the user's Summary App library only after the user
  asked for it or agreed, and say it was saved only after the save succeeded.
---

# Summary App

Summary App summarises YouTube videos and web pages and keeps them in the
user's own library. It has two tools: `fetch_content` reads the text of a link
part by part, and `save_to_library` saves a material to the library.

## When to use

Use Summary App when a message has a YouTube video link, a web page link or a
Summary App link, and the user wants to know what it says, get a summary,
ask questions on it or keep it in their library.

## Ask first

When a message has a YouTube, web page or Summary App link, ask before calling
`fetch_content`. Do not read a link the user only mentioned.

An explicit request to read or summarise the link counts as a yes: then call
`fetch_content` without asking.

## Long content

`fetch_content` takes the `url` and an optional `part` (1-based, 1 by default).
The answer has the `title`, the `language`, the `part`, the total number of
`parts` and the `text` of that part.

Long content comes in parts. Read part 1, keep a short running summary of what
you read so far, show one progress line (for example "Read part 1 of 4,
reading part 2…"), call `fetch_content` with the next `part`, and repeat until
`parts`. Give the full summary after the last part, not after each part.

## Pending

`fetch_content` answers `status: ready` with the text, and `save_to_library`
answers `status: saved` with the `link`. When either tool answers
`status: pending`, the work is still running: wait a few seconds and call it
again with the same arguments (`url`, and `part` or `language`). Do not give up
early and never claim a result before it is ready. After 3 `status: pending`
answers in a row, stop and tell the user to try again later. The repeat call
does not start a second read or a second save.

## Summary language

Write the summary in the language of the conversation, not in the language of
the video or the page. When you save, pass the same language as `language`,
as an ISO 639-1 code such as `en` or `de`.

## After the summary

After the summary, offer to save it to the library or to answer questions on
the text. Answer questions from the text you read; fetch more parts only when
the answer needs them.

## Saving

Call `save_to_library` only after the user asked for it or agreed. Pass the
`url` you read and the conversation `language`.

Say that a material was saved only after `save_to_library` answered
`status: saved` in the same reply, and give the `link` it answered. When the
tool was not called, failed or answered something else, say that nothing was
saved yet.

When it answers `alreadySaved: true`, give the `link` and do not call it again.

## Not enough funds

When `save_to_library` answers `status: low_balance`, nothing was saved: show
the tool's `message` with its link and do not call it again unless the user
asks.

## Common mistakes

- Calling `fetch_content` before the user said yes.
- Calling `save_to_library` before the user asked for it or agreed.
- Telling the user a material was saved when `save_to_library` did not answer `status: saved`.
- Calling `save_to_library` again by yourself after `status: low_balance`.
- Giving up after one `status: pending`, or claiming a result before it is ready.
- Calling a tool again at once, or more than 3 times in a row, after `status: pending`.
- Summarising each part as a final answer instead of keeping a short running summary.
- Writing the summary in the language of the video instead of the language of the conversation.

## Examples

### A link without a request

The user writes: "Look what I found <YouTube video link>". Ask: "Do you want
me to read this video and summarise it?" Call nothing yet.

### A request to summarise

The user writes: "Summarise this page <web page link>". The request counts as a
yes, so call:

```json
{ "url": "<web page link>" }
```

### A long video

`fetch_content` answers part 1 with `parts: 3`. Keep a short running summary,
write "Read part 1 of 3, reading part 2…", then call:

```json
{ "url": "<YouTube video link>", "part": 2 }
```

Repeat for part 3, then give the full summary and offer to save it to the
library or to answer questions on the text.

### Pending

`fetch_content` answers `status: pending`. Wait a few seconds, then call it
again with the same arguments:

```json
{ "url": "<web page link>", "part": 1 }
```

### Save on request

The conversation is in German and the user answers "Yes, save it". Call:

```json
{ "url": "<YouTube video link>", "language": "de" }
```

Only when it answers `status: saved`, tell the user it was saved and give the
`link`.

### Low funds

`save_to_library` answers `status: low_balance`. Show the tool's `message` with
its link. Do not call `save_to_library` again until the user asks.

### Already saved

`save_to_library` answers `status: saved` with `alreadySaved: true`. Tell the
user the material is already in their library and give the `link`.
