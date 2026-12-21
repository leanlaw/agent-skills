# LeanLaw agent skills

Agent skills for law firms that use [LeanLaw](https://leanlaw.co). Each skill teaches an AI agent
(Claude, GitHub Copilot, or any agent that supports the open skills format) one piece of your firm's
billing workflow and does the work through your LeanLaw account.

These skills don't include a LeanLaw login of their own. They need the **LeanLaw MCP connector**,
which gives an agent access to your firm's clients, matters, time and invoices using the permissions
you approve. See [platform.leanlaw.co/agents](https://platform.leanlaw.co/agents) to set it up.

## Skills

| Skill | What it does | Status |
|---|---|---|
| `leanlaw-onboard-client` | Takes a new client from a signed engagement letter to a billable matter: reads the letter, checks every party for conflicts against the firm's clients and matters, then, after you confirm a full read-back, creates the client, the matter and the fee arrangement, including fixed-fee installment schedules | Available |
| `leanlaw-weekly-dashboard` | Sends each timekeeper a weekly billable hours report: hours and value for the week, month to date and year to date, their top five matters, and progress against a monthly goal, delivered Monday morning by email through LeanLaw's `send_report_email` tool, or through the agent's Gmail, Slack or Teams connector. Read-only; built to run as a weekly scheduled task | Available |
| `leanlaw-missing-time-review` | Compares your calendar, sent email, and Slack or Teams messages with the time already logged, works out the client and matter for anything missing, and drafts the missing entries for you to review. Checks today, yesterday, this week or last week depending on when you run it, matches meetings and email to clients by attendee and contact email, and creates only the entries you approve | Available |
| `leanlaw-subscription-overage` | Bills a subscription client's hours beyond the month's included hours at each attorney's own rate, before the monthly invoice is drafted. Asks how the firm counts hours against the included hours (lowest rate first or earliest first), orders the time that way using each entry's saved hourly rate, splits the entry that crosses the line, shows you the overage by attorney, and converts only the entries you approve to billable | Available |

## How they work with your data

- **Nothing is written without your confirmation.** Before a skill creates a client, a matter, a
  fixed fee or a time entry, it shows you exactly what it will create and waits for your yes.
- **The connector's permissions still apply.** A skill can only do what you allowed when you
  authorized the connector, and the connector acts as you, with your role in LeanLaw. Your firm
  sets your AI access to Off, Read, or Read and change, and data your LeanLaw role doesn't show
  you, such as rates or other people's time, is left out. Each skill checks this first and tells
  you what it can still do.
- **Skills say what they can't do.** When a task needs something the connector doesn't offer, such
  as trust deposits, the skill tells you to do it in
  [LeanLaw](https://myleanlaw.co) instead of guessing.

## Installing

First, connect the LeanLaw MCP connector to your agent. Instructions are at
[platform.leanlaw.co/agents](https://platform.leanlaw.co/agents).

### Claude Code

```
/plugin marketplace add leanlaw/agent-skills
/plugin install leanlaw@leanlaw-agent-skills
```

### Claude (claude.ai and the desktop app)

Download a skill's folder from `plugins/leanlaw/skills/`, zip it, and upload it under
**Settings → Capabilities → Skills**.

### Other agents

Each skill is a folder with a `SKILL.md` file that follows the open agent skills format. Copy the
folder to wherever your agent loads skills from, for example `.github/skills/` for GitHub Copilot.

## Support

Questions or feedback: email support@myleanlaw.com.
