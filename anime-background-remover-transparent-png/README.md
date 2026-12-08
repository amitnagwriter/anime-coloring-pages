# Anime Background Remover Test: How to Get Clean Edges on a Transparent Anime PNG

Disclosure: I write freelance content for PixAI, and this article was commissioned by PixAI. Links to PixAI in this article are tracking links.

Symptom: you removed the background, the preview looks clean, and a thin white outline appears around the hair as soon as the character sits on a dark background.

This is a known weakness of any anime background remover. The outline hides on white and shows on dark. This page documents two PixAI methods run on three hard cases (long hair, light clothing and sheer fabric), a zoomed-in edge comparison, and a manual cleanup for the worst edge in each image. The hair result comes first.

![Anime character's hair on a dark navy background, with a white outline left by background removal on the left and a cleaner edge after a 1 px cleanup on the right](transparent-anime-png-hair-before-after.png)  
Same hair on dark navy, with the white outline left by Background Remover on the left and the edge after a 1 px cleanup on the right

## Cause: Why White Edges Appear

White edges come from how the edge of a cutout is built.

Edge pixels are a blend of the character color and the old background color. After the background is removed, some of that old color stays in those pixels. On a white page it is invisible. On a dark page it shows as a pale outline.

Thin parts make it worse. Single hair strands, lace and see-through fabric are the hardest inputs for any background remover, because they are mostly edge.

## Test Setup: The Three Source Images

All three images were made in the [PixAI image generator](https://pixai.art/generator/image?utm_source=upwork&utm_medium=article&utm_content=amit) with Tsubaki.3, each on a plain white background. This is the usual starting point, and it is where white edges come from. Each character fills most of the frame, so the edges are large enough to zoom into later and the hard part (loose strands, a pale dress, sheer fabric) is easy to see. Both methods ran on the same three source images. The prompts used to generate them are listed with each image.

### Hair

Hard case: thin loose strands around the face and shoulders, where hair and background blend.

![Original anime character with long dark brown hair and loose strands on a plain white background, used as the first test image](hair_source.png)  
Source image 1: long dark brown hair with loose strands on a white background

Prompt:

```
Anime illustration of an original adult female character, waist-up, centered, filling most of the frame. Very long dark brown hair, blowing gently, with many thin loose strands separated around the face and shoulders. Simple teal top. Clean line art, soft cel shading. Plain solid white background, no scenery, no shadows, no text.
```

### Light clothing

Hard case: the pale cream dress and white collar have little contrast against the white background, so their outer edges are harder to detect.

![Original anime character in a pale cream dress with a white collar on a plain white background, used as the second test image](clothing_source.png)  
Source image 2: pale cream dress with a white collar on a white background

Prompt:

```
Anime illustration of an original adult female character, three-quarter view from the knees up, centered, filling most of the frame. Short black bob. Pale cream long-sleeved dress with a white collar, soft folds, thin delicate outline. Clean line art, soft cel shading. Plain solid white background, no scenery, no shadows, no text.
```

### Sheer fabric

Hard case: the chiffon sleeves and veil are see-through, so the remover has to decide what is fabric and what is background.

![Original anime character in a navy dress with sheer white chiffon sleeves and a long veil on a plain white background, used as the third test image](sheer_source.png)  
Source image 3: translucent chiffon sleeves and a sheer veil on a white background

Prompt:

```
Anime illustration of an original adult female character, waist-up, centered, filling most of the frame. Silver hair tied up. Fully covered high-neck navy dress with wide, visibly translucent white chiffon sleeves and a long sheer veil spreading out to both sides. Delicate fabric folds and subtle gray shading define the translucent fabric, with the white background faintly visible through it. Clean line art, soft cel shading. Plain solid white background, no scenery, no cast shadows, no text.
```

## Method A: Background Remover Preset

Method A needs one preset and one click.

1. Open the [Enhance page](https://pixai.art/generator/image/enhancement?utm_source=upwork&utm_medium=article&utm_content=amit) in PixAI.
2. Upload an image or select one from your history.
3. Under Preset, select Background Remover. A different preset may be selected by default, so check before you click Generate.
4. Read the credit cost on the Generate button. It showed 1,000 credits per image during testing. Click Generate.
5. When the task finishes, open it from the history on the left and click Download.

![PixAI Enhance page with the Background Remover preset selected and the 1,000 credit cost shown on the Generate button](enhance-page-background-remover-credit-cost.png)  
Enhance page with Background Remover selected and the 1,000 credit cost shown on the Generate button

Note: the preview may show the transparent area as white. That does not mean the background is still there, and it does not prove the background is gone. Check the downloaded file, as the later sections show.

Note: use the Download button. Right-clicking and saving may produce a WebP file instead of a PNG, so check the file extension after saving.

## Method B: Edit Pro With the Transparent Background Toggle

Method B asks an editing model to remove the background and keep everything else.

1. In the image generator, select [PixAI Edit Pro](https://pixai.art/model/2006468692900798466?utm_source=upwork&utm_medium=article&utm_content=amit) as the model.
2. Upload the same source image.
3. Under Settings, turn on the Transparent background toggle.
4. Enter a short prompt that asks to keep the character as it is:

```
Keep the character unchanged, remove the background
```

5. Read the credit cost next to the send button. It showed 8,000 credits per image during testing. Generate and download the result.

Output settings used: PNG, 1K, 3:4 and Standard. The page also has an Auto tone option, which stayed off so the comparison with Method A stays fair.

![PixAI Edit Pro settings with the Transparent background toggle turned on and the 8,000 credit cost shown next to the send button](edit-pro-transparent-background-toggle-credit-cost.png)  
Edit Pro settings with Transparent background turned on and the 8,000 credit cost shown next to the send button

Edit Pro is an editing model, so it can redraw parts of the image. Compare every result with its source. In all three tests the face, pose and outfit stayed recognizable, but some details looked redrawn: the hair strands and shading differ slightly, the collar detail on the dress changed a little, and the sheer veil came back hanging in a different shape. The files are also smaller, 816x1088 against 1232x1632 for the source.

## Edge Comparison: Zoom In

The zoom shows where the two methods differ. For each image, the same area was cropped from the Method A and Method B files and enlarged on a dark navy background. Method B's files are smaller, so they were enlarged more (about 4.5x against 3x for Method A) to show the same area at the same size.

### Hair

![Zoomed-in comparison of anime character hair strands after background removal, with a pale outline from Method A on the left and Method B on the right, on dark navy](hair_zoom_A_vs_B.png)  
Loose hair strands from Method A (left) and Method B (right) on dark navy

Method A leaves a pale outline around every strand, with a slight glow, though all the loose strands are present. Method B has no white outline. Its strands are thinner and look redrawn. In this crop, neither method cut off any strand.

### Light clothing

![Zoomed-in comparison of an anime character's dress collar and shoulder edge, with a thin pale line from Method A on the left and a clean edge from Method B on the right, on dark navy](clothing_zoom_A_vs_B_dress_edge.png)  
Dress collar and shoulder edge from Method A (left) and Method B (right) on dark navy

Method A leaves a thin pale line along the dress edge and around the hair tips. Method B has a clean edge. Neither method deleted any of the pale dress or the white collar, although Method B's collar shading is slightly different.

### Sheer fabric

![Zoomed-in comparison of a sheer veil beside an anime character's face, with most of the veil lost in Method A on the left and a solid white veil in Method B on the right, on dark navy](sheer_zoom_A_vs_B.png)  
Veil beside the face from Method A (left) and Method B (right) on dark navy

Method A lost most of the veil. Only a narrow white strip remains, with faint haze beside the hair. Method B kept the veil, but as solid white fabric hanging in a different shape. Neither method kept the sheer fabric see-through.

## Verification: Light and Dark Backgrounds

A transparent image has to work on any background. Check every result on at least one light color and one dark color. In an editor such as Photopea, choose Layer → New Fill Layer → Color Fill, pick white or dark navy, and move the fill layer below the image. Each image below is shown on white (left) and dark navy (right), with Method A on the top row and Method B on the bottom row.

### Hair

![Hair results from both methods on white and dark navy backgrounds, with Method A on the top row and Method B on the bottom row](hair_white_dark_check.png)  
Hair results on white and dark navy, Method A on top and Method B below

Method A's pale outlines around the loose strands show on dark and almost vanish on white. Method B looks clean on both.

### Light clothing

![Light clothing results from both methods on white and dark navy backgrounds, with Method A on the top row and Method B on the bottom row](clothing_white_dark_check.png)  
Clothing results on white and dark navy, Method A on top and Method B below

On dark, Method A leaves a faint pale outline around the hair and the dress edge, and white hides it. Method B looks clean on both.

### Sheer fabric

![Sheer fabric results from both methods on white and dark navy backgrounds, with Method A on the top row and Method B on the bottom row](sheer_white_dark_check.png)  
Sheer fabric results on white and dark navy, Method A on top and Method B below

On white, the veil is hard to judge because the veil is white too. On dark, Method A's veil is only a narrow ribbon, and Method B's veil reads as solid white fabric.

The dark background shows the pale outlines Method A leaves around the hair and dress, and how much of the sheer fabric was lost or turned solid. Nothing showed up only on white: no dark or gray fringe appeared in any result. White mostly hides pale edges, which is why a cutout that looks clean at first can still have visible problems on a darker background.

## Fix: Clean Up the Edges by Hand

The worst edge in each image was cleaned up manually. Photopea's Layer → Defringe was the first attempt to remove white edges from a cutout, but on these Background Remover files it turned the images into colored blocks every time, so a mask was used instead. These steps worked on the hair and the dress:

1. Choose Layer → Duplicate Layer.
2. Cmd-click (Ctrl-click on Windows) the thumbnail of the duplicate layer to select its pixels.
3. Choose Select → Modify → Contract, enter 1 px, and leave "Apply at canvas bounds" unchecked.
4. Choose Layer → Raster Mask → Reveal Selection.
5. Hide the original layer with its eye icon, then choose File → Export As → PNG.

Keep the contraction at 1 px. In testing, 2 px started to break the thin strands. For the full walkthrough of these fixes, see PixAI's [guide to white edges on transparent backgrounds](https://blog.pixai.art/en/how-to-make-background-transparent-white-edges/).

### Hair

![Anime hair strands on dark navy before and after a 1 px contract and mask cleanup, with the pale halo mostly gone on the right](hair_cleanup_before_after_dark_v2.png)  
Hair strands on dark navy, before (left) and after (right) Contract 1 px and a mask

Result: the soft pale halo around the strands is mostly gone. A thin light line and slightly stair-stepped edges remain on the thinnest strands.

### Light clothing

![Anime dress collar and shoulder edge on dark navy before and after a 1 px contract and mask cleanup, with the pale outline almost gone on the right](clothing_cleanup_before_after_dark.png)  
Dress collar and shoulder edge on dark navy, before (left) and after (right) Contract 1 px and a mask

Result: the pale outline along the dress edge and the hair tips is almost entirely gone. The hair tips are slightly thinner, which is the cost of contracting the edge.

### Sheer fabric

![Sheer veil and hair on dark navy before and after a 1 px contract and mask cleanup, with the fringe trimmed but the lost veil not restored](sheer_cleanup_before_after_dark_labeled.png)  
Veil and hair on dark navy, before (left) and after (right) Contract 1 px and a mask

Result: this fix is not enough here. The contraction trimmed the fringe and the haze beside the veil, but it leaves dotted, stair-stepped edges and cannot bring back the veil that was removed. To keep the see-through look, generate the image again on a background close to the color you will use it on.

## Final Check: Export and Reopen the PNG

Check the file itself, not the preview.

1. Export the cleaned image as PNG, not JPG. JPG removes transparency.
2. Open the saved file again, put a dark fill layer under it, and look at the edges one more time. In Photopea, choose File → Open, then Layer → New Fill Layer → Color Fill.
3. Confirm the file extension is .png.

![Photopea screenshot of the exported hair PNG reopened over a dark navy fill layer to check the edges](transparent-anime-png-reopened-dark-background.png)  
Exported hair_cleaned.png reopened in Photopea on a dark navy fill layer

Some apps flatten transparency when you send or upload an image, for example by adding a white background. Check your transparent anime PNG again after it is posted.

## Decision Guide: Which Method to Use

Neither method won everywhere. Method A keeps the artwork as it is but leaves pale outlines. Method B gives clean edges but redraws details. The table summarizes the three test images.

![Table comparing Method A (Background Remover) and Method B (Edit Pro) on long hair, light clothing and sheer fabric, with the cleanup needed and what to use for each](transparent-anime-png-method-comparison-table.png)  
Results for hair, light clothing and sheer fabric with Method A and Method B, and what to use for each

Cost and size also matter. During testing, Method A cost 1,000 credits per image and returned 1232x1632. Method B cost 8,000 credits per image, eight times as much, and returned 816x1088.

Recommendations based on these tests:

- **Social media posts:** Method A plus the 1 px cleanup. The file is larger and cheaper, and the cleanup removes most of the pale outline that would show on a dark feed or theme.
- **A transparent character sprite (one static image):** Method A plus cleanup, so the character stays the same as the source. Check the edges on a dark background before use.
- **Stickers:** Method B, if the art is simple and a few redrawn details are acceptable. The edge is clean with no manual step, and 816x1088 is large for a sticker. Compare it with the source first.

For sheer fabric like the veil, neither method keeps it see-through. Generate the image on a background close to the color you will use it on instead.

## Frequently Asked Questions

### Why does my transparent PNG have white edges?

The edge pixels of a cutout blend the character's color with the old background color. In these tests, Background Remover left pale outlines that were almost invisible on white and clear on dark navy. Check every result on a dark background. A 1 px contract and mask removed most of the outline on the hair and the dress.

### Why is my PNG not transparent?

Check the file, not the preview, because the preview may show the transparent area as white. Use the Download button, since right-clicking may save a WebP file. Export your edits as PNG, not JPG, because JPG removes transparency. Then reopen the file over a dark fill layer to confirm.

### Can I remove the background from anime art for free?

A free route was not tested, so this answer covers only what was on screen. During testing, Background Remover on the Enhance page showed 1,000 credits per image, and Edit Pro with the Transparent background toggle showed 8,000. Photopea, used here for the edge cleanup, is a free editor.

### How do I keep thin hair strands when removing the background?

In this test, both methods kept the loose strands in the crop that was checked. Method A kept them with a pale outline. Method B made them thinner, and they appear redrawn. In the manual cleanup, 1 px kept the strands, but 2 px started to break the thin ones.

## Summary

Workflow: remove the background, zoom in, check on light and dark, clean up, then download the PNG and check again.

The quick removal is only the first step. In these tests, a result that looked clean on white still showed pale outlines or a lost veil on dark navy. The dark-background check decides whether a transparent anime PNG is ready to use, and neither method gave perfect edges on every image.

To see how your own art holds up, run [Background Remover](https://pixai.art/generator/image/enhancement?utm_source=upwork&utm_medium=article&utm_content=amit) or Edit Pro on one of your characters, then check the edges on a dark background.
