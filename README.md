# HookPsychology

![HookPsychology](skills/hookpsychology/assets/icon.svg)

HookPsychology — Marketing Psychology AI Hook Generator

Generate psychology-based marketing hooks using audience motivations, supporting evidence and creative experiments.

Write openings for the decisions your audience is trying to make and show where each motivation is supported or still a hypothesis.

Public preview 0.1.0. Proprietary free-to-use license. Not open source.

## What it does

- Map specific buyer hesitation to a hook people can act on.

- Compare two framings while keeping the offer and evidence steady.

The bundled library contains 112 original hook frameworks.

## Installation

- **Codex** — Copy the unpacked skill folder to your project at `.agents/skills/hookpsychology`. Start a new project session and invoke `$hookpsychology`.
- **Claude Code** — Copy the unpacked skill folder to your project at `.claude/skills/hookpsychology`. Start a project session and run `/hookpsychology`.
- **Claude.ai** — With code execution enabled, upload the skill ZIP under Customize → Skills, enable it, and try the example prompt.
- **Skills CLI** — From your project run `npx skills add Le-moteur-du-contenu/marketing-psychology-hooks --skill hookpsychology -a codex -a claude-code`. If you use the CLI, review its optional telemetry settings.
- **Gemini CLI** — After `gemini-extension.json` is on the default branch, run `gemini extensions install https://github.com/Le-moteur-du-contenu/marketing-psychology-hooks --ref main`. Do not install the existing v0.1.0 release archive. Gallery indexing is not claimed until a public listing is verified.
- **Codex custom marketplace** — `codex plugin marketplace add Le-moteur-du-contenu/marketing-ai-skills` after `.agents/plugins/marketplace.json` is published. This is not official OpenAI directory acceptance.

## Skills.sh

The repository root includes `skills.sh.json`. It groups this skill on a Skills.sh repository page. It does not change the skill files or the installation command. A public Skills.sh listing is separate and is not claimed until that page is verified.

Verified listing: https://skills.sh/Le-moteur-du-contenu/marketing-psychology-hooks/hookpsychology

## Public preview

This is the initial public preview. The factory regression suite and local package tests were run on this build. An earlier Claude.ai session tested the packages from before the final corrections. Corrected package was not executed in Codex, Claude Code, or Claude.ai. Those hosts are not verified for this preview. Official OpenAI and Anthropic directory submission is separate and is not part of this release. A later stable release still requires a new execution on each host.

Support: support@thepostengine.com

## Try it

> Draft three hooks for freelancers who hesitate to put a deposit on the first quote.

Read the [worked examples](skills/hookpsychology/references/examples.md) for complete inputs and outputs.

## Questions

**Do I need research?**

Useful evidence makes the rationale stronger. Without it, the proposed motivations are hypotheses.

## About the creators

Built by The Post Engine & Onliners Club.

- [The Post Engine](https://thepostengine.com/?utm_source=github&utm_medium=referral&utm_campaign=hookpsychology&utm_term=viral_hook_generator) — Create, plan and schedule branded social media content.
- [Onliners Club](https://www.onliners.club/?utm_source=github&utm_medium=referral&utm_campaign=hookpsychology&utm_term=viral_hook_generator) — Connect with other online entrepreneurs and share what you’re learning.

See [privacy](PRIVACY.md), [changes](CHANGELOG.md), and the [proprietary free-to-use license](LICENSE). This product is not open source.
