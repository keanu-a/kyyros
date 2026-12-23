# DESIGN.md - Kyyros

The visual source of truth. If the code and this file disagree, this file wins.
If something isn't covered here, propose it and wait. Don't invent a new style.

## 1. DIRECTION

**Feels like an editing timeline with a crowd in it. Never like YouTube.**

- **The idea:** Kyyros is about the moment. Vertical position lines, ticks, and timestamps all mean "someone said something here."
- **Quiet until touched.** The interface is black and grey. The videos bring the color.
- **Sharp.** Everything is a square or rectangle.
- **One loud thing at a time.** Hovering a card lights up that card and nothing else.

## 2. COLOR

Dark is the default and only theme for now. Names follow shadcn/ui, so its components pick up the brand without extra classes. `track`, `joint`, and `brand-bright` are Kyyros-only additions. Use the names, never the hex values.

| Token | Value | Use |
| --- | --- | --- |
| `background` | `#111111` | Page and cards |
| `accent` | `#181818` | Hover background for cards, menu items, and quiet buttons. Not a bright color, despite the name |
| `border` | `#2C2C2C` | Grid lines |
| `primary-foreground` | `#EDEDED` | Text on `primary` |
| `ring` | `#35B8A6` | Focus outlines. Same color as `brand-bright` |
| `track` | `#4A4A4A` | The timeline line under a video |
| `joint` | `#B8B8B8` | Crosses where grid lines meet |
| `foreground` | `#EDEDED` | Titles, names, main text |
| `muted-foreground` | `#A6A6A6` | Dates and supporting text |
| `primary` | `#0B5852` | Logo tile and primary buttons |
| `brand-bright` | `#35B8A6` | Ticks, comment line, timestamp label, hover and focus outlines |

**Rules**
- `brand-bright` means a comment, or the thing you're pointing at. Never decoration.
- Don't use `primary` for text or thin lines on `background`. The contrast is only 2.3:1.
- Text on `primary` is `primary-foreground`. Text on `brand-bright` is `background`.
- `border` and `track` are too faint to be the only sign that something is a control.

**Contrast (all pass WCAG AA for text)**
- `foreground` on `background`: 16.1:1
- `muted-foreground` on `background`: 7.8:1
- `foreground` on `primary`: 7.1:1
- `background` on `brand-bright`: 7.7:1

## 3. TYPE

Two families, both from `next/font/google`:

- **Chakra Petch** (600, 700): headline, video titles, and timestamps. Its cut corners echo the square shapes, so it carries the brand.
- **Barlow** (400, 600, 700): everything else. Names, dates, comments, buttons, forms, and descriptions.

| Role | Font | Size | Weight | Line height | Tracking |
| --- | --- | --- | --- | --- | --- |
| Headline | Chakra Petch | `clamp(44px, 5vw, 76px)` | 700 | 0.98 | -0.02em |
| Lead video title | Chakra Petch | 34px | 700 | 1.15 | -0.01em |
| Card title | Chakra Petch | 22px | 600 | 1.25 | 0 |
| Timestamp | Chakra Petch | 14px, 16px on the lead video | 600 | 1.4 | 0 |
| Intro text | Barlow | 20px | 400 | 1.4 | 0 |
| Body, names, dates | Barlow | 16px | 400, names 600 | 1.4 | 0 |
| Comment label | Barlow | 14px, 16px on the lead video | 600 | 1.4 | 0 |
| Buttons | Barlow | 16px | 600, primary 700 | 1.4 | 0 |

**Rules**
- Keep Chakra Petch to short text. Never use it for comments, descriptions, or anything longer than a title.
- No all-caps and no italics in Chakra Petch. That pushes it from techy into esports logo, and Kyyros is for music fans too.
- Timestamps always use `tabular-nums`.
- Sentence case everywhere.
- Order of importance in the feed: title, then uploader, then date. A comment never outranks the title.

## 4. SHAPE

- Radius is `0` everywhere: buttons, inputs, avatars, dialogs, drawers, toasts, menus, and markers. Set `--radius: 0`, and remove hard-coded `rounded-*` classes, including `rounded-full` on the Avatar.
- No shadows. Separate things with lines and space.
- Only exception: a loading spinner may be round. Prefer a thin line that fills instead.

