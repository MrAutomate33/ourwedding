# Wedding Website

A small static website for Mariëlle and Jérémy's wedding.

## Local development

Use Node.js 24 and npm:

```sh
npm ci
npm run dev
```

Open the local URL printed by Vite. React controls need the development server
or a production build; do not open the source HTML directly.

```sh
npm run build
npm run preview
```

The build type-checks the React controls and creates the static site in `dist`.
All existing page URLs are retained. The public homepage remains the Save the
Date; `wedding.html` remains the full-site draft.

## UI and theme

Reusable interactive controls use Fluent UI React v9. Static editorial content,
Bootstrap layout utilities, images and external embeds remain in the HTML pages.
The Icelandic wedding palette and semantic colors are defined in `css/theme.css`;
`src/theme.ts` maps those same CSS variables to Fluent UI tokens. Keep shared
colors there instead of introducing page-specific hex values.
Buttons have filled, themed backgrounds; island wrappers remain transparent.
Information cards use translucent color without backdrop blur.
Section content and decorative gift rain stay below the fixed navigation.
Menus and the mobile drawer retain their separate overlay layers.
The Fluent header keeps the full section menu on the wedding page. The dress
code and accommodation pages show a Back link and the language picker instead.
The Hotel Bergse Bossen discount code uses a native, keyboard-accessible
spoiler after the website and Google Maps buttons. It reveals the code in
place and works without JavaScript.
Accommodation cards stack vertically, with the photo or placeholder beside the
details on larger screens and above them on mobile. Each card lists driving and
walking times and distances from Sparrendaal. The crawl row shows the same
distance as walking and estimates the time at 1–2 km/h. The Google Maps and
website buttons sit together.
Use local, responsive WebP photos with translated alt text for accommodation cards.

Headings use Playfair Display; body text and Fluent controls use Inter. Proposal
photos use the Fluent Carousel with five-second looping autoplay and manual controls.
Each viewport entry resets to the first photo; playback pauses offscreen, on hover
or focus, and while the document is hidden, without changing the user's play/pause
choice. The carousel enters view at 10% visibility so it can play on short screens;
without IntersectionObserver, autoplay remains paused. Reduced-motion preferences
disable automatic playback unless the user chooses to play.
Portrait slides show neighboring photo previews. When pruning images, keep
all candidates referenced by `srcset`, as well as fallback formats, video
posters, and images referenced by CSS or JavaScript.
Both dress-code tabs reuse the Fluent carousel with the same five-second
looping autoplay and pause controls. Only the visible gallery plays, and
each tab keeps its place when you switch away. Outfit photos use 2:3
portrait frames and are cropped around the person
before being added as WebP assets.
The speaker icon to the right
of the Icelandic quote plays the supplied [Gunnar pronunciation clip](./audio/astin-finnur-ser-leid.mp3).
Schedule annotations use
reusable `aside.schedule-support-note` blocks inside their associated events.
Our Story hearts appear 0.8 seconds apart and replay on visibility re-entry with
a five-second cooldown. The Journey proposal video pauses offscreen and restarts
from the beginning on each viewport visit, without looping while it stays visible.
The Wedding Day layers petals across its static botanical artwork. Schedule rows
use a translucent version of the section's base color so the artwork and petals
show through faintly without fading the schedule text. The fill and row dividers
fade to transparent at the sides.
Petals loop only while the section is visible, respect reduced motion, and
can be turned on or off with the Show petals switch above the schedule.
The wind game shows only the microphone button in its mobile layout; the
desktop layout also offers the manual Hold for wind button.
The Microsoft Forms RSVP embed loads when its panel first comes into view,
after the site loader finishes. Guests can also open the form in a separate tab.

The Journey terrain uses a transparent, 3x-resolution WebP texture for sharp,
fast scrolling; the SVG is retained as its editable source. Re-render from the
SVG instead of enlarging the existing WebP when changing artwork resolution.
First Meeting, First Date, and Iceland Adventure show two labeled perspectives.
The separate Proposal at Kerlingarfjöll section uses the same design alongside
the photo carousel. Replace the `journey.itemN.jeremy` and `journey.itemN.marielle`
entries (`N` is 1, 2, or 6) for the timeline, `proposal.perspective.jeremy`
and `proposal.perspective.marielle` for The Answer, or
the `proposal.moment.jeremy.*` paragraphs and `proposal.moment.marielle` for The Moment.
The Journey There uses a single, labeled Jérémy perspective with
paragraphs under `proposal.journey.*`.
Update all three language dictionaries in `js/script.js` when the stories are available; the HTML text
in `wedding.html` is the Dutch fallback. To add perspectives to another
milestone, copy its `timeline-perspectives` block into that milestone's
`timeline-card`, keep the shared `journey.perspective.*` labels, and create
distinct milestone-specific story keys and Dutch fallback text. The blocks
stack on mobile and sit side by side on desktop, including on the featured card.

## GitHub Pages

In the repository's **Settings > Pages**, choose **GitHub Actions** as the build
source. The Pages workflow builds pull requests and deploys `dist` on pushes to
`main` (or manual runs on `main`). Do not publish the unbuilt source directory.
Relative build URLs support the existing `/ourwedding/` project-site path.
Publishing the full wedding draft as the homepage is a separate launch decision.
