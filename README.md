# BITP3463 Case Study — Stirling-PDF Redaction Issue Tracker

Mock issue-tracking and service-quality repository created by **Aliya H.** (`1 BITS S3G1`) for **BITP3463 — Professional Practices in Computing** (Semester 1, Session 2026/2027), Faculty of Information and Communication Technology (FTMK), Universiti Teknikal Malaysia Melaka (UTeM).

> **Disclaimer:** This repository is an independent academic case study and is **not** affiliated with Stirling-PDF maintainers. It does not fork the upstream codebase or duplicate issues on the official repository. All test documents use synthetic data only (`020202-02-0202`), never real personal identifiers.

## Case Scope
- **System under study:** Stirling-PDF v3.6.2 (self-hosted official Docker image, default settings)
- **Local endpoint tested:** `http://localhost:8080/redact`
- **Upstream reference (existing bug):** [Stirling-Tools/Stirling-PDF#9317](https://github.com/Stirling-Tools/Stirling-PDF/issues/9317)
- **Related upstream enhancement:** [Stirling-Tools/Stirling-PDF#9194](https://github.com/Stirling-Tools/Stirling-PDF/issues/9194)

## Test Environment
| Item | Value |
| :--- | :--- |
| Installation Method | Docker |
| Docker Version | `4.102.0 (247973)` |
| Stirling-PDF Version | `3.6.2` (official image, default settings) |
| Operating System | Windows 11 26H2 |
| Browser | Microsoft Edge `159.0.4402.78` 64-bit (InPrivate, no extensions, cookies cleared) |
| Test Document | `020202-v3.pdf` (Microsoft 365 Word export, non-rasterized text layer) |

### Test File Breakdown (`020202-v3.pdf`)
- **90** single-line occurrences of `020202-02-0202`
- **9** occurrences wrapped after the first hyphen (`020202-` / `02-0202`)
- **1** occurrence wrapped after the second hyphen (`020202-02-` / `0202`)
- **1** negative control line (`This text should not be redacted at all: 020202-`)

## Issue Tracker Structure
This repository models a lightweight support and request-tracking lifecycle across GitHub Issues and Projects:
1. **Bug Report (`#1`):** Independent reproduction of wrapped-hyphen redaction skips (`TC-01` to `TC-04`)
2. **Enhancement (`#2`):** Human-in-the-Loop (HITL) pre-redaction review mode & Manual Search & Mark bar proposal
3. **User Advisory (`#3`):** Interim regex workaround and post-redaction `Ctrl+F` verification guide
4. **Verification & CSAT (`#4`):** Regression checklist and post-resolution satisfaction tracking