## 5. GRID

- Grid lines are 1px in `border`. Cells share one line, so lines never double up.
- Three equal columns on desktop. The headline takes one column and the lead video takes two, so vertical lines run straight down the page.
- Columns: 1 on phones, 2 on tablets, 3 on desktop.
- The page has a 1px `border` on its left and right edges, so edge cards can show a full outline.
- Card padding: `24px 24px 32px`. On phones: `16px 16px 24px`.

**Crosses**
- A 13px cross with 1px strokes in `joint`, centered on each inside intersection.
- They sit above the lines and stay grey, even next to a hovered card.
- They are decoration: draw them with CSS and hide them from screen readers.

## 6. COMPONENTS

### Video card
Top to bottom:
1. Thumbnail, 16:9, square corners
2. Timeline: 24px tall, a 1px `track` line, and one tick for each comment position
3. Title
4. Uploader row: avatar and name on the left, date on the right

The whole card is one link. Don't put the avatar beside the title. That is YouTube's layout.

### Ticks
- 3px wide and 8px tall in `brand-bright`. The featured comment's tick grows to 16px on hover.
- Position: `left: (timestamp / duration) * 100%` as an inline style.
- A video with no comments shows the line with no ticks.

### Featured comment
- One comment per video, shown on hover and keyboard focus.
- A 2px `brand-bright` vertical line crosses the thumbnail at the comment's position.
- The label sits near the bottom of the thumbnail: timestamp on `brand-bright`, comment on `background`.
- The timestamp is always the part touching the line. Past 50% of the video, the label flips to the left so it stays inside the thumbnail.
- One line of text, never wrapping. Cut long comments with an ellipsis.

### Lead video
- Same as a card, but two columns wide. Its featured comment is always visible.

### Avatar
- Square: 28px in cards, 36px on the lead video.
- No photo: show an angular two-tone pattern chosen from the user's ID, so it's the same everywhere. Use `brand-bright`, `#D6D6D6`, or `#8F8F8F` on `#333333`.

### Buttons
- Primary: `primary` background, `foreground` text, bold.
- Secondary: no background, `foreground` text, semibold.
- In the header, buttons fill the full 64px height.

### Header
- 64px tall, with the logo in a 64px `primary` tile at the left edge.

### shadcn/ui or custom
- **Use shadcn** for standard controls: button, input, textarea, dialog, dropdown menu, tooltip, tabs, form, and toast. Restyle through the theme first, then by editing the file in `components/ui/`. Don't override styles at each place it's used.
- **Build custom** for anything that carries the Kyyros idea: video card, timeline, ticks, featured comment, grid and crosses, and the pattern avatar. Don't build these from shadcn's Card.
- Keep shadcn's keyboard and screen reader behavior when restyling.
- Remove shadcn defaults that break this file: rounded corners, shadows, and zoom animations.

## 7. STATES

| State | Look |
| --- | --- |
| Card hover | 1px `brand-bright` outline on the grid lines, `accent` background, featured comment appears |
| Card keyboard focus | Same as hover, with a 2px outline |
| Other focus | 2px `brand-bright` outline. On a `primary` button, use `foreground` |
| End of feed | One `muted-foreground` line of text in the last grid cell |

- Use `outline`, not `border`, for hover and focus, so nothing shifts.
- Hover changes are instant or under 150ms. No bouncing, scaling, or fade-up entrances.
- Respect `prefers-reduced-motion`.
- On touch screens there is no hover. Cards show ticks only, and tapping opens the video.

## 8. NEVER

- Circles or rounded corners
- Gradients, glass effects, glows, or drop shadows
- Brand color as decoration, on every grid line, or as a filled headline block
- Multiple comments showing on a feed card
- Different accent colors for different users
- Carousels, or videos that play by themselves in the feed

## 9. NOT DECIDED YET

Ask before building any of these:

- Watch page layout, player controls, and comment list
- Upload, login, and signup pages
- Form fields. The border needs at least 3:1 contrast, so `border` is too faint. Suggested: `#767676`
- Error and success colors
- Loading and empty states
- Showing the full "Kyyros" name in the header
- A shorter top section, and hiding the headline for logged-in users
- Light mode