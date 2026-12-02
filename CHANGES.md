# FETCH sandbox: change list

This is an **unofficial** set of changes to the Library of Congress FETCH repositories. It is not an LC release. Each change is a separate commit on the `sandbox` branch of these repos:

| Repo | Sandbox repo | Branched from LC's |
|---|---|---|
| inventory_service | https://github.com/martymar3200/fetch-inventory_service-sandbox | `main` |
| vue | https://github.com/martymar3200/fetch-vue-sandbox | `main` |
| fetch-local | https://github.com/martymar3200/fetch-fetch-local-sandbox | `develop` |
| automation, build, database | `fetch-<repo>-sandbox` | `main` (no changes yet) |

This list is up to date as of 2026-12-02 (`inventory_service` `0bb7e6c`, `vue` `df83bd6`, `fetch-local` `2157690`).

## How to take changes

In your clone of each repo:

```bash
git remote add sandbox https://github.com/martymar3200/fetch-vue-sandbox.git
git fetch sandbox
git log --oneline --no-merges origin/main..sandbox/sandbox   # origin/develop for fetch-local
git cherry-pick -x <commit> [<commit> ...]                   # oldest first
```

- **Check the Needs column first.** A commit can apply cleanly without the commits it needs and still fail when it runs.
- **Rows marked ⇄ change both the server and the screen.** Take the `inventory_service` and `vue` commits together, or neither.
- **Take commits in the order they're listed.** Within a group, that's the order they were made. A trial cherry-pick of every commit onto LC `main` (2026-11-05, commits up to Shipping) had no conflicts.
- **Status:** *Tested in app* means someone clicked through it in a running FETCH. *Tests pass* means only the automated tests (`pytest`, or `vue` lint + unit tests) were run.

### Don't take these

| Repo | Commit | Why |
|---|---|---|
| all six | `e4cffff`, `2f7a65d`, `ab2baf4`, `2157690`, `ea80626`, `4e5f8af` | README notice saying the repo is an unofficial fork. |
| fetch-local | Commits that touch only `CHANGES.md` | This list. |
| inventory_service | `1047838` | Merge of LC v2.01 (`418e622`). LC `main` already has it. |
| vue | `1ea0a1d` | Merge of LC v2.01 from LC's `sync-v2.01` branch (`136c30d`, LC PR #7). If your fork has v2.01, skip it. If not, later `vue` commits that touch `PicklistExecute.vue` may conflict. |

### Database migrations

Three commits add Alembic migrations. They form one chain: `677e42e` (Move T6) → `d24303b` (Shipping 4) → `c676021` (Shipping 13). Take them in that order, or change `down_revision` in the first one you take to your newest migration. Run `alembic heads` afterwards to make sure there is still only one head.

---

## Local development

| Repo | Commit | Change | Needs / moves with | Status |
|---|---|---|---|---|
| vue | `5f48e6a` | Local HTTPS: nginx `local.conf` on 443, TLS 1.2/1.3 | All three Local HTTPS commits together, or login breaks | Tested in app |
| fetch-local | `5a8e763` | Local HTTPS: mount mkcert certificates into the `web` container | ⇄ the other two | Tested in app |
| fetch-local | `5e161f6` | Local HTTPS: API served over HTTPS (fixes login) | ⇄ the other two | Tested in app |
| inventory_service | `bc69f23` | `./helper.sh seed blank\|demo`: choose an empty or demo database | Independent | Tested in app |

The Local HTTPS commits are for local development only. They are not production TLS configuration.

## Accession scan speed

| Repo | Commit | Change | Needs / moves with | Status |
|---|---|---|---|---|
| inventory_service | `119a4c9` | Slow-request logging and a `Server-Timing` header | Independent | Tested in app |
| inventory_service | `9b42336` | Stop loading each user's job history on every request | Independent | Tested in app |
| vue | `132672f` | No full job reload after each accession tray scan; fixes the Trays in Job counts | Independent | Tests pass; timing measured |

## Pick lists

