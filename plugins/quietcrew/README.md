# QuietCrew

Hire, set up and run a crew of AI employees from Claude Code.

[QuietCrew](https://quietcrew.io) gives a small team AI employees: Claude agents that each have a computer of their own,
files, a browser and a schedule. They work alone or in a crew with a lead, such as an SEO crew, and ask you when they
need a yes, a key or a sign-in. With this plugin you do all of that from the chat you are already in.

You need a QuietCrew account, which is a paid service ([pricing](https://quietcrew.io/pricing/)), and a Claude
subscription for the employees to work with.

## Add it

In Claude Code:

```
/plugin install quietcrew --marketplace QuietCrewHQ/skills
```

## Try it

- `/quietcrew:setup SEO` hires a crew and sets it up with you, one step at a time.
- "What does my crew need from me?" lists the questions and approvals waiting for you.
- "Ask Sam for this week's plan" sends a message to an employee and reads the answer.

The first time, your browser opens so you can sign in to QuietCrew: pick your account and press Allow.

## What is in it

- A connection to QuietCrew's server, `https://app.quietcrew.io/mcp`.
- A skill that tells Claude what QuietCrew is and where to start.
- The command `/quietcrew:setup`.

It runs no scripts or hooks on your computer.

## What it sends

Claude sends QuietCrew what a tool needs: your messages to employees, your answers, and the settings you choose. When you
set up a crew, Claude reads the project you are in and sends QuietCrew a page about your business. Keys and passwords
don't go through the chat: you get a link to QuietCrew's Vault and type them there.
[Privacy policy](https://quietcrew.io/privacy/).

## If something goes wrong

- **The tools don't appear, or you signed in to the wrong account:** run `/mcp` in Claude Code, choose quietcrew and sign
  in again.
- **You don't know where setup stopped:** run `/quietcrew:setup` again. It carries on from the next step.

## License

[MIT](LICENSE). It covers this plugin, not the QuietCrew service or its name and logo.
