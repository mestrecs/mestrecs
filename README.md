### Hi, I'm Rodrigo

I run a construction company in Curitiba, Brazil, and I build **[CYOU](https://www.cyou.com.br/preview)**, the platform that runs it: finance, job sites, purchasing, invoices and a WhatsApp agent the whole team talks to.

I don't type most of the code. Several AI coding chats (Claude Code, Codex, Gemini CLI) work on the same repo at the same time, and I built the guardrails that keep them from stepping on each other.

#### What I open-sourced

**[mestrecs/skills](https://github.com/mestrecs/skills)**: five Agent Skills for running many AI coding chats on one repo without collisions. A worktree per chat, one test queue, a PR per task, review by a different model, a merge queue, and a sweep that cleans up stale worktrees, branches and PRs.

<img src="demo-chats-paralelos.gif" alt="Three AI chats working on one repo in parallel, each in its own worktree, merged one at a time" width="720">

#### From my own repo

- **358 PRs merged in 30 days**, all through this workflow
- Search work goes to the cheap model: the same 127-file answer cost about **9x less** on Haiku than on Sonnet (one measured run)
- Reviews stop at 3 rounds, so the debate between models always ends

#### Find me

Reddit [u/rodrigues_92](https://www.reddit.com/user/rodrigues_92) · [cyou.com.br](https://www.cyou.com.br/preview)
