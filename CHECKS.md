# FMEData checks

Every pull request to this repository runs automated checks on the workspaces and data it changes. A nightly
job also checks the FME Academy lesson pages against this repository and publishes a report:
<https://s3.amazonaws.com/FMEData/reports/index.html>.

This page lists every check: what it looks for, why, and how to fix a failure.

## How to read a failure

A failure looks like this, both in the job log and next to the line in the pull request's "Files changed" tab:

```
FD001 C:\FMEData\Data\Parks\Park.shp not found (see CHECKS.md#fd001)
```

The first word is the check's id. Find its section below. It says how to fix the problem or, if the finding is
intentional, how to record an exception.

- **Error:** fails the pull request. Only checks listed under `enforce` in `.github/checks/checks.toml` can fail
  one, plus FD006, which always can.
- **Warning:** shown on the pull request; doesn't block it.
- **Notice:** listed in the nightly report only.

## Folders that aren't enforced

`Resources/` and partner folders such as `Workspaces/AcceleratorES/` are shared with other teams and partners,
so their findings appear only as notices in the report's "Not enforced" section. Two exceptions apply
everywhere: FD006 (public safety) and FD010 (removing a file a lesson links). The list is `[exempt]` in
`.github/checks/checks.toml`.

## Recording an exception

When a finding is intentional, add an entry to `[allow.paths]` or `[allow.urls]` in `.github/checks/checks.toml`,
with the reason:

```toml
[allow.paths]
"Data/Orthophotos.zip" = "Hosted outside the repo because of its size"
```

An entry without a reason is rejected.

## Running the checks yourself

```
cd .github/checks
python -m pip install pytest
python -m pytest
python -m fmedata_checks pr --repo ../.. --base origin/main
```

## Checks

### FD001

**A workspace's `C:\FMEData` path doesn't match a file in this repository.** Learners extract FMEData to
`C:\FMEData`, so a path that isn't in the repository fails on their machine. "Differs only in case" means the
file exists with different capitalization: Windows doesn't mind, but the S3 copy is case-sensitive.

Fix: add the missing file under `Data/` (or wherever the path points), or correct the path in the workspace and
save it. Paths under `Output/` are ignored, because workspaces write their results there.

### FD002

**A workspace's FMEData S3 URL doesn't resolve.** URLs under `https://s3.amazonaws.com/FMEData/FMEData/` are this
repository's `main` branch, so they're checked against the repository. Other FMEData URLs, such as
`https://s3.amazonaws.com/FMEData/Orthophotos.zip`, are checked over the network in the nightly job only.

Fix: as for FD001. If the file is deliberately hosted outside the repository, add the URL to `[allow.urls]`.

### FD003

**A workspace reads data from a personal `C:\Users\<name>` folder.** No learner has that folder, and the path puts
a person's user name in a public repository. The check never prints the name.

Fix: move the data into FMEData and point the workspace at `C:\FMEData\...` or its S3 URL. A user path in the
workspace's header comment (the command line FME records when it saves) is only a notice; it disappears when the
workspace is saved from `C:\FMEData`.

### FD004

**An exercise starts from a workspace that isn't beside its complete workspace.** An exercise's Resources section
lists a complete workspace, and often a starting one. When the starting workspace is missing, learners can't begin
the exercise. Many exercises start from a blank canvas or from an earlier exercise's result, so a complete
workspace with no starting partner is fine on its own. FD004 reports one only when a lesson listing it as the
complete workspace starts from a workspace that isn't in this repository, or opens a starting workspace in Step 1
without listing one. A Step 1 that gives the path of a workspace in this repository, such as an earlier exercise's
result, isn't reported. Complete workspaces that no lesson lists aren't reported.

Names aren't standardized yet, so FD004 pairs workspaces tolerantly: in the same folder, ignoring case and
separators, `-complete`, `--complete`, `_Complete`, `_Completed`, `Complete`, `_Completo`, and `.Complete` all
pair with the same name without the suffix, or with `start`, `begin`, `initial`, `inicio`, or `blank` in its place
(`Ex2.0_Reading_Completed` pairs with `Ex2.0_Reading_Begin`). A suffix with no separator must be capitalized
(`Ex1Complete`), because a lowercase one is part of a word (`incomplete`).

