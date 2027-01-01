# Mission Board feature backlog

Updated 2026-12-31 · [Build order and decisions](BUILD-BACKLOG.md) · [Requirements](BLUEPRINT.md) · [Test evidence](VALIDATION.md)

**Release goal** — Someone can capture an idea, return after an interruption, see what to do next and keep a reliable record. They can work offline or enlist their preferred assistant without sharing the rest of the board.

Only B01 is implemented in this repository. It validates proposals and returns in-memory candidates. All rows below describe remaining work. Build IDs identify dependencies or the nearest workstream. Priority and packaging are proposals. Keep this list stable across design experiments. Promote a row to an issue when its scope is agreed, then link the issue and acceptance evidence here.

## Prototype 3 candidate

First collect feedback on capture, finding work again and resuming on a phone. Choose one friction point to improve. Use a fictional example such as “Plan a neighborhood garden” with a private note, a sibling mission and a linked document. Test without any account. Preserve previous builds separately.

| ID | Work | Acceptance check | Build |
|---|---|---|---|
| F01 | Clean workspace | A fresh install has no personal data, fixed identity, destination or project names. Check assets, downloads, prompts, caches and examples. Offer blank, optional sample or import. | B04, B08 |
| F02 | One-action capture | Enter a title and save from the first screen or keyboard. Default to Idea in Inbox. Let people add detail later. Aim for 15 seconds in a first-use trial. | B04 |
| F03 | Editable organization | Create, move and rename nested categories. Keep one home and stable IDs. Recompute inherited settings. Preserve tags, links and history. Reject cycles. | B01, B04 |
| F04 | Compact Resume | Show current state, last meaningful result, one next action, blockers and document links. Find that action within 30 seconds after reopening. Keep full notes a tap away. | B04, B06 |
| F05 | Truthful progress | Apply the same seven states, kind and evidence rules to imports, AI and manual edits. Preserve partial counts when pausing. Keep steps distinct from outcome completion. Make any reset explicit. | B01, B04, B07 |
| F06 | Scoped context | Export only approved records, necessary ancestry, effective guidance with origins, workspace, revision and scope. Exclude sibling content, unselected notes and document bodies. Never follow links automatically. | B02 |
| F07 | Reliable save | Validate a candidate before writing. On quota, interruption, conflict or failure, preserve the prior durable copy, show unsaved work, allow recovery and withhold success and receipts. Test two writers. | B03 |
| F08 | Portable backup | Restore into a separate workspace on a clean device with no bundled catalog. Validate versions, IDs, counts, references, duplicate keys, limits and migrations. Explain every omission and leave existing work intact on failure. | B03, B08 |
| F09 | Universal AI exchange | Preview exactly what leaves. Return a typed proposal by clipboard or file, inspect before/after including side effects, accept or cancel. Reject stale or unrelated changes. Demonstrate with a real chat without editing JSON. | B02, B05 |

**Suggested boundary** — Keep the prototype small enough to test F01–F09 together. If necessary, use fixture-based previews before durable storage exists and label them clearly. Treat successful restore and a verified save as prerequisites for entrusting it with real work.

## First release checks and supporting features

| ID | Work | Acceptance check | Build |
|---|---|---|---|
| F10 | Assistant settings | Resolve each field independently across product, workspace, nested categories, mission and temporary session. Show sources, examples and reset. Support short chat, deep notes and one step at once. Imported text never grants permissions. | B02, B06 |
| F11 | Knowledge and evidence | Quick notes, multiple safe links, Markdown, external references and readable export. Preserve Unicode and long text, provenance, confidence and unknown dates. Keep one editable source of truth. | B06 |
| F12 | Recoverable history | Separate work sessions from metadata changes and event time from recording time. Replay identical requests once, reject changed duplicates and undo via a new auditable event. Explain what deletion retains. | B03, B07 |
| F13 | Find and organize | Start with search and status filters. Evaluate favorites, optional priorities, sorting, list and Kanban. Results agree across views and fallback engines. Preserve focus, query and position after edits. | B04, B11 |
| F14 | Small screens and accessibility | Reach Save with the mobile keyboard open. Verify keyboard-only capture, focus return, zoom, contrast, status labels, reduced motion and a screen reader. Offer alternatives to dragging. | B04, B09, B13 |
| F15 | Offline and recovery | Reopen after a cold offline start on every claimed target. Test update, interrupted migration, rollback and backup recovery. Install and restore without developer tools or a Git account. | B08, B13 |
| F16 | Performance and portability | Profile actual devices with 100, 500 and 5,000 fictional missions, long notes and history. Measure input-to-paint, save latency, startup, memory and export size. Compare build complexity before adding native modules. | B13 |
| F17 | Pilot and release | Include a non-Git user and an interrupted phone session. Record time, mistakes and lost work. Choose name, license, supported targets and tested install path. Provide privacy, backup, release, support and contribution docs. | B09, B13 |

