# Native PST engine: what was built and how it was validated

Branch `native-engine-phase0`, merged to `main`. The app (Avalonia, .NET 8) now reads and writes Outlook Unicode PST files through **OpenPST**, a from-scratch C library vendored in `native/openpst/`. The original managed engine was removed. Reference docs: `Ctools.MD` (C modules), `PythonTools.MD` (Python reference tools), `OpenOutlook_Design_Document.md` (every file-format rule found, with how), `OpenOutlook_Avalonia_Integration_Plan.md` (phases, decisions).

## Phases delivered

| Phase | What |
|-------|------|
| 0 | C source vendored, CMake + scripts (`scripts/build-native.*`), `OpenOutlook.PstNative` binding, `IPstEngine` seam |
| 1 | Native read engine: Unicode-512, ANSI, 4K-page (OST, zlib-compressed blocks), cyclic encryption |
| 2 | Always-edit mode: native writer, journal + `.lck`, write-behind, read-only fallback only when locked; `.bak` is opt-in |
| 3 | Import (EML files / folders, drag and drop), cross-archive copy and move, folder ops |
| 4 | Reading-pane options (space-bar paging, portrait full-screen, always-preview), Options backup toggle, Check and Repair window |
| after | Headless UI tests, soak harness, SCANPST-driven corrections (below) |

Other app work: reading pane with HTML / Rich Text / Plain Text / Headers views; embedded web view is removed at startup on Linux when WebKitGTK is missing (no crash dialog).

## How correctness is judged

Microsoft's SCANPST.EXE is the oracle. Method: repair a throwaway copy repeatedly, diff the nodes between passes (`tools/python/pstdiff.py`, `run_scanpst2.ps1 -Repair`), turn each difference into a rule, a check and (where possible) a fixer rule. Files can need more than three passes.

## Checks (`opst_check`, Python `pstcheck.py`)
refs, nids, tables, idmap, xblocks, rowvers, subnodes, rowcells (incl. row completeness and conversation id), amap, folders.

## Fixer rules (`opst_fix`, Python `pstfix.py`)

| Rule | Fixes |
|------|-------|
| R1 | rows without ID cells (+ ID map record); root-table normal folders included |
| R2 | ID-map records of deleted nodes |
| R3 | messages missing from the message index |
| R4 | duplicate / too-high row versions |
| R5 | header NID counters too low (every node type) |
| R6 | rows without the row-only cells 0x0E17 / 0x3013 |
| R7 | blocks not marked allocated in the AMaps; cbAMapFree recomputed; stale FMap bytes rewritten (since 2026-12) |
| R8 | incomplete folders (tables, parent row); hierarchy rows that do not mirror their folder |
| R9 | orphan blocks; wrong BBT reference counts |
| R10 | contents rows vs message: size, flags, delivery time, missing cells, conversation id (C library only) |
| R14 | table rows whose ID (0x0E30) does not map back to them: if another object owns the ID the row gets a new one (+ change number and replica blob, as in R1); if the ID has no record, the record is added (C library only, since 2026-12) |

Results on the owner's original files: `rmarrash_2.pst` 15 SCANPST-flagged items -> NO_ERRORS in one fixer pass; `rmarrash_1.pst` 215 flagged -> 0 (minor only before R10 was complete).

## Engine defects found by testing, and fixed
Found by the soak harness and SCANPST probing (rules 27-35 in the design document): rows moved/copied/imported into tables with more columns were incomplete; message size was estimated (~350 bytes short) instead of measured; conversation index header held the wrong time bits; random conversation id instead of MD5(upper(topic)); empty display-cc written; message-index second bucket key missing; AMap free-space double counting in the writers; folders created by early code lacked tables.

## Test tooling

| Tool | Purpose |
|------|---------|
| `tools/PstSoak` | Seeded random operations (read/flag, move, copy, delete, import, folder create/delete, cross-archive copy, reopen) on a **clean** copy; checker after every operation; refuses a non-clean start; `--keep` the result for SCANPST |
| `tools/PstProbe` | Imports messages that differ in one field each, so SCANPST's rewrites can be attributed to a field |
| `tests/OpenOutlook.HeadlessTests` | Avalonia.Headless drives the real window (open, read, space-bar, portrait, repair window) and saves screenshots; needs `OPENOUTLOOK_TEST_PST` |
| `native/openpst/tests` | `test_write` (damage hooks reproduce each historical defect), `test_basic`, `test_formats` |
| `tools/python` | Python reference engine, checker, fixer, SCANPST driver |
| `scripts/wsl-*.sh` | Build and test on Linux in WSL; the app also starts under Xvfb |

Run a soak: `PstSoak clean.pst --second clean2.pst --seed 1 --ops 300 --keep out.pst`, then scan `out.pst` with SCANPST. Both inputs must be SCANPST-clean first.