| Repo | Commit | Change | Needs / moves with | Status |
|---|---|---|---|---|
| vue | `38f99a3` | Add to Pick List works for users with a default building | Independent | Tests pass |
| inventory_service | `80243ba` | Rules 1/6: requested items on a withdrawal pick list can be scanned | Take before `a406778` | Tested in app |
| inventory_service | `a406778` | Rules 2/6: only valid status changes; Complete needs every item scanned | `80243ba` | Tested in app |
| inventory_service | `a1d14d6` | Rules 3/6: scans check the job's state and status | `a406778` | Tested in app |
| inventory_service | `6a8b5ac` | Rules 4/6: create, add and remove check the requests | `a1d14d6` | Tested in app |
| inventory_service | `ca34708` | Rules 5/6: can't delete once items are retrieved | `6a8b5ac` | Tests pass |
| inventory_service | `847bd08` | Rules 6/6: no internal errors in update responses | `ca34708` | Tests pass |
| vue | `6d4e3ca` | Screen shows the server's reasons; on mobile, Complete only while Running | `a406778` | Tested in app |
| inventory_service | `6553d59` | Tests that lock in walking order | Independent | Tests pass |
| inventory_service | `78fb2b4` | Load pick list details in one query set (a scan on a 300-item job went from 4,835 SQL statements to 46) | **`d8ba77c`** (Requests). It applies cleanly without it but fails on import | Tested in app |
| inventory_service | `db73137` | Compact scan response | ⇄ vue `df94d43`; needs `78fb2b4` | Tested in app |
| vue | `df94d43` | Screen applies compact scan results in walking order | ⇄ inventory_service `db73137` | Tested in app |
| vue | `bd1b521` | Warn when a scan is ignored | `6d4e3ca` | Tests pass |
| inventory_service | `04db773` | Sort by item count and user name; keep jobs with no building; stable paging | Independent | Tested in app |
| vue | `7a9e584` | Job Number search, full filter options, Last Updated, sort kept when filtering | Best with `04db773` | Tested in app |
| vue | `15c9738` | Retrieved status taken from the request | `df94d43` | Tested in app |
| inventory_service | `897a7d9` | Run time counts only time spent Running; report shows full hours | Independent | Tested in app |

## Move process (shelving moves)

| Repo | Commit | Change | Needs / moves with | Status |
|---|---|---|---|---|
| inventory_service | `ad6e945` | T0: Move Tray Item requests no longer fail with a 500 | — | Tested in app |
| inventory_service | `23a80cd` | T1: Move job errors go to the Shelving Move Discrepancy report | `ad6e945` (take T0 first) | Tested in app |
| vue | `2174ef3` | T2: `postShelvingJobContainer` returns the saved or queued result | Independent | Tested in app |
| vue | `cbbe591` | T3: Move screen saves each move as it's scanned, fills in the position, works offline | `2174ef3`; server needs T0 + T1 | Tested in app |
| inventory_service | `93f5540` | T4: a move never changes item status | Sits on T0/T1 (same file) | Tested in app |
| inventory_service | `323acce` | T5: delete only shelving jobs that were never started | Sits on T0/T1 (same file) | Tested in app |
| inventory_service | `677e42e` | T6: move history columns (**migration**) | See Database migrations | Tested in app |
| inventory_service | `43ecbea` | T7: record every move (from where, who, audit event) | `677e42e` | Tested in app |
| inventory_service | `5f60d39` | T8: Move History report endpoints | `43ecbea` | Tested in app |
| vue | `2eff2fe` | T8: Move History report screen | ⇄ inventory_service `5f60d39` | Tested in app |

## Requests

| Repo | Commit | Change | Needs / moves with | Status |
|---|---|---|---|---|
| inventory_service | `bc2c3bf` | Request View filters on `GET /requests/` | — | Tests pass |
| inventory_service | `ae9705f` | Request View sorting | `bc2c3bf` | Tests pass |
| inventory_service | `d8ba77c` | No per-row queries on `GET /requests/` | `ae9705f` | Tests pass |
| inventory_service | `0a84003` | Batch View filters, sorting, paging, cost; batch delete returns 204 | — | Tests pass |
| vue | `69193ce`, `5e84878` | Encode query values in the axios serializer (affects every GET) | These two together | Tests pass |
| vue | `f2f79dc` | Dashboard filters, sorting, pick list mode | `bc2c3bf`, `0a84003` | Tests pass |
| vue | `c5489c8` | Filter row on the Batch Request Job screen | — | Tests pass |
| vue | `e1c4334` | Request page handles failed loads; delete rule | — | Tests pass |

