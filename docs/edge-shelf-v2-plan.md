# Edge Shelf V2 — a collector’s gallery

**Product and delivery plan · 30 December 2026 · Draft for independent review**

> Pick three sculptures. Choose a room. Send someone the keys to your exhibition.

**Decision requested** — Should the first V2 release focus on creating, visiting and reinterpreting a small exhibition? Test that proposition against a private collection organiser and a practical shelf planner before investing in a large catalogue of 3D rooms.

| First release | Next experiment | Hold until there is evidence |
| --- | --- | --- |
| A phone-friendly editor, cover image and private-by-default exhibition with optional link sharing | Can a friend return a better arrangement that the owner actually revisits? | A public feed, more rooms, AR, paid plans and a continuous programme of events |

[First visit](#the-first-30-seconds) · [Starting point](#what-we-have) · [Product vision](#six-experiences) · [Delivery](#delivery-sequence) · [Engineering](#engineering-and-quality) · [Validation](#how-we-will-decide) · [Review questions](#questions-for-independent-review)

## Why a collector would come back

A collector puts a Gorilla on a sideboard and wants a second opinion. They try Yuna beside it, change the light to dusk and send a link to a friend. The friend opens the room on their phone, swaps Yuna for a Highland Cow and sends their arrangement back. The collector can flip between the two, keep either, or try a third arrangement. Neither person needs to buy anything.

That is the hypothesis behind V2. A beautiful room makes a good first impression. A decision about a display, a friend’s response or a new find in the archive gives someone a reason to return. The first release should work even if that friend is the only other person who ever uses the app.

| Collector | What they want to do today | Reason to return |
| --- | --- | --- |
| Curious visitor with no pieces | Create a dream exhibition without claiming to own anything | Try a challenge or see a friend’s version |
| Collector with one piece | Show why this particular sculpture matters | Photograph it in a different setting or try a companion |
| Established collector | Record multiple copies, retired finishes and display locations | Track a missing variant, restyle a shelf or document a new arrival |
| Friend or gift buyer | Open a shared room with no account | Respond with an arrangement or revisit an explicitly shared wishlist |

The independent [collector gallery](https://edgesculpturecollectorscommunity.com/edge-collectors-community-gallery/) and [display discussion](https://edgesculpturecollectorscommunity.com/community/share-your-collection/show-us-your-shelf-share-your-edge-display/) provide examples of collectors sharing arrangements and discussing display ideas. The [manufacturer’s archive](https://edgesculpture.com/archive) provides product codes and historical variations. These sources suggest useful questions to test. They do not establish demand for 3D galleries, subscriptions or a new social network.

## The first 30 seconds

Target for a first-time visitor on a phone. Keep a single obvious action visible at each step. Times are design targets.

| Time | What the visitor sees | What the app does |
| --- | --- | --- |
| 0–5 s | A finished exhibition and **Make it mine** | Show a lightweight preview immediately. Offer a one-tap example and a route to existing displays. |
| 5–15 s | **Pick up to three** with large thumbnails and search | Offer ready combinations and allow a single centrepiece. Use temporary selections. |
| 15–22 s | **Choose a room** with the chosen pieces already in view | Offer a light and a dramatic setting. Place pieces at credible relative scale, with the best angle selected. |
| 22–30 s | **Enter gallery** followed by **Swap**, **Light** and **Share** | Let the visitor inspect a piece, change something and see a clean cover image. Keep the draft if sign-in is interrupted. |

A guest can try the editor and export a basic image without registering. Ask for sign-in at durable cloud save or link publication. A shared room opens directly, without the onboarding sequence. On return, open the last room or show the latest response with one tap to resume.

**Navigation at maturity** — Home for the last room and relevant activity, My Collection for inventory and archive, My Worlds for displays, Discover for exhibitions and collectors, Studio for photography, finishes and play. Launch with the editor, My Collection and a small set of curated examples. Add destinations when they have useful content. Hide editing controls during visits and tours.

## What we have

Repository baseline [`fe995e2`](https://github.com/tbuckley92/edge-shelf/tree/fe995e2517841e6205ba74b1ed1179d2222f08fa). This describes checked-in code and data. Deployment status and the separate visual prototypes need their own checks.

| Existing foundation | Consequence for V2 |
| --- | --- |
| [Collection and displays](collector-displays.md) and [display service](../server/displays.mjs) | Reuse current, previous and wishlist copies, named cabinets, rocks, pillars and revision checks. A copy can appear in several displays. A new V2 scene must also work without an inventory copy. |
| [Profile service](../server/profile.mjs) and [account notes](../README.md) | Preserve opt-in profiles, field visibility, badges and levels based on current copies. Keep room publication independent of profile visibility. The rose on the demo pillar is a visual prototype. |
| [Catalogue](../dist/catalog.json) and [asset index](../dist/assets.json) | 288 unique product IDs, 158 archive flags, 149 populated release dates, 286 entries with three positive dimensions and 287 matching asset records. These counts describe the snapshot. Verify the files, dates, scale and coverage separately. |
| [Cabinet packing](../dist/packing.mjs) | V1 fits rows to 100 cm with a 3 cm gap. A real cabinet needs user dimensions, depth, shelf clearances and an explicit result for every piece that cannot be placed. |
| [App configuration](../netlify.toml) and [database migrations](../supabase/migrations) | The repository describes Netlify functions, Supabase/Postgres and Shopify account integration. Confirm the live deployment and sign-in flow before choosing infrastructure. Preserve existing identities. |

**Prototype evidence to inspect separately** — Compare the A–D display study, the Copenhagen sideboard beneath the circular artwork and the Castle lighting variants. Record which interactions, camera limits, light sources and assets are actually available for reuse. Check the Gorilla’s contact with the furniture and the grain or refocusing visible while moving. Reproduce these issues on target devices before choosing a renderer. A convincing still does not establish interactive performance.

## Six experiences

### 1. My Gallery

Give each exhibition a title, a cover, optional short captions and a favourite viewing angle. Start with guided camera positions, tap-to-inspect, placement slots, undo and a few lighting presets. Add free placement, rotation, furniture changes, first-person movement and a guided cinematic tour as device tests allow. Keep an accessible list view throughout.

| Room | Signature interaction | Priority |
| --- | --- | --- |
| Copenhagen | Slide from daylight to evening across the sideboard. Inspect the changing contact shadows and reflections. | First candidate for the default room |
| Scottish Castle | Toggle windows, spots and fire separately. Watch the tiger rug, furniture and sculpture respond together. | Dramatic alternative, initially a fixed view if needed |
| Japanese Sanctuary | Change rain, lanterns and blossom around a reflecting pool | Later candidate |
| Natural History Museum | Write brass labels and curate a spotlight tour | Later candidate |
| African Lodge | Follow a sunset into firelight | Later candidate |
| Underwater Gallery | Adjust caustics and optional marine ambience | Later candidate |
| Christmas Manor | Decorate the room and switch on snowfall outside | Seasonal experiment |

**Ambient mode** would play a slow, looping tour on a tablet or television. Offer still mode, pause, reduced motion and a manual time-of-day override. Test long sessions for heat, stability and power use before positioning it as a screensaver.

### 2. The Edge Archive

Build a searchable illustrated history by design, code, size, colourway, edition, release year and retirement status. Connect each variant to its dimensions, related pieces, authorised making-of media and inspection views. [Yuna](https://edgesculpture.com/yuna_lioness_bust) is a useful pilot for a piece with a backstory and sculpting footage.

- Let a collector record acquisition date, photographs, story, edition number and a certificate against an individual copy. Default all of these fields to private. Keep signed, numbered and limited-edition attributes separate.
- Curate sets such as Big Cats, Born to be Wild, Miniatures and the first release year. Count distinct qualifying variants once per set and show its inclusion rules. Retain the separate copy-based profile level.
- Let people follow a missing variant or try it in a room. Show an ownership percentage only with a defined opt-in population, sufficient participation and a visible denominator. Never present it as market rarity.
- Keep earned digital collectibles in their own album. Label them clearly and let people exhibit them without changing physical ownership, set completion or levels.

### 3. Visit and curate together

**First version** — An owner previews exactly what visitors will see, then creates a revocable unlisted link to one exhibition. A guest opens it, taps a sculpture for its story, exports a cover or tries their own version. No account is needed to view or experiment.

**Guest Curator** — The owner enables suggestions for a chosen exhibition. A visitor rearranges a copy and returns a proposal. Show A/B views from the same camera, list the swaps and give the owner **Save as new display**. If the owner has since edited the room, preserve both revisions. A visitor never writes to the original.

**Community expansion** — Optional permanent EdgeID, follows, a rose with sender attribution, guestbooks, comparison of voluntarily shared collections, saved inspiration and featured shelves. Start with editorial picks and preset reactions. Put reporting, blocking, moderation ownership and removal tools in place before opening public discovery or free text. Give one-piece collections a regular place in the spotlight.

### 4. The Studio

1. **Photography.** Begin with a one-tap portrait or square cover, a clean crop and an optional exhibition title. Later add lenses, focus, backdrops, movable lights, high-resolution exports and short vertical reels. Reuse tested framing and lighting principles from Copenhagen. Check the exported image against the on-screen scene.
2. **From clay to sculpture.** Let visitors scrub through source material showing clay, moulding, casting, base colours, hand finishing and the completed work. Label reconstructions. Start with one documented piece and link to authorised footage where reuse rights are absent.
3. **Paint your own Edge.** Test bronze, silver, marble, obsidian, verdigris and original palettes on one suitable model. Make fan finishes distinguishable from production colourways in the editor and exports. Explore a community design competition only with appropriate permissions and clear submission terms.

### 5. Play and discovery

Try one repeatable editorial format before committing to a calendar. A good first brief is **One sculpture, two moods**. Give everyone the same piece, ask for a pair of lighting treatments, then show selected entries with an invitation to try the setup. A curator can prepare this with an existing room and one approved catalogue piece. Measure the time spent selecting and checking entries before scheduling a second event.

| Cadence to test | Examples | What to measure |
| --- | --- | --- |
| Daily, if sustainable | Guess the Edge from a detail or silhouette, a gradual reveal, a quiz, spot the colourway difference | Voluntary replay and subsequent exploration of the piece |
| Weekly | Shelf of the Week, a three-piece challenge, best real cabinet or a miniature hidden in the Castle | Unique creators, returning visitors and participation across collection sizes |
| Monthly or seasonal | The Vault of retired pieces, a mystery exhibition, seasonal rooms, a launch preview | Repeat visits and editorial hours per event |
| Annual | A private retrospective of additions, favourite scenes and discoveries with a shareable edit | Saves and deliberate shares, with preview and opt-out |

Recognise creativity and participation with permanent badges, cosmetic decorations, avatar options and digital pieces. Keep rewards separate from ownership levels. Avoid ranking by spend or collection value. Let collectors use the app without alerts, streaks or competition.

### 6. At home

Start with a comparison on a measured surface. Let a collector enter width, depth and clear height, place existing and prospective pieces side by side, and see remaining clearance. Show **fits the entered dimensions**, **too large** or **unknown** for each arrangement. Explain measurement uncertainty and make no load-bearing assessment.

Later, support multiple shelves, a digital recreation of a real cabinet, private room photographs, calibrated photo visualisation and AR on supported devices. Always offer a measured alternative. Keep a try-on reversible. Provide a separate, optional gift list with private reservations to prevent duplicate purchases. A product link belongs beside a deliberate request to explore a piece.

## Delivery sequence

Each release tests a decision. A negative result should change the next release.

| Stage | Deliverable | Exit decision |
| --- | --- | --- |
| 0 · Establish the baseline | Check V1 account continuity, catalogue coverage, rights and mobile performance. Observe collectors using the existing prototypes. Compare three tasks using the same pieces, creating a room, finding a variant and planning a fit. | Select the first task from observed usefulness and repeat intent. Record the evidence that would overturn the gallery recommendation. |
| 1 · Make a room | One polished Copenhagen scene, a low-cost Castle alternative, three to five approved pieces, guest editing, a saved draft, a cover and an unlisted read-only visit. | Can a newcomer make something personal quickly? Can another person open it reliably? Verify privacy before inviting external visitors. |
| 2 · Send a version back | Add opt-in Guest Curator, matching-camera A/B, a return link, a private response indicator and save-as-new. Try one editorial challenge. | Do real visitors make alternatives and do owners reopen them? If sharing is rare, test private archiving or planning next. |
| 3 · Deepen collecting | Improve archive metadata, stories, sets and follow-a-piece. Add an opt-in directory and roses only if the pilot supports social use. Trial the measured cabinet. | Compare repeat use of archive, gallery and planning against their cost and support burden. |
| 4 · Expand selectively | Test one finish editor, one guided tour or reel and one additional world in separate experiments. Consider calibrated home previews, wider community features and paid extras. | Expand only the experiences that improve return visits or solve a documented collector problem at an acceptable cost. |

### First build in order

| Work | Prerequisite | Acceptance test |
| --- | --- | --- |
| A. Check the candidate assets | Access to approved source material | For Gorilla ED24, Yuna, Fox, Highland Cow and African Elephant, record exact variant, dimensions, contact point, permitted camera range, delivery rights and fallback. Substitute any unavailable candidate explicitly. |
| B. Make one room work on phones | At least three usable pieces | One, two and three pieces sit on the sideboard without floating, overlap or clipping. Swap and undo work by touch and keyboard. A failing 3D load leaves an editable still view. |
| C. Preserve a guest draft | Stable scene format | Refresh, cancelled sign-in, successful sign-in and a stale save preserve user choices. Creating a scene adds zero inventory rows. |
| D. Publish one exhibition | Preview, sanitised scene and revocation path | A second browser opens the selected room without login. Private records remain inaccessible. Unpublishing stops new reads. |
| E. Return a proposal | Read-only visits and explicit remix permission | A second person changes a copy, the owner compares it, and saving creates a separate scene. The original, counts and wishlist remain unchanged. |

**Outside the first build** — Paid plans, an open social feed, public comments, a marketplace, real-time multiplayer, complete 3D coverage, custom painting, AR and a live events calendar. Keep V1 displays available throughout.

## Engineering and quality

### Keep inventory, scenes and sharing separate

| Record | Rule |
| --- | --- |
| Catalogue variant | Stable design and variant keys map to current product handles and historical aliases. Store provenance for dates, scale and media. Missing information stays unknown. |
| Collection copy | Preserve existing owner, status and copy identity. Only an explicit collection action changes inventory. A digital reward is a separate entitlement. |
| Private scene | Store a versioned room, camera, lighting and placements by catalogue variant. A placement may reference a private copy. Detaching a copy leaves a catalogue placement where possible. Maintain a revision per scene. |
| Published exhibition | Generate a separate, minimal snapshot containing approved public catalogue assets, placements, camera, lighting and explicitly selected text. Exclude private copy IDs, ownership flags, contact details, uploads, notes, prices and certificates. |
| Proposal | Attach a separate arrangement to a specific published revision. Remixes inherit no private metadata or publication rights. Require a deliberate owner action to save a proposal. |

Use additive V2 storage and a feature flag. The V1 display service assumes placements belong to inventory, so avoid silently inserting wishlist copies for guests. Keep existing access checks, owner isolation, revision conflict handling and audit behaviour. Test old clients with the new storage and practise switching V2 off without removing saved data.

Default to private. Explain that an unlisted link can be forwarded. Give sharing, listing in Discover, public identity and accepting proposals separate controls. Generate link previews from approved public content only. Revocation must cover the scene, controlled preview files and pending invitation access. Explain that downloaded copies and third-party previews can persist. Use rate limits, a removal path and expiry for invitation drafts.

### Match rendering to the assets

- **Verified 3D.** Allow orbit and relighting only within the tested range for a correctly scaled model with an approved finish. Deliver optimised derivatives only where client distribution is acceptable. Keep production masters out of browser bundles.
- **Registered photographs.** Use a limited set of approved viewpoints and matching light treatments when a complete surface is unavailable. Check edges, holes, colour, furniture contact and scale. Do not invent a rear view.
- **Catalogue fallback.** Provide a cut-out or labelled placeholder and a clear indication of unavailable controls. Preserve selection, saving, sharing and inspection as far as the asset allows.
- **Performance.** Show a poster first, load only the active scene and selected assets, and keep moving frames stable. Compare baked and dynamic lighting with identical camera paths. Reduce expensive reflections, shadows or resolution before accepting visible grain during motion. Pause background work on hidden tabs.
- **Visual acceptance.** Capture daylight, dusk, fire-only, windows-only, spots-only and combined views where applicable. Compare moving and settled frames. Inspect contact shadows, the rug, furniture, openings, surfaces and sculpture colour. Confirm that toggles affect the correct receivers. Document approximations.
- **Accessibility.** Support tap-to-place, keyboard controls, readable labels, status cues beyond colour, reduced motion, pause and a non-3D alternative. Check portrait, landscape, large text and interruption recovery.

### Distribution and operating cost

Instrument transfer size, memory pressure, scene failures, image export time and cost per completed share. Track editorial and moderation hours separately. Prefer a local cover export for the pilot. Price server-rendered reels and image processing against measured demand before committing. Keep raw room photos private, give people deletion controls and require a separate choice before any public use.

## How we will decide

**Decision rule** — Compare the proportion who voluntarily resume each task on a later day under equal access. If measured planning or archive use leads while gallery activity ends with the first export, put the stronger task on Home and keep the gallery as a sharing tool. If people revisit their own rooms but seldom invite anyone, prioritise a private gallery and postpone the social directory. If no task sees repeat use, investigate specific collector occasions before adding a subscription.

**Gallery pilot outcome** — The share of activated creators who return on another day within seven days to edit, curate, compare a response or update a collection. Activation means a first intentional arrangement change followed by saving, exporting or publishing. Use only cohorts with a full observation window. Exclude internal demos, automatic scene loads and passive ambient playback. Report anonymous and signed-in behaviour separately where measurable.

**Test the mechanism** — Track first room opened → first edit → save or export → link created → distinct visitor opens → proposal returned → owner compares → new version saved. Report the numerator and eligible denominator at each step. A click on Share cannot establish that someone received it. Track wishlist and product visits as secondary outcomes.

### Pilot design

1. Observe 12 people initially, four interested newcomers, four owners of a few pieces and four established collectors. Rotate task order to reduce novelty effects. Include at least one small phone and participants who prefer reduced motion. Use their own devices where practical.
2. Give each person an unaided task with the same small selection. Ask them to create a display, find a retired variant and decide if a piece fits. Observe mistakes. Ask which task they would repeat, then check what they actually revisit over the following week.
3. Recruit six willing creator–friend pairs for a separate, directed sharing test after the observation week. Invite each creator to send one exhibition to their friend. Test browser-to-browser handoff, signing in after editing, revocation and identifying who can see what. Record confusion separately from lack of interest.
4. If the task is usable, run a larger opt-in comparison of the strongest two starting experiences. Choose the minimum worthwhile improvement and sample size from the observed baseline before drawing retention conclusions.

| Proposed initial target | If it fails |
| --- | --- |
| At least 9 of 12 create a personalised view unaided in 30 seconds. Measure first open to deliberate change visible on screen. | Reduce choices, improve defaults or remove loading from the first interaction. |
| At least 5 of 6 invited pairs open and return a version without assistance in a directed usability task. | Fix the handoff before adding follows, gifts or competitions. This test measures usability. Track spontaneous use separately. |
| On a representative iPhone and mid-range Android, aim for a usable preview within 2.5 seconds on a defined mobile connection and at least 30 fps during a scripted pan on the supported 3D tier. | Record device, browser, network and cold/warm runs. Simplify motion or use the fixed-view tier. Repeat after a ten-minute session. |
| No unintended ownership mutations, private data exposure or successful cross-owner edits in regression tests. | Block the affected release and keep existing V1 workflows available. |

These thresholds are proposed for review. A small pilot can expose usability problems. It cannot establish a population retention rate. Review voluntary return, recipient participation, support time and device failure by cohort before scaling. Use minimal event data and avoid collecting private captions, certificates, room images or raw invitation links in analytics.

## Free and paid experiences

Keep inventory, archive access, standard rooms, basic sharing, visiting, participation and earned achievements free. Explore optional Plus membership for premium environments, advanced lighting, high-resolution output, reels and personalisation. Compare subscription interest with buying an individual room permanently. Validate willingness to pay after repeat use, before building billing.

Preserve existing free features. If a membership lapses, retain arrangements and permanent purchases. Offer a free viewing or substitution path and restore premium styling on renewal. Keep collection access, export of personal records and privacy controls independent of payment. Keep promotional consent separate from account creation.

## Questions for independent review

1. What would bring someone back in a week without a purchase, new artwork or a reminder? Which alternative should beat the gallery in a fair test?
2. Which single interaction is valuable enough to justify 3D? Which scenes work equally well as a photograph? What should be cut from the first build?
3. Can the handoff work for a person who has never heard of Edge Shelf? Where might collectors misunderstand ownership, privacy or the permanence of a link?
4. Which V1 assumptions would cause data loss, duplicate inventory or sign-in friction? Where is the evidence for reusing each prototype?
5. What can a small team operate consistently? Which event, paid feature or rendering cost is most likely to distract from collector value?

**Review outcome** — Recommend proceed, revise or pause. Name the smallest test that could change the decision, the first three implementation tasks and the features to leave out.
