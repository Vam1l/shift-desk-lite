<p align="center"><img src="./shiftpulse-logo.svg" alt="ShiftPulse ECG logo" width="96"></p>

# ShiftPulse

**Track. Document. Perform.**

A local-first productivity tracker for shift-based clinical workflows.

[Launch ShiftPulse](https://vam1l.github.io/shift-desk-lite/?v=9.9.5)

![Version](https://img.shields.io/badge/version-9.9.5-08785e) ![Platform](https://img.shields.io/badge/platform-Web%20%7C%20iOS-284e78)

## Overview

ShiftPulse simplifies hourly productivity tracking and shift documentation through a focused, mobile-friendly interface. It is designed to minimize administrative overhead without integrating with clinical systems.

## Features

- Configurable hourly productivity targets and shift tracking
- Weighted asynchronous and synchronous task counters
- Single-action undo for accidental entries
- Break timers and editable break history
- Animated ECG-inspired status indicators for active work, breaks, end-shift review and inactivity
- Hourly productivity exception prompts and editable comments
- Compact end-shift review dialog with structured performance metrics
- Automatic dashboard reset after saving a completed shift, preserving shift history
- Historical shift records, native Excel workbooks and CSV exports
- Flexible shift start/end, live productivity pacing and performance summaries
- Local backup, merge restore and confirmed shift deletion
- Installable Progressive Web App with offline caching

## Getting started

Open the [web application](https://vam1l.github.io/shift-desk-lite/?v=9.9.5) in your browser.

On iPhone, open the application in Safari, select **Share → Add to Home Screen**, and enable **Open as Web App** if offered. Launch online initially to allow offline assets to cache.

## Privacy and data

The application is designed to store productivity records locally in the browser, without an external records database, analytics integration, or EHR connectivity. Do not enter patient identifiers or protected health information.

Records are device- and browser-specific. Export reports regularly to retain a separate copy. Offline availability depends on successful initial caching, and mobile operating systems may suspend background timers.

## Technology

Built with HTML, CSS and vanilla JavaScript, with a web app manifest and service worker for installation and offline support. Hosted on GitHub Pages.

## Project status

Version 9.9.5 · Flexible shift initialization and discard controls. Intended as a personal productivity aid; not an official clinical documentation or employer reporting system. Browser and device compatibility should be verified before routine use.


### v9.9.0
Goal-first shift summary with weighted productivity per productive hour, hourly goals met, and compact scrolling ECG status indicators. Detailed metrics remain in exports.


### v9.9.0
Unified pace bar with expected-pace marker, contextual break controls, and goal-first completed shift history cards. Existing detailed records and exports are preserved.


### v9.9.0
Flexible shift start, retrospective bulk or hourly task counts, previous breaks, and explicit unknown productivity. Bulk counts are not assigned to individual hours.


### v9.9.2
Discard the current unsaved shift from Shift Summary after confirmation, without affecting saved history.

### v9.9.5
Simplified late-start wizard, skip by default, compact live-only pacing.


**v9.9.5:** Skipped earlier task counts no longer suppress tracked productivity; partial tracked hours are prorated and exports identify assessment scope.


**v9.9.5:** Live pace uses actual shift start even when earlier task counts are skipped; tracked-only summary explicitly labeled.


**v9.9.7:** Settings & Tools consolidates dashboard utilities and offers persistent System default, Day mode and Night mode appearance preferences.
