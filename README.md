# phman32-g3-kb-portal-2026
https://joanjornales1986-cmyk.github.io/phman32-g3-kb-portal-2026/
<img width="458" height="104" alt="kb g3" src="https://github.com/user-attachments/assets/eaf2d0e7-0b05-411b-be6d-fef7b04b6405" />


A lightweight static knowledge base (KB) portal built for rapid troubleshooting reference during AWS re/Start & iTuro (Cohort PHMAN32) training.

## Overview

This portal provides a fast, searchable troubleshooting guide backed by structured data files and served as a static web application.

## Repository Structure

- `index.html` — Main entry point and layout structure for the KB portal
- `style.css` — Styling and layout rules for the portal interface
- `app.js` — Client-side logic for loading, searching, filtering, and displaying KB entries
- `kb_data.json` — Structured JSON knowledge base dataset consumed by the web app
- `g3-kb-website.csv` — Source/export spreadsheet data used to maintain KB records
- `README.md` — Project documentation
- `LICENSE` — Repository license

## How It Works

1. Knowledge base records are maintained in tabular/JSON format (`g3-kb-website.csv` and `kb_data.json`).
2. `index.html`, `style.css`, and `app.js` render the searchable troubleshooting portal in the browser without requiring a backend server.
3. Changes to `kb_data.json` or UI files can be tested locally or deployed to static hosting (such as GitHub Pages or Amazon S3 static website hosting).

## Updating Knowledge Base Entries

1. Add or update troubleshooting records (symptoms, root cause, and resolution steps) in your dataset (`g3-kb-website.csv` and `kb_data.json`).
2. Verify JSON syntax and ensure field names match what `app.js` expects.
3. Commit and push changes to `main` (or deploy updated files to your static hosting bucket/site).
