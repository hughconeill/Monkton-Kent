# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Sphinx documentation site recording the history of Monkton (Thanet, Kent) — led by
Stuart Horsburgh. It started focused on St Mary Magdalene church (architecture, clergy
back to 1291, bells, war memorial, and a full churchyard survey) and has since grown to
cover the village's Anglo-Saxon/medieval origins, Terry Marsh's reminiscence columns,
Stuart's research section (his 1926 centenary walk and more), listed buildings, other places named Monkton worldwide, a
photo gallery, a Credits page, a mailing-list sign-up page, and a version history page — see "Architecture" below for the current page list.
Content is Markdown via MyST, rendered with the Furo theme, and deployed to GitHub
Pages. See `PROJECT-BRIEF.md` for scope/handover and `README.md` for local setup.

## Commands

```bash
source .venv/bin/activate          # venv already exists at .venv/
pip install -r requirements.txt    # install/update deps

make html                          # build to build/html/
make clean                         # remove build/ (use `make clean html` after adding/
                                    #   moving pages: incremental builds leave stale sidebars)
make livehtml                      # live-reload dev server (needs sphinx-autobuild,
                                    #   not currently in requirements.txt — pip install it first)
python3 -m http.server -d build/html 8000   # serve a built site locally
make book                          # build the three printable PDF volumes (needs
                                    #   LibreOffice) - see scripts/README.md
```

There is no test suite or linter configured — "correctness" here means the site builds
without Sphinx warnings/errors and renders as expected.

## Architecture

- `source/conf.py` — Sphinx config: MyST + `sphinx_copybutton` + `sphinx_design`
  extensions, Furo theme, brand colors, logo/favicon. Also loads
  `source/_static/custom.css` (via `html_css_files`) for style tweaks the
  theme's `html_theme_options` can't express — currently just left-aligning
  the sidebar logo, which Furo centers by default. `html_js_files` loads
  GoatCounter analytics (`gc.zgo.at/count.js`, pointed at the
  `monkton-kent.goatcounter.com` account) on every page via the
  `data-goatcounter`/`async` attributes Sphinx attaches to the tag — no
  separate script file or template override needed.
- `source/index.md` — home page. Its `toctree` is the actual site nav; only pages
  listed there (directly or via a nested `toctree`) are reachable/built into the
  visible site. **When adding a new page, it must be added to a `toctree` or it
  won't appear in the sidebar.**
