# AI Prompt: Euphoriax UEFN Tool Landing Page In Cluely-Inspired Style

Use this prompt together with:

- `docs/style-analysis.md`
- `docs/implementation-notes.md`
- `tokens/style-tokens.json`
- `product-briefs/euphoriax-uefn-tool-landing-page-brief.md`

## Prompt

Create a complete responsive landing page for **Euphoriax UEFN Tool**, an independent UEFN automation product for Fortnite creators.

Design style:

Use the provided Cluely-inspired style guide as the design language: cinematic blue-sky hero, centered elegant serif H1, compact saturated-blue pill CTA, large glossy product mockup, white/silver sections, sparse copy, dark glassy UI panels, visual-first cards, thin FAQ rows, and pale blue-gray footer. Do not copy Cluely assets, logo, screenshots, source code, copy, or branding.

Product truth:

Euphoriax lets a creator pick a ready-made gameplay package on the website, set parameters, paste their UEFN project path, click Send, then run one tiny Python script inside UEFN. The package is delivered to their project and is designed to automate the repetitive setup work: importing assets, writing Verse, compiling Verse, placing devices, and wiring devices to Verse.

Hero:

- H1: `UEFN gameplay systems that build themselves`
- Subcopy: `Pick a package, set the options, paste your project path, and run one tiny script in UEFN. Euphoriax builds the assets, Verse, devices, and wiring for you.`
- Primary CTA: `Get early access`
- Secondary CTA: `See how it works`
- Include proof chips: `No extra install`, `One-time deliveries`, `Built for UEFN creators`

Hero visual:

Create an original cinematic sky/sunrise background over an abstract UEFN-like island/editor scene. In the foreground, show a glossy Euphoriax dashboard mockup with a package selected, parameter controls, project path input, and Send button. Add a small dark floating UEFN log panel showing delivery/build steps. Do not use Epic, Fortnite, or UEFN logos unless user-provided.

Page sections:

1. Minimal nav: logo `Euphoriax`, links `How it works`, `Packages`, `Security`, `Roadmap`, CTA `Get early access`.
2. Hero as described above.
3. `How Euphoriax helps while you build`: two large visual cards, one for website package selection and one for UEFN puller/build log.
4. `From package to playable in four steps`: timeline/cards for `Load assets`, `Write Verse`, `Compile Verse`, `Place and wire devices`. Include small status badges: `tested`, `in progress`, `tested`, `tested core`.
5. `A package is a complete gameplay system`: show package anatomy: `package.json`, `verse/`, `placement/`, `assets/`. Explain that packages can be public/private and expose parameters.
6. `Secure delivery, not a public file dump`: cards for `One key, one delivery`, `Expires after 1 hour`, `Pulled once`, `Private packages stay private`.
7. `Built on tested UEFN automation`: proof points: `221 device paths catalogued`, `Model import proven`, `Verse compile trigger proven`, `Device placement proven`, `Editor-side tag writing proven`, `UEFN Python only`.
8. `For package authors`: show `+ New package` admin flow: drop in Verse, placement Python, assets, parameters, visibility.
9. FAQ with: official Epic affiliation, install requirements, what the script contains, private packages, what is proven, what is in development, `.uasset` policy, Patreon entitlements.
10. Footer CTA: `Build the system during setup, not after hours of manual linking.` CTA `Join early access`. Include disclaimer: `Euphoriax is an independent creator tool and is not affiliated with Epic Games, Fortnite, or Unreal Editor for Fortnite.`

Copy constraints:

- Keep copy short, confident, and concrete.
- Avoid generic SaaS cliches.
- Do not claim the full production system is finished unless the user explicitly says it is.
- Say `built around tested UEFN automation primitives` rather than `fully production ready`.
- Use `early access` language where appropriate.

Visual constraints:

- No purple SaaS gradients.
- No dark full-page terminal theme.
- No decorative orbs or bokeh blobs.
- No nested cards.
- Use product UI mockups as the main visual content.
- Main palette: white, pale silver-blue, saturated blue, near-black, dark slate UI panels.
- Feature cards should be rounded silver-blue trays with product UI inside.

Implementation:

- Build a polished responsive page.
- Text must fit on mobile and desktop.
- Include hover and focus states.
- Include subtle reveal/shimmer motion only where it improves polish.
- Use generated/original visuals or CSS mockups if product screenshots are unavailable.
- Keep the site clearly original to Euphoriax.

