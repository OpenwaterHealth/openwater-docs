---
title: Open-LIFU Quickstart Guide
description: The controlled quickstart for operating Open-LIFU — PC and phone setup, then the five stages of a session from login to a recorded sonication.
---

# Open-LIFU Quickstart Guide

> **Document ID:** LBL-00007 · **Revision:** A · **Software:** v1.21.1 (Slicer extension), v1.12.1 (Desktop application) · **Released:** 2026-12-07

## Research use only

!!! danger "Read before you operate"
    The Open-LIFU platform is for research use only. **Not for use in
    therapeutic procedures.**

    This guide is a step-by-step summary. For complete instructions, safety
    information, and contraindications, refer to the
    [LBL-00009 Open-LIFU User Manual](user-manual.md).

## What this document is

The Quickstart Guide takes an operator **from session setup to sonication,
step by step**: install the software on the PC and phone, then run a session
through its five stages. It is the short form of the
[User Manual](user-manual.md) — use it at the bench, and go to the manual for
anything it doesn't cover.

It is a controlled document. The PDF below is the authoritative revision —
this page summarizes and routes into it.

[:material-file-document-outline: Download LBL-00007 Rev A (PDF, 20 pp.)](LBL-00007-RevA-RUO-Open-LIFU-Quickstart-Guide.pdf){ .md-button .md-button--primary }
[:material-download: Latest Desktop Application](https://github.com/OpenwaterHealth/openlifu-desktop-application/releases/latest){ .md-button }

## Before the first session

Set up the PC and phone once:

1. **Open-LIFU Desktop Application** — download the Windows installer and
   remove the space from the install path.
2. **Open-LIFU Photogrammetry App** — install from the
   [Google Play Store](https://play.google.com/store/apps/details?id=health.openwater.openlifu3dscanner)
   on an Android 14 or newer phone.
3. **Android Tools (ADB)** — install from the application's Login page. Only
   needed for USB transfers.
4. **Meshroom 2025.1.0** — only needed to reconstruct photoscans on the local PC
   (Offline Mode).

Recommended PC: Windows 11 with all recommended updates, 5 GB of free disk
space, and an NVIDIA GPU (CUDA 11 or later).

## Every session follows the same five stages

| Stage | What you do |
|---|---|
| **1 · Start a session** | Pick the database and log in; choose or add the subject; load or create a session |
| **2 · Place the transducer** | Place and lock the target; run the virtual fit and approve a position; fit the transducer on the subject |
| **3 · Co-register images** | Capture the photos and build the photoscan; register it to the MRI; register the transducer and check the fit |
| **4 · Sonicate** | Compute and approve the solution; send it and sonicate |
| **5 · Save and record** | Save or exit the session; record each run with notes |

!!! tip "Save the plan, come back later"
    Save the session after the virtual fit, then reload it when the subject is
    present to finish planning and sonicate.

## What's inside

| Section | Covers | Page |
|---|---|---|
| **Setup** | Desktop Application, Photogrammetry App, Android Tools (ADB), Meshroom | 2 |
| **Session overview** | The five stages at a glance | 7 |
| **1 · Start a session** | Database and login, subjects and volumes, sessions | 8 |
| **2 · Place the transducer** | Target placement, virtual fit, fitting on the subject | 11 |
| **3 · Co-register images** | Photoscan capture, MRI registration, transducer registration | 14 |
| **4 · Sonicate** | Computing, approving, and sending the solution | 17 |
| **5 · Save and record** | Saving or exiting, recording runs | 19 |

## Related documentation

| For | See |
|---|---|
| Complete operating instructions and safety information | [User Manual](user-manual.md) |
| Capturing photoscans with the phone | [Photogrammetry App User Manual](photogrammetry-app.md) |
| Building and validating sonication protocols | [Creating & Editing Sonication Protocols](sonication-protocols.md) |
| Running from source or contributing code | [Developer Quickstart](developer-quickstart.md) |

## Service and support

- **Email** — [support@openwater.cc](mailto:support@openwater.cc)
- **Community** — [Discord](https://discord.gg/fS7vfAX4fA)

---

*This page reflects LBL-00007 Revision A, Slicer extension v1.21.1 and Desktop
application v1.12.1, released 2026-12-07 (ECO-000401). All information is
subject to change without notice. For the controlled revision, use the
[PDF](LBL-00007-RevA-RUO-Open-LIFU-Quickstart-Guide.pdf).*
