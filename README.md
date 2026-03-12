# Invoice Creator

A clean, Stripe-inspired invoice builder that runs entirely in the browser — no backend, no installs, no account needed.

Built as a vibe coding prototype using Cursor AI.

## What it does

- Fill out worker and client details on the left
- Watch a professional invoice preview update live on the right
- Add multiple line items with auto-calculated totals
- Download the finished invoice as a PDF

## Features

- Two-column layout with live preview (inspired by Stripe's invoice builder)
- Auto-generated invoice numbers (INV-0001, INV-0002...)
- Due date defaults to 30 days from today
- Multiple currency support
- Add and remove line items dynamically
- Subtotal and grand total update in real time
- One-click PDF download
- Zero dependencies — single HTML file, works offline

## How to use

1. Download `invoice.html`
2. Open it in any browser (Chrome recommended)
3. Fill in your details and line items
4. Click **Download PDF** to save your invoice

## Tech stack

- HTML, CSS, JavaScript (vanilla — no frameworks)
- [html2pdf.js](https://github.com/eKoopmans/html2pdf.js) for PDF generation
- Google Fonts (Inter)

## About

This prototype was built in a single Cursor AI session as part of learning agentic AI and vibe coding workflows. The goal was to replicate a real-world invoice creation flow similar to Stripe's invoicing product.

Built by [Madhur Munjal](https://ca.linkedin.com/in/madhurmunjal) — Principal PM exploring the intersection of AI, fintech, and future-of-work.
