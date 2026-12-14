# Adding a theme to the store

1. Make it in the [bench](https://insiderphd.github.io/katiepoint-sleep-themes/bench/) and
   check it on each screen size (the Device menu: X4, X3 and EEGO A4) with no errors in Checks.
2. Make a folder `themes/<id>/`. The id is lowercase letters, digits and `-`, up to 31
   characters; it is the folder name on the reader's SD card.
3. Put the bench's `theme.html` in it, with any SVG or image files it uses. Inter and the
   bench's icon fonts and Lucide icons are added at build time; other fonts go in the
   folder.
4. Add `theme.json`:

   ```json
   {
     "name": "Bedside clock",
     "description": "One sentence on what it shows, as the store lists it.",
     "order": 70
   }
   ```

   A theme that shows an SD plugin's values (`{{plugin.<name>.<key>}}`) also says which
   plugin it needs and where to get it, and gives sample values for the store preview and
   the bench (without them both show the theme empty):

   ```json
   "requires": {
     "plugin": "word-of-the-day",
     "name": "Word of the Day",
     "url": "https://github.com/InsiderPhD/katiepoint-sleep-themes/tree/main/plugins/word-of-the-day"
   },
   "samples": { "plugin.word_of_the_day.word": "petrichor" }
   ```

   The device's Get More Themes preview and the web store show "Needs the Word of the Day
   plugin" with the link, or what's still missing on that reader. Plugins only run on the
   X4 Pro, X4C and Picco. Plugins kept in this repo live in `plugins/<id>/`.

5. Run `npm install` and `npm run check` (the bench's checks at every screen size), then
   `npm run build` to see `dist/<size>/<id>/preview.png`.
6. Open a pull request. The Action rebuilds `dist/` and the bench when it merges; don't
   hand-edit either.

Things that keep a theme working on every reader:

- Lay out with flex and percentages: the X3 screen is 528×792, the EEGO A4's is 552×768,
  the others 480×800.
- At most 4 live font/size pairs, 64 live elements and 4096 bytes of templates.
- `data-glyphs="digits"` on big numbers.
- Live text off greyscale images, and overlay themes with no page background.

When the firmware's compiler changes, `tools/sync-compiler.sh <firmware checkout>` copies
it into `tools/compiler/`; commit that and the Action rebuilds every theme with it.
