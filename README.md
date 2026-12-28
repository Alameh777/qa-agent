# qa-agent

**A QA agent for Claude Code that tries to break your project, fixes what broke, and explains what it learned.**

[![License: MIT](https://img.shields.io/badge/license-MIT-0b6b4f)](LICENSE) [![Stars](https://img.shields.io/github/stars/Alameh777/qa-agent?color=0b6b4f)](https://github.com/Alameh777/qa-agent/stargazers)

![qa-agent](assets/banner.svg)

Most AI test runs end with a list of problems and leave the rest to you. This agent works through the list.

It uses your project like a customer, an attacker and a crowd. For each problem it writes down the exact file and lines, fixes the cause, repeats the test that failed, and explains what happened so that you can avoid it next time.

## Install

One file, no dependencies. This makes the agent available in all your projects.

**Mac or Linux**

```bash
mkdir -p ~/.claude/agents && curl -fsSL https://raw.githubusercontent.com/Alameh777/qa-agent/main/agents/qa.md -o ~/.claude/agents/qa.md
```

**Windows (PowerShell)**

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\agents" | Out-Null; Invoke-WebRequest https://raw.githubusercontent.com/Alameh777/qa-agent/main/agents/qa.md -OutFile "$HOME\.claude\agents\qa.md" -UseBasicParsing
```

Then start a new Claude Code session. If you already have an agent file called `qa.md`, rename yours first, because this replaces it.

<details>
<summary>Other ways to install</summary>

**As a plugin**

```bash
claude plugin marketplace add Alameh777/qa-agent
claude plugin install qa-agent@qa-agent
```

**For one project only:** put [`agents/qa.md`](agents/qa.md) in `.claude/agents/` inside that project.

</details>

## Use

Ask for it by name:

```text
Use the qa agent to check the whole project. I expect 5,000 users.

Use the qa agent to test only security.

Use the qa agent to check what changed since the last commit.
```

## What makes it different

- **Finds, fixes, retests:** a problem counts as solved only when the test that failed now passes.
- **Every feature, every role:** real clicks in a browser, checked against the database.
- **Security in 15 topics:** it tries real attacks on your local copy, as a visitor, a user, another company and an admin.
- **Heavy use:** normal load, step-by-step increase, sudden rush and long runs, with results before and after each fix.
- **Responsive design:** eight screen widths, in Arabic and English.
- **A report you can learn from:** what was wrong, where, why it happened, how it was solved, and how to spot it next time.
- **Fixes you can undo:** in a Git project, it works on a separate branch with one commit per problem, and never pushes.

## How it works

1. **Prepare.** Starts the project in Docker and lists every page, button, route, role and port.
2. **Test.** Features, security, screen sizes and languages, speed and heavy use.
3. **Fix.** One problem at a time: record, find the cause, fix, retest, protect with an automated test.
4. **Final round.** Rebuilds from scratch and repeats the checklist, because late fixes can break earlier work.
5. **Report.** A clear "ready" or "not ready", with everything in `docs/qa-report.md`.

## What it writes for each problem

| Part | What you get |
| --- | --- |
| What was wrong | In plain words, with what could have happened to your users |
| Where | Folder, file, and from which line to which line, before and after the fix |
| Why it happened | The cause, not only the symptom |
| How it was solved | What changed, and why that way |
| How it was tested | The result before and after |
| The lesson | How to recognize or avoid it next time |

## Works best as a team

Each agent works alone, but they are made to follow each other:

| Step | Agent | Job |
| --- | --- | --- |
| 1 | [frontend](https://github.com/Alameh777/frontend-agent) | Designs and builds the pages, and sets up Docker for them |
| 2 | [backend](https://github.com/Alameh777/backend-agent) | Studies the front end, shows a plan, then builds everything behind it |
| 3 | **qa** (this one) | Tests the whole project, fixes the problems and writes the report |

**Want all three?** Install them with one command from [AI Agents Full Team](https://github.com/Alameh777/ai-agents-full-team).

## Make it yours

The whole agent is one readable file: [`agents/qa.md`](agents/qa.md). It expects many users, Docker, and content in Arabic and English. If that does not match your work, change "What you work on" and the targets under "Speed and heavy use".

## Good to know

- Use it only on projects that you own or have permission to test. It tests a local copy, never a live site without your clear agreement.
- No test can prove that a system is "100% secure". For sensitive data, get a professional security review before launch.
- Load tests on your computer show what is slow and what improved. A real server will give different numbers.
- A full run is long and uses a lot of your Claude plan. For small changes, ask it to check only what changed.
- This is a new project. If something goes wrong, [open an issue](https://github.com/Alameh777/qa-agent/issues) and say what you asked for and what happened.

## Credits

Created by [Alameh](https://github.com/Alameh777), built with Claude.

The security checklist is rewritten and combined from [security-audit-skill](https://github.com/cloudflare/security-audit-skill) by Cloudflare (MIT) and [security-best-practices](https://github.com/openai/skills/tree/main/skills/.curated/security-best-practices) from openai/skills (Apache 2.0, copy in [`LICENSES`](LICENSES/Apache-2.0.txt)). Neither company is involved in or endorses this project.

## License

[MIT](LICENSE). Adapted parts keep their original licenses, which are noted at the bottom of the agent file.

If this agent helps you, a star helps other people find it.
