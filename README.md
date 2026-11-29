# HMS: hospital management system

A complete hospital management system for Indian private hospitals, from the front desk to the
accounts. This repository holds the **ready-to-install evaluation version for Windows**. It holds no
source code.

**Download:** open [Releases](../../releases) and download the latest `HMS-native-<version>.zip`.

## What it covers

- **Patients and the OPD:** registration with ABHA, appointments and queues, consultations and
  prescriptions, the doctor app.
- **Inpatients:** admissions, the bed board, the nursing station, medicines and vitals, discharge,
  the emergency department, the operation theatre, day care, dialysis.
- **Diagnostics:** laboratory with machine connections and quality control, radiology with Form F and
  the dose register, the blood centre.
- **Pharmacy and stores:** dispensing, stock and expiry, Schedule H1 and narcotics registers,
  purchasing and vendors.
- **Money:** billing, insurance and TPA claims, GST e-invoices, accounts with the day book, balance
  sheet and Tally export.
- **Hospital operations:** HR and payroll (PF, ESI, TDS), diet, housekeeping, laundry, CSSD,
  biomedical waste, ambulance, assets, security.
- **Quality and compliance:** NABH indicators and the evidence pack, infection control, incidents,
  medical records, DPDP privacy requests, a sealed audit trail and role-based access.
- **Set up your way:** forms, printouts, numbering, workflows and approvals, in English and Hindi.

A step-by-step user guide for every job, with pictures, comes inside the download and opens from
**Help** in HMS.
## Screenshots

| | |
|---|---|
| ![Home dashboard](01-home.png) | ![Bed board](02-bed-board.png) |
| **Home:** what needs doing now, at a glance | **Bed board:** every bed by ward, free, occupied or being cleaned |
| ![Nursing station](03-nursing-station.png) | ![Lab worklist](04-lab-worklist.png) |
| **Nursing station:** doses and vitals due, with a 24-hour dose strip per patient | **Lab worklist:** samples by stage with turnaround countdowns |
| ![Billing](05-billing.png) | ![Executive dashboard](06-executive-dashboard.png) |
| **Billing:** the day's bills and collections by mode | **Executive dashboard:** revenue, occupancy and visits for the owner |

_Screens from a test installation with made-up demo patients._
## The 7-day evaluation

HMS runs **fully for 7 days from installation**, with no licence needed. After that it becomes
read-only: records can still be viewed, printed and exported, but nothing new can be entered until a
licence is installed. To continue, use **Administration → Licence** to create an activation request
and contact us (see below).

You can load **demo data** during installation (made-up staff, patients and three months of activity
in every module), so every screen has something to show. Do not enter real patient data in an
evaluation copy.

## What you need

- Windows 10 (1809 or later), Windows 11 or Windows Server 2019 or later, 64-bit
- 8 GB of memory (6 GB is enough for an evaluation) and 10 GB of free disk
- **PostgreSQL 16 or 17** already installed, and its `postgres` password
  ([download PostgreSQL](https://www.postgresql.org/download/windows/))

Java, the sign-in server and the web server are inside the download. Nothing else is needed.

## Install

1. Download the zip from [Releases](../../releases).
2. Check the download (optional): in a Command Prompt, run
   `certutil -hashfile HMS-native-<version>.zip SHA256` and compare the result with the checksum in
   the release notes.
3. Right-click the zip → **Extract All** (do not run it from inside the zip).
4. Double-click **Install-HMS.cmd** and allow administrator rights. It checks the computer first,
   says how to fix anything missing, then asks a few questions (hospital name, administrator,
   demo data, backups). Installation takes 5 to 10 minutes.
5. Your browser opens HMS. Sign in with the administrator e-mail and password you chose.

`README-FIRST.txt` inside the download explains installing, upgrading, backups and removing HMS in
full.

**Windows may warn you** ("Windows protected your PC") because the files are not yet code-signed.
Choose **More info → Run anyway** only if the checksum matches.

## Licence

HMS is proprietary software. This evaluation copy is provided under the terms in
[EVALUATION-LICENSE.md](EVALUATION-LICENSE.md): evaluation only, no copying, reverse engineering or
redistribution, no real patient data, and no warranty. Third-party components inside the download
(Java, Keycloak) remain under their own licences.

## Contact

For a licence, a guided demonstration, or help with the evaluation:

- **E-mail:** pailogix@outlook.com
- Or open an [issue](../../issues) in this repository.

Please do not send real patient data, by e-mail or in an issue.
