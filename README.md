# Long Image Splitter (picture-cutting-tool)

![cover](images/cover.png)

Automatically cuts a long, hand-drawn image (several grey story blocks joined together) into single images. Each piece gets the same width of white border on all four sides, and is exported as a high-resolution JPG, numbered 1, 2, 3… in order, so they are easy to upload in sequence to platforms like Xiaohongshu.

## Features

- **Single web page**: just one `long-image-splitter.html` file. No installation, no server. Images are processed only on your device and are never uploaded.
- **Automatic detection**: finds each block from the grey card background, and sets the cut lines from the white gaps between them. Detects 2–6 pieces automatically.
- **Even white border**: the border is added around the grey card by the same pixel value on all sides, so all four sides match.
- **Manual fine-tuning**: cut lines can be moved with the ↑ ↓ buttons, deleted, or added; on desktop you can also drag the red lines directly.
- **Original-resolution export**: copied at whole-pixel 1:1, with no scaling. JPG quality defaults to "Highest".
- **Several ways to import**: click to choose, drag into the window (desktop), or pick from the photo library in Safari on iPhone / iPad.
- **Dark mode**: follows the system setting automatically.

## How to use

1. Open `long-image-splitter.html`. Use a desktop browser on a computer, or Safari on iPhone and iPad.
2. Import your long image: drag it into the window, or click "Choose image" at the top right.
3. Check the preview: green boxes show the grey background area of each piece, and red lines are the cut lines. Red text means a cut line is over content and needs to be moved.
4. Adjust as needed:
   - **Count**: automatic, or set 2–6 pieces.
   - **Border**: defaults to 3.4% of the image width; you can change it to match your template.
   - **White threshold / grey tolerance**: adjust if the grey background colour is slightly off.
   - **Minimum gap**: blank areas shorter than this height are ignored.
   - **Quality**: Highest or High.
5. Save: each image has a "Save this one" button below it. On iPhone and iPad a share sheet opens; choose "Save Image" to put it in your photos. You can also tap "Share all at once", but some browsers don't support sharing multiple files.

## Notes

- Browsers limit canvas size (about 16 million pixels). If your image is larger, you'll be warned; export a smaller original from your source software.
- Mobile browsers can't save to the photo library silently, so each save needs one confirmation.
- Ink lines outside the grey card are cropped away, so keep your content inside the grey background.
- Hand-drawn grey edges may vary by 1–2 pixels, so the white border may vary within that range.

## Technical details

- Plain HTML, CSS and JavaScript, using Canvas to process images.
- No third-party libraries or services.

## License

This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).
