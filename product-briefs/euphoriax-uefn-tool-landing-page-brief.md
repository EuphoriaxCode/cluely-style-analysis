# Euphoriax UEFN Tool Landing Page Brief

Product source: [EuphoriaxCode/UEFN-Tool](https://github.com/EuphoriaxCode/UEFN-Tool)  
Extraction date: 2026-06-21  
Intended style: pair this with the Cluely-inspired style analysis in this repository.

## Product Summary

**Product name:** Euphoriax UEFN Tool  
**Short brand name:** Euphoriax  
**Category:** UEFN automation / Fortnite creator tooling / gameplay package installer  
**Audience:** Fortnite Creative and UEFN creators who build maps, game modes, and reusable gameplay systems.  
**Core promise:** Pick a ready-made gameplay package, set a few options, send it to your project, run one tiny UEFN Python script, and let the system assemble itself.

## Best One-Liner

Euphoriax turns ready-made UEFN gameplay packages into working, wired-up systems inside a creator's own project.

## Cluely-Style Hero Direction

Use a calm, cinematic hero, not a dark terminal SaaS hero.

Recommended H1 options:

- `#1 UEFN automation for Fortnite creators`
- `UEFN gameplay systems that build themselves`
- `Build complete Fortnite systems in seconds`
- `From package to playable UEFN system`

Recommended subcopy:

`Pick a gameplay package, tune the options, paste your project path, and run one tiny script in UEFN. Euphoriax handles the assets, Verse, devices, and wiring.`

CTA options:

- `Get early access`
- `Open the tool`
- `Send a package`
- `Try the demo`

Secondary CTA options:

- `See how it works`
- `View package flow`
- `Read the docs`

## The Problem

Setting up a polished gameplay system in UEFN is slow and repetitive. A creator often has to:

- Place gameplay devices manually.
- Configure device settings one by one.
- Write Verse code.
- Compile Verse.
- Link devices to Verse manually through Details panels.
- Repeat the same setup for reusable systems across different projects.

The pain is not only technical difficulty; it is the friction of doing the same setup work again and again.

## The Solution

Euphoriax sells and delivers self-contained gameplay packages. A package can include:

- Verse source code.
- Python placement logic.
- Models, materials, textures, UI files, or other source assets.
- Parameter definitions that the buyer can change before sending.

The buyer selects a package on the website, sets parameters, pastes their UEFN project path, and clicks Send. A short-lived delivery is staged for their license key. Then the buyer runs one small Python puller inside UEFN, which pulls the staged package and builds it inside the open project.

## Primary User Journey

1. Creator opens the Euphoriax website.
2. Creator signs in or presents a license key.
3. Creator picks a package they can access.
4. Creator sets package parameters, such as team size, round time, color, score limit, actor label, or spawn height.
5. Creator pastes the UEFN project folder path.
6. Creator clicks Send.
7. Backend creates a one-time delivery bound to that creator's license key.
8. Creator opens UEFN and runs one tiny Python puller script.
9. The puller authenticates, downloads the waiting delivery, and runs the build.
10. The creator gets a working system in their level.

## Operator / Package Author Journey

The operator should be able to add a package with a simple `+ New package` flow:

1. Upload or drop in Verse files.
2. Upload or drop in placement Python.
3. Upload optional source assets.
4. Fill in package metadata: name, description, version, author.
5. Define buyer-editable parameters.
6. Set visibility to public or private.
7. Save and make the package available to entitled licenses.

This matters for landing-page messaging because Euphoriax is not only a buyer tool. It is also a scalable package library and authoring platform.

## What A Package Is

A package is one sellable gameplay system. The repo defines this shape:

```text
packages/<package-id>/
  package.json
  verse/
  placement/
  assets/
```

`package.json` contains metadata, visibility, parameters, Verse file list, placement entry, tag names, and asset manifest.

Supported parameter types planned by the package spec:

- `int`
- `float`
- `bool`
- `string`
- `color`
- `enum`

## The Four-Step Build

The product story should center on this pipeline:

1. **Load assets:** download and import models, textures, materials, or UI assets.
2. **Write Verse:** write the package's `.verse` files into the buyer's project.
3. **Compile Verse:** trigger UEFN's Build Verse Code.
4. **Place and wire devices:** place devices, configure them, tag them, and link them to Verse.

Landing-page section title ideas:

- `How Euphoriax builds inside UEFN`
- `From package to playable in four steps`
- `What happens after Send`

## Proven Technical Claims

Use these as strong credibility points:

- UEFN-side Python runs with UEFN's embedded Python 3.11.8 and the `unreal` module.
- Source asset import is tested for single-FBX flows.
- Imported models can be placed in the level.
- Project mount detection is tested.
- Verse compilation from inside UEFN is tested using UEFN's own Build Verse Code shortcut through Python stdlib `ctypes`; no extra install is required.
- A specific gameplay device can be placed by class path.
- The reference catalog contains 221 device-path rows.
- Adding `VerseTagMarkupComponent` to devices from Python is tested.
- Writing compiled Verse tags into `internal_tags` is tested on the Python/editor side.
- The current render-server layer includes accounts, generated license keys, staged deliveries, `/api/pull`, one-time consumption, and 1-hour expiry.
- Current login/integration paths include email/password, Auth0 hosted login, Google login, and Patreon login/linking options.

## Important Status / Honesty Notes

Do not overpromise these as finished production features unless the product has been completed after the analyzed commit:

- Writing brand-new `.verse` files into the correct project folder and having UEFN auto-detect them is not yet verified.
- Wait-for-build-complete detection after async Verse compile is not built yet.
- Runtime confirmation that Verse reads Python-written tags in a live session is still pending.
- Device settings and channel/event wiring from Python are not fully mapped yet.
- Multi-asset package import still needs generalizing beyond the single-FBX prototype.
- The full production package runner is not complete in the repo; current prototypes prove important parts.
- The older prototype is explicitly not the final secure backend.

Safe phrasing:

- `Built around tested UEFN automation primitives.`
- `The core UEFN-side breakthroughs are proven.`
- `Now being turned into a production package-delivery platform.`
- `Join the early build.`

Avoid:

- `Every UEFN system installs perfectly today.`
- `Fully production-ready.`
- `Supports every device setting.`
- `No limitations.`

## Security And Trust Story

Security is a major product differentiator. The landing page should include a trust section.

Core security model:

- Deliveries are bound to exactly one license key.
- Deliveries expire after 1 hour.
- Deliveries are one-time pulls.
- The pull endpoint does not accept a delivery id from the client; the key selects the pending delivery.
- Public packages are available to valid keys.
- Private packages require entitlements.
- Production should use TLS only.
- License keys should be long random secrets and stored hashed.
- No package browsing endpoint should expose the package library.
- Payloads should include checksums and ideally signed manifests.
- UEFN-side path confinement is required so scripts write only inside the buyer's project.

Landing-page language:

`Each delivery is staged for one license key, pulled once, and expires automatically. Your package library is not browsable, and buyers only receive the package they are entitled to run.`

## Current App Features To Show In Mockups

Use these UI surfaces in product mockups:

- Login/register screen.
- Hosted login button.
- License key panel.
- Package picker.
- Package cards with locked/unlocked states.
- Patreon-linked entitlement badge.
- Project path input.
- Send button.
- Delivery staged success state.
- UEFN puller log showing the four steps.
- Admin package authoring screen with `+ New package`.
- Usage analytics: downloads per package, active licenses, recent pulls.

## Existing UI Text / Copy Bank

Useful extracted copy, rewritten cleanly in English:

- `Build complete Fortnite worlds in seconds.`
- `Choose a ready-made package, set your options, paste your project path, and click Send.`
- `One tiny script in UEFN and your map builds itself.`
- `Devices placed, Verse compiled, everything linked.`
- `Hours of setup to seconds.`
- `One click in UEFN.`
- `Secure per license key.`
- `No manual linking.`
- `No extra install.`
- `Safely delivered.`
- `A growing package library.`
- `Public packages for everyone, private packages for entitled creators.`
- `Choose a package, paste your project path, and let your world build itself.`

## Suggested Landing Page Structure

### 1. Minimal Nav

Links:

- How it works
- Packages
- Security
- Roadmap or Docs

CTA:

- `Get early access` or `Open the tool`

### 2. Cinematic Hero

Visual:

- Bright sky/sunrise over an abstract Fortnite-like island editor scene.
- Large product mockup in foreground.
- Mockup should show Euphoriax dashboard plus a UEFN editor-style log/control overlay.

Copy:

- H1: `UEFN gameplay systems that build themselves`
- Subcopy: `Pick a package, set the options, paste your project path, and run one tiny UEFN script. Euphoriax builds the assets, Verse, devices, and wiring for you.`
- CTA: `Get early access`
- Supporting proof chips: `No extra install`, `One-time deliveries`, `Built for UEFN creators`

### 3. Workflow Section

Heading:

`How Euphoriax helps while you build`

Two main visual cards:

- Card 1: Website package picker with parameters and project path.
- Card 2: UEFN puller log showing assets, Verse, compile, devices.

### 4. Four-Step Build Section

Show the pipeline:

`Load assets -> Write Verse -> Compile Verse -> Place and wire devices`

Each step should have a tiny status badge:

- `tested` for asset import.
- `in progress` for Verse write/detection.
- `tested` for compile.
- `tested core` for device placement/tagging.

This keeps the page credible.

### 5. Package Library Section

Explain:

- Each package is a complete gameplay system.
- Packages can include Verse, placement Python, and assets.
- Parameters render automatically on the website.
- Packages can be public or private.

Mock package cards:

- `Capture Point` as a proposed full gameplay system.
- `Team Deathmatch` as a proposed full gameplay system.
- `Wisp Model` as the current worked example.
- `Cube` and `Cylinder` as simple demo packages.

Use labels so the page does not imply all proposed packages are finished.

### 6. Security Section

Heading:

`Secure delivery, not a public file dump`

Cards:

- `One key, one delivery`
- `Expires after 1 hour`
- `No package browsing`
- `Private packages stay private`

### 7. Builder / Operator Section

Heading:

`Add a new system without rebuilding the platform`

Explain the `+ New package` author flow:

- Drop in Verse.
- Drop in placement Python.
- Add assets.
- Define parameters.
- Set public/private.

### 8. Technical Proof Section

Use understated proof points:

- `221 device paths catalogued`
- `Verse build trigger proven`
- `Model import proven`
- `Device placement and tagging proven`
- `UEFN Python only: no pip required`

### 9. FAQ

Recommended questions:

- `Is this an official Epic Games tool?`
- `Do creators need to install anything?`
- `What does the UEFN script contain?`
- `Can I sell private packages?`
- `What parts are already proven?`
- `What is still in development?`
- `Does it send .uasset files?`
- `How do Patreon entitlements work?`

### 10. Footer CTA

Copy:

`Build the system during setup, not after hours of manual linking.`

CTA:

`Join early access`

Footer disclaimer:

`Euphoriax is an independent creator tool and is not affiliated with Epic Games, Fortnite, or Unreal Editor for Fortnite.`

## Visual Direction For Cluely Style

Translate Cluely's style into this product:

- Hero background: cinematic sky over a stylized editor island, sunrise or bright horizon.
- H1: elegant serif, white, centered.
- CTA: small saturated-blue pill.
- Main mockup: glossy dashboard card plus UEFN log panel.
- Main page background: white with huge whitespace.
- Feature cards: silver-blue rounded trays containing product UI, not generic icons.
- Dark panels: use for UEFN log and package payload details.
- Accent: blue active states for package selection, delivery status, compile success.
- Footer: pale blue-gray with quiet link columns and status pill.

Avoid:

- Dark hacker terminal as the whole page.
- Purple SaaS gradients.
- Generic game screenshots.
- Fortnite/Epic branding unless legally allowed.
- Claims that the repo marks as unverified.

## Product Mockup Concepts

### Hero Mockup

Three-layer composition:

1. Background: bright UEFN-like island/editor landscape, abstract enough to be original.
2. Front window: Euphoriax package dashboard with selected package, parameters, project path, Send button.
3. Floating dark UEFN log panel:

```text
[Euphoriax] Delivery found
[Euphoriax] STEP 1 assets: imported
[Euphoriax] STEP 2 verse: written
[Euphoriax] STEP 3 compile: complete
[Euphoriax] STEP 4 devices: placed and linked
```

For public launch before full completion, change this to:

```text
[Euphoriax] Delivery staged
[Euphoriax] Asset import: proven
[Euphoriax] Verse compile: proven
[Euphoriax] Device placement: proven
```

### Workflow Card 1

Dashboard card:

- Package selected: `Team Deathmatch`
- Parameters: `Round time`, `Score limit`, `Team size`
- Project path field
- Button: `Send to UEFN`
- Status: `Delivery staged for 59:48`

### Workflow Card 2

UEFN-side card:

- Tiny script panel: `pull_and_run.py`
- License key masked: `eux_••••••••`
- Step timeline
- Result: `Ready in your level`

### Security Card

Show a delivery lifecycle:

`Create -> Pending -> Pulled`  
Side branch: `1 hour -> Expired`

## Recommended Page Copy

Hero:

```text
UEFN gameplay systems that build themselves

Pick a package, set the options, paste your project path, and run one tiny script in UEFN. Euphoriax builds the assets, Verse, devices, and wiring for you.
```

Workflow section:

```text
How Euphoriax helps while you build

It turns reusable gameplay systems into short-lived deliveries that can be pulled directly into your own UEFN project.
```

Feature cards:

```text
Pick a package
Choose from public packages or private systems unlocked for your license.

Tune the parameters
Set round time, team size, colors, score limits, and other options before the package is delivered.

Run one tiny script
The UEFN puller contains only the server URL and your license key. No external Python install.

Let the build happen
The package runner handles the repetitive UEFN setup work: assets, Verse, devices, and linking.
```

Security:

```text
Secure by design

Deliveries are bound to one key, pulled once, and deleted if they expire. Private packages are only visible to entitled creators.
```

Technical proof:

```text
Built on tested UEFN automation

Model import, Verse compile triggering, device placement, and editor-side Verse tag writing have been proven in UEFN. The production platform is now being built around those primitives.
```

## AI Builder Instructions

When generating the landing page:

- Use this product brief as product truth.
- Use the Cluely-inspired style files in this repo for design direction.
- Generate an original site for Euphoriax, not a clone of Cluely.
- Do not use Cluely assets or copy Cluely copy.
- Do not use Epic/Fortnite/UEFN logos unless the project owner provides rights-cleared assets.
- Include a legal independence disclaimer.
- Keep status claims honest by distinguishing proven primitives from production-roadmap work.
- Make the site feel premium, cinematic, and product-led.

## Source Files Inspected

Key files from `EuphoriaxCode/UEFN-Tool`:

- `README.md`
- `docs/01_VISION.md`
- `docs/02_ARCHITECTURE.md`
- `docs/03_SECURITY.md`
- `docs/04_PACKAGE_FORMAT.md`
- `docs/05_UEFN_RUN_ORDER.md`
- `docs/06_WHATS_POSSIBLE.md`
- `docs/07_TODO_ROADMAP.md`
- `docs/capabilities/*.md`
- `packages/README.md`
- `packages/example-wisp-model/*`
- `prototype/README.md`
- `render-server/README.md`
- `render-server/frontend/landing.html`
- `render-server/frontend/index.html`
- `render-server/app.py`
- `reference/device_paths.csv`

