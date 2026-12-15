# AI Observatory Animation

[🇺🇸 English](README.md) | [🇨🇳 中文说明](README.zh-CN.md)

**Turn one AI research question into a Mandarin animated scene, with a source behind every factual line.**

[AI Observatory on Bilibili](https://space.bilibili.com/1657848318) · [Read the skill](SKILL.md) · [Watch the cold open on paper](#cold-open) · [See the worked example](references/example.md)

## Cold open

> **Host A:** I say 5%, you say 20%. So you're the pessimist?
>
> **Host B:** You said extinction by 2035. I said permanent loss of control by 2100.
>
> **Producer, off mic:** Can we put the question on screen before we put the percentage on screen?

*Fictional dialogue and numbers, inspired by an AI Observatory episode on P(doom).*

## What you get

| Output | Use it to |
| --- | --- |
| Two cover and opening pairs | Choose a hook and check that the first exchange delivers on it. |
| Claim-to-source ledger | Track the primary source, locator, qualifier, and verification status for each claim. |
| Scene manifest | Hand off stable line IDs, dialogue, subtitles, visuals, and source references. |
| Review checklist | Catch unsupported claims, awkward Mandarin, and illegible mobile graphics before publishing. |

## Quick start

Load the `ai-observatory-animation` folder in an Agent Skills-compatible client, or paste [SKILL.md](SKILL.md) into your assistant of choice. Give it a primary source, an audience, and a target duration. Start with one scene.

```text
Use the AI Observatory Animation skill. Turn the source below into a
45-second Mandarin pilot for viewers who follow AI news but don't read papers.
Give me two cover/opening pairs, a claim ledger, and one scene for two speakers.
Mark anything you can't verify. Leave audio and timing fields blank.
Source: <paste a paper, report, or excerpt>
```

## From paper to preview

```mermaid
flowchart LR
    A["One question"] --> B["Source + qualifier"]
    B --> C["Cover + cold open"]
    C --> D["Dialogue + visual cues"]
    D --> E["Human review"]
```

Read the dialogue aloud before doing any animation. Once you have picked the recordings, use their actual durations for subtitles and scene timing. Stable line IDs let you replace one bad take without rerecording the whole episode.

## About the series

This skill accompanies the long-animation chapter in the SPAR handbook on Chinese-language AI safety content. It follows the workflow used to make **AI Observatory (AI观察室)**.

## Limits

This repository provides instructions and a newly written example. It does not render, fact-check without sources, or publish videos. It contains no original episode scripts, character art, or voice assets.
