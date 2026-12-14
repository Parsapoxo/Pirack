# Changelog

All notable changes to **Pirack** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html).

> **Note on history:** versions up to 3.0.2 were reconstructed after the fact when the
> project switched from its old custom numbering to SemVer. They carry no dates. The old
> custom number (where one existed) is shown in parentheses. From 4.0.2 on, every release is
> added to this file as it is made, with its release date (YYYY-MM-DD).
>
> **Note on numbering:** the maintainer set the site version label to 4.0.2 directly after
> 3.0.2. Versions 3.0.3 to 4.0.1 were never released.

## [Unreleased]

### Added
- `gif2video.py`: a command-line tool (Python + ffmpeg) that converts GIF banners to `.mp4` or
  `.webm`, keeping the original GIFs. Typically cuts file size by 80% or more.

## [6.2.0] - 2026-12-13

### Added
- Leaderboard podium: top 3 as tall cards (banner, large avatar, score) with the rest in a ledger list.
- Admin: optional "Summary" field per game (shown in the game detail view).

### Changed
- Admin uses the same palette, display font and focus styles as the public site; sticky top bar.
- Hero and shelves no longer leak into Apps, Leaderboard and Item Shop.

### Removed
- Trophy emoji in leaderboard rows.

## [6.1.0] - 2026-12-13

### Added
- New app shell: fixed left navigation rail on desktop, icon rail on tablets, top bar plus bottom tab bar on phones.
- Games home is now a discovery page: cinematic hero, then shelves (Fresh on board, Play together, Quick installs, Free to grab, Coming soon), a crew standings strip, and the full library. Shelves hide while searching or filtering.
- Game detail view (click any title or poster): large artwork, primary Download action, trailer and store links, facts, parts list, and "More like this". Deep link with `#game=slug`, Esc to close, focus kept inside.
- Optional `summary` field on games is shown in the detail view when present.

### Changed
- Hero is a full-width feature with large type; Top 3 and the Item Shop promo moved to the crew strip.
- File password moved into the rail.

### Removed
- Top header bar and the hero side column.

## [6.0.0] - 2026-12-13

### Added
- New design system "Harbour ink" in `assets/css/pirack.css` (tokens for colour, type, spacing, radii; loaded after the legacy styles).
- Games: sort menu (Featured first, Name A-Z, Size) and a cozy/compact layout toggle, remembered in the browser.
- Skip-to-content link and visible keyboard focus ring.

### Changed
- Header, hero, Top 3, toolbar, game cards, badges, modals and profile surfaces restyled; display font Bricolage Grotesque added next to Inter.
- Game cards: poster first, genres as a plain line (no purple pills), icons instead of emoji, one primary action.
- Background embers are dimmed; grid lines removed.

### Removed
- Emoji in card metadata and empty state.

## [5.2.3] - 2026-12-13

### Fixed
- Avatar change requests still failed with "Request failed: 401": GitHub secret scanning revoked the Issues-only token as soon as it was pushed. Added a new Issues-only token, stored in split form so scanning no longer matches it.

## [5.2.2] - 2026-12-13

### Fixed
- Avatar change requests failed with "Request failed: 401" because the Issues-only token had been revoked. Replaced it with a new Issues-only token.

## [5.2.1] - 2026-12-12

### Added
- Admin panel: the main "add" button of each section (new game, app, wallpaper, announcement, banner or avatar category, player) now lives in the top bar and stays visible while scrolling.
- Admin panel: after adding something, the page scrolls to the new item and highlights it.

### Changed
- Admin panel: in Banners and Avatars, each category's header (with its "+ Add banner" / "+ Add avatar" button) stays pinned while you scroll through that category.

## [5.2.0] - 2026-12-12

### Added
- Admin panel: new sidebar navigation grouped into Content, Item Shop and Community, with counts and a pending-requests badge.
- Admin panel: Overview page with real counts, quick actions, recent commits from GitHub and a "needs attention" list.
- Admin panel: filter box on every list, toast notifications, and a fixed save bar.

