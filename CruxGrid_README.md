# CruxGrid

A single-file decision matrix studio. List your options, score them against weighted criteria, and see which one wins, how close the race is, and whether the winner survives if your weights are wrong.

Built for the *Build with Claude* competition. One HTML file. No build step, no backend, no install.

## The problem

Big choices (a job offer, a city, a laptop, what to build first) mix things that can't be compared directly: money, time, stress, growth. Pros and cons lists treat every point as equal. A weighted matrix fixes that, but spreadsheets are slow to set up and never tell you whether the answer is fragile.

## What it does

- **Studio**: pick a topic template (Custom, Career, Grad School, Relocation, Laptop, Startup) or start blank. Add options and deciding factors, set a weight per factor, and score each option from 1 to 10.
- **Cost vs benefit**: flip any factor to "cost" and its scores are inverted (a high cost score counts against the option).
- **Weighted result**: every option gets a normalized percentage. The leader, the margin over second place and ties are shown at the top.
- **Radar chart**: compares options across all factors at a glance.
- **Stress test**: re-scores the matrix with each factor's weight pushed to its maximum and to 1, and tells you which swings change the winner. If none do, the lead is robust. If some do, it names them.
- **Regret check**: flags high-weight factors where the winner scores badly.
- **Factor library**: curated extra criteria per topic (reversibility, hidden stress, opportunity cost and more) you can append in one click.
- **Memory vault**: save decisions in your browser and reopen them later.
- **Public feed**: browse example matrices and clone one as a starting point.
- **Copy Summary**: copies the ranking, the three heaviest criteria and the stress-test result as plain text for a chat.
- Light and dark theme, works on phones.

## How the score works

For each option, for each factor:

```
effective = benefit ? score : 11 - score     (score is 1 to 10)
total     = sum(effective * weight)
percent   = total / (sum(weight) * 10) * 100
```

Weights use a 1 to 5 or 1 to 10 scale and can be switched. The winner is the highest total; equal totals are reported as a tie.

## Tech

- Plain HTML, CSS and JavaScript in one file
- Inline SVG for the radar chart
- `localStorage` for theme, saved decisions and published matrices (all wrapped so the app still works if storage is blocked)

## Run it

Open the HTML file in any browser.

## Limitations

- The "public feed" is local to your browser. Published matrices are not shared with anyone else, and clone counts on the seed examples are sample numbers.
- Scores are your own judgement. The tool organizes your thinking; it does not know the facts.
- The stress test changes one weight at a time. Combined changes are not tested.

## Roadmap

- Real shared feed (small backend)
- Export to image or PDF
- Pairwise comparison to help set weights
- Combined-weight stress test

## License

MIT