## Batch upload of requests

| Repo | Commit | Change | Needs / moves with | Status |
|---|---|---|---|---|
| inventory_service | `48078ac` | File import works: right building, delivery limits, deleted requests | — | Tests pass |
| inventory_service | `d317c66` | Clear errors for bad files; 5,000-row limit | `48078ac` | Tests pass |
| inventory_service | `4bb24a3` | Audit events for imported requests | `48078ac`, `d317c66` | Tests pass |
| inventory_service | `d52258f` | Deletes no longer reset the connection after a 204 | Independent | Tests pass |
| vue | `dfa4641` | Screen shows the right result when an import fails | Best with `d317c66` | Tests pass |

## Withdrawal

| Repo | Commit | Change | Needs / moves with | Status |
|---|---|---|---|---|
| inventory_service | `35b7e6d` | Withdrawal jobs save status and assignee | Best with `80243ba` | Tested in app |
| inventory_service | `909704e` | Withdraw only emptied trays; free their shelf space | Independent | Tested in app |
| inventory_service | `f7cf13d` | Remove non-tray items and trays from a job (was a 500) | Independent | Tested in app |
| inventory_service | `424ae5c` | API refuses Complete until items are pulled | Best with `909704e` (updates its tests) and `35b7e6d` | Tested in app |
| inventory_service | `d92c3c5` | Bulk Upload works again (was a 500) | Together with `ca30e5b` | Tested in app |
| inventory_service | `ca30e5b` | Bulk Upload rows checked like a scan; Tray Barcode column works | `d92c3c5` | Tested in app |
| inventory_service | `58e433f` | Can't delete while the job's pick list is open | Independent | Tested in app |

## Refile

| Repo | Commit | Change | Needs / moves with | Status |
|---|---|---|---|---|
| inventory_service | `63b6a35` | Refuse to revert refiled items or Completed jobs to the queue | — | Tested in app |
| inventory_service | `70c6f42` | Reverted items recorded in the job's History | `63b6a35` | Tested in app |
| inventory_service | `9424ba0` | Scans only on Running jobs, and only for items in the job | — | Tested in app |
| vue | `2565d7e` | Revert Items to Queue sends only pending rows | Best with `63b6a35` | Tested in app |
| vue | `6e03d53` | A refused scan or revert shows the server's reason and reloads the job | Best with `9424ba0` | Tested in app |
| vue | `c4bd3b1` | Dashboard Job ID search sends `workflow_id` | Independent | Tests pass |
| vue | `a83438e` | Dashboard Queue Location search sent as typed | Independent | Tests pass |
| vue | `34aecc2` | Tray check keeps its own scans | Independent | Tests pass |

## Shipping

| Repo | Commit | Change | Needs / moves with | Status |
|---|---|---|---|---|
| vue | `a1fdae9` | 1: dashboard row menu no longer crashes | Independent | Tests pass |
| inventory_service | `7d00085` | 2: first scan starts the job and assigns the scanner; run time tracked | Best with `897a7d9` | Tests pass |
| vue | `6f54a76` | 2: screen shows the status the server sets on the first scan | **`7d00085`** | Tests pass |
| inventory_service | `031a83b` | 3: PATCH can't complete or reopen a job | — | Tests pass |
| inventory_service | `d24303b` | 4: completed jobs keep their bin contents (**migration**); open bins with items can't be cleared | See Database migrations | Tests pass |
| inventory_service | `eb86345` | 5: no scans or removals on a Completed job | — | Tests pass |
| inventory_service | `62a34d3` | 6: job list sorts and searches by job number | — | Tests pass |
| vue | `3e5e7ac` | 6: dashboard filters and sort work with the API | **`62a34d3`** | Tests pass |
| vue | `3839ce5` | 7: manifest and printed sheet show non-tray items | — | Tests pass |
| inventory_service | `e743232` | 11: remove returns the updated bin; a job with no items can't be completed | ⇄ vue `86c035b` | Tests pass |
| vue | `86c035b` | 11: screen shows the bin the server returns after a removal | ⇄ inventory_service `e743232` | Tests pass |
| inventory_service | `369adf2` | 12: Complete removes the job's empty bins | — | Tests pass |
| vue | `9d7fa68` | 12: wrong bin dropped after a location mismatch | Best with `369adf2` | Tests pass |
| inventory_service | `7340f4d` | 10: loading an item no longer loads its shipping bin (shared models) | Independent | Tests pass |
| inventory_service | `a3422bc` | 8: job list sends counts, not every bin and item | `d24303b` | Tests pass |
| vue | `b59b6a8` | 9: manifest fetched once, filtered on screen | — | Tests pass |
| inventory_service | `c676021` | 13: one active bin per barcode (**migration**) | `d24303b`. Clear duplicate active barcodes first, or the migration fails | Tests pass |
| inventory_service | `9b40571` | 13: each change and its audit entry saved in one transaction | — | Tests pass |
| inventory_service | `b33e398` | Audit text uses plain status names | — | Tests pass |
| inventory_service | `d4a5bb4` | Active-bins report counts non-tray items | — | Tests pass |
| inventory_service | `2177a7c` | Job list and detail closed while the Shipping module is off | ⇄ vue `0ad7288` | Tests pass |
| vue | `0ad7288` | Menu hides Shipping while the module is off | ⇄ inventory_service `2177a7c` | Tests pass |