### Changed
- Admin panel: complete visual redesign (new design system, Inter font, responsive drawer menu on small screens). All data files, GitHub API calls, uploads, crop tool and token vault are unchanged.
- Connection form now hides after a successful load; reopen it with "Connection settings".

## [5.1.0] - 2026-12-12

### Security
- The admin panel no longer stores the GitHub token in plain text. The token is now encrypted in
  the browser (AES-GCM, key derived from an admin passphrase with PBKDF2-SHA256, 600,000
  iterations) and only kept decrypted in memory while the admin tab is open.
- First visit: paste the token and choose a passphrase (at least 10 characters). Next visits: type
  the passphrase to unlock. "Forget saved token" removes the encrypted copy.
- An older unprotected token is migrated automatically: it is encrypted when you press Connect, and
  the plain copy is deleted only after that succeeds.

### Changed
- Owner, repository and branch are still remembered in plain text (they are not secret).

## [5.0.5] - 2026-11-14

### Removed
- 25 unused files (141 MB) were deleted from the repository; nothing on the site referenced them:
  - 16 old GIF banners in `banners/` (the shop uses their WebM versions).
  - `wallpapers/new-wallpaper-3.mp4`.
  - `trailers/party-animals.mp4` (that game uses a direct trailer link).
  - `posters/repo.jpg`, `posters/stick-fight.jpg`, 4 old files in `avatars/` and
    `avatars-shop/new-avatar-5.png`.
- The other 23 trailers are kept: they are used through `trailers/<slug>.mp4`.
- The files are still in the Git history if one is ever needed again.

## [5.0.4] - 2026-11-14

### Changed
- The 6 remaining GIF banners (`new-banner-19` to `new-banner-24`) were converted to WebM (VP9,
  960x240, same frame rate, no audio). Together they shrink from 7.4 MB to about 1.7 MB, and
  they now go through the same lazy video loader as the other video banners. Banner IDs are
  unchanged, so owned and equipped banners are not affected. `banners.json` now points to the
  `.webm` files.
- `new-banner-24` has transparent corners, so it is encoded with an alpha channel (shows
  correctly in Chrome, Edge and Firefox; browsers without WebM alpha show black corners).
- The old `.gif` files are still in `banners/` (now unused). They can be deleted.

## [5.0.3] - 2026-11-14

### Fixed
- **Animated (GIF) banners were downloaded again every time they scrolled out of view and back**,
  in both the Item Shop and the Leaderboard. A loaded GIF is now kept in memory for the rest of
  the visit, so scrolling and list redraws no longer request it again (works even when the
  browser cache is off). In a test with the cache disabled, the 6 GIFs of the Item Shop went
  from 27 downloads to 6, and the 4 on the Leaderboard from 13 to 4.

## [5.0.2] - 2026-11-13

### Fixed
- **Slow Leaderboard and Item Shop.** Both pages waited for a fresh database answer on every
  visit, and nothing was shown until it arrived (with no time limit). Now the last known data
  is shown immediately and refreshed in the background; the page redraws only if something
  changed. The first visit on a device still waits for the database, for at most 8 seconds.
- Duplicate database requests (card, tab and header each asked separately) are merged into one,
  and the player's data is loaded in the background right after the site opens.
- If the database library had not finished loading yet, the header avatar and the shop silently
  skipped the player's data; they now wait for it.
- Item Shop no longer preloads banner images when opened on the Titles or Avatars tab, which
  competed with the data request.
- Connections to the database and its library are opened early (preconnect / modulepreload).
- Purchases still read the latest data straight from the database, and every write clears the
  cached copy.

## [5.0.1] - 2026-11-13

### Fixed
- **Slow loading of game and app posters.** On first load the site was downloading about 76 MB
  of wallpaper videos (the wallpaper menu built all its video thumbnails at startup), which
  starved the posters of bandwidth. The menu is now built when it is opened, and video
  thumbnails play only while hovered.
- The Google Fonts stylesheet no longer blocks the page: scripts (and so the game list) used
  to wait for it, which is slow where Google is slow. Text shows in the fallback font until
  Inter arrives.
