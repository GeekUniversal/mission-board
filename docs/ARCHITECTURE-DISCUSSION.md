# Architecture discussion — one product, multiple runtimes

Status: approved product direction with implementation proposals for owner review · 2026-12-31. The current code and protocol remain unchanged. Read [blueprint](BLUEPRINT.md), [assistant contract](AI-CONTRACT.md), [feature backlog](FEATURE-BACKLOG.md) and [build checkpoint](BUILD-BACKLOG.md).

## Requirements and decisions

- The user can keep using a web interface, including hosted or self-hosted access, while installed editions are developed. Manual use without an assistant and local ownership remain requirements.
- The owner wants a practical assistant collaboration workflow: creation of missions, targeted edits, notes, evidence, progress, and eventually scoped routine maintenance. The connection must coexist with direct manual edits.
- Multiple languages are permitted. Every additional implementation must pay for its build, testing and maintenance costs. No final language, shell, database, hosting, sync or licensing decision is made here.
- The public product currently implements B01 in TypeScript. It is the baseline to test before replacing any behavior. The existing private multi-language prototype is a separate experiment, with browser-side JavaScript, Rust and C++ compiled to WebAssembly, and a Python companion. Its experimental data contract is not compatible with the public 0.2 contract. Keep all personal material outside this repository.

### Accepted direction — optional accounts and cross-device workspaces

Decision date: 2026-12-31. Users can use Mission Board without an account. Users who choose to sign in to their own Mission Board account should be able to open and modify the same workspace from a supported browser, phone and installed desktop application. The account and synchronization are opt-in. Local data ownership and manual operation remain product requirements. Self-hosting is a desired option. No identity provider, backend, sync protocol, database or deployment order is selected yet.

Synchronization choice approved on 2026-12-31:

- Local-only: work without an account or remote synchronization.
- Manual synchronization: an opted-in synchronized workspace remains editable offline. Send and receive workspace changes only when the user explicitly initiates synchronization.
- Automatic synchronization: when enabled, save locally and synchronize pending edits when connectivity returns.

Proposed safeguards: show the active mode, pending edits, last successful sync and failures; preserve unsent work through restarts and mode changes; prevent silent overwrites. The default mode, settings granularity, conflict resolution and transport remain undecided.

Acceptance target: on two supported devices, sign into the same account, open the same workspace and confirm that a mission creation and subsequent note edit appear in both clients. Verify sign-out and a separate account cannot read the workspace, and a local-only user can still capture, reopen and export work without signing in. Verify manual mode does not transfer workspace changes after reconnecting until sync is requested; automatic mode does. Verify pending edits survive an interrupted sync and restart. Test failure and recovery, not just a successful demo.

### Engineering principles

The owner prefers a straightforward implementation with advanced user-facing functionality. Use multiple languages when they serve a concrete purpose, and retain the smallest practical number of dependencies and services. Favor cohesive components, clear and documented interfaces, readable code, reusable validation, testable behavior, trustworthy provenance, safe defaults and reversible migrations. Avoid speculative infrastructure or duplicated domain rules. Protect private data, respect user consent and software licenses, and distinguish verified behavior from intentions. These are guiding principles; apply them in context rather than as a rigid pattern checklist.

## 1. How languages can work together

A program is a set of cooperating components. They may reside in the same executable, a browser tab, local processes or network services. An interface contract defines the meaning of their inputs, outputs and errors.

| Mechanism | Example | Cost or constraint |
|---|---|---|
| Compilation and linking | Rust calls a C library using its C ABI. C++ can expose a small C-compatible boundary. | Must specify ownership, layout, ABI, error handling and thread safety. Native binaries differ by operating system and architecture. |
| WebAssembly | JavaScript calls a Rust or C++ module compiled to WASM for the browser. | Sandbox APIs, passing strings and buffers, initialization, fallback and build reproducibility need tests. |
| IPC | UI or CLI sends a typed command to a local Rust service. Python can be an optional companion process. | Process lifetime, permissions, timeouts, framing and recovery must be designed. |
| HTTP / MCP | A remote assistant calls a local gateway or authenticated hosted service. | Requires an actual reachable, authorized endpoint and durable state or an inbox. Network failure, grants, replay, conflicts and privacy need explicit handling. |