## Reporting

| Repo | Commit | Change | Needs / moves with | Status |
|---|---|---|---|---|
| vue | `17cde77` | R1: CSV downloads fixed for Verification Status; not offered where there's no CSV route; errors shown | — | Tests pass |
| inventory_service | `778f0df` | R2: CSV downloads include sub-tier owners; Open Locations CSV applies its search filters | — | Tests pass |
| inventory_service | `fbb0504` | R3: Open Locations sorts by shelf barcode (was a 400) | — | Tests pass |
| inventory_service | `bfba968` | R4: Shelving Job Discrepancy filters by every chosen user | — | Tests pass |
| vue | `bff148d` | R5: Shelving Job Discrepancy shows the pre-assigned location | — | Tests pass |
| vue | `1e6b9ce` | R6: paging keeps the filters after a reload or from a link | — | Tests pass |
| vue | `a67a7e3` | R7: only columns the server can sort are sortable | Replaced by S4; take both or neither | Tests pass |
| vue | `d4cf623` | R8: column filters offered only when they see every row | Replaced by S4; take both or neither | Tests pass |
| inventory_service | `5c596cf` | S1: shared sort and column-filter helper (`app/report_views.py`) | — | Tests pass |
| inventory_service | `0c8e216` | S2: plain-column reports sort and filter every column on the server | `5c596cf` | Tests pass |
| inventory_service | `73bd635` | S3: record-based reports sort and filter every column on the server | `5c596cf`, R2–R4 | Tests pass |
| vue | `aa7fc89` | S4: every report column sorts and filters across all pages | ⇄ inventory_service S1–S3; needs vue R1–R8 | Tests pass |

## Admin menu

| Repo | Commit | Change | Needs / moves with | Status |
|---|---|---|---|---|
| vue | `cc8e390` | A1: shelf type delete no longer reports a 204 as "in use" | Independent | Tested in app |
| inventory_service | `94ae51c` | A2: bulk shelf create/edit requires `can_manage_locations` (**permission change**) | Independent | Tested in app |
| inventory_service | `40e47af` | A3: barcode type changes require `can_manage_system_configurations` (**permission change**) | Together with `20b484a` | Tested in app |
| inventory_service | `20b484a` | A3: test user gets the barcode type permission | Together with `40e47af` | Tests pass |
| vue | `644c6eb` | A4: shelf add/edit form loads shelf types by size class | Independent | Tested in app |
| vue | `298fc34` | A5: delivery locations chosen when creating an owner are saved | Independent | Tested in app |
| vue | `5a93eda` | A6: settings pages treat only a 404 as "not created yet" | Independent | Tested in app |
| vue | `f45709c` | A7: missing `/` before IDs in list configuration URLs | Barcode type edit needs it as well as A3 | Tested in app |
| inventory_service | `ad70410` | Duplicate user email, group name, membership or grant returns a 400, not a 500 with SQL | — | Tests pass |
| inventory_service | `2897a26` | Refuse changes that leave nobody with `can_manage_groups_and_permissions` | `ad70410` (same files) | Tests pass |
| inventory_service | `55f7fb9` | Group delete returns 204 with no body | After `ad70410`, `2897a26` (same file) | Tests pass |
| vue | `e11e492` | Group users and permission bundles saved one request at a time, then reloaded once | — | Tests pass |
| vue | `5fa2832` | Loading overlay cleared when a form's option preload fails | — | Tests pass |
| vue | `18cb812` | Media type Edit no longer calls a missing endpoint key | `5fa2832` (same lines) | Tests pass |
| vue | `4b9a11c` | List-config forms and Bulk Create stay open when a save fails | — | Tests pass |
| vue | `df83bd6` | "No users currently in this group" shows for an empty group | After `e11e492` (same file) | Tests pass |