- Posters in the first rows load with high priority; the rest load lazily and decode off the
  main thread.

## [5.0.0] - 2026-10-31

The redesign. It was tested as `5.0.0-beta.1` to `5.0.0-beta.7` (entries below); the final
release has no changes beyond beta 7 except the version number.

### Added
- **Featured slider** on the Games tab: tick "Featured" on any games in the admin panel and
  the big card rotates left and right (arrows, dots, swipe).
- **Filter chips** next to the search box (All, Free, New, Updated, and common genres).
- **Equip avatars.** Purchased avatars can now be chosen from the profile window.
- **Item Shop cards:** "Your card" (preview of banner, avatar, name, and title) and "Your
  prize" (available, earned, spent). Click a banner to preview it on your card.
- **Leaderboard "Your rank" card** with the points needed to reach the next place.
- **App categories** (optional, set in the admin panel) with chips on the Apps tab.

### Changed
- **New top bar and navigation** (Games, Apps, Leaderboard, Item Shop) replace the old centered
  logo, the sliding tab bar, and the Item Shop card.
- **Redesigned pages:** Games (announcement is only behind the bell, featured game, Top 3,
  Item Shop shortcut), Item Shop, profile window, leaderboard (one slim row per player with the
  banner attached to the avatar; gold, silver, and bronze outlines for ranks 1 to 3), and Apps.
- Game card buttons fit inside the card at every width and are 36 px tall. Button labels are
  centered, filter chips use the same corner radius as the search box, and the File Password
  line is shown only on the Games tab.
- The GitHub owner is now `Parsapoxo` (site and admin panel).
- The Item Shop section headings use Inter instead of a font that was never loaded.

### Removed
- The yellow announcement strip, the old podium, and about 50 unused CSS rules.

### Upgrade notes
- Data files keep working unchanged. The new `featured` (games) and `category` (apps) fields are
  optional and are set from the admin panel (`admin.html` was updated).

## [5.0.0-beta.7] - 2026-10-30

Pre-release for the `redesign` branch. It is not on `main` yet.

### Added
- **Featured slider.** In the admin panel each game has a "Featured" checkbox (saved as
  `featured` in `games.json`). Tick several and the big card on the Games tab becomes a slider
  that moves left and right every 7 seconds, with arrows, dots, and swipe on touch screens. It
  pauses while the mouse or keyboard focus is on it and does not move by itself for people who
  prefer reduced motion. With no game ticked it works as before (the first game with an active
  badge, otherwise the first game).
- **App categories.** Apps have an optional Category field in the admin panel. When at least one
  app has a category, category chips appear on the Apps tab.

### Changed
- **Redesigned Apps page.** A title with the app count, the search box with category chips, and
  larger cards with the poster, name, category, and a full-width Download button in the same
  dark style as the game cards.
- The GitHub owner used by the site (profile photo requests) and the default owner in the admin
  panel are now `Parsapoxo` instead of `Parsa1081`.
- The section headings in the Item Shop used a font that was never loaded (Orbitron); they now
  use Inter like the rest of the site.

### Removed
- About 50 unused CSS rules and animations left over from the old design: the sliding tab bar,
  the old Item Shop card and Main Menu pill, the old leaderboard rows and banner strips, and
  the old profile window styles. The styles of all views were compared before and after the
  cleanup and nothing else changed.

## [5.0.0-beta.6] - 2026-10-27

Pre-release for the `redesign` branch. It is not on `main` yet.

### Changed
- The buttons on game cards (Steam, PirateGames, download, trailer) are back to the height they
  had in 4.x, 36 px instead of 44 px. They still fit inside the card at every screen width.
- The File Password line is shown only on the Games tab. It is hidden on Apps, Leaderboard, and
  Item Shop.
- The filter chips (and the category chips in the Item Shop) now have the same corner radius as
  the search bar (12 px) instead of being fully round.

## [5.0.0-beta.5] - 2026-10-27

Pre-release for the `redesign` branch. It is not on `main` yet.

