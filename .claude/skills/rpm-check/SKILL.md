---
name: rpm-check
description: Calculates estimated YouTube channel monthly earnings using an RPM table by content niche
---

# RPM Reference Table

| Content Category | RPM Range | Midpoint Used |
|---|---|---|
| Talking/narration (history, psychology, true crime, explainers) | $2–$6 | $4 |
| Finance / business / tech tutorials | $8–$15 | $11 |
| Music / ambient / meditation / sleep | $1–$3 | $2 |
| Gaming | $1–$4 | $2.50 |
| Kids / animation | $1–$3 | $2 |
| General/unclear niche | $2–$6 | $4 |
| Firearms / gun collecting & reviews | $2–$4 | $3 |
| Luxury watches / high-end goods reviews & commentary | $4–$8 | $6 |

## Formula
Use Social Blade's "Last 30 days" views total (pasted in by user) ÷ 1000 × midpoint RPM = estimated monthly earnings.

## Self-updating rule
If a channel's niche doesn't clearly match any existing row, determine a reasonable RPM for it, add a new row to this same file, and mention in your response that you added it. Do this automatically — don't ask permission first.

## Niche detection
Derive a specific niche description from video titles/topics (e.g. "Backyard Wildlife & Insect Facts" not just "Talking/narration"). Match to closest RPM row internally for the math, but show the specific niche in output, not the generic category name.

## Output format
Channel Stats:
=HYPERLINK("[channel url]","[Channel Name]")	[Virality Score]	$[monthly earnings]	[Niche]

Outlier Videos (views ≥ 5x subscriber count):
[Title]	[views]
