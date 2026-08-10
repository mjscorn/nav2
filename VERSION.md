# Prototype version numbers

Cover-screen badges read from `CONCEPT_LIVE_VERSIONS` in `index.html`. Bump the relevant concept(s) on every deploy.

## Numbering rules (semver-style)

| Part | When to bump | Examples |
|------|----------------|----------|
| **Major** `X.0.0` | New nav paradigm, concept fork reset, or removal of a primary journey | Concept picker fork, collapsed peek rail, hub/spoke canvas |
| **Minor** `x.Y.0` | New user-facing capability or interaction model | Bookmarks focus mode, L0 pinning/reorder, hover flyouts in peek |
| **Patch** `x.y.Z` | Fixes, polish, copy, tooltip/layout tweaks, single-bug fixes | Pin flash fix, label width fix, version badge |

**Concept A vs B**

- Bump **both** when a change ships in shared hybrid nav code.
- Bump **only B** when the change is B-exclusive (hub/spoke, L0 chevrons, spoke panel, B nav width rules).
- Bump **only A** when the change is A-exclusive (inline L1 expand, A-only layout).

On each deploy commit, note the new version(s) in the commit message and add a row below.

## Current versions

| Concept | Version | Commit |
|---------|---------|--------|
| A | **1.13.9** | *`b32221d`* |
| A + B | **1.13.16** | *`b32221d`* |
| B | **1.14.21** | *`b32221d`* |

## Release history