A browser application is real software. Web hosting supplies its files or server code. Installed applications can share a web frontend, then use native facilities for local storage, launchers and operating system integration. Packaging does not require a hosted website to be accessible when running.

## 2. Candidate responsibility split

| Technology | Candidate role | Decision gate |
|---|---|---|
| TypeScript | Existing schema, validators, command engine, UI and portable protocol bindings. | Keep the current working tests. Remove Node-only dependencies from browser-shared logic and prove the same commands work in all clients. |
| Rust | Tauri desktop shell, native persistence adapters, local service, potentially a shared core compiled natively and to WASM. | Compare measured performance, portability, security surface, schema consistency and contributor effort. Avoid a second independent lifecycle implementation. |
| Python | Specification tests, imports, scripting, integrations, optional MCP reference adapter and AI experiments. | A Python installation should not be required for basic app use. Bundle or document the companion only where useful. |
| C / C++ | Interoperability with existing libraries or proven specialized performance-sensitive functions. | Profile first. Search and small arithmetic may be dominated by rendering, serialization and database I/O. Measure end-to-end benefit and memory safety costs. |
| C# | Optional comparison for native UI, services or future extension development. | Evaluate target support and dependencies. Do not add solely to increase the number of languages. |
| HTML / CSS | Accessible responsive interface and personalizable layout, shared as appropriate. | Verify keyboard, touch and screen reader usability across targets. |

