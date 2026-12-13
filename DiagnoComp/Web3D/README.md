# DiagnoComp · Web 3D implementation package

This directory contains the Web 3D assignment and reference assets for the agent developing the main DiagnoComp Windows application. Implement in the active DiagnoComp application checkout. Keep the supplied files as reference material. Record the source commit in the application task tracker so the input is reproducible.

## Start here

1. Read [the complete implementation directive](DIAGNOCOMP_WEB3D_TASK.md), [hardware and laptop decisions](reference/DIAGNOCOMP_3D_HANDOFF.md) and [approved visual rules](reference/DIAGNOCOMP_VISUAL_STATE.md). Inspect the current application code, AGENTS.md, build, tests and active roadmap before editing. Historical status notes describe earlier stages.
2. View [the approved visual reference](reference/DIAGNOCOMP_VISUAL_REFERENCE_V1.png) and [chassis detail](reference/DesktopDetail.webp). Open [the offline demo](DiagnoComp_3D_Demo.html) locally in a browser. Inspect [the original interactive source](prototype/prior.html). Its GPU switch is simulated. Keep demo data out of production.
3. Map W3D-01 through W3D-09 into the existing app development pipeline, respecting dependencies. Reuse the current hardware inventory, telemetry, settings, localization, UI and testing infrastructure. Preserve ongoing changes. Continue through implementation and verification.
4. Convert [all 38 synthetic scenarios](tests/scenarios.json) to tests or repeatable checks. Report actual results, including unverified hardware cases. Confirm live per-device telemetry, physical placement, resource use, offline packaging and recovery when the renderer is unavailable.
5. Update the app project state and report completed work, build and run commands, test results and remaining limitations in concise Uzbek.

The application repository is the implementation target. This package provides requirements, example source and fixtures. If the main application checkout is unavailable, obtain the correct target before editing unrelated code.

## Location

GitHub: `incolb/Claude`, branch `main`, path `DiagnoComp/Web3D/`. Resolve all relative paths from this directory. Keep the DiagnoComp application checkout separate from this reference repository.
