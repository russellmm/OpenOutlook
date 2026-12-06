# OpenOutlook build status

Status date: **2026-12-05**, build **0.1.97**. OpenOutlook is a working personal mail client for **Windows 11** and **Linux** (Ubuntu 26.04 on a bare-metal GNOME / Wayland desktop, plus WSL2/WSLg and CI), used daily by its owner on both. It is still not a release candidate: the first-release gates in `PRODUCT_REQUIREMENTS.md` are not all met (see the list at the end).

What exists, per platform and per feature, is in **`docs/FEATURES.md`**. How it is built is in `DESIGN_SPEC.md` (sections 1-10 are the original baseline, section 11 onwards the design as built). The chronological working log is `docs/session-handoff-2026-10.md`; older history is in `docs/history/` (the state through 2026-10-02, when the app was Linux-only and read-only for PSTs, is in `docs/history/BUILD_STATUS-through-2026-10-02.md`).

## Current state

- **Repository:** `github.com/russellmm/OpenOutlook`; work happens on `native-engine-phase0`, which is pushed to `main` after every step (both point at the same commit).
- **Tests (2026-10-29, `e4c2a34`, Windows):** 748 unit tests pass plus the 5 known `OfflineMessageCacheTests` failures (Unix file permissions; they cannot pass on Windows), 80/80 headless UI tests; `python scripts/check-edge-cases.py` passes (every edge case in `docs/EDGE_CASES.md` names an existing test). Last Linux run (2026-11-02, 0.1.92 source, bare metal): unit 759/759, headless 83/83 (Windows not run since 0.1.84). C library: `ctest` 3/3 (`test_basic`, `test_formats`, `test_write` with 188 checks and the clean-file guard; last run 2026-10-16, no C changes since). GitHub Actions CI was removed on 2026-11-05 at the owner's request (`.github/workflows/linux.yml` is in git history before `8ea3f0a`); nothing runs on push.
- **0.1.97 (2026-12-05, `1fdfb8a`):** PST engine fixes carried over from the Rust port in OpenOutlookRust (details in `docs/native-engine-status.md`, "Engine fixes from the OpenOutlookRust port"): stale FMap bytes checked and repaired (R7), new fixer rule **R14** for rows whose ID belongs to another item, flags shown in the lists of engine-created PSTs, named-property columns remapped and shared blocks kept shared when copying between PSTs, no empty node 0x261 in new files, values over 4 GiB refused. `opst_fix_report` gained `id_conflicts` (C# `PstFixReport.IdConflicts`, shown by Check and Repair). ctest 3/3 (MSVC, clean-file guard included), PST unit tests 110/110; full unit and headless suites not run.
- **0.1.96 (2026-11-15):** Microsoft Deleted Items (and any folder the local copy holds only in part): a bar under the list says "There are more items in this folder on the server - Click here to view more on Microsoft Exchange" and fetches the next 100 older messages per click (`MainWindow.MoreOnServer.cs`, `GraphInboxReader.GetFolderCountsAsync/GetMoreMessagesAsync`); Delete inside Deleted Items now asks at once (it first asked Microsoft about every selected message, one request each) and then deletes in `$batch` calls of 20 in the background (`GraphMailWriter.DeletePermanentlyManyAsync`, which still refuses anything no longer in Deleted Items). Gmail folders do not have the bar yet. Tests: `GraphPermanentDeleteBatchTests`, `DeletedItemsHeadlessTests`; the three Microsoft headless tests that failed since 0.1.93 (their fakes answered single moves, the app sends `$batch`) are fixed, so headless is 86/86 in about 40 s; unit 763 pass + the 5 known failures.
- **0.1.95 (2026-11-15):** the title-bar search box searches every data file and mailbox copy (Hotmail, Gmail), Deleted Items included, in subject, sender, recipients and message text, with a scope picker (All / Current mailbox / Current folder) and an In Folder column; new headless test `SearchHeadlessTests`. Not yet tried against the owner's real mailbox copies.
- **0.1.94 (2026-11-09):** the Hotmail message list fills the Size column at once: the list request expands PR_MESSAGE_SIZE (`singleValueExtendedProperties`, `Integer 0x0E08`); before, sizes only appeared after the mailbox copy synced. Checked live with `MailSmoke sizes` (read-only; 50 of 50 Inbox messages had a size). Windows unit tests 760 pass + the 5 known failures.
- **0.1.93 (2026-11-05, `faca383`):** Microsoft mail actions (Delete, Archive, read/unread, flag, Junk Cleaner) are sent as Graph `$batch` calls of 20 instead of one request per message (179 junk deletes took about two minutes before); throttled parts are retried after `Retry-After`, only refused messages are put back, and the mailbox copy syncs as soon as the action is confirmed. Drag-and-drop moves (`MainWindow.OnlineMove.cs`) and the Deleted Items path (`GraphMailBatchDeleter`) still go one message at a time. Windows unit tests 759 pass + the 5 known failures; headless UI tests not run.
- **Published builds**
  - Windows (0.1.97, 2026-12-05): `F:\Claude\OpenOutlook_win` on this PC, also mirrored to `C:\StandAlone\OpenOutlook` (`OpenOutlook.Desktop.exe` + `openpst.dll`, `openoutlook-oauth.json`, `chromium\`), published locally with `dotnet publish` (see `README.md`); `openpst.dll` rebuilt with MSVC (ctest 3/3). Not started yet. The version and commit show in File > Account > About.
  - Linux (0.1.97, 2026-12-05): `publish/openoutlook_0.1.97_amd64.deb` and `publish/OpenOutlook-linux-x64.tar.gz`, built in WSL by `scripts/wsl-package.sh 0.1.97` and checked with `scripts/wsl-deb-smoke.sh`. Not yet installed on the bare-metal box.
  - Previous Linux (0.1.92, 2026-11-02; replaced by 0.1.94): `publish/openoutlook_0.1.92_amd64.deb` (installed on the bare-metal box) (+ `publish/openoutlook_current_amd64.deb`) and `publish/OpenOutlook-linux-x64.tar.gz`, built by `scripts/wsl-package.sh` and checked with `scripts/wsl-deb-smoke.sh`. Every Windows publish also builds the Linux packages with the same version. Published binaries and the OAuth configuration are not tracked by Git.
- **PST engine:** OpenPST (C, `native/openpst`) reads and writes Unicode PST files, creates new ones and checks and repairs them (fixer rules R1-R14, format rules 1-43). The owner's three main PSTs, repaired by OpenOutlook's Check and Repair, scan clean in SCANPST.EXE (2026-10-18); a clean-file guard proves the fixer leaves SCANPST-clean files byte-identical (`docs/native-engine-status.md`).
- **Accounts:** Hotmail (Microsoft Graph) and Gmail (Gmail API) used live on Windows and on the bare-metal Linux desktop (libsecret). New mail shows within a minute (light check, F9 = Send/Receive All); a red dot (Windows) or dock badge (Linux) marks new mail while the window is in the background.
- **Mailbox copies:** both account types keep a local PST copy; folders, message bodies and most actions work from it (`docs/offline-mirror-plan.md`, `docs/FEATURES.md` section 4). Saved drafts appear in Drafts at once.
- **Reading:** sanitized HTML laid out by the bundled headless Chromium (snapshot tiles with character-level text selection) or the embedded WebView2 on Windows; Trust Center picture downloads, tracking pixels skipped, colours as written. Heavy CSS-picture mailings no longer stall the reading pane (0.1.80). Message pictures are taken at the display scale, so text is sharp on HiDPI screens (0.1.87), and the first screen of a message shows in about 0.3 s (0.1.89-0.1.90: fast PNG tiles, one shared headless browser, pictures served from memory instead of base64 per element).
- **Composing:** Outlook-style compose window with HTML edited in place (Format Text tab, pictures as inline parts), recipient suggestions, Select Names, Check Names, Yes / No / Cancel on close. On GNOME / Wayland the same editor runs in the bundled headless Chromium and is drawn into the body, so it is edited in place there too (0.1.85; full resolution since 0.1.87). Sent Items catches up a few seconds after Send (0.1.87).
- **Calendar and People:** Hotmail calendar (four views, create / change / delete events, reminders window); Microsoft contacts in People (create / edit / delete). See `docs/calendar.md`, `docs/people.md`.
- **Junk mail (Microsoft accounts):** Junk Cleaner with keywords and 19 rules (sender not verified, fake address, pretends to be a company, random mailer name, no To, Bcc, crowd, emoji subject, bulk rating, ...) behind an **Other rules...** window, preview, automatic cleaning and log; Outlook's junk lists (Safe / Blocked Senders, Junk Email Options, Outlook's own lists read from its `.ost`); **Inbox spam check** (0.1.82-0.1.83: suspects ticked in the list's first column, Block Sender and Delete / Delete) and **Junk Email marks** (0.1.84: the ticks show what the Junk Cleaner will delete; unticked messages are kept by every clean).
- **Interface:** responsive ribbon, column header menu, pane dividers that cannot collapse a pane (0.1.81), View > Change View > Default View, log viewer, theme-aware drag cursors on Linux.

## Commands

```
dotnet build OpenOutlook.sln
export OPENOUTLOOK_TEST_PST="F:/Claude/OpenOutlook/rmarrash_2.pst"        # optional private fixture (copy of the owner's small archive)
dotnet test tests/OpenOutlook.Tests                                        # Windows: 5 OfflineMessageCacheTests fail by design
dotnet test tests/OpenOutlook.HeadlessTests
python scripts/check-edge-cases.py
powershell scripts/build-native.ps1          # C library for Windows (after any C change)
bash scripts/build-native.sh                 # C library for Linux
python scripts/fetch_chromium.py             # the bundled browser (win64 and linux64) into third_party/chromium
MSYS_NO_PATHCONV=1 wsl bash /mnt/f/Claude/OpenOutlook/scripts/wsl-dotnet-test.sh       # unit tests on Linux (in WSL)
MSYS_NO_PATHCONV=1 wsl bash /mnt/f/Claude/OpenOutlook/scripts/wsl-package.sh 0.1.88    # Linux packages
MSYS_NO_PATHCONV=1 wsl bash /mnt/f/Claude/OpenOutlook/scripts/wsl-deb-smoke.sh         # start the packaged program as a check
tools/MailSmoke/bin/Debug/net8.0/MailSmoke.exe inboxspam ["subject text"]               # read-only: what the Inbox spam check marks, with headers
```

Never commit private PSTs, logs, tokens, `openoutlook-oauth.json`, `.secrets/` or real message contents; never write to the owner's `rmarrash_*.pst` files in tests (work on copies). MailSmoke's live steps use the real accounts (`sendtest` sends real mail).

## Open items before a first release

1. Calendar: several calendars at once, overlay, editing a whole recurring series, offline access, scheduling tools (`docs/calendar.md`). Tasks, signatures, spelling, rules, undo/redo and Automatic Replies are not built.
2. People phases 2-4: contacts in the mailbox copy, address book across accounts, contact groups, Gmail contacts (`docs/people.md`).
3. Offline sending (Outbox) and queued actions for the mailbox copies; folder/label rename and delete from a copy; Sent Items probably lags like Drafts did before 0.1.71.
4. Search across the server beyond what a mailbox copy keeps (the search box covers all data files and mailbox copies, Deleted Items included, since 2026-11-15).
5. Gmail: draft editing, permanent delete (needs a broader scope), Junk Cleaner / spam check for Gmail; the Google consent screen is still in Testing mode with a shared project name.
6. Native print dialog; full-fidelity EML of inline images and original headers.
7. Dark mode (the app does not follow GNOME's dark preference), high-DPI and large-archive (4 GB) verification; dependency vulnerability review.
8. Linux: the WebKitGTK interactive reader is not used under Wayland (snapshot reader instead); window position cannot be remembered under WSLg.
9. Options dialog: most stored values do not change behaviour yet.
10. Compose: Format Painter, multilevel lists, borders, Replace and signatures are not built.
