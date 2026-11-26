# ad-creative-diagnosis-skills

Claude Code skills for the question after a creative test: why did that ad do
what it did, and what is safe to conclude from it?

Not creative generation and not format compliance. The judgment between
"Ad B beat Ad A" and a decision about what to make next.

## The problem this repo rests on

Two ads almost always differ in several ways at once: the opening, the offer, the
proof, the audience that happened to see them, the week they ran. A result
attaches to the whole package, yet it gets reported as if one element caused it.
Teams then clone the winner, the clones fade, and the lesson recorded is
"creative is unpredictable".

Most of the unpredictability is a diagnosis problem. These skills cover listing
what actually differed, ruling out non-creative causes of a win, reading each
element with the metric that belongs to it, separating attention from
conversion, borrowing from public ads without over-trusting them, and keeping a
log that does not turn into folklore.

## The six skills

```
skills/
  variable-separation/        list what differed between two ads, count it, size the claim
  winner-autopsy/             rule out spend, audience, placement, timing and novelty before crediting creative
  hook-readout/               match each element to its own metric, and read hooks at small volume
  attention-vs-conversion/    the four combinations of clicks and customers, and which to scale
  copy-with-care/             what competitor and public ads can and cannot teach you
  creative-learning-log/      one entry per test, with confidence labels and a review rhythm
```

## Start here

| What you are doing | Skill |
|---|---|
| Comparing two ads | `variable-separation` |
| An ad is the best in the account | `winner-autopsy` |
| Comparing openings, or conversions are too few | `hook-readout` |
| High clicks, weak results, or the reverse | `attention-vs-conversion` |
| Someone wants to copy a competitor's ad | `copy-with-care` |
| A test just finished | `creative-learning-log` |

**Run `variable-separation` first.** Every other skill assumes you know which
variables differed.

## Install

```bash
git clone https://github.com/MadalaVijay/ad-creative-diagnosis-skills
cp -r ad-creative-diagnosis-skills/skills/* your-project/.claude/skills/
```

## The ideas these keep returning to

**A result belongs to a package, not an element.** Say which variables differed
before saying which one worked.

**Rule out the surroundings before crediting the creative.** Audience mix,
placement mix, spend, timing and novelty each flatter an ad without making it
better.

**Judge each element by its own metric.** Cost per result mixes every stage;
early-funnel metrics settle sooner and say more about hooks.

**Attention and conversion are separate jobs.** The ad that earns clicks is not
automatically the one that earns customers.

**Public ads show what was made, not what worked.** Borrow the idea, state its
assumptions, and test it as a hypothesis.

**A finding without its confidence label becomes folklore.** Log what you did not
learn alongside what you did.

## Prior art

These skills are about diagnosis, not production. Related work:

- [AgriciDaniel/claude-ads](https://github.com/AgriciDaniel/claude-ads) audits
  creative and generates it across many platforms. These skills pick up after a
  test and ask why the result came out as it did.
- [google/oculi](https://github.com/google/oculi) tags image and video ads by
  content, which can supply the element labels that `variable-separation` asks
  for.
- [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)
  covers copywriting and ad creative among many marketing topics.
- Pairs with the sibling libraries
  [paid-ads-skills](https://github.com/MadalaVijay/paid-ads-skills) (where
  `creative-fatigue` decides whether an ad is wearing out),
  [ad-placement-skills](https://github.com/MadalaVijay/ad-placement-skills)
  (production: ratios, crops and safe zones), and
  [incrementality-skills](https://github.com/MadalaVijay/incrementality-skills)
  (when a creative claim deserves a holdout).

## What this does not cover

- Writing hooks, scripts or copy, and generating the creative itself
- Fatigue detection, which belongs to `creative-fatigue`
- Sizing creative for placements, which belongs to `ad-placement-skills`
- Statistical significance and sample-size planning. A statistician should
  review any test that will drive a large budget decision
- Legal advice on copyright or trademark when borrowing from public ads
- Any benchmark for what a good hook rate or click rate looks like. These skills
  contain none, because the answer varies by account and has to be measured

## Notes

Written from running paid acquisition and from watching winners fail to
reproduce. These skills do not claim any element, format or angle works better
than another; they describe how to find out in your own account.

Conventions here, such as treating a handful of conversions per ad as too few,
are starting points. Tune them to your volumes and your cost of being wrong.

MIT licensed. Issues and corrections welcome.
