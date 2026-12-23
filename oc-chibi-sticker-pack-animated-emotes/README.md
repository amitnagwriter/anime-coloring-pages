---
description: A full test log of turning one OC into four chibi stickers and two animated emotes with PixAI, including what failed and how I fixed it.
permalink: /oc-chibi-sticker-pack-animated-emotes/
---

# Chibi Sticker Pack and Animated Emotes from One OC: Test Log, Failures and Fixes

*Disclosure: I write freelance content for PixAI, and this article was commissioned by PixAI. Links to PixAI in this article are tracking links.*

Symptom: you have one original character, and you cannot turn it into files you can use as chat stickers. You also do not know if the animated versions survive at small size.

This page documents one full run. I used the [Chibi Sticker Generator](https://pixai.art/ai-tools/chibi-sticker?utm_source=upwork&utm_medium=article&utm_content=amit), a chibi sticker maker built into PixAI, to turn one OC image into four stickers and two animated chibi emotes. Then I checked every file at small size. The log covers each step, what failed and what I changed.

The finished pack starts with the four static stickers.

![Four chibi stickers of the same original character with teal hair and a yellow star hair clip, shown in a row on a white background: happy with arms raised, winking with a peace sign, shy and hugging the knees, and asleep next to a small cat](four_stickers_side_by_side.png)  
Four chibi stickers of the same OC: happy, wink, shy and sleepy

Two of them also move. This is the happy sticker as an animated emote.

![Looping GIF of the chibi character cheering on a cream background, with the arms swinging up and one leg kicking out in a small bounce](emote_happy_solid_bg.gif)  
The happy sticker as an animated emote

## Setup: One OC Image and Four Emotions

Everything later depends on the first image, so the OC needs a clear face, a clear outfit and a plain background.

I made a new character in the PixAI image generator with the Tsubaki.3 model. The prompt asked for a front-facing, full-body pose, a limited color palette and a plain light gray background:

```
An original anime-style character, full body, standing and facing the viewer straight on, neutral friendly expression. Short messy teal hair with a yellow star-shaped hair clip, large round amber eyes, a cream oversized hoodie with a small red scarf, dark shorts and simple white sneakers. Simple clean design with a limited color palette. Flat soft shading, clean line art. Plain light gray background, no other objects, even lighting.
```

One run gave me four versions, and I kept the one with the clearest face. I also picked two details to watch in every later step: the yellow star clip and the red scarf. The star clip made it into all four stickers. The scarf shows in the happy and wink stickers, but the shy and sleepy poses hide it.

![Full-body anime-style original character standing and facing the viewer on a plain light gray background, with short messy teal hair, a yellow star hair clip, large amber eyes, a cream oversized hoodie with a red scarf, dark shorts and white sneakers](oc_source.png)  
The original OC, front-facing on a plain gray background

Next came the four emotions. I chose happy, playful (a wink with a peace sign), shy and sleepy. They cover cheerful, cheeky, quiet and calm moods. Each one has its own pose, so the pack does not feel like four copies of the same sticker.

## Step 1: Generate the Chibi Sticker Sheet

The generator gives you one sheet of many poses. This step makes the sheet and checks it against your OC.

Open the [Chibi Sticker Generator](https://pixai.art/ai-tools/chibi-sticker?utm_source=upwork&utm_medium=article&utm_content=amit) and upload the OC image. The tool showed a cost of 8,000 credits per run at the time of writing. I read that before clicking Generate.

![Screenshot of the Chibi Sticker Generator page with the original character image uploaded and a Generate button showing a cost of 8,000 credits](sticker_generator_upload.png)  
The Chibi Sticker Generator with the OC image uploaded, before clicking Generate

You cannot pick the poses. The tool chooses them, so you generate once and see which emotions turned up. One click gave me one sheet, not separate stickers. The page says it is powered by PixAI Edit Pro. PixAI also describes the tool in its [launch post](https://blog.pixai.art/en/pixai-chibi-sticker-generator-launch/).

The sheet is a single PNG, 768 x 1280 pixels and about 2.0 MB, on a cream paper background. It is not transparent. It holds many chibi poses and faces, plus extras such as a cat, a rice ball, bubble tea, a book, a moon cloud and a star keychain.

![Sticker sheet on a cream paper background with many chibi poses and faces of the character, plus small extras such as a cat, a rice ball, bubble tea, a book, a moon cloud and a star keychain](sticker_sheet.png)  
The full sticker sheet from one Generate click, with extras around the poses

Check the sheet against your OC. Look at the hair, the outfit, the signature details and your four emotions. Here the teal hair, the cream hoodie and the star clip matched, and all four emotions were on the sheet. The red scarf showed in only some of the poses.

One emotion did not work. My first list had surprised. That pose read as awe, hid the scarf and sat too tight to crop cleanly. I swapped in the wink with a peace sign, which was already on the sheet, so I did not need a second run. The sleepy pose has a small cat beside the character. I kept it because the cat belongs to the pose.

## Step 2: Cut Out Four Single Stickers

The sheet is one image, and a chat app needs each sticker as its own file. This step turns four poses from the sheet into four separate stickers.

The generator gives you one sheet, not separate files. Here is how I cut out the four:

1. Mark the four poses on the sheet. I did this in Canva.
2. Crop each pose and leave a little empty space around the character, so the outline does not get cut off. I used a short Python script that uses OpenCV. Any free image editor such as Canva, Photopea or Krita can do the same job.
3. Make each crop square. Mine came out between 355 and 412 pixels on a side.
4. Remove the background with any image editor or background remover tool. I used the [PixAI Transparent Background Generator](https://pixai.art/ai-tools/transparent-background?utm_source=upwork&utm_medium=article&utm_content=amit).

![The same sticker sheet with four square boxes marking the poses chosen for the happy, wink, shy and sleepy stickers](sticker_sheet_crops.png)  
The sticker sheet with the four chosen poses marked for cropping

The PixAI Transparent Background Generator does one image per run. It showed 8,000 credits per run at the time of writing, so the four stickers cost 32,000 credits in total.

Check what you got. All four downloads were PNG files, 1254 x 1254 pixels, between about 1.4 and 1.7 MB. The corners were transparent in all four, and more than half of each image was transparent. They were also larger than my crops. Compared with the crops, the dark outline looked sharper and the cream border from the sheet was gone.

![Four chibi stickers of the same original character with teal hair and a yellow star hair clip, shown in a row on a white background: happy with arms raised, winking with a peace sign, shy and hugging the knees, and asleep next to a small cat](four_stickers_side_by_side.png)  
The four finished stickers side by side, one file for each emotion

## Step 3: Animate Two Stickers

Not every sticker needs to move. This step picks two and turns them into animated chibi emotes.

I picked the happy and wink stickers. Cheering gives the happy sticker plenty of arm and body movement, and the peace sign gives the wink sticker a hand to move. Shy and sleepy are calm poses with less to animate.

Open the [Chibi Animated Sticker Generator](https://pixai.art/ai-tools/gif-chibi-emote?utm_source=upwork&utm_medium=article&utm_content=amit). It turns one character image and an action into a looping GIF. It takes a single image and recommends a 1:1 shape, so a square sticker fits. The actions on my screen were the presets Snack Time, Cheer, Pop Up and Cheek Pinching, plus Custom, where you type the action yourself. I used the Cheer preset for one emote and Custom for the other. Each run showed 18,000 credits before I clicked Generate, at the time of writing.

![Screenshot of the Chibi Animated Sticker Generator page with the wink sticker uploaded, the Custom action selected and a peace sign and wink description typed into the text field, above a Generate button showing 18,000 credits](animated_generator_custom.png)  
The Chibi Animated Sticker Generator with a sticker uploaded and a Custom action typed in

Failure: the input mattered more than the action. The transparent stickers from Step 2 produced black backgrounds in both runs. The happy one had a black glow with white patches that changed shape as the arms moved. The wink one came out on a solid black square.

Fix: I tried the happy sticker again with its original cream background and the same Cheer preset. This time, the result had a clean cream background. The original OC image on gray also produced a clean gray background. For the final emotes, I therefore used the square sticker images with their original backgrounds rather than the transparent versions.

**The happy emote.** Input: the happy crop with its original cream background. Action: the Cheer preset. The tool turned the lying-back sticker into a standing cheer, with the arms swinging up, one leg kicking out and a small bounce. It still reads as the OC: the teal hair, star clip, red scarf and cream hoodie are all there, and the sticker's cream border stayed. The file is a GIF, 960 x 960 pixels, 9 frames at 170 ms, 1.76 MB (1,763,429 bytes).

![Looping GIF of the chibi character cheering on a cream background, with the arms swinging up and one leg kicking out in a small bounce](emote_happy_solid_bg.gif)  
The happy sticker cheering as a looping GIF on a cream background

**The wink emote.** Input: the wink crop with its original cream background. Action: Custom, with this text:

```
The character stays seated in the same position and keeps winking. The peace-sign hand moves up and down twice, with a small gentle bounce of the body, then returns to the starting pose. The face, outfit and plain background stay unchanged.
```

The result is a small bounce with the peace-sign hand moving. The wink stays held, because the sticker already winked and my text said to keep winking, so the eye never opens and closes. If you want to see the wink move, ask for an action the pose does not already show, or start from an open eye. The character still looks like the OC, with the star clip and scarf in place. The file is a GIF with the same 960 x 960 pixels and 9 frames at 170 ms, at 1.76 MB (1,762,603 bytes). The tool returned these same dimensions and frame timing on every run.

![Looping GIF of the chibi character sitting and winking with a peace sign on a cream background, bouncing slightly while the peace-sign hand moves](emote_wink_solid_bg.gif)  
The wink sticker bouncing with a peace sign as a looping GIF

Both GIFs have a solid background. Neither is transparent.

## Step 4: Check Every File at Small Size

Chat apps show stickers and emotes very small. A pack is only ready once every file holds up at that size.

I ran all six files through the same checklist:

- Small size: shrink each file to 128 px and 64 px. Can you still tell the emotion and recognize the character?
- Outline: is the outline clean, or are there leftover bits of the sheet or the background?
- Light and dark backgrounds: put each file on white and on dark. Is there a white edge or a halo?
- Loop (GIFs only): does the last frame flow back into the first, or does it jump?
- Movement (GIFs only): is the movement clear at small size?
- File size: how big is each file?

![Grid of six files on a white row and a dark navy row: the four chibi stickers and the two GIFs, with the GIFs keeping their solid cream backgrounds in both rows](light_dark_all.png)  
All four stickers and both GIFs on white and on dark, with the GIFs keeping their solid cream backgrounds

The four stickers passed the light and dark check. I found no white edge or halo on the dark background. The GIFs have solid backgrounds, so they stay cream squares on both.

The outline check found leftovers. The wink sticker has a small brown and grey shape at the bottom left, the shy sticker has a grey and white tail piece by its sneakers, and the sleepy sticker has a grey fragment at the left. I left all three as they came, because editing a file to change the result would hide what the tool gave me. If you want clean files, erase them in an image editor.

![The same six files shown at 128 px and 64 px on white, dark and cream backgrounds, to check which expressions stay readable at small size](small_size_preview.png)  
The same six files at 128 px and 64 px on white, dark and cream

At 128 px every emotion reads. At 64 px the happy and sleepy stickers still read, thanks to the open arms and the zZ marks. The wink and the shy faces are hard to make out, so the pose, the teal hair and the star clip do the work of identifying the character.

The two GIFs behave differently. The happy cheer is clear at 64 px, with the arms and leg moving across the frames. Its last frame does not flow back into the first, so it hops when it repeats. The wink GIF ends close to where it starts and loops more smoothly, but at 64 px its small bounce and hand movement are easy to miss.

File sizes were 1.7 MB for the happy sticker, 1.7 MB for wink, 1.6 MB for shy and 1.4 MB for sleepy. Each GIF was about 1.8 MB.

**What failed.** The result I rejected was the black background. The transparent wink sticker produced a GIF with a solid black square around the character, and the transparent happy sticker produced a black glow with white patches. Neither would sit cleanly on a light chat background. I fixed it by animating the square crop with its cream background instead, and I left the black GIFs out of the pack. Getting two usable GIFs took five runs at 18,000 credits each, which was 90,000 credits at the time of writing.

![Two frames side by side: on the left the wink sticker animation on a solid black square, and on the right the kept version on a cream background](failed_vs_kept.png)  
The black square from the transparent wink sticker next to the kept GIF on cream

## Before You Upload Your Sticker Pack

Your files are ready, but every chat app and platform has its own rules for stickers and emotes.

Those rules cover the file format, the pixel size, the file size and whether animation is allowed. They change over time. Check the current rules of the platform you want to use before you upload, and resize or convert the files if needed. My PNG stickers are 1254 x 1254 pixels and my GIFs are 960 x 960 pixels, so some platforms may ask for smaller files. I did not upload this pack anywhere, so I have no platform results to show.

## Frequently Asked Questions

### How do I make a chibi sticker of my OC?

Upload one clear OC image on a plain background to a chibi sticker maker such as the Chibi Sticker Generator. You get one sheet of poses, not separate files. Crop the four poses you want, make each crop square and remove the background. Before you use any sticker, shrink it to 128 px and 64 px and view it on light and dark backgrounds.

### Can I make animated chibi emotes with AI?

Yes. The Chibi Animated Sticker Generator turns one character image and one action into a looping GIF. My two GIFs are 960 x 960 pixels with nine frames each. A sticker that already winks may keep its wink, so pick an action the pose does not already show. Then watch the loop, because my happy GIF hops when it repeats.

### Do AI chibi stickers have a transparent background?

Not by default. The sticker sheet had a cream paper background. The Transparent Background Generator returned PNG files with transparent corners, with some leftover fragments around the characters. My final GIFs have solid cream backgrounds, because the transparent stickers produced black backgrounds in the animation tool. Cream-background crops gave clean results.

### Is the Chibi Sticker Generator free?

It runs on credits. At the time of writing, my screen showed 8,000 credits for one sticker sheet and 8,000 credits per image in the Transparent Background Generator. The Chibi Animated Sticker Generator showed 18,000 credits per run. Costs can change, so read the number on the Generate button before you click.

## Conclusion

The path was one OC image, then a sticker sheet, four single stickers, two animated emotes and a check at small size. The tools gave me the stickers and the movement in a few clicks. Cutting the stickers out and checking them at small size is what turned the files into an OC sticker pack I could actually use. Platform-specific adjustments may still be needed.

To test your own character, run it through the Chibi Sticker Generator and the [Chibi Animated Sticker Generator](https://pixai.art/ai-tools/gif-chibi-emote?utm_source=upwork&utm_medium=article&utm_content=amit), then repeat the same small-size check on your results.
