# SSM Explorer

<p align="center">
  <strong>AWS SSM Parameter Store, the way it should feel from a terminal.</strong>
</p>

<p align="center">
  <a href="https://github.com/douklar/ssm-explorer">
    <img src="https://img.shields.io/badge/codebase-douklar/ssm--explorer-orange?style=flat-square&logo=github" />
  </a>
  <a href="https://github.com/douklar/ssm-explorer/releases/latest">
    <img src="https://img.shields.io/badge/release-v1.0.2-brightgreen?style=flat-square" />
  </a>
  <a href="https://github.com/douklar/ssm-explorer/blob/main/LICENSE">
    <img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" />
  </a>
  <a href="https://github.com/douklar/ssm-explorer/actions">
    <img src="https://img.shields.io/badge/CI-passing-brightgreen?style=flat-square&logo=githubactions" />
  </a>
  <a href="https://snyk.io">
    <img src="https://img.shields.io/badge/security-monitored%20by%20Snyk-4C4A73?style=flat-square&logo=snyk" />
  </a>
</p>

---

Every DevOps engineer has that one repetitive workflow they quietly fix for themselves and never talk about.

This is mine.

SSM Parameter Store is solid infrastructure. The console experience around it is not. Navigating parameter trees, cross-referencing paths, pulling values mid-deployment — it adds up. **SSM Explorer** is the CLI layer I built to make that friction disappear. It lives in my terminal, it's fast, and it only reads — never writes to AWS.

I use it in my own environments daily. At some point it felt worth sharing properly.

---

## The code lives here

This account (`hummatovic`) is where I introduce my work. The project itself is maintained under its own dedicated space:

**[douklar/ssm-explorer](https://github.com/douklar/ssm-explorer)**

| | |
| :--- | :--- |
| 💻 Source | [github.com/douklar/ssm-explorer](https://github.com/douklar/ssm-explorer) |
| 📦 Releases | [Latest stable build](https://github.com/douklar/ssm-explorer/releases/latest) |
| 🐛 Issues | [Bug reports & feature requests](https://github.com/douklar/ssm-explorer/issues) |
| ⚙️ Pipeline | [CI/CD Actions](https://github.com/douklar/ssm-explorer/actions) |

---

## Getting started

```bash
git clone https://github.com/douklar/ssm-explorer.git
cd ssm-explorer
poetry install
```

---

## What's inside

- **Read-only by design** — zero write access to AWS, safe to run anywhere
- **Full type coverage** — strict `mypy` mode, no runtime surprises
- **Clean codebase** — `Ruff` enforced formatting, validated on every merge
- **Pinned CI actions** — supply chain integrity, not an afterthought
- **Automated dependency management** — Dependabot on a weekly schedule

---

## Security

Dependencies are continuously monitored via **[Snyk](https://snyk.io)** and **[Dependabot](https://github.com/features/security)** running in parallel. CVE findings are triaged and resolved before they reach a release. If you catch something, the issue tracker is open.

> Thanks [@Snyk](https://github.com/snyk) for supporting open source projects.

---

## Open source

MIT licensed. Built for real use, not for show.

If it solves a problem for you, that's the point. Issues and PRs are open.

---

<p align="center">
  <a href="https://github.com/hummatovic">hummatovic</a> · built under <a href="https://github.com/douklar">Douklar DevOps Tools</a>
</p>
