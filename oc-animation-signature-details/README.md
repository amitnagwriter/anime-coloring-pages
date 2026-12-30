---
title: "OC Turn Test: Holding Three Signature Details Through Head Movement"
description: Three short image-to-video turns of one original character, checked frame by frame for a hair clip, eye color and collar trim, plus one prompt fix.
permalink: /oc-animation-signature-details/
---

# OC Turn Test: Holding Three Signature Details Through Head Movement

*Disclosure: I wrote this article in collaboration with PixAI.*

Problem: a character can look right in a still image and drift once she moves. A turn asks the video model to draw angles that the source picture never showed, so small design marks are at risk.

This page is for anyone who has an original character with a few must-keep features and wants a quick way to verify them after animating. It uses one source image, two turn sizes, one prompt revision and a three-frame check. The source image comes first.

![Anime-style adult woman with shoulder-length dark brown hair, amber eyes, a teal crescent-moon hair clip and a yellow-edged white collar over a charcoal jacket, facing the viewer against a light gray background.](00-start-image-original.png)  
The start image I used for every clip

## Summary of Findings

Keeping the design was the easy part. Controlling the movement was not.

| Question | Finding |
|---|---|
| Did the three details survive? | Yes, in every first, middle and last frame checked |
| Did the small request produce a turn? | Barely. The result was closer to a head tilt |
| Did the large request stop at three-quarter view? | No. It ran on to full profile |
| Did rewriting one line help? | Partly. The turn stopped sooner, but still past the target |

The last row rests on a single run, so read it as an observation and not as proof.

## The Character and the Pass Criteria

The character is an adult woman with shoulder-length dark brown hair, a neutral expression and a plain charcoal jacket. The simple clothing leaves three features to carry her identity.

| Feature | Passes if |
|---|---|
| Hair clip | It is still a teal crescent moon |
| Eyes | They are still amber |
| Collar | It is still wide, white and pointed, with mustard-yellow trim |

![The same anime-style woman with circles around her teal crescent-moon hair clip, amber eyes and yellow-edged white collar.](01-start-image-circled.png)  
The three details I tracked, circled on the start image

## How to Animate a Character from a Single Still

Change one thing at a time. A locked camera and fixed settings mean that any difference between clips has fewer possible causes.

**Requirement:** video generation needs a PixAI Starter plan or above (checked December 2026).

