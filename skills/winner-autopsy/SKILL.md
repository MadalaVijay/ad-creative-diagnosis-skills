---
name: winner-autopsy
description: Work out why a top-performing ad won before copying it. Use when an ad is the best in the account, when someone wants "more like this", or when a winner stops working after being cloned.
---

# Why did the winner win?

A winning ad is a result with several possible causes. Copying it assumes the
cause was the creative. Often it was something around the creative, and the
clones fail for that reason.

## Rule out the non-creative causes first

Work through these in order. Each one, if true, shrinks the credit the creative
deserves.

1. **Spend and volume.** Did it spend enough for the result to mean anything? A
   top ad on a small spend and a few conversions is a lucky draw, not a winner.
2. **Audience mix.** Who actually saw it? Check the split between new and
   returning people, and between cold and warm audiences. An ad delivered mostly
   to warm people will show a flattering cost.
3. **Placement mix.** Placements differ widely in cost. An ad that landed more
   of its spend in a cheap placement looks efficient for that reason.
4. **Timing.** Did it run in a stronger week, near a payday, a sale, a holiday,
   or alongside a change elsewhere in the account?
5. **Novelty.** Fresh ads often get a short boost. Compare against a similar ad
   at the same age, not against older ads.
6. **Downstream.** Does the cost per result hold when measured on your own
   records, or only in the platform's report? See your reconciliation workflow.

## Then ask what the creative contributed

Only after those, look at the ad itself. Use `variable-separation` to list what
differs from the ads it beat, and `attention-vs-conversion` to see whether it
won on attention, on conversion, or both.

State the finding in three parts:

- **What the data shows**: the result, its volume, and who saw it
- **What it does not show**: the confounds you could not rule out
- **The hypothesis worth testing**: the single element you suspect, framed as
  a guess

## The cloning test

The honest test of a winner is whether a close variant also wins. Make one or
two variants that keep the suspected winning element and change another, run
them against the same audience, and see what carries over. If the clones do not
hold, the original's result was probably not the creative.

## When the winner fades

A winner that declines can be fatigue, which `creative-fatigue` diagnoses, or it
can be regression: the first reading was inflated and the true level is lower.
A decline toward the level of similar ads, with no fatigue signature, points to
regression.

## Output

The winner's volume and spend. The audience, placement and timing mix with a note
on each. The confounds left standing. The one or two hypotheses about the
creative, labelled as hypotheses, with the variant test that would check them.

## What this does not cover

Detecting fatigue, which belongs to `creative-fatigue`. Producing the variants
or sizing them for placements. Competitor ads, which `copy-with-care` handles
because the evidence there is thinner still.
