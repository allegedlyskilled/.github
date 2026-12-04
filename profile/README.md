<h1 align="center">allegedlyskilled</h1>

<p align="center">
  Plugins and skills for Claude Code.
</p>

<p align="center">
  <a href="https://github.com/allegedlyskilled/marketplace">Marketplace</a> ·
  <a href="https://github.com/allegedlyskilled/.github/blob/main/CONTRIBUTING.md">Contributing</a> ·
  GPL-3.0
</p>

---

### Install

Add the marketplace once, then install what you want:

```
/plugin marketplace add allegedlyskilled/marketplace
/plugin install seo-ultra@allegedlyskilled
```

---

### [seo-ultra](https://github.com/allegedlyskilled/seo-ultra)

**Makes what you build findable.** It writes the search decisions into `SEO.md` before touching titles or schema, then checks the HTML as it's actually served. It catches what agents miss by reading only the source: a staging `noindex` that shipped, canonicals on the wrong host, a single-page app whose served HTML is empty. It refuses to invent reviews or ranking promises.

`/plugin install seo-ultra@allegedlyskilled`

### [human-style](https://github.com/allegedlyskilled/human-style)

**Makes agent-written work read like yours.** It copies the repo's own commit and PR history, drops tool attribution and template PR bodies, and cuts narrating comments. Where a project requires AI disclosure, it follows the project's policy.

`/plugin install human-style@allegedlyskilled`

### [gitsight](https://github.com/allegedlyskilled/gitsight)

**Git source control inside Claude Code.** A `/git` pane with repos, changes, diff and graph, plus a band above the prompt showing the current branch.

`/plugin install gitsight@allegedlyskilled`

---

<sub>Each skill ships with evals in the <code>claude plugin eval</code> layout, so you can check it does what it says before you trust it.</sub>
