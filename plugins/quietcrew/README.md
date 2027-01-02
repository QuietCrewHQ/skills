# QuietCrew

Hire, set up and run a crew of AI employees from Claude Code.

[QuietCrew](https://quietcrew.io) gives a small team AI employees: Claude agents that each have a computer of their own,
files, a browser and a schedule. They work alone or in a crew with a lead, such as an SEO crew, and ask you when they
need a yes, a key or a sign-in. With this plugin you do all of that from the chat you are already in.

You need a QuietCrew account, which is a paid service ([pricing](https://quietcrew.io/pricing/)), and a Claude
subscription for the employees to work with.

## Add it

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

## Try it

- `/quietcrew:setup SEO` hires a crew and sets it up with you, one step at a time.
- `/quietcrew:setup someone to find Reddit threads for us` does the same for one employee: say the job instead of
  a crew.
- "What does my crew need from me?" lists the questions and approvals waiting for you.
- "Ask Sam for this week's plan" sends a message to an employee and reads the answer.

The first time, your browser opens so you can sign in to QuietCrew: pick your account and press Allow.

## What is in it

- A connection to QuietCrew's server, `https://app.quietcrew.io/mcp`.
- A skill that tells Claude what QuietCrew is and where to start.
- The command `/quietcrew:setup`, which hires a crew or an employee and sets them up in the chat, step by step.

What `/quietcrew:setup` covers:

- For a crew, it hires the crew, tells it about your business, signs each computer in to Claude with you, then starts
  the week and tells you what the lead asks.
- For one employee, it hires them, hands over the job, signs their computer in to Claude with you, then tells you what
  they ask.

It runs no scripts or hooks on your computer.

## What it sends

Claude sends QuietCrew what a tool needs: your messages to employees, your answers, and the settings you choose. When you
set up a crew, Claude reads the project you are in and sends QuietCrew a page about your business. For one employee, it
sends the job with a few lines about your business. To sign a computer in to Claude, you paste the one-time code from
Claude's sign-in page into the chat, and Claude passes it on. Keys and passwords don't go through the chat: you get a
link to QuietCrew's Vault and type them there.
[Privacy policy](https://quietcrew.io/privacy/).

## If something goes wrong

- **The tools don't appear, or you signed in to the wrong account:** run `/mcp` in Claude Code, choose quietcrew and sign
  in again.
- **You don't know where setup stopped:** run `/quietcrew:setup` again. It carries on from the next step.

## License

[MIT](LICENSE). It covers this plugin, not the QuietCrew service or its name and logo.
