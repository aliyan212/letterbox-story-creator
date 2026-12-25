# letterbox-story-creator

A small, single-file tool for making Instagram highlight slides for films
you have reviewed on Letterboxd.

Type the film, drop in its cover, and it builds a standard
Letterboxd-style 1080×1920 story slide: title, year, your star rating,
your best review line, colours picked automatically from the cover, and
the cover itself as a poster inside the slide. Download the PNG, post it
as a story with a Link sticker to your full review, and add it to a
`cinema` highlight.

No account, no build step, no dependencies. Everything runs locally in
your browser — your cover image never leaves your device.

## Use it

1. Open `index.html` in any browser (or open the GitHub Pages deployment:
   https://aliyan212.github.io/letterbox-story-creator/).
2. Fill in the film title, year, stars, and the best line from your
   review. Set your Letterboxd username.
3. Add the movie cover: tap the cover box to choose a file, drag and
   drop it, copy an image and paste with Ctrl/Cmd+V, or on mobile
   copy the cover (long-press → Copy) and tap **Paste cover from
   clipboard**. The page is responsive: on a phone the preview sits
   on top and the form below it.
   - The main colour, second colour, and dark background are picked
     automatically from the cover.
   - Tap a colour swatch to apply it to Main, Second or Background
     (choose with the buttons above the swatches). There are also
     one-tap preset palettes, Shuffle / Reset for the cover colours,
     hex fields next to each colour, and a Lock colours tickbox so a
     new cover does not overwrite colours you set yourself. Colours
     are remembered on your device.
   - The cover appears as a poster in the top-right of the slide.
     Untick **Show the cover inside the slide** to hide it, or use the
     **Cover size** slider to resize it.
4. Paste your Letterboxd review URL and use **Copy review URL** when
   Instagram asks for the Link sticker.
5. Click **Download slide (PNG)**. The number in the top label then
   moves to the next one (01 → 02), and **New film** clears the title,
   quote and cover for the next slide. Your username, label and
   settings are remembered on your device. Long titles and quotes
   shrink automatically to fit.

## Put it on Instagram

1. Post the downloaded slide as a story.
2. Tap the sticker icon → **Link**, paste your Letterboxd review URL,
   and set the sticker text to *Read the full review*.
3. Drag the link sticker over the white pill on the slide.
4. Share the story, then add it to your `cinema` highlight.

The link sticker has to be added while posting the story — it cannot be
added later inside the highlight. Once added, it stays clickable in the
highlight.

## Design

Deliberately standard: plain dark background, normal fonts, left-aligned
text, Letterboxd's three dots, and colours taken from each film's cover.
One layout for every film, so a whole highlight looks consistent.

## Files

- `index.html` — the whole app (HTML, CSS, and JavaScript in one file)

## License

MIT — see [LICENSE](LICENSE).
