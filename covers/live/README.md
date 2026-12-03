# Livestream cover design guidelines

Use the [original pixel character](../../characters/pixel-streamer/source.png) as the reference for every cover. Adapt the title and decorations to each stream's theme while keeping the same character and visual style.

## Aspect ratio and composition

- **Preserve the character's original proportions.** Use the original transparent artwork as the reference for identity, face shape, head-to-body ratio, and pose. Later redraws can introduce distortions. Scale the character and the full cover uniformly. When editing the background, keep the character intact wherever possible.
- If the image dimensions differ from the target, scale uniformly, crop, or extend the background to fit. Avoid commands that force both dimensions, such as ImageMagick's `-resize WIDTHxHEIGHT!`. At export, verify that the horizontal and vertical scale factors match and compare the character visually with the reference.
- Create one **2048 × 1536 (4:3) master**. Crop 64 pixels from each side and 228 pixels from both the top and bottom to produce the **1920 × 1080 (16:9) version** from that same image.
- Keep the title, LIVE badge, character's entire head, face and headphones, and main graphics inside the **center crop (x = 64–1984, y = 228–1308)**. Leave some space between these elements and the crop edges wherever possible.
- The 4:3 master should work as a finished cover in its own right. Fill the top and bottom with **large, densely packed, overlapping groups** of pixel windows, folders, code cards, keyboards, gamepads, and nodes across the width of the image. Connect the groups with checkerboard patterns, trails, hearts, and stars. A single row of small icons leaves too much empty space.
- Use the top and bottom bands for decorations that can be cropped away. Keep essential information in the center. Vary the visual weight of the decorations and keep the title and character unobstructed. Where possible, fit larger objects such as windows and keyboards entirely inside the cropped-off bands so the 16:9 edges look clean.

## Style and cover text

- Combine a bright e-girl palette with anime-style pixel art inspired by Japanese video games. Use square pixels, stepped contours, dark outlines, and offset shadows.
- Use a pale `#fff8ff` background with hot pink `#ff5bbd`, vivid purple `#7745f5`, deep purple `#28163e`, mint green `#a0f6e5`, and small yellow accents.
- Keep the character's purple hair, pink headphones with a cat motif, pink and mint hair clips, heart necklace, and oversized purple sweater. By default, she smiles with her cheek resting on her hand.
- Place the large title on the left and the character on the right, with a few pixel graphics related to the theme. The default title means “Open Source Project Maintenance.” On the cover, set “开源项目” on the first line and “维护” on the second.
- Limit the cover text to the title and LIVE. Use abstract colored bars and punctuation in code windows to keep them legible at small sizes. Exclude text-to-speech and voice selection themes from livestream covers.

## Export and review

- Save both aspect ratios as **PNG and JPG** in the same directory. Export JPGs at quality 95 with 4:4:4 chroma sampling. Keep the PNGs for future edits.
- Keep only the selected final files in the cover directory, one PNG and one JPG per aspect ratio. Store drafts in a temporary directory and clean it up after confirming the final versions. Avoid stacking version suffixes in filenames. Keep a single final prompt specification in `../../prompts/` and update the asset index to match.
- Compare the character visually with the original artwork. Check **face width and length, forehead-to-chin distance, neck and torso length, and the size and position of the head relative to the shoulders**. The canvas aspect ratio alone cannot verify character proportions. Inspect the actual 16:9 crop to confirm that the Chinese title and key graphics are fully visible, then check the density of the decorations in the 4:3 master.

## Reusable prompt

```text
Create a livestream cover for “[stream theme]” using the attached character reference. Preserve the character's identity, face shape, head-to-body ratio, pose, and pixel art style. Scale the character uniformly.
Create a 2048 × 1536 (4:3) master that supports a direct center crop to 1920 × 1080 (16:9).
Keep all essential content within x = 64–1984 and y = 228–1308, with some space inside the crop edges wherever possible.
On the left, set a large, legible title with “[title line 1]” above “[title line 2]” and include the LIVE badge. Place the same character on the right.
Use pink, purple, and mint green on a pale grid background. Add pixel graphics that reflect the stream's theme.
Fill the top and bottom crop bands with large, densely packed, overlapping groups of pixel decorations. Connect the groups with checkerboard patterns and trails to avoid a sparse row of icons or empty strips.
The top and bottom decorations may be cropped. Keep the title, face, headphones, and main graphics fully visible and unobstructed.
Use thick outlines, square pixels, and stepped shadows. Omit additional taglines, URLs, and watermarks.
```
