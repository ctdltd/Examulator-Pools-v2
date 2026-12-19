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

### 26353.06 - 2026-12-19

- CSA_CCSK_2024: 40,303 questions, built 2026-12-17
- CSA_CCSKPLUS_2024: 53,565 questions, built 2026-12-17

### 26353.05 - 2026-12-19

- IAPP_AIGP_2026: 40,818 questions, built 2026-12-17
- IAPP_CIPM_2025: 37,401 questions, built 2026-12-17
- IAPP_CIPPA_2025: 26,531 questions, built 2026-12-17
- IAPP_CIPPC_2025: 28,186 questions, built 2026-12-17
- IAPP_CIPPE_2025: 36,386 questions, built 2026-12-17
- IAPP_CIPPUS_2025: 43,302 questions, built 2026-12-17
- IAPP_CIPT_2025: 36,791 questions, built 2026-12-17

### 26352.04 - 2026-12-18

- EC-COUNCIL_CCISO_2026: 189,244 questions, built 2026-12-17
- EC-COUNCIL_CEH_2026: 102,531 questions, built 2026-12-17
- EC-COUNCIL_CHFI_2024: 242,837 questions, built 2026-12-17
- EC-COUNCIL_CND_2024: 160,279 questions, built 2026-12-17
- EC-COUNCIL_CPENT_2025: 58,222 questions, built 2026-12-17
- EC-COUNCIL_CSA_2025: 74,932 questions, built 2026-12-17
- EC-COUNCIL_CTIA_2024: 47,072 questions, built 2026-12-17
- EC-COUNCIL_ECIH_2024: 60,375 questions, built 2026-12-17

### 26352.03 - 2026-12-18

- ISACA_CCA_2026: 127,059 questions, built 2026-12-17
- ISACA_CCP_2026: 164,563 questions, built 2026-12-17
- ISACA_CCS_2027: 112,973 questions, built 2026-12-17

### 26352.02 - 2026-12-18

- COMPTIA_CYSAPLUS_2026: 110,880 questions, built 2026-12-17
- COMPTIA_PENTESTPLUS_2024: 129,737 questions, built 2026-12-17
- COMPTIA_SECAIPLUS_2026: 58,366 questions, built 2026-12-17
- COMPTIA_SECOTPLUS_2026: 95,175 questions, built 2026-12-17
- COMPTIA_SECURITYPLUS_2026: 201,266 questions, built 2026-12-17
- COMPTIA_SECURITYX_2024: 271,951 questions, built 2026-12-17

### 26352.0728 - 2026-12-18

- ISACA_AAIA_2026: 210,587 questions, built 2026-12-17
- ISACA_AAIR_2025: 263,034 questions, built 2026-12-17
- ISACA_AAISM_2026: 264,100 questions, built 2026-12-17
- ISACA_CCOA_2026: 263,482 questions, built 2026-12-17
- ISACA_CDPSE_2025: 264,821 questions, built 2026-12-17
- ISACA_CGEIT_2020: 265,109 questions, built 2026-12-17
- ISACA_CISA_2024: 272,068 questions, built 2026-12-17
- ISACA_CRISC_2025: 283,974 questions, built 2026-12-17
- ISC2_AISC_2026: 347,301 questions, built 2026-12-17
- ISC2_CC_2026: 277,564 questions, built 2026-12-17
- ISC2_CCSP_2026: 386,814 questions, built 2026-12-17
- ISC2_CGRC_2024: 130,148 questions, built 2026-12-17
- ISC2_CISSP_2024: 216,687 questions, built 2026-12-17
- ISC2_CISSP_2027: 481,913 questions, built 2026-12-17
- ISC2_CSSLP_2023: 250,560 questions, built 2026-12-17
- ISC2_ISSAP_2025: 245,363 questions, built 2026-12-17
- ISC2_ISSEP_2025: 380,717 questions, built 2026-12-17
- ISC2_ISSMP_2025: 336,154 questions, built 2026-12-17
- ISC2_SSCP_2025: 362,767 questions, built 2026-12-17

### 26334.2246 - 2026-11-30

- ISACA_CISM_2024: 292,606 questions, built 2026-11-30
- ISACA_CISM_2026: 627,638 questions, built 2026-11-30

### 26305.015223 - 2026-11-01

- ISACA_AAIA_2026: 210,587 questions, built 2026-11-01
- ISACA_AAIR_2025: 263,034 questions, built 2026-11-01
- ISACA_AAISM_2026: 264,100 questions, built 2026-11-01
- ISACA_CCOA_2026: 263,482 questions, built 2026-11-01
- ISACA_CDPSE_2025: 264,821 questions, built 2026-11-01
- ISACA_CGEIT_2020: 265,109 questions, built 2026-11-01
- ISACA_CISA_2024: 272,068 questions, built 2026-11-01
- ISACA_CISM_2026: 292,606 questions, built 2026-11-01
- ISACA_CRISC_2025: 283,974 questions, built 2026-11-01
- ISC2_AISC_2026: 347,301 questions, built 2026-11-01
- ISC2_CCSP_2026: 386,814 questions, built 2026-11-01
- ISC2_CC_2026: 277,564 questions, built 2026-11-01
- ISC2_CGRC_2024: 130,148 questions, built 2026-11-01
- ISC2_CISSP_2024: 216,687 questions, built 2026-11-01
- ISC2_CISSP_2027: 481,913 questions, built 2026-11-01
- ISC2_CSSLP_2023: 250,560 questions, built 2026-11-01
- ISC2_ISSAP_2025: 245,363 questions, built 2026-11-01
- ISC2_ISSEP_2025: 380,717 questions, built 2026-11-01
- ISC2_ISSMP_2025: 336,154 questions, built 2026-11-01
- ISC2_SSCP_2025: 362,767 questions, built 2026-11-01

### 26301.200056 - 2026-10-29

- First release in this repository: all 30 question pools (ISC2, ISACA, CompTIA and EC-Council exams).
