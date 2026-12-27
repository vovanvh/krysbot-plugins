# Summary App

Summary App reads the YouTube videos and web pages you link to and summarises them in the language of your
conversation. Long videos and pages are read part by part with a short progress line, so you can read the full
summary, ask follow-up questions and keep the materials you want in your library.

The plugin bundles the Summary App skill, which tells the assistant when to read a link and when to save a material,
and connects the Summary App server at `https://api.krysbot.com/mcp/summary-app`. Sign in with your Summary App
account when you connect it.

## Use it

- Paste a YouTube video link or a web page link and ask for a summary.
- If you only mention a link, it asks before reading it.
- Long videos and pages are read part by part, and the full summary comes after the last part in the language of your
  conversation.
- After the summary, ask follow-up questions on the text or ask to save the video or page to your library.
- A video or page is saved with its summary only when you ask for it, and you get a link to the saved material.

## Data

- Only the link you ask to read or save is sent to `api.krysbot.com`, never the rest of your conversation.
- Reading a link fetches the video captions or page text to build the summary; nothing is saved to your library
  unless you ask.
- When you ask to save a material, the link and the summary language are stored in your Summary App library.
- Your library is also on the Summary App website: https://summary-app.krysbot.com. Privacy policy:
  https://summary-app.krysbot.com/privacy.
