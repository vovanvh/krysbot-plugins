# Krysbot plugins

Plugin bundles and skills for the Krysbot language-learning apps. Each plugin folder is a Claude plugin, and its
`skills/<plugin>/` folder is the matching skill for Gemini. The files are generated from the app sources, so please
open an issue instead of a pull request.

## Plugins

- **Correction Log** (`correction-log/`, available): keeps the mistakes you make while you practise a language you
  are learning, each with the corrected sentence, a short explanation and its type. MCP server:
  `https://api.krysbot.com/mcp/correction-log`. Website: https://correction-log.krysbot.com.
- **Summary App** (`summary-app/`, available): summarises YouTube videos and web pages and saves them to your
  library when you ask. MCP server: `https://api.krysbot.com/mcp/summary-app`. Website: https://summary-app.krysbot.com.

Each plugin folder holds:

```
<plugin>/
├── .claude-plugin/plugin.json   Claude plugin manifest
├── .mcp.json                    the plugin's MCP server
├── README.md                    what the plugin does and which data it keeps
└── skills/<plugin>/SKILL.md     the skill (Claude and Gemini)
```

The root `.claude-plugin/marketplace.json` lists every plugin folder, so the repository is also a Claude plugin
marketplace named `krysbot-plugins`.

## Links

- Repository: https://github.com/vovanvh/krysbot-plugins
- Correction Log folder: https://github.com/vovanvh/krysbot-plugins/tree/main/correction-log
- Correction Log skill (raw): https://raw.githubusercontent.com/vovanvh/krysbot-plugins/main/correction-log/skills/correction-log/SKILL.md
- Summary App folder: https://github.com/vovanvh/krysbot-plugins/tree/main/summary-app
- Summary App skill (raw): https://raw.githubusercontent.com/vovanvh/krysbot-plugins/main/summary-app/skills/summary-app/SKILL.md

The link scheme is the same for every plugin:

- Folder: `https://github.com/vovanvh/krysbot-plugins/tree/main/<plugin>`
- Skill (raw): `https://raw.githubusercontent.com/vovanvh/krysbot-plugins/main/<plugin>/skills/<plugin>/SKILL.md`

## Claude

- Claude apps (web, Desktop): Customize → Plugins → Add → Upload plugin, then pick a ZIP of the plugin folder, for
  example `correction-log/` zipped with the folder at its root.
- Sign in with your account for that app when Claude connects the MCP server.
- Claude Code from a local copy of this repository: `/plugin marketplace add ./<path-to-this-repo>`, then
  `/plugin install correction-log@krysbot-plugins` or `/plugin install summary-app@krysbot-plugins`.
- Claude Code from GitHub: `/plugin marketplace add vovanvh/krysbot-plugins`, then `/plugin install correction-log@krysbot-plugins`
  or `/plugin install summary-app@krysbot-plugins`.

## Gemini

- Connectors: add a custom MCP server with the plugin's MCP server URL, for example `https://api.krysbot.com/mcp/correction-log`,
  and sign in with your account for that app.
- Skills: upload the folder `<plugin>/skills/<plugin>/`, for example `correction-log/skills/correction-log/`.
- The skill files as raw links: https://raw.githubusercontent.com/vovanvh/krysbot-plugins/main/correction-log/skills/correction-log/SKILL.md and
  https://raw.githubusercontent.com/vovanvh/krysbot-plugins/main/summary-app/skills/summary-app/SKILL.md

## License

MIT, see [LICENSE](LICENSE).