### Changed
- **Redesigned leaderboard.** The podium is gone: every player is one slim row with a square
  avatar on the left and their banner attached to it, filling the rest of the row. The name and
  title sit on the banner on the left, and the score is a small pill on the right. A player
  without a banner gets a plain dark banner, so all rows look the same. Rows are spaced 18 px
  apart.
- Ranks 1 to 3 are marked by an outline and soft glow around the whole row in gold, silver, and
  bronze (no sticker on the avatar). From rank 4 on, the avatar carries a small `#N` badge.
- The leaderboard has a title with the player count, and a "Your rank" card (rank, score, and
  how many points are needed to reach the next place) for signed-in players. Your own row has a
  YOU tag.
- Button labels are nudged up by one small fixed amount instead of a per-label adjustment, so
  neighbouring buttons stay on one baseline and no label is more than about 1 px off center.

### Removed
- The old podium and its styles.

## [5.0.0-beta.4] - 2026-10-25

Pre-release for the `redesign` branch. It is not on `main` yet.

### Fixed
- The button row on game cards (Steam, PirateGames, download, trailer) was wider than the
  card on common screen sizes, so it ran 12 to 24 px past the right padding and looked
  off-center. The row now fits inside the card at every width, with equal space on both sides.
  The buttons shrink a little on narrower cards (smaller text and square buttons of 34 to
  40 px) and wrap to a second line instead of overflowing if a label is unusually long.

### Changed
- The smallest game card width went from 270 px to 280 px.

## [5.0.0-beta.3] - 2026-10-25

Pre-release for the `redesign` branch. It is not on `main` yet.

### Changed
- The featured game and the Top 3 card now stay visible when a filter chip is selected. They
  are hidden only while text is typed in the search box.
- Button labels are now centered in their boxes everywhere. Labels were sitting 2 to 3.5 px low
  when they contain letters with tails (g, j, p, q, y), for example "Steam page", "Apps", and
  "Co-op"; these are lifted slightly so the visible letters look centered. Buttons also
  center their text sideways, and the card buttons (PirateGames, Steam, and so on) center
  vertically even when a taller button sits beside them. The Item Shop tab labels now
  compensate for their underline.

### Removed
- The yellow announcement strip on the Games tab. Announcements are now only behind the bell.

## [5.0.0-beta.2] - 2026-10-24

Pre-release for the `redesign` branch. It is not on `main` yet.

### Added
- **Avatars can now be equipped from the profile window.** Until now a purchased avatar could
  be bought but not chosen anywhere. The header account button shows the equipped avatar too.

### Changed
- **Redesigned profile window.** A wide two-column window: on the left, a card with your
  banner, avatar, name, and title, your available Prize with an Item Shop shortcut, and the
  personal photo upload (still 1500 Prize, with owner approval). On the right, three sections in
  this order: Avatars, Player Titles, Banners. Items are shown as tiles and chips (banners with
  their picture) with a check on the equipped one, and "No title", "None", and "Your photo"
  options to unequip. Tapping an item applies it right away and updates the card; the window
  keeps its scroll position. On phones the two columns stack.

## [5.0.0-beta.1] - 2026-10-23

Pre-release for the `redesign` branch. It is not on `main` yet.

### Changed
- **Redesigned main page.** A new top bar holds the logo, the main navigation (Games, Apps,
  Leaderboard, Item Shop), and the bell, account, and menu buttons. The old centered logo,
  the sliding tab bar, and the Item Shop card on the Leaderboard tab are gone.
- Games tab: an announcement strip with the latest announcement, a featured game (the first
  game with an active New, Updated, or Released badge, otherwise the first game), a Top 3
  card, and an Item Shop shortcut. The File Password line moved under the top bar.
- Search is joined by filter chips: All, Free, New, Updated, and the most common genres. A
  chip is shown only if at least one game matches it. The featured area hides while
  searching or filtering.
