# Examulator question pools (v2)

Question pools for the free [Examulator](https://github.com/ctdltd/Examulator) practice-exam
program by Certification Tool and Die, Ltd. Each pool holds the questions for one exam edition
(for example ISC2 CISSP 2024 or ISACA CISM 2026).

## Compatibility

These pools are for **Examulator** (generation 2), the version on Google Play and in [ctdltd/Examulator](https://github.com/ctdltd/Examulator). They are **not** compatible with Examulator 3; its pools are in [ctdltd/Examulator-Pools-v3](https://github.com/ctdltd/Examulator-Pools-v3).

## Installing a pool

**From the app (recommended).** Open **Select Exam** and choose **Install** or **Update** next to
the exam. The app downloads the pool from this repository, checks its SHA-256 checksum and
installs it. It also tells you when a newer pool is available. (Examulator 26300.01 and earlier
download pools from Google Drive; later versions use this repository first.)

**By hand.** Download `Examulator-{EXAM}-v2-{version}-db.zip` from the
[latest releases](https://github.com/ctdltd/Examulator-Pools-v2/releases), check it (below), then:

- **PC (Windows, macOS, Linux):** unzip it and copy the `.db` file into the app's question-pool
  folder (on Windows `%LOCALAPPDATA%\CertificationToolAndDie\Examulator\ExamData`), or unzip it into the program's
  `wwwroot\data` folder; versions after 26300.01 install pools found there when they next start.
- **Android:** use the app's import option and pick the unzipped `.db` file.

## Checking a download

Every release has a `SHA256SUMS.txt`, and GitHub shows each file's SHA-256 on the release page.
Compare the file's hash with it:

- Windows (PowerShell): `Get-FileHash .\Examulator-...-db.zip -Algorithm SHA256`
- macOS / Linux: `shasum -a 256 Examulator-...-db.zip`

## File names and versions

`Examulator-{AGENCY}_{CODE}_{EDITION}-v2-{YYDDD}.{HHmmss}-db.zip`, for example
`Examulator-ISC2_CISSP_2024-v2-26301.200056-db.zip`:

- `YYDDD` is the day the pool was built (year and day of the year: 26301 = 28 October 2026).
- `HHmmss` is the time it was published. A later version of the same pool replaces the earlier one.

A release contains only the pools that changed; pools from earlier releases remain current until
they are replaced. The app always picks the newest version of each pool across all releases.

## Changelog

Newest first. Each release lists the pools it updated.

<!-- changelog -->

### 26301.200056 - 2026-10-29

- First release in this repository: all 30 question pools (ISC2, ISACA, CompTIA and EC-Council exams).
