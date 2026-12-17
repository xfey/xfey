These PNGs form the clickable app gallery in the profile README.

- `apps.json` contains application names, dates, descriptions, and destinations.
  Dates use `YYYY/MM` or `YYYY/MM/DD` when a day is known. The README generator
  sorts newest first, keeping the existing order for equal dates. Entries with
  a known day precede month-only entries in the same month.
- The profile and website share the prepared `icons/<slug>.png` files. Each
  has a 1024 × 1024 px transparent canvas and a single black shadow with a
  28 px Gaussian blur, 15% opacity and a 9 px downward offset. Flat icons use
  an 820 px square with 205 px corners. The shadow follows the original case
  of the 1UP monitor. Youtu-Tip uses a grayscale version of its penguin.
- `icons/skydive-skills.png` places the original [Skydive Skills book](https://github.com/xfey/skydive-skills/blob/main/assets/logo/book.svg)
  on the same white rounded square as the other gallery icons.
- `icons/dashuang.svg` is the monochrome gallery version of the game's
  大爽 wordmark, orbit, star and controller. Its PNG is used on the website.
- `icons/fm127-original.png` preserves the supplied FM127 image. Its prepared
  icon keeps that silhouette on a white rounded surface with a soft shadow.
- `<slug>.png` and `<slug>-dark.png` contain the light and dark versions of each
  application tile.

Each transparent tile is 402 × 450 px, displayed at 134 × 150 px. It shows only
the app icon, a Helvetica Neue Medium name, and the release date beneath
in Helvetica Neue Regular. Logos fit a 96 px area including their shadows.
Font files are not included in the repository.
The Skydive Skills, Dashuang, FM127 and LinkUs tiles use Arimo Medium/Regular
at the same sizes.

All apps are shown, in centered groups of five in a wide README, with each row
sharing the same center line. The current 15 apps fill three rows of five.
Narrow layouts wrap naturally, with up to two columns at a typical
phone width. Each app is independently clickable and
includes descriptive alt text. Additional apps create more rows without hiding
older entries. App descriptions remain in the manifest for the personal website;
they are not displayed in the README gallery. Research projects stay in the
README's separate text section. The older `brewing*.png` assets are unused.

The rendering tools are maintained locally and are not included in this repository.