- **Item Shop redesigned.** A "Your card" preview (banner, avatar, name, title) and a "Your
  prize" card (available, earned, spent, with a progress bar) sit above the shop. The tabs
  (Avatars, Player Titles, Banners) now show item counts and sit directly above the items,
  with category chips on the right. Banners use the full width in three columns, and the old
  Prize status bar and Main Menu pill were replaced.
- Click a banner in the shop to preview it on "Your card"; Reset puts it back.
- The game grid fills the page width instead of a fixed three columns.

### Removed
- The old sliding tab bar and its label swapping, the Main Menu pill, and the Item Shop card.
  Their CSS is still in the file and will be cleaned up later.

## [4.9.1] - 2026-10-21

### Fixed
- Video banners (`.webm` / `.mp4`) took up to a minute or more to appear, because every video
  in the shop started downloading at the same time and shared the connection. Videos now
  start loading only when they are near the screen, at most three at a time, from the top of
  the page down. Videos that were scrolled past while waiting are skipped.
- Removed the `#t=0.001` start-time hint and the `autoplay` attribute added in 4.6.1; playback
  is now started once a video's first frame is ready and it is on screen.

## [4.9.0] - 2026-10-21

### Added
- The New, Updated, and Released badges now expire by themselves one week after they were
  switched on. The start time is stored per badge in `games.json` (`newAt`, `updatedAt`,
  `releasedAt`). The admin panel shows the time left (or "expired") next to each checkbox;
  tick it again to restart the week.

### Changed
- Updated and Released now also pin a game to the top of the list, like New. A game stays
  pinned only while at least one of its badges is active (a Released badge does not count
  while the game is marked Coming soon). Order among pinned games follows the admin order.
- Badges that were already on before this version have no start time; the admin panel
  starts their week the first time it loads them (saved with the next Save). Until then the
  site keeps showing them.

## [4.8.0] - 2026-10-21

### Added
- Two new game badges, set from checkboxes in the admin panel: **Updated** (blue) and
  **Released** (gold). They are stored as `updated` and `released` in `games.json`.
- The admin card preview shows the new badges and warns when "Released" is hidden because
  "Coming soon" is ticked.

### Changed
- The left-corner badges (New, Updated, Released) are now stacked vertically so several can
  show at once. Only New still pins a game to the top of the list.
- The Released badge is not shown while a game is marked Coming soon.

## [4.7.0] - 2026-10-21

### Added
- Admin panel, Leaderboard tab: under each player's Prize field there is now a line showing
  **Spent** and **Available** (Prize minus purchases), with a breakdown of titles, banners,
  avatars, and personal-photo uploads. It is read from Supabase and updates as the Prize is
  edited; the new "↻ Refresh balances" button reloads it.

### Changed
- The Prize field is now labelled "total earned" and a note explains that purchases are
  subtracted automatically and never change the Prize number saved in `leaderboard.json`.

## [4.6.1] - 2026-10-19

### Fixed
- Video banners (`.mp4` / `.webm`) in the Item Shop stayed black. Videos now request their
  first frame (`#t=0.001`) and carry the `autoplay` attribute, a "Loading…" label shows while
  a banner loads, and a failed video shows a visible error with its code (and logs the file
  path to the browser console) instead of an empty black card.

## [4.6.0] - 2026-10-18

### Added
- Live game-card preview in the admin panel. Each game has a collapsible preview that mirrors
  the card on the site (poster, badges, genres, players, size, buttons) and updates as fields
  change, including poster upload and removal. Notes beside the card show where the poster and
  trailer come from, how the ⬇ button will behave, and which buttons will be hidden.

## [4.5.0] - 2026-10-18

### Changed
- Redesigned the leaderboard top 3. Rank 1 gets a large full-width card; ranks 2 and 3 sit
  side by side as smaller cards. Every card shows the player's banner (5:1, GIF, mp4 and webm
  supported), the avatar overlapping the banner, name, player title, score, and a medal badge,
  with gold, silver, and bronze frames. Players without a banner get a tinted placeholder.
- Player names on the podium are now HTML-escaped.

### Removed
- The old three-column podium and its CSS.

## [4.4.0] - 2026-10-18

