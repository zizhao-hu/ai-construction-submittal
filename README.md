# MEP Submittal Packet Generator

**Theme:** Revenue-Generating AI Project
**One-liner:** A CLI + lightweight web app that takes a manufacturer's PDF spec sheet and a project spec section, then outputs a formatted product submittal packet ready for the engineer of record to stamp and approve.

## Problem

On every commercial construction project, MEP (mechanical, electrical, plumbing) contractors must submit product submittals: formatted documents proving each piece of equipment meets the design spec. A typical mid-size project has 40-80 submittals. Each one requires copy-pasting performance data from manufacturer PDFs, cross-referencing the spec section, filling out a cover sheet, and formatting the whole thing into a transmittal. Contractors estimate 2-4 hours per submittal. There is no tool for this — just Bluebeam and patience.

## The sketch

The user drops a manufacturer PDF (e.g., a chiller submittal from Carrier) and pastes or uploads the relevant spec section (e.g., Division 23 60 00). Claude extracts the key performance parameters from the manufacturer PDF, identifies the spec requirements that must be met, produces a compliance matrix (requirement vs. provided value), and generates a formatted submittal packet: cover sheet, compliance table, and relevant excerpts flagged. ReportLab or WeasyPrint renders the final PDF. A thin FastAPI + HTMX frontend handles drag-and-drop for non-CLI users. Stripe handles metered billing at $29/submittal or $149/month unlimited.

## Why now

Claude's PDF handling via the Files API and long-context processing makes extraction from dense, inconsistent manufacturer spec sheets actually reliable now. A year ago you'd hand-roll a parser per equipment category and it would break constantly. The construction industry has lagged badly on AI adoption, so the bar for "good enough" is low.

## Demo surface

Side-by-side screenshot: a 40-page Trane AHU spec PDF on the left, a clean two-page submittal packet with a compliance matrix on the right, generated in under 30 seconds.

## Risks / honest take

Manufacturer PDFs are structurally chaotic — scanned images, multi-column tables, embedded performance curves as graphics. Extraction quality will vary and an error in a submittal can cause a rejection or, worse, a wrong equipment install. Engineers reviewing submittals have zero tolerance for formatting slop. You'd need a review step users trust, not just "AI says it's right." The honest wedge is saving 80% of the formatting time, not fully automating approval.

## Stack guess

Python, `pdfplumber` + `pymupdf` for extraction, Claude Sonnet 4.6 (Files API), ReportLab for PDF output, FastAPI + HTMX for web UI, Stripe for billing, Railway or Fly.io for hosting.

---

_Spawned from [auto-brainstorm](https://github.com/zizhao-hu/auto-brainstorm) on 2026-04-27. Theme: `revenue`. This repo is auto-generated — if no one stars, forks, or files an issue within 7 days, it gets garbage-collected._
