# Audience Switch Audit

A Claude skill that answers the question most competitor audits skip: which of your competitor's audiences would actually jump ship to you, and which ones are a waste of your budget.

## What it does

Most competitor audits stop at "here is their advantage." This one goes further:

- Segments each competitor's audience by **why they buy** (aesthetic, function, trend, value, identity, gift, community), not demographics
- Scores every segment on jump-ship signals vs loyalty signals, with the evidence quoted
- Ranks them: movable now, movable with a trigger, brand royalty (yours and theirs)
- Names the specific trigger that would move each group, like "one bad shipping delay" or "a creator they trust switching"
- For each movable segment, describes the influencer niche, genre and personality to pair with it (never specific names), plus the anti-fits to avoid
- Labels its confidence on every score and says plainly that it infers switching from public signals

## How to use it

Give it your brand and 2 to 3 competitors. Optional: your category and market, plus any reviews or survey data you already have. It pulls public signals (reviews, Reddit threads, TikTok and Instagram comments, "alternative to X" posts), cites a source for every claim, and drops what it cannot source.

## Install

Zip the `audience-switch-audit` folder and upload it in Claude under Settings, Capabilities, Skills. Start with `SKILL.md`.

## Example (illustrative)

A mock run of Owala auditing Stanley might flag Stanley's "bought it for the trend" segment as movable now (trend fatigue; trigger: a creator they follow switching bottles), while gift buyers stay brand royalty you will never win. That example is a shape illustration only. A real run cites actual threads and reviews for every row.

## Honesty

This audit infers switching likelihood from public signals. It does not know what any individual will do. Treat the output as a targeting hypothesis to test, not a fact. Each score carries a confidence label, and the report ends with what would raise it, like your own review data or a small survey.