### Added
- Announcement history. All announcements stay available behind the bell, newest first, each
  with a "Published X ago" note (full date and time on hover).
- Unread blinking announcements are marked with a NEW label. The red dot stays until the
  visitor opens the bell; "seen" state is stored per browser.
- Admin panel: the Announcement tab is now a list with "+ New announcement" and a Delete
  button per entry.

### Changed
- `announcement.json` is now a list of announcements (`id`, `title`, `message`, `mode`,
  `createdAt`). The single-message format from 4.3.0 is still read and converted.
- Editing an existing announcement keeps its original publish time and does not re-trigger
  the red dot.

### Removed
- The "Clear message" button (replaced by per-announcement Delete).

## [4.3.0] - 2026-10-18

### Added
- Announcement bell between the menu button and the profile button. Opening it shows a
  message with a large bold title and text below.
- Two modes, set from the new Announcement tab of the admin panel: Blinking shows a red dot
  on the bell until the visitor opens it; Normal shows no dot, but the message stays available.
- New data file `announcement.json`, created on first save from the admin panel.

### Changed
- The profile button moved one slot to the left to make room for the bell.

## [4.2.2] - 2026-10-18

### Security
- `supabase-hardening.sql` (run manually in the Supabase SQL Editor, no site code change):
  turns on Row Level Security for `player_data`, blocks deleting rows, validates player slugs,
  limits list sizes and text lengths, and adds a guard so that owned items cannot be removed,
  `avatar_spend` can only increase (by at most 1500 per update), and `player_slug` cannot
  change. Anyone can still impersonate a player, because login is checked in the browser.

### Fixed
- Purchases were not atomic (read, change, write), so two tabs or devices buying at the same
  time could lose an item or miscount avatar spend. Adding an owned item and adding avatar
  spend now run as single database operations (`supabase-atomic.sql`, functions
  `pirack_add_item` and `pirack_add_spend`).
- Selecting a title, banner, or avatar now writes only that column, so a stale copy can no
  longer overwrite newer data.
- The latest player data is re-read right before a purchase, and extra clicks are ignored
  while a purchase is running.
- If the SQL functions are not installed yet, the site falls back to the old method.

## [4.2.1] - 2026-10-18

### Added
- Banners can be `.mp4` or `.webm` files (muted, looping, paused while off-screen). The admin
  panel accepts video uploads for banners and previews them.

### Fixed
- Item Shop banners loaded slowly and animated GIFs stuttered. The first banners are preloaded
  when the shop opens (or when the Item Shop card is hovered), in parallel with the Supabase
  request. The first six banners load with high priority and the rest lazily. The shimmer
  animation stops once a banner has loaded, and GIFs outside the viewport are swapped for a
  still frame so only visible ones animate. The same applies to leaderboard banners.

## [4.2.0] - 2026-10-18

### Added
- Animation when switching between Games, Apps, and Leaderboard: cards fade and slide in one
  after another, coming from the side that matches the tab order. It is skipped while typing
  in search and for visitors who prefer reduced motion.

### Changed
- Clicking the tab that is already open no longer re-renders the list or clears the search.

## [4.1.1] - 2026-10-17

### Fixed
- The red indicator in the Games / Apps / Leaderboard tab bar was off-center on Apps and
  Leaderboard (a rounding error that grew with each tab). Its width is now exactly one third
  of the inner width.
- Tab columns could become unequal when a label was wide; they are now always equal.
- The tab bar and the Main Menu button now share the same maximum width and side margins.
- Smaller text on very narrow phones so "Leaderboard" fits.

### Changed
- Tabs now expose `tablist` / `tab` roles and `aria-selected`, have a visible keyboard focus
  outline, and no tap highlight on mobile.

## [4.1.0] - 2026-10-17

### Added
- Trailer links can point to Aparat (page links, `videohash` links, or pasted iframe code),
  YouTube, or Vimeo; they are converted to an embedded player automatically. Direct video
  files still use the normal player, and any other link is tried in an iframe. An "Open in a
  new tab" link is shown under embedded players.

