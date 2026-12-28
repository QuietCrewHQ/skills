# QuietCrew for Claude Code

Hire, set up and run your [QuietCrew](https://quietcrew.io) crews from Claude Code.

## Add it

In the Claude app, QuietCrew's "Add QuietCrew" button opens this plugin: press **Add marketplace**, then **Install**.

In a terminal:

```bash
claude plugin marketplace add QuietCrewHQ/skills
```

```bash
claude plugin install quietcrew@quietcrew
```

The first time Claude uses it, you sign in to QuietCrew in your browser: pick your account and press Allow.

## What it adds

- The QuietCrew tools (`https://app.quietcrew.io/mcp`): hiring a crew, setting it up, talking to your employees,
  answering what they ask, and reading what they did.
- A skill that tells Claude what QuietCrew is and where to start.
- `/quietcrew:setup`, which hires a crew and sets it up in the chat, step by step.

Keys and passwords never go through Claude: when a crew needs one, Claude gives you a link to QuietCrew's Vault.

## License

[MIT](LICENSE). It covers the files in this repository, not the QuietCrew service or its name and logo.