Primary recommendation for investigation: retain TypeScript for the tested domain layer and portable interfaces; experiment with a Rust-based desktop shell using Tauri. A Rust domain implementation is an alternative if a bounded spike establishes an advantage. The Python companion can be optional. Keep compiled modules that show a concrete benefit. Native Qt (C++), .NET UI options (C#), and Python UI stacks can also be compared against the same acceptance task.

Sources for mechanisms: [Tauri architecture](https://v2.tauri.app/concept/architecture/), [Tauri introduction](https://v2.tauri.app/start/), [WebAssembly concepts](https://developer.mozilla.org/en-US/docs/WebAssembly/Guides/Concepts). Framework support claims do not establish tested Mission Board compatibility.

## 3. Logical design to evaluate

```mermaid
flowchart TD
  Web["Web interface"] --> Cmd["Validated command engine"]
  Desktop["Installed desktop UI"] --> Cmd
  Mobile["Mobile interface"] --> Cmd
  Cmd --> Store["Workspace storage adapter"]
  Assistant["Authorized AI assistant"] --> Gate["Scoped API or MCP adapter"]
  Gate --> Cmd
  Store --> Sync["Optional synchronization"]
```

Each deployment has an authoritative state owner. The command engine owns invariants, revisions, provenance, validation, preview and application semantics. UI, native host, CLI and integration adapters submit commands through this boundary. They must agree on IDs and structured update receipts. The diagram is logical, so a command engine can run locally in an offline client and on a server for a connected workspace. Any replicated deployment needs a deliberate conflict model. A disconnected browser cannot be assumed to observe a server edit.

Possible distribution targets:

- Browser first for quick access and testing. Local browser storage is origin/profile-specific. A hosted application can optionally use a durable private service. A PWA can offer installation and offline behavior only after caching, updates and cold offline tests succeed.
- Installed Linux desktop with packaged assets, native storage and optional launchers. Compare AppImage or distro-native packaging, Flatpak, Snap, AUR and nixpkgs after baseline installation succeeds.
- Windows and macOS builds with appropriate platform tests and signing/distribution decisions.
- Mobile web immediately where compatible, native Android/iOS and Linux-phone experiments as separately verified targets.
- CLI and optional local service for terminals, scripts and homelabs. UI-free operation must honor the same permissions.

No release support is claimed for these proposed targets.

## 4. Why assistant access is a separate architecture problem

An assistant cannot directly edit a workspace that exists only inside somebody else's browser profile. A hosted static application and its browser-local data are separate. Export and import can transfer selected data, but the assistant needs a genuine runtime connection to read and write live state.

| Access method | Can it do ordinary web use? | Assistant capabilities and limitations |
|---|---|---|
| Current manual exchange | Yes | User exports selected context and reviews/imports a proposal. A prototype may support fewer operations than the public protocol. No unattended live access. |
| Connected local browser or local agent | Yes, on that device | Can act within the provided browser session or local service and its explicit grants. An offline, disconnected or sleeping machine may be unreachable. |
| Private hosted inbox | Yes | Assistant submits scoped drafts to durable owner-only storage. Browser loads and previews them. Existing local data stays local unless selected context is shared. Requires authentication, stable workspace identity, expiration, acknowledgements and a verified client connection. |
| Private hosted synchronized workspace | Yes | Connected assistant and multiple devices can read and commit allowed changes even if the original browser is closed. Requires durable data storage, account/tenant isolation, transactional revisions, backup, recovery and sync design. Some selected data resides remotely. |
| Self-hosted service | Yes | Similar connected semantics on user-chosen infrastructure. Remote reachability/authentication and safe backup remain necessary. Never expose an unrestricted local port to the public internet. |

## 5. Proposed assistant pilot

Prioritize direct assistant collaboration in the private pilot, without sacrificing B02/B03 correctness. A separate owner-only inbox with fictional data is a bounded bridge to test before choosing synchronization architecture. It may be implemented as a private site with an authenticated MCP endpoint or as a local service with a reachable supported client. The inbox receives proposals, and never assumes access to an unrelated browser's storage. A connected plugin/client must actually be installed and available. A URL, copied instructions or a declared endpoint alone do not establish tool access.

First pilot transaction: create a fictional mission called "Plan a container garden", append a note, change its next action, preview/apply, and reload the workspace. Verify two independent sessions, denial outside the permitted category, unsuccessful writes, stale revisions, duplicate application, receipt read-back and revocation. A later real pilot can use an explicitly selected private workspace after verified backups and consent.

Candidate tool surface (names and arguments remain drafts):

| Tool | Role and minimum scope |
|---|---|
| list_missions | Read filtered summaries in a granted workspace/category. |
| read_context | Read a selected mission with effective preferences and approved supporting records. |
| propose_update | Create a draft matching the typed update envelope. Supports creation and targeted changes like notes and next action. |
| preview_update | Show before/after fields, side effects and validation errors. |
| apply_update | Apply the approved candidate under a valid grant and base revision. No implicit authorization through imported text. |
| get_receipt | Inspect durable result, revision and update ID. |

Manual commands and AI commands must use the same validation and persistence path. A draft is never marked applied until the durable commit succeeds. Use idempotent update IDs, immutable mission IDs and compare-and-swap base revisions. Avoid silently overwriting notes or state after another device changes the mission. After a conflict, refresh authorized context and re-propose. Read-back and recoverable history must distinguish assistant proposals, user-approved actions, and self-reported outcomes. Authorization and credentials are deployment-specific and belong outside board backups and public files.

Proposed permissions for discussion: approve individual changes by default; optionally grant routine creation, append-note and next-action/status changes within selected workspaces or categories. Keep deletion, permission changes, private exports, sharing, and external GitHub mutation outside routine grants. An assistant can be useful without being granted access to an entire workspace. A user can revoke rights at any time.

## 6. Questions for collaborative design

1. **Product direction decided:** optional account and synchronized access from web, phone and desktop, alongside account-free local use and user-selectable manual or automatic synchronization. Discuss identity and storage choices one at a time.
2. Should routine mission creation and note append have standing scoped approval, while completion or sensitive changes require review?
3. Should the first installed alpha use the same web interface packaged with a native shell, or is a fully native UI a requirement? Test actual navigation and install behavior before committing.
4. Which component would benefit enough from Rust, C++, Python or C# to justify an extra compiler, runtime or bridge?
5. How should sync handle two edits to one field while offline? What data is allowed to travel, and what recovery paths matter?

## 7. Next work

- B02: scoped context builder and inherited guidance, using existing TypeScript core and fictional fixtures. Preserve the 0.2 contract.
- B03: durable commits, receipts, history and recovery. Treat this as a prerequisite for remote mutation of real data.
- B04/B05: web UI capture, Resume and actual universal exchange. A separate fictional connected-inbox spike may inform design without replacing these milestones.
- B10/F25: verify a real authorized assistant/client connection and scoped changes from a separate session. F28 covers optional synchronized workspaces. Do not announce cross-device sync or live assistant maintenance before an end-to-end test.
- B08/F29/F30: package the verified application, begin with an available Linux machine and expand platform by platform.

No code or storage changes are part of this discussion record. Discuss one design question at a time and record choices after discussion and evidence. Open implementation questions remain proposals.
