# Shift Desk Lite

**A lightweight, local-first productivity tracker for shift-based clinical workflows.**

[Launch Shift Desk Lite](https://vam1l.github.io/shift-desk-lite/)

![Version](https://img.shields.io/badge/version-8.0-08785e) ![Platform](https://img.shields.io/badge/platform-Web%20%7C%20iOS-284e78)

## Overview

Shift Desk Lite simplifies hourly productivity tracking and shift documentation through a focused, mobile-friendly interface. It is designed to minimize administrative overhead without integrating with clinical systems.

## Features

- Configurable hourly productivity targets and shift tracking
- Weighted asynchronous and synchronous task counters
- Single-action undo for accidental entries
- Break timers and editable break history
- Hourly productivity exception prompts and editable comments
- Historical shift records and Excel-compatible CSV exports
- Installable Progressive Web App with offline caching

## Getting started

Open the [web application](https://vam1l.github.io/shift-desk-lite/) in your browser.

On iPhone, open the application in Safari, select **Share → Add to Home Screen**, and enable **Open as Web App** if offered. Launch online initially to allow offline assets to cache.

## Privacy and data

The application is designed to store productivity records locally in the browser, without an external records database, analytics integration, or EHR connectivity. Do not enter patient identifiers or protected health information.

Records are device- and browser-specific. Export reports regularly to retain a separate copy. Offline availability depends on successful initial caching, and mobile operating systems may suspend background timers.

## Technology

Built with HTML, CSS and vanilla JavaScript, with a web app manifest and service worker for installation and offline support. Hosted on GitHub Pages.

## Project status

Version 8.0 · PWA edition. Intended as a personal productivity aid; not an official clinical documentation or employer reporting system. Browser and device compatibility should be verified before routine use.