| Version (A / B) | Commit | Summary |
|-----------------|--------|---------|
| 1.13.9 / 1.13.16 / 1.14.21 | *`b32221d`* | A+B L0 pins moved to Customize only; tighter Bookmarks→Reports spacing; remove Accounting Rules section gap |
| 1.13.7 / 1.13.14 / 1.14.19 | *`8f40a5c`* | Financial Planning L2 guide line; inset L2 hover/active; 8px L0/L1 row padding; L0 hover chevron matches icon color |
| 1.13.6 / 1.13.13 / 1.14.18 | *`279de0d`* | Bump left-nav L0 and L1 label size to 14px across all prototypes |
| 1.13.5 / 1.13.12 / 1.14.17 | *`dc35378`* | Darker L0 labels (weight 400/500); heavier IA rethink icon strokes and raster filter |
| 1.13.4 / 1.13.11 / 1.14.16 | *`535bfaf`* | L0 hover scale via transform (no crop); fix IA rethink notifications dropdown icon; Customize scales on hover |
| 1.13.3 / 1.13.10 / 1.14.15 | *`16f80b7`* | Figma L0/L1 typography (12px), 20×20 L0 icon slot, unified nav surface `#F0F4F6`, IA rethink payroll icon |
| IA rethink | *`f9b1668`* | Figma SVG L0 nav icons; Inbox in global top bar |
| 1.13.9 (A+B) | *`7cddfd0`* | Bookmarks-only view: keep Customize and Add new in bookmarks list; remove Add current page |
| 1.13.8 (A+B) | *`3a80d39`* | Keep concept picker in-memory only so URL stays unchanged and refresh returns to intro |
| 1.13.7 (A+B) | *`1d008aa`* | A+B L0 hover: icon scale, trailing chevron, pin 8px left of chevron; `#a-ab` preview link and routing fixes |
| 1.13.6 (A+B) / 1.14.14 | *`878f160`* | A+B hybrid concept: expanded-nav hover flyouts, 400ms dwell, titleless collapsed flyouts, warm L0 switching, suppress-after-collapse |
| 1.12.11 / 1.14.11 | *`050e751`* | Collapsed-nav expand affordances, default landing page combobox rebuild, tooltip and search focus polish |
| 1.12.10 / 1.14.10 | *`497a079`* | Rename bulk L1 control to Reorder all with grip icon; match navigation customize tab typography to 14px nav sizing |
| 1.12.9 / 1.14.9 | *`500a577`* | Customize modal bulk page edit (Edit button), full-row drag with scaled ghosts and edge auto-scroll; Concept A cross-L0 L1 reorder with hover-to-expand |
| 1.12.8 / 1.14.8 | *`5ea9198`* | Thicker-stroke active notifications bell; company switcher/profile mark typography; invoice trowser canvas scroll with fixed footer and 20px form gap |
| 1.12.6 / 1.14.6 | *`b8149bd`* | Payroll run scenario swaps Sam Patel and Alex Kim order; pre-fill Alex Kim with 80 hours |
| 1.12.5 / 1.14.5 | *`05d4efc`* | Remove auto-focus from AI panel and company switcher search fields on open |
| 1.12.4 / 1.14.4 | *`86363ea`* | Gray #21262A active header utility icons; sync Notifications filled bell from Figma |
| 1.12.3 / 1.14.3 | *`fd196a8`* | Figma filled Tasks and Notifications active icons; #21262A inactive and primary-blue active header utility icon colors |
| 1.12.2 / 1.14.2 | *`a71e275`* | Utility header icons use underline-only active state without background fill |
| 1.12.1 / 1.14.1 | *`5622123`* | Utility panel expand affordance with not-yet-prototyped modal; AI zero-state primary-blue links and 20px starter spacing |
| 1.12.0 / 1.14.0 | *`40b0b17`* | Header Tasks, Notifications, and Inbox utility side panels with shared dock, canvas-locked panel swap, and primary-blue active indicators |
| 1.11.2 / 1.13.2 | *`786d964`* | Invoice detail footer actions by status; More actions dropdown with print, share, and archive |
| 1.11.1 / 1.13.1 | *`c2f2dcb`* | Canvas detail panels clip inside main canvas when AI panel is open; payroll run uses zero overtime |
| 1.11.0 / 1.13.0 | *`02ee028`* | Payroll step transitions, missing-hours modal, post-run overview banner, print confirmations, sales funnel sentence case |
| 1.10.0 / 1.12.0 | *`148e9c9`* | Payroll overview and employees pages, multi-step run payroll trowser, Create menu Run payroll action, biweekly pay period |
| 1.9.9 / 1.11.3 | *`d2a7f24`* | New invoice trowser canvas uses solid slate blue (#7A93A2) instead of semi-transparent primary |
| 1.9.8 / 1.11.2 | *`898d38c`* | Bank transactions match proof panel with record links, P&L-style category dropdown, fixed table columns, Stripe matches INV-1047 |
| 1.9.7 / 1.10.7 | *`7819dd0`* | Bank transaction cards equal height with shared edit action; P&L comparison column headers stick below filters on scroll |
| 1.9.6 / 1.10.6 | *`4b0bb43`* | Invoice product typeahead opens full catalog on focus; prototype field focus uses primary blue active stroke with orange reserved for keyboard tab |
| 1.9.5 / 1.10.5 | *`56405c2`* | Sales funnel invoice mock totals with abbreviated amounts; cash flow bar gradients |
| 1.9.4 / 1.10.4 | *`0cec5df`* | Equalize home widget row heights; cash flow chart fills stretched card |
| 1.9.3 / 1.10.3 | *`8c831e6`* | Sales funnel hover View details uses secondary button style |
| 1.9.2 / 1.10.2 | *`ddd3d2a`* | Home dashboard charts from mock data, Butterscotch palette, enter animations, sales funnel blue accents |
| 1.9.1 / 1.10.1 | *`cb2bd0a`* | Home bank accounts widget logos from Figma, circular white badges, add-another-bank row |
| 1.9.0 / 1.10.0 | *`5770b77`* | New invoice trowser with catalog typeahead, products & services page, send flow with confirmation modal, customer actions and panel polish |
| 1.0.0 / 1.0.0 | `fe13fa4` | Initial hybrid nav export |
| 1.0.1 / 1.0.1 | `e9d8a51` | Dark mode, bookmarks, platform flows |
| 1.0.2 / 1.0.2 | `a1a2b28` | Fix thin L1 labels on Pages |
| 1.0.3 / 1.0.3 | `7cf5fbe` | Canvas bottom-right corner radius |
| 1.0.4 / 1.0.4 | `f6e3b80` | Omni panel OS corner when open |
| 1.0.5 / 1.0.5 | `bbd2fe2` | Collapsed page overflow menu |
| 1.1.0 / 1.1.0 | `ad47a14` | Concept D nav toggle, header controls |
| 1.2.0 / 1.2.0 | `b11d6ba` | Bookmarks focus toggle |
| 1.2.1 / 1.2.1 | `6ba8f0a` | Bookmarks add-new row outside focus |
| 1.3.0 / 1.3.0 | `2d66b67` | Collapsed-nav icon peek rail |
| 1.3.1 / 1.3.1 | `8266170` | Peek tooltips, dark flyouts |
| 1.3.2 / 1.3.2 | `1d31d3e` | Bookmarks flyout navigation |
| 1.3.3 / 1.3.3 | `7f84db8` | Omni full-screen expand modal |
| 1.4.0 / 1.4.0 | `8c49703` | Concept picker (fork A & B) |
| 1.4.1 / 1.4.1 | `dd66ad7` | Concept picker card polish |
| 1.4.2 / 1.4.2 | `52c059c` | L1 bookmarks, search, flyouts |
| 1.4.3 / 1.4.3 | `3b44c40` | Fix blank local preview |
| 1.4.4 / 1.5.0 | `4fd3c41` | L0 pinning/reorder; B hub/spoke (B minor) |
| 1.4.5 / 1.5.1 | `0397944` | Create pinned-action pin flash fix |
| 1.4.5 / 1.5.0 | `75d266e` | Pin hints, drag polish, peek Bookmarks flyout |
| 1.4.6 / 1.5.1 | `4d45edb` | Grabber resize UX, AI panel nav restore, FP flyout polish, version badges |
| 1.4.7 / 1.5.2 | `c79e9a4` | Cover badge prefix v1.x.x |
| 1.4.8 / 1.5.3 | *`fd96ec8`* | L1 reorder grab cursor matches L0 hold behavior |
| 1.4.9 / 1.5.4 | *`9815c4e`* | Unpin keeps hidden section collapsed; overflow counter pulse |
| 1.4.14 / 1.5.9 | *`4a105c4`* | Bank transactions categorize table; nav polish (app icons, collapse toggle) |
| 1.5.0 / 1.6.0 | *`03a2aa2`* | Invoices and customers tables, customer flyout with edit mode, bank tx polish |
| 1.6.0 / 1.7.0 | *`bce3104`* | Standard reports and P&L drill-in, global search page navigation, toolbar and search polish |
| 1.6.1 / 1.7.1 | *`16568c3`* | Page surface #F0F4F6 with stronger nav hover and active states |
| 1.7.0 / 1.8.0 | *`9d0988a`* | Invoice detail panel, flyout hover polish, P&L report period dropdown, bank card badge contrast |
| 1.8.0 / 1.9.0 | *`89820dd`* | Global search for customers and invoices, softer nav hover/active states, P&L period dropdown dismiss |
| 1.8.1 / 1.9.1 | *`ecfb4d5`* | IDS notification-thin header icon, home widgets and hero polish, P&L table cleanup, nav interaction fixes |
| 1.8.2 / 1.9.2 | *`9b521c7`* | Concept A inline expand scroll keeps L1s above Customize, synced with open animation |

*Next version-badge commit: patch as needed.*
