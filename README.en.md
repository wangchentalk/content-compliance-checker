# Content Compliance Checker

[![version](https://img.shields.io/badge/version-v1.0.0-blue)](https://github.com/wangchentalk/content-compliance-checker/releases) [![license](https://img.shields.io/badge/license-Attribution-green)](./README.en.md)

> Scan draft content for platform red lines that could trigger throttling, downranking, or bans, and get actionable replacement suggestions. Built for creators publishing on Douyin, Xiaohongshu, Channels, WeChat Official Accounts, and Bilibili.

[中文](./README.md)

## What it is

Content Compliance Checker is a skill that runs inside an AI Agent. Its core job is to scan your draft copy, script, subtitles, or titles before publishing, surface platform red lines you may have tripped over, and tell you where the problem is, how dangerous it is, and how to fix it.

It is built for creators without a compliance background. You do not need to study each platform's community guidelines. Paste your draft and say "check this for throttling risks", and you get a scannable health report.

Its standout value is catching landmines before launch. Many accounts lose traffic overnight because of one or two income-promise words, absolute claims, or off-platform引流 phrases that could have been caught beforehand.

## Core capabilities

The skill has four review dimensions, usable alone or combined.

| Dimension | Name | When to use | Trigger example |
| --- | --- | --- | --- |
| 1 | Platform red-line detection | Any draft, across five platforms | "Check this for throttling risks" |
| 2 | Income-promise & exaggeration | AI side-hustle, tool reviews, paid courses | "Any risk posting this on Douyin?" |
| 3 | Multi-platform fit | Specified platform, or one draft for many | "What should I watch for on Xiaohongshu?" |
| 4 | Wang Chen writing-rules audit | Chinese text that should follow personal style rules | "Also audit against my style rules" |

Dimensions 1 and 2 are on by default; dimension 3 activates when a platform is named; dimension 4 activates on request.

## Three steps to start

### Step 1 Install

Option 1: One-click link install (recommended)
Send the line below to your Agent software. No manual steps needed (use the copy button on the code block):

```
Install this Skill https://github.com/wangchentalk/content-compliance-checker
```

Hand it to your Agent software and simply wait for it to install automatically.

Option 2: Zip upload install
Download `content-compliance-checker.zip` from the Releases page. In your Agent software, open the skill marketplace or add-skill entry and import the local zip directly. This works for any Agent that supports local zip import.

### Step 2 State your need

Paste your content and describe what you want:

- "Check this script for throttling risks."
- "Any risk posting this on Douyin? Focus on income promises."
- "What should I watch for on Xiaohongshu?"
- "Also audit against my style rules: no em-dashes, add sources."

### Step 3 Get the report

The skill picks the right dimensions and returns a structured health report. You do not need to know the platform rules; the report itself is your edit checklist.

## Dimension details

### Dimension 1 Platform red-line detection

Checks against universal red-line categories: absolute/superlative claims, fake authority endorsements, fake financial/education/beauty promises, exaggerated medical claims, superstition, false urgency, off-platform引流, and vulgar or policy-violating content. Each hit shows location, category, risk level, and a replacement.

### Dimension 2 Income-promise & exaggeration

Scans for income-promise seed words (side hustle, monthly income, lie-flat earnings, guaranteed payoff, AI side hustle, get-rich, etc.). These are heavily enforced on platforms like Douyin: light cases get throttled, severe cases banned. Rewrite or remove unconditionally.

### Dimension 3 Multi-platform fit

Gives platform-specific notes: Xiaohongshu cracks down on competitor bashing and fake reviews; Douyin catches live-spoken words via ASR in real time; Channels is strict on price and authority wording and fake news-style pitches. Also reminds you of 2026 mandatory AI-content labeling rules.

### Dimension 4 Wang Chen writing-rules audit

Applies the personal style rules: no em-dashes, no flip formulations, dialectical framing, source citations, restrained emoji and empty slogans.

## Brand

This skill belongs to the personal IP "AI·王陈说" (AI·Wang Chen Shuo).

- Brand: AI·王陈说
- Site: https://wangchenai.com

Principle: the brand is added only when you explicitly ask, or when the report is clearly for public release. It is never forced into every report.

## File structure

```
content-compliance-checker/
├── SKILL.md                # Main skill file: dimension rules and flow
├── references/
│   ├── redlines.md         # Platform red lines, income-promise seeds, per-platform diffs, 2026 rules (with sources)
│   ├── style-rules.md      # Wang Chen writing rules (dimension 4)
│   └── examples.md         # Two before/after health-report samples
├── README.md               # Chinese docs (default)
└── README.en.md            # English docs
```

## License

Free to use and modify. If redistributed or remixed, keep the original author attribution (AI·王陈说).

## Contributing

Suggestions and improvements are welcome.

- Open an Issue with questions or ideas.
- Open a Pull Request to change SKILL.md or the samples.
- Keep the Chinese README as the default and sync README.en.md on changes.
