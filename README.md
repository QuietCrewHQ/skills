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

Or in a Claude Code session, in one line (Claude Code 2.1.275 or later):

```
/plugin install quietcrew --marketplace QuietCrewHQ/skills
```

The first time Claude uses it, you sign in to QuietCrew in your browser: pick your account and press Allow.

## What it adds

- The QuietCrew tools (`https://app.quietcrew.io/mcp`): hiring a crew or an employee, setting them up, talking to your
  employees, answering what they ask, and reading what they did.
- A skill that tells Claude what QuietCrew is and where to start.
- `/quietcrew:setup`, which hires a crew or an employee and sets them up in the chat, step by step.

What `/quietcrew:setup` covers:

- For a crew, it hires the crew, tells it about your business, signs each computer in to Claude with you, then starts
  the week and tells you what the lead asks.
- For one employee, it hires them, hands over the job, signs their computer in to Claude with you, then tells you what
  they ask.

Keys and passwords never go through Claude: when a crew or an employee needs one, Claude gives you a link to
QuietCrew's Vault.

## License

[MIT](LICENSE). It covers the files in this repository, not the QuietCrew service or its name and logo.
