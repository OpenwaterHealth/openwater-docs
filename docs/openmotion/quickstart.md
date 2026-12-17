---
title: Open-Motion Quickstart Guide
description: The controlled quickstart for operating Open-Motion — setup and hardware connection, then the five stages of a session from placing the Sensor Modules to a recorded scan.
---

# Open-Motion Quickstart Guide

> **Document ID:** LBL-00018 · **Revision:** A1 · **Software:** Open-Motion Research v1.5.4 · **Rev A released:** 2026-12-07

## Research use only

!!! danger "Read before you operate"
    The Open-Motion platform is for research use only. **Not for use in
    diagnostic procedures.** Only suitably trained individuals should use the
    Open-Motion device. If you haven't been trained, contact Openwater Support.

    **If the fiber optic connections are disconnected or not properly secured to
    the Console, Class 3B laser energy may be emitted from open ports**, which can
    cause serious eye injury. Make sure all fiber optic connectors are attached
    and unused ports are covered before plugging in or operating the device.

    **Operating the device without the delivery optic diffuser in contact with
    the subject's skin may expose the eyes to laser radiation above Class 1
    limits.** Verify the diffuser optic is present, intact, and in contact with
    skin before every scan.

## What this document is

The Quickstart Guide takes an operator **from setup to a recorded scan, step
by step**. It is the short form of the
[User Manual](user-manual.md) — use it at the bench, and go to the manual for
camera patterns, other body sites, troubleshooting, and error codes.

It is a controlled document. The PDF below is the authoritative revision —
this page summarizes and routes into it.

[:material-file-document-outline: Download LBL-00018 Rev A1 (PDF, 12 pp.)](LBL-00018-RevA1-RUO-Open-Motion-Quickstart-Guide.pdf){ .md-button .md-button--primary }
[:material-download: Latest software release](https://github.com/OpenwaterHealth/openmotion-bloodflow-app/releases/latest){ .md-button }

## Before the first session

You need a Windows 11 PC (2.0 GHz CPU, 8 GB of RAM, 100 GB of free storage), a
free USB 2.0 or later port, a grounded wall outlet, and 70% isopropyl alcohol
with a lint-free cloth for cleaning. An internet connection is only needed for
software and firmware updates.

Install Open-Motion Research from the latest release or the included USB stick,
then connect the Console to power and to the PC and check that its status LED
is solid green.

!!! warning "Firmware updates"
    Interrupting power to the Sensor Modules before a firmware update finishes
    installing may corrupt the system. If this happens, contact Openwater
    Support.

## Every session follows the same five stages

| Stage | What you do |
|---|---|
| **1 · Prepare** | Place the Sensor Modules; set the session label, cameras, and scan length in Scan Settings |
| **2 · Check contact** | Run Check and re-seat Sensor Modules until the cameras are green |
| **3 · Record** | Click Start, press Space to add timestamped notes, then Stop or let a timed scan finish |
| **4 · Review and export** | Open History to replay previous scans or export them to CSV |
| **5 · Shut down** | Close the app and power off; discard the headband; clean and store the device |

!!! note "Subject data"
    Use a study or subject code in the session label — never a name or other
    subject-identifiable information. The scan database is not encrypted;
    protect the computer and any exported files according to your study's
    data-handling rules.

## What's inside

| Section | Covers | Page |
|---|---|---|
| **Before you begin** | What you need, what's in the box | 2 |
| **Setup** | Installing and updating the software and firmware, connecting the Console | 3 |
| **Session overview** | The five stages at a glance | 5 |
| **1 · Prepare** | Placing the Sensor Modules, Scan Settings | 6 |
| **2 · Check contact** | Running the contact check and fixing problems | 8 |
| **3 · Record** | Running a scan and adding notes | 9 |
| **4 · Review and export** | Scan History, replay, CSV export | 10 |
| **5 · Shut down** | Shutdown, cleaning, storage | 11 |
| **Reference** | Status LED and toolbar badge meanings | 12 |

## Related documentation

| For | See |
|---|---|
| Complete operating instructions, safety, and troubleshooting | [User Manual](user-manual.md) |
| Synchronizing Open-Motion with another instrument | [External Connectivity](connectivity.md) |
| Building firmware or working with the Python library | [Developer Quickstart](developer-quickstart.md) |

## Service and support

- **Email** — [support@openwater.cc](mailto:support@openwater.cc)
- **Community** — [Discord](https://discord.gg/fS7vfAX4fA)

---

*This page summarizes LBL-00018 Revision A1, which updates Revision A
(Open-Motion Research v1.5.4, released 2026-12-07 via ECO-000401). Rev A1
changes the laser safety warning on page 9; this summary will be brought in
line with it in the next ER update. All information is subject to change
without notice. For the controlled revision, use the
[PDF](LBL-00018-RevA1-RUO-Open-Motion-Quickstart-Guide.pdf).*