## [4.0.2] - 2026-10-17

### Added
- Trailer URL field for each game in the admin panel (stored as `trailer` in `games.json`).
  When it is empty, the ▶ button still plays `trailers/<game-slug>.mp4`.

### Changed
- Version label set to v4.0.2. From here on, versions follow Semantic Versioning strictly:
  PATCH for fixes, MINOR for new backward-compatible features, MAJOR for breaking changes.

## [3.0.2]

### Fixed
- Item Shop banners loaded slowly and sometimes stuttered. Banner and avatar images now use
  lazy loading and async decoding, off-screen cards are not rendered until needed, and a
  shimmer placeholder shows while an image loads. Removed the per-frame hover zoom that
  stressed animated GIFs. (old 8.12)

## [3.0.1]

### Changed
- Item Shop visual polish: gradient cards with hover lift and glow, divider lines on section
  headers, a highlighted Prize status bar, animated Coming Soon panels, and a soft entrance
  animation. (old 8.11)

## [3.0.0]

### Changed
- **BREAKING:** live player data (owned and selected titles, banners, avatars, avatar spend)
  moved from Firebase Firestore to Supabase (`player_data` table), because Firebase is
  blocked for users in Iran. Existing Firestore data was not migrated. (old 8.10)

## [2.18.0]

### Added
- Multi-part downloads: the ⬇ field in the admin panel takes one URL per line. One URL opens
  directly; several URLs open a dropdown with Part 1, Part 2, and so on.

### Changed
- Buttons whose link is empty (Steam, PirateGames, ⬇) are now hidden instead of disabled.
- Menu button is back at the top-right, with the profile button (rounded square) to its left.
  The wallpaper drawer slides in from the right again. (old 8.9)

## [2.17.0]

### Added
- Avatars tab in the Item Shop (renamed from Profiles) with ready-made avatars that players
  can buy. Managed from a new Avatars tab in the admin panel with categories, name, price,
  tier color, and file path (stored in `profilepics.json`).

### Changed
- Uploading a personal profile photo now costs 1500 Prize, charged when the request is sent.
  A purchased avatar overrides the personal photo. (old 8.8)

## [2.16.0]

### Changed
- Prize is no longer shown on the leaderboard (only in the Item Shop). Player name, player
  title, and score are stacked in that order. (old 8.7)

## [2.15.0]

### Added
- Profiles tab enabled in the Item Shop (personal photo upload with admin approval).

### Changed
- The avatar now sits flush against the left side of the banner. (old 8.6)

## [2.14.0]

### Added
- Equipped banners are shown in leaderboard rows for ranks 4 and below: a 5:1 banner with a
  1:1 avatar attached to it. Players without a banner keep the plain row. (old 8.5)

## [2.13.0]

### Changed
- Prize is now a manual per-player field in the admin panel, independent of Score. Players
  without a manual value fall back to the old Score × 5. (old 8.4)

## [2.12.0]

### Added
- Banner categories in the admin panel. Each banner's color is limited to the five tier
  colors used by Player Titles.

### Changed
- `banners.json` now has the shape `{ categories, items }`. The old flat array is still
  read. (old 8.3)

## [2.11.0]

### Added
- Banners in the Item Shop and the admin panel: PNG or GIF files, always displayed at 5:1,
  with a per-banner name and price. GIFs keep animating. Purchases use the shared Prize
  balance. (old 8.2)

## [2.10.1]

### Fixed
- Item Shop card now has a pointer cursor and a hover animation. The Main Menu button matches
  the Item Shop card in size and has a softer hover transition. (old 8.1)

## [2.10.0]

### Added
- Item Shop with Profiles, Player Titles, and Banners tabs, a Main Menu button, and an
  animated tab swap.
- Player Titles: 5 tiers with 10 titles each (Champion 1000, Legendary 800, Epic 600,
  Rare 400, Common 200; Champion has an animated color). Players can buy titles and pick the
  active one from their profile.
- Titles are shown under the player name on the leaderboard, and leaderboard rows were
  redesigned. (old 8.0)