1. Go to [PixAI video generation](https://pixai.art/generator/image/animation?utm_source=upwork&utm_medium=article&utm_content=amit).
2. Set the source picture as the start frame. First & Last Frames mode accepts an empty end frame.
3. Configure the run: V4.2 Lite, 5 seconds, audio off.
4. Write the prompt as separate lines for movement, stillness and camera.
5. Confirm the price on the button. It read 18,000 credits per clip at the time of writing, which made 54,000 for all three clips.
6. Select Generate.

Small turn prompt:

```
She slowly angles her face just a little toward the left edge of the frame, then holds.
Her shoulders and body stay still.
Locked camera, no zoom or pan.
```

Every clip started from the same picture with the same settings and was generated once. Other modes and options are described in PixAI's [image-to-video guide](https://blog.pixai.art/en/pixai-image-to-video-tutorial-model-guide-prompt-writing/).

![PixAI video settings showing the start image, an empty end frame, the small turn prompt, V4.2 Lite, 5 seconds, First & Last Frames mode and a cost of 18,000 credits.](02-video-settings.png)  
Settings for the small turn, ready to generate

## Comparing the Two Turn Sizes

The method is the same for both: extract the first, middle and last frames, then compare each one with the source for the three features.

### Small turn

**Expected:** a slight turn with a still body.

**Observed:** mostly a head tilt. The face stayed near its starting angle, which means the features were never seriously challenged.

![Three frames of the anime-style woman tilting her head slightly, with the teal hair clip, both amber eyes and the yellow-edged collar visible in each.](03-small-turn-frames.png)  
Small turn: first, middle and last frames

![Animation of the anime-style woman slowly tilting her head, with the teal hair clip, amber eyes and yellow-edged collar staying in view.](small-turn.gif)  
Small turn in motion

### Big turn

**Expected:** upper body and face reaching a three-quarter view.

**Observed:** the rotation continued to full profile. The backdrop also grew darker and a vertical gray panel showed up, despite the locked-camera instruction. The features that remained in view were unchanged.

![Three frames of the anime-style woman turning from a front view to full profile, with the teal hair clip, an amber eye and the yellow collar edge visible throughout.](04-big-turn-frames.png)  
Big turn: first, middle and last frames

![Animation of the anime-style woman turning from a front view into full profile while the background darkens and a gray panel appears.](big-turn.gif)  
Big turn in motion

### Detail check

Results for all three clips, including the retry described further down:

![Detail check table showing the hair clip, amber eyes and yellow-edged collar marked Correct for the small turn, big turn and retry, with notes that the far eye and far collar point are hidden in the big turn.](07-detail-check-table.png)  
Detail check for the three clips

A mark of Correct means the feature is visible and unchanged across the three checked frames. The alternatives were Not visible (the angle hides it), Changed (it looks different) and Missing (the area is in view without it).

In the profile frame, the far eye and far collar point face away from the viewer. That is expected from the angle, so it was not counted as a failure. The near eye and near collar edge still matched.

Sampling three frames has a limit: a short glitch can fall between them. Play each clip in full too.

## Fixing the Overshoot With One Line

**Symptom:** the large turn passed the requested view and changed the background.

**Likely cause:** the line named a view but gave no firm instruction to stop there.

**Change:** only the first line of the big turn prompt was rewritten.

Before:

```
She rotates her upper body and face noticeably toward the left edge of the frame, reaching a three-quarter view, then holds.
```

After:

```
She rotates her upper body and face partway toward the left edge of the frame, stopping at a three-quarter view with both eyes visible, then holds.
```

The revision lowers the intensity word, names a stopping point and adds a condition that can be checked by eye.

![Side-by-side frames showing the anime-style woman in full profile against a gray background, and turned less far against a plain light background with part of her far eye visible.](06-big-turn-vs-retry.png)  
Last frames: the big turn on the left and the retry on the right

**Result: partly fixed.** The retry ended before full profile on a plain background, with all three features intact in the checked frames. It still went deeper than a clear three-quarter view, and the far eye was only partly visible.

The same prompt can return different results, so one retry does not show that the new wording was the reason.

![Three frames of the anime-style woman turning from a front view to a deep side angle, with the teal hair clip, amber eyes and yellow-edged collar visible in each.](05-retry-frames.png)  
Retry: first, middle and last frames

![Animation of the anime-style woman turning from a front view to a deep side angle against a plain light background.](retry.gif)  
Retry in motion

## Rules to Carry Into the Next Run

Each rule comes from a weak point in this test.

| If this happens | Try this |
|---|---|
| The turn overshoots | Name the stopping point in the first prompt and add a visible condition, such as both eyes in view |
| The head tilts instead of turning | Ask for a sideways turn with a level head (not yet tested) |
| Something new appears behind her | Inspect the edges of the last frame |
| A glitch might hide between samples | Watch the full clip after the frame check |

## Conclusion

Use this checklist before sharing a clip of your own character:

- [ ] List the few features that must not change
- [ ] Compare the first, middle and last frames with the source
- [ ] Separate hidden by angle from changed or missing
- [ ] Check how far the character actually turned
- [ ] Check the background
- [ ] Play the whole clip

In this run, the design held and the motion needed correction. That is why my next attempt to animate my character will spell out where the movement ends before anything else.

To repeat the OC animation test with your own design, open [PixAI video generation](https://pixai.art/generator/image/animation?utm_source=upwork&utm_medium=article&utm_content=amit), add one image and ask for a small movement first.