## Creating files (2026-10-05)
`opst_create(path, display_name, &p)` writes a new empty Unicode PST (never overwrites; nothing is left behind on failure) and returns it open for writing; the CLI has `openpst NEW.pst create "Name"`, .NET has `PstEngineFactory.Create(path, name)`. Validated against SCANPST: the blank file and soaked files made from it (seeds 11, 12, 13, 21, 22: 150-200 operations each, 33-73 items, 8-11 folders) are NO_ERRORS, and the node set / header counters were compared with a blank file Outlook 2024 made (`blank.pst`). Rule 36 in the design document lists what the file contains and which SCANPST messages each missing node produces. Tests: `PstCreateTests` (4).

## Status
- 2026-10-05: fixer rule R11 (design rule 37); `rmarrash_2.pst` and `test-archive.pst` repaired to SCANPST NO_ERRORS (originals kept in `.local/originals`, not in git); `test_write` 168 checks pass on both.
- 8 soak seeds (300-400 operations): no checker findings; SCANPST NO_ERRORS on every result.
- Tests: `test_write` 168 checks pass; .NET 417 pass, 6 known Windows-only failures (5 unix-permission cache tests, 1 loopback socket test); 4 headless UI tests pass. **Later the same day:** 531 .NET tests (all pass on Linux; the 5 Unix-permission tests fail on Windows) and 21 headless UI tests; see `BUILD_STATUS.md`.

## Known limits / next
- Writing is Unicode-512 only; ANSI and 4K files open read-only.
- Topic upper-casing for the conversation id covers ASCII, Latin-1, Latin Extended-A, Greek, Cyrillic; other scripts untested against SCANPST.
- Old imports keep their old conversation index (the fixer repairs rows, not already-written indexes).
- R10 and the amap/folders checks are not in the Python fixer/checker for every case.
- Soak does not yet cover folder rename/move.
- Roadmap (plan section 11): more ribbon features, Graph write, 1 GB perf pass, fuzzing/ASAN CI, packaging.

## Later work (2026-10-05): online accounts, drag and drop, UI fixes

| Area | What was done |
|------|---------------|
| Microsoft sign-in on Windows | Windows Credential Manager token store (`WindowsCredentialSecretStore`, chunked blobs) and `SecretStores.CreateDefault` per OS; loopback listener closes gracefully (Windows reset the connection and lost the response); the system-browser launch used `xdg-open` only and now works on Windows/macOS; the account dialog names the right secret store |
| Gmail | `GmailMailbox` (labels with counts, newest messages of any label, summaries, full content with HTML, account verified once per token); Gmail accounts in the folder pane with labels as folders; reading pane; actions with the `gmail.modify` scope: mark read/unread (also after viewing), star, archive, trash, move to label, copy = add label, create label |
| Google client | Desktop-app clients need the client secret on token requests: optional `googleClientSecret`, sent only to Google; the sign-in configuration is now loaded at startup (it was only loaded when the Accounts window opened, so Gmail was empty after a restart until the Accounts window had been visited) |
| Hotmail | Move to Folder / Copy to Folder (`GraphMailWriter.CopyAsync`, `CreateFolderAsync`), New... in the picker |
| Move Items picker | `FolderPickerWindow` laid out like Outlook (prompt, folder tree with bold unread + blue counts, OK / Cancel / New...), used for archives, Gmail and Hotmail |
| Right-click menu | built at startup for every folder type (Mark read/unread, Flag, Clear Flag, Move, Copy / Add Label, Delete); it was only attached after an archive folder loaded |
| Drag and drop | messages can be dragged onto folders of the same Gmail/Hotmail account (left = move, right = Move Here / Copy Here). Two bugs found by tests that replay real input: the drag handlers were only attached after an archive loaded, and the folder pane's reorder handler forced the red no-drop cursor for every other drag (also affected archive folders) |
| Other fixes | native web view hidden while the File screen / Options / dialogs are open (it was painted over them); Linux: web view removed when WebKitGTK is missing; Check and Repair window; engine fixes in the previous section |
| Headless UI tests | `tests/OpenOutlook.HeadlessTests` (Avalonia.Headless): archive reading, space-bar paging, portrait mode, repair window, Gmail tree and actions against a stateful fake Gmail, picker, right-click menu, web-view guard, real mouse press/move/drop |

Accounts and setup: see `accounts-setup.md`. Handoff for the next session: see `session-handoff-2026-10.md`.

Known limits (at the time; Gmail compose, reply, forward and attachment saving were added later on the same day, see `session-handoff-2026-10.md`): Hotmail unread counts in the picker come from the folder list; the Google consent screen shows the project's name ("Home Assistant 13") because the OpenOutlook client shares a Google Cloud project with another app (cosmetic; fix by renaming the consent screen or using a separate project).

## SCANPST "minor" on mirror PSTs (2026-10-06) - root cause found and fixed

