---
name: hook-readout
description: Read what a hook is doing using the metrics that belong to it, instead of judging it by cost per result. Use when comparing openings, when a video gets views but no clicks, or when conversions are too few to compare ads directly.
---

# Reading a hook

The hook is the first moment of an ad: the opening second of a video, the first
line of text, the first frame of an image. Its job is narrow, to earn the next
few seconds of attention. Judge it by the metrics at that stage, because cost per
result is shaped by everything after it.

## Match the metric to the element

| Element | Metric that speaks to it | What it cannot tell you |
|---|---|---|
| Hook | Share of impressions that watch the first few seconds, or for stills, how often people stop | Whether the offer is good |
| Body | Hold: how far through the video people watch | Whether the hook worked |
| Call to action | Click-through rate among those who engaged | Who was attracted |
| Promise match | What happens after the click: bounce, form starts, purchases | Anything about the ad's attention |

Metric names vary by platform. Check the definition in the live documentation
before comparing numbers across platforms, since a "view" can mean different
durations.

## Why this matters at small volume

Conversions are rare, so cost per result between two ads is mostly noise until
each has many of them. Early-funnel metrics occur far more often and settle
sooner. Comparing hooks on the early-funnel measure gives a readable answer
while the conversion comparison is still empty. Label it as a hook reading, not
a performance verdict.

## Three patterns and what they usually mean

**Strong early attention, weak hold.** The hook promises something the body does
not deliver, or the body starts slowly. The fix sits in the body, not the hook.

**Weak early attention, strong hold among those who stay.** The opening is losing
people who would have liked the rest. Test a different opening on the same body.

**Strong attention and strong clicks, weak results downstream.** The hook may be
attracting curiosity rather than intent. See `attention-vs-conversion`.

## Guard against false precision

- Compare hooks on the same audience and placement. Attention differs sharply
  across both.
- Compare at similar age and similar impressions.
- A small gap between two hooks is inside normal variation. Treat a difference as
  real only if it is large and holds across a second window, and tune "large" to
  your own account.
- Do not read a hook from a placement where the video autoplays muted unless the
  hook works without sound.

## Output

The hook metric for each variant with impressions behind it, the hold and click
metrics alongside, the pattern from the list above that fits, and the single
change worth testing next. Say clearly that the result is an attention reading.

## What this does not cover

Writing hooks or scripts. Judging an offer, which `attention-vs-conversion`
covers. Tracking setup for video metrics, and platform definitions that change
over time.
