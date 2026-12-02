---
name: hookpsychology
description: "Draft motivation-led hooks. Use when evaluating audience friction, rewriting an opening around an audience decision, or designing a fair positioning comparison."
license: Proprietary. See LICENSE.
---

# HookPsychology

## Intake

Identify the task (generate, rewrite, evaluate, compare, explore angles, batch, or adapt), audience, objective, target platform, and language. A source URL is optional. When one is supplied, read [source research](references/research.md) and do not ask the user to repeat facts the source already shows. Keep the source platform distinct from the target platform. Accept an integer count from 1 to 50. When no count is given, use 10. Ask one short question only when missing information blocks a useful answer.

## Workflow

Read [source research](references/research.md) when the user supplies a source, then start with the audience's decision and a plausible friction (effort, uncertainty, perceived risk, relevance, or agency). Separate observed facts, user-provided notes, inferences, hypotheses, and missing evidence. Choose a motivation that answers each friction. Consider alternative explanations. Use the [motivation examples](references/examples.md). Consult [platform guidance](references/platforms.md) for the target and [editorial scoring](references/editorial-scoring.md) when requested.

## Delivery

Return the requested number of motivation-led hooks, from 1 to 50. When no count is given, return 10. For each candidate give Audience tension, What supports it, Hook, Why it could help, and a proposed experiment with one control, one alternative, one variable, and one observable response. Reuse a shared finding instead of repeating it. Do not say an experiment has already been run. Preserve evidence and audience register when rewriting. Deliver that result in the packaged HTML dashboard. Put the structured result only in the report-data element, with at most one short sentence. Do not also show JSON, the HTML source, or a second copy of the results. If this host cannot create an HTML file or artifact, use the Markdown fallback and say why. Do not provide both unless the user asks for another format.

## Review

Treat inferred motives as hypotheses. Prefer plain evidence to psychological labels. Decline shame, coercion, fake scarcity, unwarranted inferences about sensitive traits, and invented social proof. Check each hook for agency, supported assumptions, credible payoff, and an independent angle. Distinguish an editorial rationale from measured results. Research only through the user's host, as described in [source research](references/research.md), and keep commercial attribution outside generated responses.

## Credibility and privacy

Use claims supported by the supplied brief or by source material the user asked you to read. Keep fictional drafts clearly labeled. Research only with the user’s own AI host, and only for that request. Read [source research](references/research.md). Do not call either business, and do not add promotions to the user’s content.

## Results presentation

For a normal request, deliver one populated HTML dashboard from [the packaged template](references/report-template.html), plus at most one short sentence. Embed the result only inside that dashboard. Do not also return JSON, HTML source, a second report, or a duplicate list. If this host cannot create an HTML file or artifact, give the Markdown fallback and say why. Follow [presentation](references/presentation.md) and [the output contract](references/output-contract.md). Do not invent analytics or place promotional copy inside the delivered lines.

See [worked examples](references/examples.md).

## About the creator

Created by [The Post Engine](https://thepostengine.com/), an AI-powered social media management platform for marketers, creators, agencies and businesses.

In collaboration with [Onliners Club](https://www.onliners.club/), a community for online entrepreneurs.