Both hotmail mirror PSTs (Windows and Linux) scanned MINOR with one invisible finding. Root cause (first found by another agent, see `docs/scanpst-hotmail-root-cause-2026-10-06.md`, confirmed here on the supplied files and on an Outlook-authored PST):
**Outlook stores a long PidTagDisplayTo / DisplayCc in ONE data tree that is referenced by both the message's property subnode and the contents-table cell subnode (BBT cRef 3).** We wrote two independent copies with identical bytes; SCANPST then re-creates the row (new low PidTagLtpRowVer). The block checker cannot see it (both layouts are structurally valid).
- Fix (`op_edit2.c`): `tcbig_put` looks up the message whose NID is the row id, and when its property subnode holds exactly the cell's value it references that data tree (`opw_add_ref`) instead of writing a copy. It happens in every table rewrite (import, flag/read, move, delete), so the sharing survives edits.
- Threshold (`OP_BIGDISPLAY`, op_wr.h): display-to / display-cc over 2,047 bytes are subnodes in the message and in the row (before: 3,000 / 3,580), because SCANPST flags the row from 2,048 bytes up and our heap values between 2,048 and 3,000 bytes had no shared tree.
- Verified with SCANPST: 60/90/94/95/100/200/400 recipients and `mkmulti` display-to lengths 100..3000 chars all NO_ERRORS; also after flag/read/un-flag and a move to Deleted Items; `pstcheck refs` clean. A 5,000-character single recipient NAME still errors (SCANPST rebuilds display-to from a recipient name that long; not a real-world case).
- Result on the owner's PC: a hotmail mirror rebuilt with the published build scans NO_ERRORS in SCANPST.
- Not done: a checker/fixer rule that detects and shares the trees in existing files (a mirror made before this change must be recreated), and a Linux run of the matrix.
- A truncation of display-to is NOT a fix: SCANPST regenerates it from the recipient table ("row doesn't match sub-object").
- Separate real bug (documented, to be worked later): messages with Bcc recipients give a real SCANPST ERRORS result. Reproduce: `MailSmoke mkbigrecips <dir> 1:bccL` then `run_scanpst2.ps1`; see `docs/handoff-linux-bare-metal-2026-10-06.md` section 6 for the suspects.
- Tools: `MailSmoke mkmulti|mkbigrecips|touchall|openpath|openeditable`.

## Engine fixes from the OpenOutlookRust port (2026-12-05)
The C engine was ported to Rust (`openpst-rs` in `github.com/russellmm/OpenOutlookRust`). During the port both engines were run side by side on copies of real mailboxes, compared byte for byte, and checked with SCANPST, including files over 8 GB. The bugs found were fixed in both engines; these are the C changes, carried over here unchanged (OpenOutlookRust commits `9c1b459`, `f843a97`, `383714e`, `ba27420`, `703c6f0`, `37108d9`). OpenOutlookRust no longer keeps a copy of the C engine; this repo is its home.

- **R7, stale FMap (`op_wr.c opw_fmap_state`, `op_check.c`, `op_fix.c`):** the free-map bytes of each AMap page are compared with the AMap's real largest free run; stale bytes are reported by the checker and rewritten by the fixer. Outlook-edited files had them (55 in one test mailbox).
- **R14, duplicate IDs (`op_fix.c`, `openpst.h`):** new rule (table above). New IDs come from `fresh_id`, which retries until the ID map does not have the ID (used by R1 and R14). **ABI change:** `opst_fix_report` has a new last field `id_conflicts` (48 bytes now); `OpenPst.cs FixReport` / `PstFixReport.IdConflicts` and `NativePstEngine.FixLines` were updated with it.
- **Flags in lists (`op_msg.c msg_flag_status`):** PSTs created by the engine use the standard contents-table template, which has no PidTagFlagStatus (0x1090) column, so a flag set on a message showed as unflagged in the message list. When the table lacks the column, the flag is read from the message itself. Tables with the column are unchanged.
- **Cross-PST copy (`op_xcopy.c`):** named properties (0x8000+) in the attachment and recipient tables are remapped to the destination file's IDs (`tc_named_pids` / `tc_remap`, `xc_tcdesc`); they kept the source file's IDs before. Data blocks shared inside one source message (for example a large attachment-table cell and the attachment value, one block with reference count 2) stay shared in the copy (`clone_plain` keeps a source-to-destination block map and calls `add_ref`); writing them twice made SCANPST report the attachment.
- **New files (`op_create.c`):** no empty SDO node `0x261` is written any more (Outlook does not write it, and SCANPST flagged it).
- **4 GiB guard (`op_edit.c opw_put_blocks`):** a single value over 4 GiB (the data tree's 32-bit size) or over 1021 x 1021 blocks is refused with `OPST_E_ARG` before anything is written; before, the size was silently wrong.
- **Imports (`op_import.c`):** honour `OPST_TEST_NOW=<unix seconds>` for a fixed "now", like `OPST_TEST_RANDOM=1` for IDs, so test runs are repeatable.
- Not carried over on purpose: OpenOutlookRust replaced the generated tables `op_foldtab.inc` / `op_htmlent.inc` with a Rust crate; OpenOutlook keeps the tables and `tools/gen_*.py`.
- Verified here: `scripts/build-native.ps1` (MSVC) `ctest` 3/3 including the clean-file guard; in OpenOutlookRust the C engine passed `pstdiff` 14/14 byte-identical, the GUI tests and `ctest` with `OPST_SANITIZE=ON`, and >8 GB files built and edited by it scanned "No errors were found" in SCANPST.
