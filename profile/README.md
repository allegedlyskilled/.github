<p align="center">
  <img src="banner.png" alt="Allegedly Skilled, beside a cartoon hand in a suit sleeve with its fingers crossed under an asterisk" width="100%">
</p>

<h1 align="center">allegedlyskilled</h1>

<p align="center">
  Plugins and skills for Claude Code.
</p>

<p align="center">
  <a href="https://allegedlyskilled.dev">Website</a> ·
  <a href="https://github.com/allegedlyskilled/marketplace">Marketplace</a> ·
  <a href="https://github.com/allegedlyskilled/.github/blob/main/CONTRIBUTING.md">Contributing</a> ·
  GPL-3.0
</p>

---

### <img src="https://raw.githubusercontent.com/allegedlyskilled/gitsight/main/.claude-plugin/icon.svg" alt="" width="32" align="absmiddle"> Start with gitsight

**Git inside Claude Code.** A `/git` pane for changes, history, branches and pull requests, and a band above the prompt with the current branch. You set what Claude may do in each repo (commit, push, force push, rewrite history), and it saves the working tree before every prompt, so you can review what Claude changed and roll it back.

```
/plugin marketplace add allegedlyskilled/marketplace
/plugin install gitsight@allegedlyskilled
```

[See gitsight →](https://github.com/allegedlyskilled/gitsight)

---

### <img src="https://raw.githubusercontent.com/allegedlyskilled/threads/main/.claude-plugin/icon.svg" alt="" width="32" align="absmiddle"> [threads](https://github.com/allegedlyskilled/threads)

**Keeps the main chat free.** The main chat answers quick questions and small fixes itself, and hands longer or parallel work to background threads, so you can ask for the next thing while the last one runs. A `/threads` pane shows what is working, idle and resolved, and you can open a thread and steer it. A thread resolves itself once its report reaches the main chat. Two settings are off by default: Strict keeps all changes in threads, and Worktree per thread gives each thread a git worktree of its own.

`/plugin install threads@allegedlyskilled`

### <img src="https://raw.githubusercontent.com/allegedlyskilled/seo-ultra/main/.claude-plugin/icon.svg" alt="" width="32" align="absmiddle"> [seo-ultra](https://github.com/allegedlyskilled/seo-ultra)

**Makes what you build findable.** It writes the search decisions into `SEO.md` before touching titles or schema, then checks the HTML as it's actually served. It catches what agents miss by reading only the source: a staging `noindex` that shipped, canonicals on the wrong host, a single-page app whose served HTML is empty. It refuses to invent reviews or ranking promises.

`/plugin install seo-ultra@allegedlyskilled`

### <img src="https://raw.githubusercontent.com/allegedlyskilled/human-style/main/.claude-plugin/icon.svg" alt="" width="32" align="absmiddle"> [human-style](https://github.com/allegedlyskilled/human-style)

**Makes agent-written work read like yours.** It copies the repo's own commit and PR history, drops tool attribution and template PR bodies, and cuts narrating comments. Where a project requires AI disclosure, it follows the project's policy.

`/plugin install human-style@allegedlyskilled`

### <img src="https://raw.githubusercontent.com/allegedlyskilled/changelog/main/.claude-plugin/icon.svg" alt="" width="32" align="absmiddle"> [changelog](https://github.com/allegedlyskilled/changelog)

**Keeps the changelog current without being asked.** When a session's work is wrapped up, it writes one entry for everything a user would notice, where the repo records changes: the changelog file, a changesets or towncrier fragment, or the commit subject a release tool reads. On a feature branch with an outdated changelog, it compares the file with the tags and fills in the releases it missed. It commits only when you asked for a commit or the repo's agent instructions allow it.

`/plugin install changelog@allegedlyskilled`

### <img src="https://raw.githubusercontent.com/allegedlyskilled/research/main/.claude-plugin/icon.svg" alt="" width="32" align="absmiddle"> [research](https://github.com/allegedlyskilled/research)

**A wiki of AI research anyone can add to.** The [wiki](https://github.com/allegedlyskilled/research/wiki) keeps topic pages and the reports behind them, and every report says which tool and model produced it and whether its sources were checked. Pages live in the repo and reach the wiki through pull requests. The skill turns research into a report page, checks its sources and opens the pull request, and a hook and a CI check catch broken pages before they merge. The plugin only works inside your own clone or fork of the repo.

`/plugin install research@allegedlyskilled`

### <img src="https://raw.githubusercontent.com/allegedlyskilled/workspaces/main/docs/icon.svg" alt="" width="32" align="absmiddle"> [workspaces](https://github.com/allegedlyskilled/workspaces)

**Keeps related repos together.** `ws` is a command-line tool that groups the git repos you work on together into a workspace: one folder with the clones, their env files, run logs and a `.code-workspace` file for VS Code-family editors. Coding agents get sandboxes, a scratch folder, temp folders that clean themselves up, background runs, and `ws context`, which prints the workspace's repos, running services and its `AGENTS.md` for an agent started inside one of the repos.

`go install github.com/allegedlyskilled/workspaces/cmd/ws@latest`

---

<sub>Each skill ships with evals in the <code>claude plugin eval</code> layout, so you can check it does what it says before you trust it.</sub>