## Data import (`python -m app.migrate`)

A command that loads an existing collection into an empty FETCH from a package of CSV files. Instructions are in `app/migrate/README.md`. **These commits build on each other. Take all of them, oldest first.** All are `inventory_service`; all pass `pytest`. Several were also checked by running real imports, up to a 1.4-million-row package.

| Commit | Change |
|---|---|
| `fdb5a7d` | M1: the command, file reading, checks, reports, spec and templates |
| `cf5cffe` | M2: load the 13 reference files (owners, tiers, delivery locations, size classes, shelf types, type lists) |
| `dae2cbf` | M2 fix: audit entity type is the table name |
| `eca9010` | M1 fix: `errors.csv` lists each file's problems in row order |
| `c7b9a62` | M3: load `locations.csv` (buildings to shelves) |
| `bf72c29` | M2/M3 test fix: tests pass when run on their own |
| `b95b468` | M4: load `trays.csv` and `non_tray_items.csv` |
| `1e70ddd` | M5: load `items.csv` (items in trays) |
| `63b8710` | M3–M5 fix: barcode patterns checked the way the app checks them |
| `72448bb` | M6: sample package and end-to-end tests, including a crash partway through and a rerun |
| `c1bf70b` | M7: production how-to (Kubernetes). Docs only |
| `8e6200f` | M8: large-package sizing guidance; split-package test |
| `03ade9e` | Sample package moved to `app/migrate/sample/` |
| `fab39dc` | Unnamed delivery locations no longer match a location named like their address |
| `dc61d92` | An import that stops partway says what's in and to rerun (exit code 3) |
| `4d0ba20` | Shelf, Tray and Item barcode types must be spelled exactly as FETCH needs |
| `24ad53c` | A read error reports the spreadsheet row |
| `8a952f1` | `dc61d92` tests clean up after themselves |
| `0720cbe` | Rows Read counts every data row |
| `a37b037` | An existing 11-character size class Short Name can be restated |
| `7243009` | Docstring fix |
| `8c968da` | The handlers package can be imported on its own |
| `dca8523` | Reads `allow_child_owner_shelving` through `get_setting_value` |
| `4badc9a` | One pass over the location tree for validate and load |
| `106b516` | One shared bulk insert for trays, non-tray items and items |
| `ba9e46f` | One shared "what else uses this barcode?" query |
| `1118aea` | Shelf types identified by Shelf Type + Size Class; `locations.csv` gets a required Size Class column |
| `1604d70` | The demo seed as a full-size sample package (`app/migrate/sample-demo/`) |
| `bce0f65` | `items.csv` takes Owner, Size Class and Media Type from the tray (old columns are ignored with a warning) |
| `5127dfd` | "Size Class" column renamed "Size Class Short Name" |
| `dac5edd` | Security: reject NUL characters and enormous numbers |
| `2d17925` | Security: refuse links in the package folder |
| `dc42412` | Security: reports readable only by the account that runs the import |
| `182ae60` | Security: the `--as` user needs `can_manage_system_configurations` |
| `56da436` | Security: every run recorded in the audit log |
| `0bb7e6c` | Clearer wording in the run records |

---

## How new commits show dependencies

From now on, each commit message ends with lines like these when they apply, so you can see dependencies in `git log`:

```
Requires: inventory_service d8ba77c
Moves-with: vue df94d43
```

`git log --format='%h %s%n%(trailers:key=Requires,key=Moves-with)' origin/main..sandbox/sandbox` lists them. Older commits keep their original messages; the tables above cover them.
