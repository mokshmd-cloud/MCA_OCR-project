# MCA OCR — Proof of Concept

**MCA OCR** is a local OCR/reconstruction pipeline built under Moksh Creations and Advisory.  
This repository is a **public portfolio / proof-of-concept repository**, not the full production source release.

The private production build processes scanned documents and PDFs into editable outputs, structured OCR text, review reports, and client-facing deliverables. It uses a conservative validation model: when reconstruction confidence is not strong enough, the system keeps the output in review-required mode instead of falsely presenting it as final.

## What this repository shows

- Project scope and product positioning.
- Output folder structure.
- Pipeline architecture overview.
- Quality-gate and review-level design.
- Privacy and credential-handling policy.
- Safe demo scripts that recreate the public output shape without exposing production logic.

## What is intentionally not included

The following are **not included** in this public repository:

- API keys, service account credentials, `.env` files, or private config.
- User/client input documents.
- User/client OCR outputs.
- Full production OCR pipeline source code.
- Production executable files.
- Bundled third-party binaries such as Poppler.
- Internal logs containing document names or extracted content.

## Product positioning

This project is best described as:

> OCR + editable reconstruction + review report.

It is **not** positioned as a perfect automatic reproduction system for every PDF. Complex forms, tables, handwriting, dense reports, charts, certificates, and designed layouts may still require human review.

## Public demo

Run the demo script:

```bash
python src_public/create_demo_output.py
```

It creates this safe example structure:

```text
demo_output/
└── sample_document/
    ├── 01_DELIVERABLE.txt
    ├── 03_REVIEW_REPORT.txt
    └── background_process/
        └── delivery_selection.json
```

The demo does not perform OCR. It only demonstrates the intended output packaging pattern.

## Repository status

This repository is designed for GitHub portfolio listing.  
The full working build remains private.

## Ownership

Copyright © 2026 Moksh M.D. Dubey.  
All rights reserved.