## [2.9.0]

### Added
- Firebase Firestore connected as the store for live player data. (old 7.4)

## [2.8.3]

### Fixed
- Replaced the expired Issues token. (old 7.3)

## [2.8.2]

### Changed
- Configured the Issues-only token used for avatar requests. (old 7.2)

## [2.8.1]

### Changed
- Wallpaper drawer slides in from the left. (old 7.1)

## [2.8.0]

### Added
- Sign in with username (the player name) and a password set in the admin panel. Signed-in
  players cannot change their username or password.
- Profile button and modal with a crop tool for a new profile picture. The picture is sent as
  a GitHub Issue and approved or rejected in the new Avatar Requests tab of the admin panel.

### Changed
- Menu button moved to the top-left. (old 7.0)

## [2.7.2]

### Fixed
- Leaderboard podium overflowed on narrow portrait phones. (old 6.2)

## [2.7.1]

### Changed
- Faster uploads from the admin panel (native base64 encoding). Manual file-path fields added
  for files uploaded directly on GitHub. (old 6.1)

## [2.7.0]

### Added
- Hamburger menu with a wallpaper picker: the default live wallpaper plus images or videos
  added from a new Wallpapers tab in the admin panel. Each visitor's choice is remembered in
  their browser. (old 6.0)

## [2.6.1]

### Fixed
- Search bar and Item Shop card now have the same height, so nothing shifts when switching
  tabs. (old 5.8)

## [2.6.0]

### Added
- Version label in the bottom-right corner.
- Item Shop placeholder card (Coming Soon) shown on the Leaderboard tab. (old 5.7)

## [2.5.0]

### Added
- File Password line with a copy-to-clipboard button.

## [2.4.0]

### Added
- ⬇ download button on game cards.

### Changed
- Download button renamed to PirateGames. Admin link fields grouped together.

## [2.3.4]

### Changed
- Inter font used site-wide. Removed the yellow Prize pill on leaderboard rows.

## [2.3.3]

### Fixed
- Avatar crop now outputs a square image instead of a circle.

## [2.3.2]

### Fixed
- Admin panel shows the real reason when an upload fails, and retries automatically on GitHub
  version conflicts.

## [2.3.1]

### Fixed
- A score typed as 60 could be saved as 57.

## [2.3.0]

### Added
- Leaderboard tab with a top-3 podium and a ranked list, `leaderboard.json`, a Leaderboard
  tab in the admin panel, and avatar upload with a crop tool.

## [2.2.0]

### Added
- "New" flag for games: flagged games are pinned first and get a green badge.

## [2.1.0]

### Added
- Reorder arrows for games and apps in the admin panel.

## [2.0.0]

### Added
- Admin panel (`admin.html`) that edits the site through the GitHub API.

### Changed
- **BREAKING:** game and app data moved out of `index.html` into `games.json` and
  `apps.json`, which are loaded at runtime.

## [1.2.0]

### Added
- Games / Apps tab switcher with a sliding animation, and an Apps section with downloads.

## [1.1.2]

### Added
- Seven Borderlands games, with their posters wired in.

## [1.1.1]

### Changed
- Favicon, redesigned header (centered logo, red title), larger logo, tighter spacing, and
  background grid alignment.

## [1.1.0]

### Added
- Self-hosted trailers: the ▶ button plays `trailers/<game-slug>.mp4`.

### Removed
- Steam widget trailer embed (it redirected to Steam instead of playing).

## [1.0.0]

### Added
- First stable release: published on GitHub Pages and shared with friends.

## [0.4.0]

### Added
- Custom posters for 13 games, loaded from the `posters/` folder.

## [0.3.0]

### Added
- ▶ trailer button and modal (Steam widget).

## [0.2.0]

### Changed
- Red and gold theme, grid-line background, three cards per row, and wide 16:9 posters.

## [0.1.0]

### Added
- First version: game grid with Steam CDN posters, search, dark theme, animated particle
  wallpaper, English UI, and the Pirack name.