Fix: add the starting workspace next to the complete one, or correct the lesson's Resources section and Step 1.
FT003 lists the same lesson from the lesson's side.

FD004 runs in the nightly report and on pull requests. The nightly report publishes each exercise's workspaces in
`findings.json`, and a pull request uses that list to check the complete workspaces it adds or renames, and the
complete workspaces whose starting workspace it removes. On a pull request it's a warning and never fails. When the
published report is missing, more than 7 days old, or older than the exercise list, the pull request's log says
FD004 was skipped.

### FD005

**A workspace is still named `exercise-...`.** The `exercise-` prefix is being phased out. Existing names are
listed in the report as notices; a pull request that adds a new one gets a warning.

Fix: drop the prefix when the workspace is next updated, and update the lessons that link it (FD010 lists them).

### FD006

**A change adds something that shouldn't be public.** This repository is public, so its files, its pull requests,
and its Actions logs can be read by anyone. FD006 looks at the lines a pull request adds for access keys and
tokens, private keys, email addresses (other than `@example.com`, `@example.org`, and `@example.net`), and personal
`C:\Users\<name>` folders. It's always enforced, in every folder.

Fix: remove the value from the file. If it was a real key or token, it's already exposed: revoke it and issue a new
one, because deleting it in a later commit leaves it in the history. FME's own header comment in a workspace
(the command line recorded on save) is reported by FD003 instead. In workspaces, FME writes some characters as
tokens (`<at>` for `@`, `<backslash>` for `\`); an email address or user folder found only that way is a warning,
not a failure, because it's usually a re-save of a workspace that already contained it.

### FD007

**A data file under `Data/` isn't used by any workspace or lesson.** Unused data makes `FMEData.zip` bigger for
every learner and hides the data that matters. A file counts as used when any workspace in this repository or any
lesson in the archive (every course version) points at it by `C:\FMEData` path or S3 URL. A reference uses the
whole dataset: a shapefile's other parts, everything in a referenced folder (such as a `.gdb`), and a folder
dataset's zip. A folder whose files are all unused is reported once.

This is a report only. It never removes anything, and it can't see every use: other teams, partner courses, and
live classes may use data that no workspace or lesson here mentions. Fix: before removing a file, check with the
people who might use it. If it's still needed, link it from the workspace or lesson that uses it. FD010 stops a
removal that breaks a lesson.

### FD008

**A data file under `Data/` has no source or license in `Data/manifest.toml`.** The license for these tutorials
requires anyone who redistributes them to keep each data source's notice, so every dataset needs a recorded source
and license. The notices are the Data Sources sections of `README.md`, `LICENSE.md`, and the
[FME Training Terms of Use](https://www.safe.com/legal/#fme-training-terms-of-use). The manifest ties them to files: each `[[entry]]` has a `source`, a `license`, an optional `url`, and
the `files` it covers, as exact paths or globs:

```toml
[[entry]]
source = "OpenStreetMap contributors"
license = "© OpenStreetMap contributors"
url = "http://www.openstreetmap.org/copyright"
files = ["Data/OpenStreetMap/**"]
```

In `files`, `*` and `?` match within one folder and `**` matches across folders, so `Data/OpenStreetMap/**` covers
the whole folder. Paths are case-sensitive. A file whose data comes from several sources can match several entries.

A `[default]` table (`source`, `license`, and an optional `url`, but no `files`) applies to every file that no entry
matches. FMEData's default is the City of Vancouver's open data, as the Data Sources notices say. A file an entry
matches takes only that entry's attribution, so an entry with no license leaves its files reported even though a
default exists. A folder zip (`Data/Addresses.zip`) credits every source of the files inside it: when one of
those files has its own entry, list the zip in that entry and in an entry for the City's data, which repeats the
default's source, license, and url. FD008 doesn't open zips; a unit test checks the shipped ones.

FD008 runs in the nightly report only, as warnings. It reports files with no entry once per folder, files whose
matching entry names a source but no license (a file several entries match needs a license from each), and manifest entries whose `files` match nothing (usually a renamed or deleted
dataset, or a folder written without `/**`). The report's "Data attribution" table shows how many files in each
folder are covered.

Fix: add or extend an entry with the dataset's source and license, or correct the pattern. Only `Data/` is checked:
workspaces are written by Safe Software, and `Resources/` is shared with other teams (see "Folders that aren't
enforced").

### FD010

**A pull request deletes or renames a file that FME Academy lessons still link.** Lessons link files in this
repository by `C:\FMEData` path and by S3 URL. When `main` changes, the S3 copy changes with it, so a removed or
renamed file breaks every lesson that links it. The finding names the lessons, from the nightly report's lesson
index.

It fails the pull request when a lesson in a course's latest version links the file. When only older course
versions link it, it's a warning: learners on archived content use that year's `FMEData<year>.zip`. If the lesson
index is more than a week old, FD010 only warns, because its list may be out of date.

Fix: keep the old file until the lessons are updated in Skilljar, or update the lessons first and then remove it.
For a deliberate removal while the lesson updates are in progress, add the path to `[allow.paths]` with a reason,
and remove the entry once the lessons are fixed.

### FD011

**A complete workspace's name doesn't end in `-complete`.** Other spellings of the suffix (`-Complete`,
`_Completed`, `_Complete`, `Complete`, `--complete`, `_complete`) make pairs hard to find and links easy to get wrong. The finding gives the name to use.
Accepted endings are `complete_suffixes` in `.github/checks/checks.toml`.

A pull request that adds a workspace, or renames one, to a name with another spelling fails. Editing a workspace
that already has such a name doesn't, and names in the folders that aren't enforced are only notices.

Fix: rename the file (`git mv`) and update the lessons that link it; FD010 lists them on the pull request. On
Windows, a rename that only changes case (`-Complete` to `-complete`) takes two steps, because the file system
treats both names as the same file: `git mv a-Complete.fmw a-tmp.fmw`, then `git mv a-tmp.fmw a-complete.fmw`.

### FD012

**A folder dataset's zip is older than its folder.** Some datasets are folders, such as a file geodatabase
(`CommunityMap.gdb`) or a folder of shapefiles (`Data/Parks`). Lessons link a zip of the folder, committed beside it
(`Data/Parks.zip`), and nothing rebuilds that zip automatically. On a pull request, FD012 warns when the change
updates the folder but not its zip; in the nightly report, it lists every zip whose folder changed after it.

Fix: zip the folder again (the zip holds the folder itself at its top level), commit it next to the folder, and
include it in the same pull request as the folder change.

## Lesson checks

These run nightly against the FME Academy lesson archive (<https://github.com/safesoftware/FMETraining>) and appear
in the report, never on a pull request. Lessons are edited in Skilljar; the archive picks up the change after
the next weekly scrape. Findings in a course's latest version are warnings; older versions are notices, because
learners on archived content use that year's `FMEData<year>.zip` and its local paths. Courses whose names match
`ignore_courses` in `.github/checks/checks.toml` (Skilljar copies such as "Clone of …" and test courses) are
skipped.

**How a course's version is read.** From its name, which ends in the FME version it teaches ("Compare Workspaces
2026.2"), the same version Skilljar's tags and labels carry. A course's newest version in the archive is its
latest, unless the `[courses]` table in `.github/checks/checks.toml` says otherwise. Versions are never read from
Academy URLs: live courses' URLs have no version, and only archived courses' URLs carry one. A course whose name
has no version is treated as archived, so its findings are notices and FD010 only warns about its links. Adding
the version to the course name makes it current.

**The `[courses]` table** records what Skilljar's published catalog says about current versions. On the Academy,
the published course with the unversioned URL (`/compare-workspaces`) is a course's current version. Hidden
courses don't count. If two live courses with unversioned URLs name different versions of one course, the command
keeps that course's existing entry, lists both copies on stderr, and exits with status 1, so a person decides.

- `archived` lists courses Skilljar publishes only on versioned URLs, such as "Publish Workflows to the Web":
  none of their versions is current.
- `current` maps a course name to its current version when that isn't the archive's newest. A course whose name
  has no version and is live on Skilljar, such as "MCP and FME", is current in the archive folder for that version.
  This applies only to a course with no versioned folder anywhere in the archive; an unversioned copy of a
  versioned course is never current. An `"annual"` course is always unversioned, so the rule doesn't apply to it.
  Once its Skilljar name carries the version, its entry is no longer needed.
- `"annual"` in `current` marks a course that has no version and stays current, such as "FME Accelerator": it's
  never archived per version, so FT006 holds it to each year's FME release instead. Skilljar's catalog can't tell
  such a course from one that's missing its version, so `annual` is set by hand, and regenerating keeps it.

CI can't call Skilljar, so the table is refreshed by hand, with a Skilljar API key in the environment (read-only):

```
cd .github/checks
SKILLJAR_API_KEY=... python -m fmedata_checks courses --fmetraining ../../../FMETraining
```

It prints the `[courses]` table to paste into `checks.toml`, and the courses whose Skilljar names should carry
their version. `--catalog <file>` reads a saved list of published courses (`[{"title": ..., "slug": ...}]`)
instead of calling the API.

### FT001

**A lesson's `C:\FMEData` path doesn't match a file in this repository.** Fix: correct the path in the lesson, or
add the file here.

### FT002

**A lesson's FMEData S3 link doesn't resolve.** Links under `FMEData/FMEData/` are checked against this repository;
other FMEData links are checked over the network. Fix: correct the link in the lesson, or restore the file.

### FT003

**An exercise's Resources section doesn't list a complete workspace, or lists one that isn't in this repository.**
A starting workspace is optional, because some exercises start from a blank workspace. "Lesson not parsed" means
the page has no Resources section, so the check couldn't read it. Fix: add or correct the workspace link in the
lesson's Resources section.

### FT004

**An exercise doesn't name a data file its complete workspace reads.** Learners who don't have FMEData installed
download each dataset from the Resources section, so a dataset the workspace reads but the lesson never names is
one they can't find. FT004 checks lessons in each course's latest version that list a complete workspace. A data
file counts as named when the lesson links it or gives its path or a folder it's in (`C:\FMEData\Data\Orthophotos`
names the tiles inside), mentions its file name, or names the zip or
geodatabase it's shipped in (`Orthophotos.zip` names the tiles in `Data/Orthophotos/`; `CommunityMap.gdb` names
`CommunityMap.gdb.zip`). Paths under `Output/` and other workspaces are skipped. The finding notes when the
starting workspace already reads the file, so learners with FMEData installed aren't blocked.

Fix: list the dataset in the lesson's Resources section, with its download link and `C:\FMEData` path.

### FT005

**A web link in a lesson is broken (the site answered 4xx or 5xx).** Sites that refuse automated requests
(listed under `bot_refusers`, such as support.safe.com) and `localhost` links are listed separately in the report,
not as broken. Fix: update or remove the link in the lesson.

### FT006

**A workspace linked from a lesson was saved in a newer FME version than the course teaches.** A course named
"... 2025.1" is taken in FME 2025.1, which can't open a workspace saved in 2026.2. The report also notes, as a
notice, a workspace that hasn't been saved since before the course's previous version.

A course marked `"annual"` in `checks.toml` has no version to compare with. Its workspaces follow each year's FME
release, due by April 30: from May 1 of a year, a workspace saved in an earlier year's release is a finding; until
April 30, last year's release is still fine. On 2027-04-30, a workspace saved in FME 2026.2 passes; on 2027-05-01,
it needs FME 2027. Only the current copy of an annual course is checked this way; older copies are archived.

Fix: save the workspace in the course's FME version (for an annual course, the current year's release), or update
the course.

### FT007

**A lesson links a workspace with the legacy `exercise-` prefix.** See FD005. Fix: when the workspace is renamed,
update the lesson's links.

### FT008

**An exercise that starts from a workspace doesn't say where to find it.** When an exercise opens a starting
workspace, Step 1 gives its full `C:\FMEData` path and the Resources section lists it. FT008 reports Step 1
opening a starting workspace without its path, Step 1 naming a workspace that Resources doesn't list, and Step 1
and Resources naming different workspaces. Exercises that start from a blank workspace aren't affected.

Fix: in Step 1, give the workspace's name and full path, for example "Open the starting workspace
(`C:\FMEData\Workspaces\<folder>\<name>.fmw`)", and list the same file under Resources.

### FT009

**A Skilljar course copy or test course is in the lesson archive.** Course names matching `ignore_courses` in
`.github/checks/checks.toml` (such as "Clone of ..." or containing "TEST") are skipped by the other lesson checks
and listed here, because they shouldn't be in the public archive at all.

Fix: delete or unpublish the copy in Skilljar so the export no longer includes it.
