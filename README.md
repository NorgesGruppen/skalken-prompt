# Build Your Own Skalken (`skalken-prompt`)

<img src="./images/skalken.png" alt="Skalken – The Leader of the Pull Request" width="480" />

One self-contained specification prompt that describes everything **Skalken** does as a stateful, evidence-based AI pull request reviewer — completely agnostic to your Git forge, cloud provider, database, and AI model vendor.

Companion repository to the NDC AI 2026 talk:
**AI Code Review That Remembers: Building Skalken for Real Teams** — Andreas Schjønhaug

## What Is Inside

- **[`PROMPT.md`](./PROMPT.md)** — The complete build specification. Give it directly to your coding agent (Claude Code, Codex, Cursor, GitHub Copilot, etc.) to build a Skalken-style PR reviewer tailored to your own infrastructure.
- **[`slides.pdf`](./slides.pdf)** — Slides from the NDC AI 2026 talk (*AI Code Review That Remembers: Building Skalken for Real Teams*).

## The Three Patterns

1. **Pin the revision** — Tie every review to the exact `{ revision, sourceCommit, targetCommit }`, handle default-branch moves via local read-only merges, and re-verify before publishing so stale reviews stay completely silent.
2. **Own the memory** — Keep open findings and audit history in your own durable store, feed them to a stateless model on every run, read all review threads live across files, and resolve objections only on concrete code or reply evidence.
3. **Earn the vote** — Approve only when coverage is complete and no blocking objections remain. Run independent finding verification to cut noise, withdraw approval whenever the code or target moves, and always stay an optional reviewer under your team's existing merge policies.

## How to Use It

1. Create an empty repository (or open the service where you want the reviewer to live).
2. Hand [`PROMPT.md`](./PROMPT.md) to your coding agent with your chosen stack:

```text
Read PROMPT.md and implement the AI pull request reviewer for our stack:
- Bot name: <your-bot-name>
- Git forge: <GitHub / GitLab / Azure DevOps / Bitbucket / Gitea>
- Language & runtime: <TypeScript (Node.js) / Python / Go / C# / ...>
- State & lock store: <PostgreSQL / SQLite / DynamoDB / Redis / Table Storage / ...>
- AI provider & model(s): <Anthropic / OpenAI / Gemini / Bedrock / Foundry / local>
- Comment language: <English / Norwegian / ...>
- Optional features to enable now: <finding verification, repo lookups, CI gate, dual-model>

Start by proposing the repository layout and adapter interfaces, then implement incrementally with the full regression test suite from Section 9.
```

## License

[MIT](./LICENSE)