## Candidates to prioritize from feedback

| ID | Candidate | Decision or proof needed |
|---|---|---|
| F18 | Subtasks and milestones | Give steps stable IDs. Test duplicate labels, renames, ordering, reopening and links to other missions. Decide when a step deserves a separate mission. |
| F19 | Available Now | Combine time, energy, connectivity, cost, equipment, access, downtime and dependencies. Show unknown constraints separately. Avoid compulsory ranking. |
| F20 | Recurring work and habits | User-selected time zone, week start, cadence, skips and occurrence history. Verify daylight transitions. One occurrence must leave future work intact. |
| F21 | Discoveries and achievements | Link a lesson, experiment, decision or success to a mission. Keep celebrations and Easter eggs optional. No forced deadlines, scores or streak penalties. |
| F22 | Onboarding paths | Mix individual, family, student, entrepreneur, business, builder, creator, developer and explorer templates. Preview categories, layout and guidance. Connections require separate consent. |
| F23 | Personalization | Presets, custom colors, backgrounds, density, visible fields, minimal mode and saved layouts per workspace. Check readability and backup size. |
| F24 | Check-ins and dashboards | Let users choose destination, date range, custom work, discoveries, partial progress and field changes. Preview inclusions. Only mark selected changes reported after confirmation. |
| F25 | Connected assistants | B10. See [connected assistant design](ARCHITECTURE-DISCUSSION.md#5-proposed-assistant-pilot). Demonstrate live creation, append-note, next-action update, review/apply and durable read-back with a real authorized client. Test denial, collisions, stale and repeated updates, revocation, and recovery. Routine automatic changes require separate opt-in and undo. |
| F26 | Optional Git | B12. Require explicit private destination, diff, conflict handling and recovery. Keep application source and workspace history separate. |
| F27 | GitHub integration | Begin with a disposable private fixture repo. Verify issue pagination, deduplication, rename, close/reopen and backup read-back. Show incomplete imports. Design Issues, Projects and Milestones mappings separately before write-back. |
| F28 | Optional accounts, sync and self-hosting | Owner-approved direction: local use without an account, with opt-in sign-in to the same workspace across web, phone and desktop. Allow local-only, manual sync (explicit transfer request) or automatic sync after reconnecting. Define identity, data ownership, isolation, encryption, key recovery, deletion and conflicts. Test disconnected edits on two devices, no background workspace transfer in manual mode, reconnect in automatic mode, pending-edit recovery, restore, sign-out and revocation. Evaluate family and team roles separately. |
| F29 | Platform coverage | Evaluate Linux, Windows, macOS, Android, iOS and Linux phones. Track installation, cold start, file picker, clipboard, permissions, upgrade and restore per target. Distinguish responsive web from native support. |
| F30 | Linux distribution | Compare Arch packages and AUR, NixOS and nixpkgs, openSUSE, Flatpak and Snap. Test clean installation, sandbox file access, upgrade and uninstall before listing support. |
| F31 | Community and sustainability | Provide fictional templates, feedback and issue forms, contribution rules and a safe extension model for themes and integrations. Evaluate paid options after usefulness is demonstrated. Avoid intrusive advertising. |

## Decision record and release sequence

- **Retained requirements** — Manual use, local ownership, optional services, provider choice, portable exchange, evidence and privacy. A checkbox alone cannot close a remote issue.
- **Proposed sequence** — Feedback → B02 scoped export → B03 durability → B04 capture and Resume → B05 assisted round trip → B06–B09 documentation, history, packaging and pilot. Review B13 safety and accessibility before any public build.
- **Proposed scope change for owner review** — B13 currently depends on B10–B12. Separate essential release checks from optional connected assistants, advanced filters and Git if they delay a useful first release. The existing build dependencies remain in effect until reviewed.
- **Open** — Final name, identity, license, language mix, UI framework, storage engine, distribution order, connected client and revenue model. Compare alternatives against the same end-to-end task, privacy guarantees, measured performance and maintenance cost.