- **Live content**: `source/church/` and `source/history/` are linked from
  `index.md`. `source/church/index.md` has its own `toctree` fanning out to
  `short-guide.md`, `bells.md`, `clergy.md`, `churchyard/index.md` (which itself
  fans out to `names-alphabetical.md`, `numbered-stones.md`,
  `survey-by-location.md`, `register-appendix.md` — the churchyard survey data),
  `richard-culmer.md`, `war-memorial.md`, and `memorials-inside.md`.
  `memorials-inside.md` numbers the 19 memorials as a Markdown ordered list
  (location in `*\[ … \]*` after the number). Each inscription sits in a
  shaded serif panel: a contentless ```` ```{rst-class} inscription ```` block
  immediately before an ```` ```{epigraph} ```` block (styled by
  `blockquote.inscription` in `custom.css`; the book converter drops
  `rst-class` and prints the epigraph as an indented italic quote). Register
  notes go *below* the panel as a "**From the parish registers:**" bullet
  list (name in bold caps, who they are, then the register facts; flag
  disagreements with the stone in italics), plus "**Family links:**" bullets
  cross-referencing other memorials. Don't nest bullet lists there — the
  converter flattens them.
  `war-memorial.md` gives each man on the memorial a `###` subheading
  (rank, name, dates, age) followed by his short biography (from the Dec
  2026 "MONKTON WAR MEMORIAL" document), under `## 1914 – 1918`,
  `## 1939 – 1945` and `## Names added later`; then the two non-Monkton
  servicemen buried in the churchyard, and two poems (line breaks via MyST
  trailing-backslash hard breaks). Commonwealth War Graves Commission
  details are not a separate section: where a man has a CWGC record, a
  bold "**Official record:**" paragraph with the CWGC link (service no.,
  next of kin, grave number/position) follows his biography.
  `source/history/terry-marshs-memories/` ("Terry Marsh's Memories",
  structured like Stuart's Research: an `index.md` with an introduction and a
  plain contents table) holds Terry Marsh's two Monkton News series, extracted
  from scanned `.docx` copies and, for the last instalments, from the
  magazine's PDF issues: `monkton-memories/` (childhood/village-life
  reminiscences, `01-`…`22-`, Sept 2022–June 2024) and `farming-life/` (his
  working life on local farms from 1976 on, `01-`…`27-`, Sept 2024–Nov 2026).
  Each article page ends with a `*Terry Marsh*` byline and an "Originally
  published in the Monkton News (Month Year)." line. Both series are complete
  as of the November 2026 issue (the editor says Terry may return some day —
  if he does, add new numbered files and update the "complete" wording in the
  section index, `farming-life/index.md` and the book manifest's `credit`).
  These folders moved from `history/monkton-memories/` and
  `history/farming-life/` in v2.1; `conf.py`'s `MOVED_DIRS` +
  `build-finished` hook writes meta-refresh redirect pages at the old URLs —
  keep it (or extend it) if pages move again.
- `source/history/index.md` has a "Featured" table (not a `{grid}`) linking
  `source/history/stuarts-research/index.md`,
  `source/history/terry-marshs-memories/index.md`,
  `source/history/farming/index.md`, `source/history/village-life/index.md`
  and `source/history/other-articles/index.md`; its toctree also lists
  `source/history/origins.md` (Anglo-Saxon/medieval Monkton, sourced from
  British History Online's Hasted transcription and the Kent Archaeological
  Society journal). `source/places.md` (linked from the root `index.md`) lists
  Monkton's 22 Historic England-listed buildings.
  `source/other-monktons.md` lists other places named Monkton worldwide
  (England, Wales, Scotland, North America, plus one non-place curiosity),
  grouped into Markdown tables by region. Unlike the rest of the site, these
  pages cite external web sources with inline Markdown links directly in
  the prose, rather than the footnote-to-`sources.md` convention below — there
  is no `sources.md` in this project (an earlier placeholder version was
  removed; it hasn't been recreated).
- `source/history/stuarts-research/` ("Stuart's Research") is Stuart
  Horsburgh's folk history of Monkton, converted from his Word document
  `Stuarts_Monkton_History.docx` (Nov 2026). It replaced the earlier
  single `history/monkton-1926.md` page (now deleted — old links to
  `history/monkton-1926.html` 404). `index.md` holds his general
  introduction and a contents table (a plain table, not `{grid}` cards, so
  the page stays printable by the volume converter); `centenary-walk/index.md`
  has the walk introduction, "The world in 1926", "Monkton in 1926", the
  route summary and the map PDF download
  (`source/_static/monkton-1926-centenary-mile-walk-map.pdf`);
  `centenary-walk/zone-1.md`…`zone-4.md` each open with that zone's map
  image (`_static/images/monkton-1926-zone-N.jpg`) followed by one `##`
  heading per house ("Left:/Right:" marks the side of the street on the
  first house of a group), with census/directory/Parish Council guide
  records as bullets with a bold date label. Stuart's own uncertainties
  (the `???` in his document) are kept as `{admonition} Stuart's query`
  boxes or a trailing "(?)" in headings, and unplaced 1901 census entries
  sit in "1901 census – entries not yet matched to a house" boxes — don't
  silently resolve these. Sibling pages: `special-stories.md`,
  `bernard-cole-interviews.md`, `parish-council-chairmen.md`,
  `final-thoughts.md`. Stuart's text is kept close to verbatim, including
  his convention of SURNAMES in capitals. When he sends a revised document,
  diff it against these pages rather than re-converting from scratch.
- `source/history/other-articles/` ("Other Articles", added on the
  `Version_3` branch, Dec 2026) holds one-off articles by contributors other
  than Stuart and Terry: an `index.md` with an introduction and a plain
  contents table (one row per article — add a row and a toctree entry for
  each new article), then one page per article with the author's byline (plus a "Found and shared
  by: Karen Wolstenhulme" credit for articles from her archive)
  under the title and photos as `photo-thumb` `{figure}`s (also added to
  `gallery.md`, and the author to `credits.md`'s "Other contributors"). The toctree entry uses an explicit short title (`Monkton and the War <monkton-and-the-war>`) so the sidebar stays tidy while the page keeps its full heading; photo captions end with *Photo: <name>.*.
  First article: `monkton-and-the-war.md`, Andy Kershaw's history of the
  village's WW2 defences (supplied as Markdown, Dec 2026). Second was
  `hopping-in-kent.md`, which moved to `history/farming/` in Version 4 (see
  below). Third:
  `monkton-village.md`, Michael David Mirams's history of the village — a
  chapter from a book whose title and date are still unknown (the page says
  so under the byline; update it when the book is identified); photos
  `MV01-…`–`MV03-…`, photographer unknown. Its line on the Royal Exchange
  ("still an inn in 1884") differs from Stuart's zone 4 (no longer an inn by
  the 1881 census) — left as the author wrote it, with a "Conflicting
  evidence" admonition after that paragraph. Fourth (Version 4):
  `gilbert-rumbold-waggon-cottage.md`, two pen-and-ink drawings of Waggon
  Cottage by the illustrator Gilbert Rumbold (`WC01-…`, `WC02-…`), with a
  quoted memoir of him; no byline (the author of the source notes is
  unknown). The section isn't
  in any PDF volume — add it to `scripts/book_manifest.yaml` if wanted.
- `source/history/farming/` ("Farming") and `source/history/village-life/`
  ("Village Life") were added on the `Version_4` branch (Dec 2026), each
  with an `index.md` (introduction + plain contents table, like Other
  Articles) and linked from the "Featured" table in `history/index.md`.
  Farming holds `hopping-in-kent.md` (W. A. Deighton, moved from
  Other Articles: `conf.py`'s `MOVED_DIRS` redirects the old URL; photos
  `Hop01-…`–`Hop08-…`, John Topham Picture Library),
  `walters-hall-hops.md` (three hop-picking newspaper cuttings, 1950s–1964,
  photos `Hop09-…`–`Hop15-…`) and `farm-news-1957.md` ("Other Farming Stories"; the file name was kept
  when it was retitled, so its URL didn't change: Gore Street Top
  and turkey plucking, `Farm01-…`–`Farm03-…`). Village Life holds
  `may-queen-1950.md` and `fete-and-flower-show.md` (1963 beauty-queen
  heat, 1965 church fete; `VL01-…`–`VL04-…`). These are transcribed
  newspaper cuttings: short cuttings are grouped onto one page under `##`
  headings, each with an italic line saying what is (and isn't) known of
  the newspaper/date, the text exactly as printed (spellings kept), the
  paper's photo reference numbers (B.…/G.…) after captions, and any
  editorial note or doubt in plain prose after the text. Where a cutting
  disagrees with another page (e.g. Gore Street Top's milk yield vs
  Stuart's Special Stories), use a "Conflicting evidence" admonition.
  New cuttings on farming or village events go in these sections.
  Version 4 is mainly material from Karen Wolstenhulme's archive (all the
  Version 4 cuttings and the Rumbold drawings so far): each such page ends
  with a `## Credits` bullet list (text/photographs, then "**Found and
  shared by:** Karen Wolstenhulme, from her archive…", as on
  `hopping-in-kent.md`), and `credits.md`'s Karen section lists what her
  archive has given — extend that list as more of her material goes up.
  Karen's scans arrive as numbered files (`Karen_NN…`) plus
  `Karen_inventory.docx`, whose Word-numbered list (count numbered
  paragraphs only; an unnumbered paragraph after #4 belongs to #4) gives
  each item's description — use it for captions. Her images are named
  `KWNN<letter>-<slug>` (NN = inventory number, letter = sub-item), e.g.
  `KW28b-monkton-pointer-horse-and-cart`. Images already on the site are
  not re-added (e.g. #5's engravings, #10's Post Office and Monkton Village
  115844, #14's Church & Stocks, #42's thatched-cottage card = the site's
  "Monkton Street 1916"). Postcards that are just photos go in the gallery
  folders; newspaper cuttings with text go in History (Village Life:
  `coronation-1953.md`; the 1969 fete is on `fete-and-flower-show.md`).
  Later batches arrived pre-processed (the user transcribed them with Claude
  desktop): a `.md` per item plus already-cropped/cleaned photos, and
  "Original - …" full scans of each cutting. Use the `.md` text (adapting
  it to the conventions here) and the cleaned photos; the originals go up as
  `KWNN-…-cutting` / `-page` images shown at the end of each cutting's section
  as "The whole cutting … (click to enlarge)". Village Life also has
  `monkton-1966.md` (Isle of Thanet Gazette feature), `focus-on-monkton-1970.md`
  (Thanet Times), `monkton-school.md` (1974–1991) and `village-news.md`
  (1931, 1971, 1972 and 1987 short cuttings), `down-memory-lane.md`
  (Monkton News census articles 1851–1901 and "An Ancient Highway"),
  `silver-jubilee-1977.md` and `golden-jubilee-2002.md` (the
  Parish Council's 2002 booklet – its parish-information page and the
  contact names/addresses/phone numbers are deliberately left out for
  privacy); Farming's `farm-news-1957.md` has the
  Thanet Down rams. Not reproduced, by decision: the two British Pathé
  "layout only" stocks stills (watermarked, need a licence – the
  stocks-on-film page links to the free film instead).
- `source/history/houses-and-places/` ("Houses & Places", Version 4) holds
  pages about particular houses/places built from Karen's photos and
  documents: `golden-point-farm.md`, `mens-institute.md`,
  `walters-hall-caravan-site.md` (the caravan-site postcards),
  `auction-1912.md` (transcribed 1912 auction particulars – Lot 2 is Delce
  Cottages/Old Post Office, Lot 3 Church Row), `old-post-office.md` (the
  rare post box), `seamark.md`, `historic-maps.md` (the medieval *Mappa
  Thaneti Insule* of about 1414, then 1769–1881, including an 1840s engraved
  Isle of Thanet map) and
  `stocks-on-film-1937.md`. They link into the Centenary
  Mile Walk with `{ref}` to MyST targets placed before Stuart's headings
  (`(golden-point-farm)=`, `(mens-institute)=`, `(delce-cottages)=`,
  `(waggon-cottage)=`, `(church-row-cottages)=`,
  `(walters-hall-caravan-site)=`, `(forge)=`, `(old-post-office)=`,
  `(glenfred)=`, `(monkton-school)=`, `(field-house)=`, `(docker-hill)=`,
  `(monkton-court-farm)=`, `(village-stocks)=`); the PDF converter skips these target
  lines. On Stuart's pages (which are in a PDF volume) link out with plain
  Markdown links, not `{doc}` – the converter doesn't understand roles.
  Karen's photos are also embedded in the Centenary Walk where a house had
  none (oasts, Drake & Fletchers, Methodist Chapel, Golden Point, Men's
  Institute, Waggon Cottage, Parsonage Farm, The Drove; then the Forge,
  the Old Post Office, Delce Cottages' post box, Rolfe's "Glenfred", Field
  House, Docker Hill and Monkton Court Farm from the 1966 feature) and the Seamark
  photo in Special Stories, with captions ending *From Karen Wolstenhulme's
  archive.* Waggon Cottage is now Cherry Tree Cottage (user, Dec 2026) –
  noted in an "Update" box on zone 3 without merging Stuart's separate
  "Cherry Tree Cottage (?)" entry. Other Articles also has
  `royal-engineers-1940.md` (only the Monkton passage of a web memoir is
  quoted), `jonathon-cole-50-years.md` (Minster Matters, 2018 – the magazine spells
  him "Jonathon", the rest of the site "Jonathan"; not harmonised) and
  `david-cawley-address.md` (author/date/place unknown, marked "Still to be
  confirmed"; `church/bells.md` links to it).
- `source/mailing-list.md` embeds a Brevo sign-up form as an `<iframe>` inside
  a ```` ```{raw} html ```` block (the iframe was chosen over Brevo's HTML embed so
  Brevo's CSS/JS can't clash with Furo, and form edits made in Brevo show up
  without a redeploy). The same iframe is also embedded under a
  "Mailing list" heading in `about.md`, and `index.md` has a "Mailing list"
  heading with a one-line link to the page, followed by a "Tips on using the
  website" `{admonition}` (Search box, Downloads, mailing list), just above
  the Table of Contents (the mailing list is deliberately not a home-page
  card — the aim is for only interested visitors to sign up). If the form's length changes in Brevo, adjust the
  iframe's `height` in **both** `mailing-list.md` and `about.md` so there's
  no inner scrollbar (currently 650). Subscribers are managed in
  Brevo, not in this repo.
- `source/downloads.md` offers the printable PDF volumes (see "The printable volumes"
  below); its volume list is generated by `make book`.
- `source/version-history.md` is a newest-first table of site releases
  (1.0 launched in the November 2026 Monkton News; 1.1 on 5 Nov 2026; 2 in the December 2026 Monkton News; 2.1 shortly after, adding Terry Marsh's final articles; 2.2 on 28 Nov 2026; 3.0 on 9 Dec 2026, adding Other Articles and the gallery folders; 4.0 on the `Version_4` branch, dated 20 Dec 2026, adding Farming, Village Life and Houses & Places from Karen Wolstenhulme's archive), linked
  from the root `toctree` and from `about.md`. **Add a row (and bump the
  version admonition at the top of `index.md` to match) (for the Version 2
  releases the Date column reads "December '26 release (DD-Mon-YY)" — the
  edition they belong to, then the actual publish date in brackets) whenever a
  significant update goes live** — new pages, sections, features, or a
  substantial batch of new material such as photos or articles. (Exception:
  for the small 2.1 release the user chose to keep the home-page admonition
  summarising Version 2 — ask before bumping it for a point release.) Routine data
  corrections and typo fixes (e.g. the 7 Nov 2026 memorial/churchyard
  corrections) do not get an entry. When a change is significant, prompt the
  user to add the row before pushing to `main`, and to bump `version:` in
  `scripts/book_manifest.yaml`. Don't rebuild the PDF volumes unless asked —
  see "The printable volumes" below.
- The original scaffold also included `source/history/the-mill.md`,
  `source/history/twentieth-century.md`, `source/people/`, `source/faq.md`,
  `source/timeline.md`, and an earlier placeholder `source/sources.md` —
  these were removed for being unfinished (bracketed placeholders, never
  wired into a `toctree`). They no longer exist; don't assume they're just
  unlinked. `source/news.md` ("In the News", press coverage of Monkton from
  the open web) existed briefly as a finished, linked page but was removed
  at the user's request — don't recreate it without being asked.
- Images referenced from `history/`/`people/`/church pages sometimes point at
  `_static/images/placeholder-*.jpg` (literal grey placeholders) — replace with real
  scans before treating a page as finished. Some newer pages (e.g. `index.md`,
  `church/index.md`) instead reference images hosted externally on Cloudinary
  (`res.cloudinary.com/monkton/...`). To find new uploads, load
  `~/.config/cloudinary.env` (holds `CLOUDINARY_URL`, outside the repo —
  never commit or echo it) and list resources with the `cloudinary` package
  in `.venv` (`cloudinary.api.resources`), then diff against the image IDs
  already referenced in `source/**/*.md`. Ignore Cloudinary's built-in demo
  assets (`sample`, `samples/...`, `cld-sample*`, `main-sample`); real uploads
  are in the `Monkton-general` asset folder. Gallery entries are
  `{grid-item-card}`s using a `w_500,c_limit,q_auto` thumbnail with a
  `:target:` to the full image. The gallery has **folders** (Dec 2026, on
  `Version_3`): `gallery.md` has a "Folders" grid of `:link:` cards (with an
  `:img-top:` thumbnail and a photo count — update the count when adding),
  then "Other photographs"; each folder is a page in `source/gallery/`
  (`church.md`: church and churchyard; `farming-and-hops.md`: haystacks, Terry Marsh's farm photos, the `Hop…` hop-harvest photos and the `Farm…` 1957 cuttings; `village-life.md`: the `VL…` May Queen, beauty-contest and fete photos; `pubs.md`: New Inn/White Stag (incl. Ginger and the bolognese contest) and the Royal Exchange; `post-office.md`: the Village Shop & Post Office and its Hornby model; `stocks-and-war-memorial.md`: the stocks and the war memorial — the memorial is next to the church but not part of it, so its photos aren't in the Church folder; `aerial-views.md`: Foxhunter Park aerials, Monkton Street in 2003 and Monkton in 2025; `streets-and-houses.md`: old postcards/photos of The Street, The Drove, The Croft, Walters Hall, Golden Point Farm, the Men's Institute, the Seamark; `foxhunter-park.md`: postcards of Walters Hall Caravan Site / Foxhunter Park; `school.md`: the village school 1960s–1991; `maps.md`: the historic maps and the 1923 Seamark map), listed in
  a hidden toctree at the bottom of `gallery.md`. New photos go in the
  matching folder page, or "Other photographs" if none fits. **Every photo
  shown on a page must also be in the gallery** (user, Dec 2026); the only
  exceptions are the "whole cutting"/"page" scans of newspaper cuttings and
  the zone maps. Don't add the same picture twice (check for duplicate
  postcards before adding; merge the captions instead). On folder
  pages, `{doc}` links in captions must be absolute (`/church/war-memorial`)
  because the page is one directory down.
  Article pages (currently Stuart's Research) embed gallery photos as small
  click-to-zoom thumbnails: a `{figure}` whose source is the Cloudinary URL
  with `w_800,c_limit,q_auto`, `:target:` the untransformed full image, and
  `:figclass: photo-thumb`. The `photo-thumb` rule in `custom.css` makes them
  inline-block at a third of the width (half on phones), so consecutive
  figures form a row of thumbnails. Use `{figure}`, not `{image}`/grids, on
  any page in the printable volumes — the converter only understands
  `{figure}`.

- `temp/` (top level, git-ignored, created Dec 2026) is the drop folder where the
  user puts incoming material (Word documents, scans, photos) for new pages. Read
  from it, but never commit its contents or reference it from `source/` —
  images used on the site go to Cloudinary or `source/_static/images/`.

## Editorial conventions (from `README.md` / `PROJECT-BRIEF.md`)

- **Citations**: the project's original convention (from `PROJECT-BRIEF.md`) was a
  Markdown footnote (`[^label]` ... `[^label]: full citation`) linking back to a
  `source/sources.md` organized by record type — that file no longer exists (see
  above), so this isn't in active use. Pages sourced from the open web
  (`origins.md`, `places.md`,
  `other-monktons.md`) instead cite with inline
  Markdown links directly in the prose/a trailing "Source(s):" line, pointing at
  the original page (British History Online, Historic England, Wikipedia, etc.)
  — prefer the most authoritative/primary source available (e.g. link a listed
  building to Historic England's own listing page over a Wikipedia mirror, when
  you have the exact listing URL).
- **Dates**: `24-Jan-1934` style everywhere in tables, register notes and prose
  (adopted Nov 2026 for US visitors); unknown parts as `?` (`?-Oct-1855`,
  `?-?-????`, `?6-Dec-1810` = probably the 6th). Dates *transcribed from a stone
  or brass* stay as carved — on the churchyard survey that's anything outside
  the `*\[ … \]*` notes, on `memorials-inside.md` anything inside an
  `{epigraph}`, and on `register-appendix.md` the dot-dates in quoted
  inscriptions (#91, #237.5). Written-out prose dates ("3rd May 1915", e.g. the
  war memorial biographies) are fine as they are.
- **Disputed facts**: where sources disagree, say so on the page (see the
  `{admonition}` "Conflicting evidence" pattern) rather than silently picking one.
- **Placeholders**: unresearched sections should stay clearly marked as placeholders
  rather than left blank or invented.
- **Images**: web-sized copies (under ~1MB) go in `source/_static/images/`;
  full-resolution originals are kept outside the repo, noted in `sources.md`. Use the
  `{figure}` directive for numbered captions.

## MyST syntax in use

- Links to a section: `conf.py` sets `myst_heading_anchors = 3`, so a
  Markdown link can end in a heading's slug, e.g.
  `[Party time!](special-stories.md#party-time)` (lower case, punctuation
  dropped, spaces to hyphens; check the `id=` in the built HTML if unsure).
  A wrong slug gives a build warning. The `(label)=` targets on Stuart's
  pages are for `{ref}` only, not `#` fragments (zone 4's Monkton Court Farm
  heading is `#left-monkton-court-farm`). Prefer these over plain page links when
  the text names a particular story or section. The PDF converter keeps the
  fragment on external links and drops it on internal ones.

- `{admonition}` (note/warning/tip), `{figure}`, `{toctree}` — core Sphinx/MyST
- `{grid}` / `{grid-item-card}` (from `sphinx_design`) — the card layouts used on
  `index.md` and section index pages like `church/index.md`
- `{dropdown}`, `:::` colon-fence directives, `{{ }}` substitutions, `- [ ]` task
  lists — enabled via `myst_enable_extensions` in `conf.py`

## Deployment

`.github/workflows/deploy.yml` is active: every push to `main` (or a manual run from the
Actions tab) builds the site with `sphinx-build -b html source build/html` and publishes
it to GitHub Pages via `actions/deploy-pages`. Work on other branches does **not** go
live until it is merged to `main`. The repository is named `Monkton-Kent` on GitHub, so
the site builds to `https://hughconeill.github.io/Monkton-Kent/`, which redirects to the
project's custom domain, `https://monkton-kent.uk/` — that's the URL to share, not the
`github.io` one.

### Releases (versions)

Each release in `version-history.md` is a **git tag + GitHub Release** (`gh release`),
named `v<version>` — `v1.1` (live from 5–7 Nov 2026, tagged retrospectively at
`71fe3cb`; 1.0 was never tagged), `v2.0` (December 2026), `v3.0` (9 Dec 2026 — released
without rebuilding the PDFs, which still carry 2.2 content), `v4.0` (Dec 2026, likewise
without a PDF rebuild unless the user asks), and so on. A new version is
developed on its own branch (e.g. `Version_2_December`) and released by:

1. bumping the version in `index.md`'s admonition, `version-history.md` and
   `version:` in `scripts/book_manifest.yaml` on the branch (rebuilding and
   committing the PDFs only if the user asks for it — see below);
2. a pull request into `main`, merged with a **merge commit** (`gh pr merge --merge`,
   not squash/rebase), so the whole release is one commit on `main`;
3. tagging that merge commit and creating the GitHub Release
   (`gh release create v2.0 --target main ...`) with short notes and the PDF volumes
   attached as release assets;
4. deleting the merged branch, locally and on GitHub
   (`git branch -d <branch>` and `git push origin --delete <branch>`).

To roll back a release: `git revert -m 1 <merge commit>` on `main` and push (the site
redeploys); the tag of the previous version shows exactly what was live. Always confirm
with the user before merging or pushing to `main`.

## The printable volumes (Downloads page)

`scripts/build_book.py` (`make book`) converts the site's content into three A4 PDF
volumes, offered on `source/downloads.md` — see `scripts/README.md` for the full guide.
The volumes, defined in `scripts/book_manifest.yaml`: `church` (church pages, then the
churchyard survey as a reference section), `stuart` (Stuart's Research only — origins, places
and other Monktons are deliberately left out), `terry` (Monkton Memories and A Farming Life, by `glob`, so
new instalments are picked up with no manifest edit). Every volume ends with
`credits.md`, and opens with a title page and an "About this volume" page whose
disclaimer/copyright/contact text lives in the manifest's `front_matter`. Headers carry
the volume name; footers carry the manifest's `version:` and "Page X of Y".

It's a purpose-built Markdown→docx converter (not a general MyST parser, so new syntax on
a page in a volume may need the converter extending — the guide explains what it handles),
writing `build/book/*.docx` (gitignored), then `scripts/bookbuild/lo_export.py` runs under
LibreOffice's own Python (on this machine the Windows LibreOffice, reached from WSL) to
update the contents page and export the PDFs. **The PDFs in `source/_static/downloads/`
are committed** — GitHub Actions can't build them — and the build also rewrites the
generated block between the `volumes:start`/`volumes:end` markers in `downloads.md`
(page counts, sizes); don't hand-edit inside the markers. When releasing a new version:
bump `version:` in the manifest along with `index.md`/`version-history.md`.
**PDF rebuilds are a separate job the user asks for** (decided Dec 2026): never run `make book` as part of a release or content change unless asked, but remind the user that the volumes are out of date when a big change lands on a page that's in a volume. Each rebuild adds ~7 MB to the git history.

## Keeping the other project docs current

This repo has three top-level docs, each for a different reader — when a change affects
what one of them promises, update it in the same turn as the change, not as a follow-up:

- **`CLAUDE.md`** (this file) — for Claude Code: what's actually live vs. scaffolded,
  file-by-file architecture, and editorial conventions as currently practiced.
- **`README.md`** — for a human contributor setting up the project locally: install
  steps, build commands, the project layout tree, and how to add a page.
- **`PROJECT-BRIEF.md`** — the project's own short brief: scope (what's in/out), who's
  responsible for what, and handover notes (repo, contacts, where originals are kept).
  It's meant to stay short enough that a new maintainer reads the whole thing.

In practice this means: adding, removing, or renaming a page updates README.md's
project-layout tree (and PROJECT-BRIEF.md's scope list, if it changes what the site
covers); a new contributor, a changed contact, or a changed repo/domain updates
PROJECT-BRIEF.md's handover notes; and a new convention, dependency, or build step
updates whichever of the three describes that area. Don't assume one file being right
means the others are — check all three against the file you're changing.
