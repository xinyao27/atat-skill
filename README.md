# AtAt skills

Give Claude Code, Codex, Antigravity, and other Mac agents eyes and hands through [AtAt](https://atatapp.com/): capture a window, area, or scrolling page, read clipboard history and Finder selections, share a local Git Memory repo, and film app demos.

This repository packages AtAt's CLI, Memory, and extension-authoring skills as a plugin for Claude Code, Codex, and Antigravity. The local ZIP is only an archive and does not imply eligibility for any external directory.

## Install

The installer lets you choose skills, agents, and scope:

```bash
npx skills add xinyao27/atat-skill
```

Claude Code plugin:

```bash
claude plugin marketplace add xinyao27/atat-skill
claude plugin install atat@atat
```

Codex plugin:

```bash
codex plugin marketplace add xinyao27/atat-skill
codex plugin add atat@atat
```

Antigravity plugin:

```bash
agy plugin install https://github.com/xinyao27/atat-skill
```

Sources: atat and atat-memory are maintained in AtAt; atat-extension is maintained in atat-extensions. Generated with pnpm publish:skill.

- Website: https://atatapp.com/
- CLI & Agent Skills docs: https://atatapp.com/cli
- Download AtAt for Mac: https://atatapp.com/download
- Guide: [How to send a screenshot to Claude Code on Mac](https://atatapp.com/blog/send-screenshot-to-claude-code-mac)
- Machine-readable docs: https://atatapp.com/llms.txt
