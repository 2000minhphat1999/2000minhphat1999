# Minh Phat — React Portfolio

A bilingual (English/Vietnamese) React portfolio focused on Python backend development, ERP/WMS workflows and supporting Computer Vision/OCR projects.

## Structure

- src/main.jsx — React application, hash-based navigation, language switch and project content.
- src/styles.css — responsive visual system, page layouts and interaction states.
- public/favicon.svg — site icon.
- scripts/check-build.mjs — verifies the generated production output.
- vite.config.js — Vite build configuration.

## Project navigation

Projects are grouped by engineering domain:

- Backend — RackFlow Mini ERP/WMS, a personal project in development.
- Computer Vision & OCR — past project work and a fabric-defect detection prototype under evaluation.

Project detail pages describe the problem, individual role, scope, implementation, evidence, limitations and next steps.

## Run locally

Requires Node.js 20.19+ or 22.12+.

    cd portfolio
    npm install
    npm run dev

Open the local URL printed by Vite.

## Validate and build

    npm run check
    npm run preview

The production build is written to dist/.

## Vercel

Keep the Vercel project Root Directory set to portfolio. The vercel.json in this directory configures the Vite build and dist output. The application uses hash-based navigation, so page selection does not depend on server-side route rewrites.

## Content integrity

- Sumida is listed as 1 year 10 months; the current CV should remain the source of truth for exact dates and title.
- Halovi is a five-month Computer Vision contract.
- Freelance work from 09/2022 to 12/2024 is intermittent and limited to two main projects.
- RackFlow is a personal project in development, not a deployed customer system.
- Fabric Defect Inspection is an experimental prototype using Faster R-CNN with MobileNetV3-FPN. Reported metrics are dataset-level evaluation results, not production-line performance.
- No unverified KPI, production metric or professional PLC/SCADA deployment experience is claimed. Modbus RTU is limited to the Premo internship.
- Contact actions use direct email, LinkedIn and GitHub links. There is no fake form submission.