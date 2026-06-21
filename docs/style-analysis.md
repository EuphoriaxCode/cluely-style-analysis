# Cluely-Inspired Style Analysis

Source analyzed: [https://cluely.com/](https://cluely.com/)  
Date analyzed: 2026-06-21  
Purpose: create an AI-ready design brief for generating a similar-feeling site for another product.

## Executive Summary

The site combines a cinematic hero with a highly polished SaaS product demo page. The first screen feels like a premium consumer software launch: sky gradient, sunrise glow, mountain horizon, centered serif headline, tiny direct copy, a compact blue CTA, and a large product UI mockup floating over a desktop wallpaper scene.

After the hero, the page becomes sparse and product-led. White space is generous. Sections are not text-heavy; they use product mockups, UI cards, stats, FAQ rows, and small explanatory captions. The look is soft, glassy, modern, and slightly Apple/macOS inspired.

## Design Personality

- Premium but not corporate.
- Calm, airy, and confident.
- Product-demo first, marketing second.
- Futuristic through polish, not sci-fi decoration.
- Consumer-grade simplicity applied to a SaaS workflow.
- Uses controversy or bold positioning through short copy, then softens it with refined visuals.

## Core Visual Formula

Use this formula when creating a similar site:

1. Full-bleed cinematic hero background.
2. Centered, elegant serif headline in white.
3. Very short supporting line below the headline.
4. One small, high-contrast primary CTA.
5. Large glossy product mockup overlapping the lower hero.
6. Transition into a white page with huge breathing room.
7. Feature sections built around UI screenshots, not illustrations.
8. Minimal FAQ and a soft blue-gray footer CTA.

## Layout System

### Page Rhythm

The page uses strong vertical contrast:

- Hero: dense visual impact in the first viewport.
- Main content: lots of white space and fewer elements per section.
- Footer: returns to pale blue-gray to close the loop with the hero.

Recommended rhythm:

- Hero min-height: 720px to 860px on desktop.
- Section vertical padding: 120px to 220px.
- Max content width: 1100px to 1180px.
- Feature card grid: 2 columns on desktop, 1 column on mobile.
- Keep the next section slightly visible after the hero on common laptop viewports.

### Desktop Composition

The desktop page is centered and cinematic:

- Navigation is tiny and placed at the top over the hero.
- Hero text is centered, not split left/right.
- Product image/mockup is centered and wide, with a strong shadow.
- Section headings are left-aligned inside the content container after the hero.
- Cards sit in neat rows with generous gaps.

### Mobile Composition

Mobile keeps the same order but compresses aggressively:

- Tiny top bar with logo and menu icon.
- Hero H1 remains serif and prominent.
- CTA remains compact.
- Product mockup is cropped/scaled rather than redesigned.
- Cards stack vertically.
- Some visual density is reduced, but the blue hero atmosphere remains.

## Typography

### Type Roles

The site appears to use a serif display face for the hero and clean sans-serif families for product/UI/body text. CSS references include Geist, Forma, and EB Garamond families.

Use this pairing:

- Display: EB Garamond, Cormorant Garamond, Newsreader, or a similar elegant serif.
- Interface/body: Geist, Inter, SF Pro, or a similar neutral sans-serif.
- Code/keyboard labels: SF Mono, Geist Mono, or a system monospace.

### Display Type

Hero headline:

- Serif.
- Light or regular weight.
- White.
- Tight line height.
- No negative letter spacing.
- Centered.
- Use line breaks intentionally.

Recommended sizes:

- Desktop H1: 64px to 86px.
- Laptop H1: 56px to 72px.
- Mobile H1: 34px to 44px.
- Line height: 0.95 to 1.08.

### Body And UI Type

The rest of the page uses a restrained sans-serif:

- Body: 14px to 16px.
- Captions: 11px to 13px.
- Button labels: 12px to 14px, medium weight.
- Section H2: 36px to 52px desktop, 28px to 36px mobile.
- FAQ rows: 14px to 15px, semibold.

Text is concise. Avoid long paragraphs. Most sections need one strong heading and one sentence of explanation.

## Color System

The palette is blue, white, silver, and near-black. The key is not just "blue"; it is the contrast between a cinematic sky-blue hero and restrained white/silver product sections.

### Primary Colors

- Ink: `#040406`
- Near black: `#0B0C0E`
- Panel black: `#1C1D22`
- Dark slate panel: `#2E3038`
- White: `#FFFFFF`
- Page mist: `#F9FAFB`
- Soft card: `#F2F4F9`
- Silver blue: `#DDE2EE`
- Mid silver: `#BBC5DD`
- Primary blue: `#3388FF`
- Highlight blue: `#80B5FF`
- Link/action blue: `#1B73EE`
- Muted text: `#5E616E`

### Color Usage

Hero:

- Use a blue sky gradient or real/generative scenic background.
- Overlay white type.
- Use blue CTA.
- Keep visual warmth through sunlight or pale cream, but avoid a beige palette.

Main content:

- Mostly white background.
- Silver-blue feature cards.
- Dark UI mockup surfaces.
- Blue accents only for active states, recording states, buttons, and highlights.

Footer:

- Pale blue-gray background.
- Small dark text.
- Floating decorative UI objects can appear, but they should look like product-related controls or keyboard keys.

## Gradients

Use soft, realistic gradients instead of loud abstract gradients.

Good gradient patterns:

- `linear-gradient(180deg, #DDE2EE 0%, #DDE2EE 80%, #FFFFFF 100%)`
- `linear-gradient(180deg, #80B5FF 0%, #3388FF 100%)`
- `linear-gradient(180deg, #F9F9FA 0%, #E8E9EC 100%)`
- `radial-gradient(92% 126% at 50% 100%, #DDE2EE 59%, #BBC5DD 100%)`

Avoid:

- Purple-blue SaaS gradients.
- Decorative gradient blobs.
- Overly dark navy pages.
- One-note monochrome blue layouts.

## Components

### Navigation

Navigation is deliberately understated:

- Logo at far left.
- 2 to 4 small links.
- White text over hero.
- Compact height around 44px to 56px.
- No large nav buttons needed unless product requires it.

### CTA Button

The main CTA is small, rounded, and saturated blue:

- Height: 28px to 36px.
- Border radius: 999px.
- Font size: 12px to 14px.
- Background: `#3388FF` or vertical blue gradient.
- Text: white.
- Optional icon at the left.
- Shadow: small dark-blue or black shadow at low opacity.

This is not a giant marketing button. It feels like a polished OS control.

### Product Mockups

Product mockups are the main selling device:

- Use realistic app windows, modals, controls, and screen overlays.
- Dark translucent UI panels over lighter scene backgrounds work especially well.
- Add macOS-like details when appropriate: window dots, toolbar strips, floating command palettes, keyboard hints.
- Use strong but soft shadows.
- Product screenshots should look functional, not decorative.

Recommended mockup details:

- Radius: 14px to 24px.
- Dark panel gradient: `#2E3038` to `#1C1D22`.
- Hairline borders: white at 8% to 18% opacity.
- Inner shadow or highlight on top edge.
- Small blue active dot/button.

### Feature Cards

Feature cards feel like soft hardware trays:

- Silver-blue gradient backgrounds.
- Rounded corners, usually 16px to 24px.
- Product UI inside the card.
- Short title and one-sentence body.
- Little badges or status pills.
- Avoid text-only cards.

### FAQ

FAQ is minimal:

- Plain white background.
- Thin dividers.
- Compact rows.
- Question text in near-black.
- Chevron icon on the right.
- No heavy accordion cards.

### Footer

Footer is quiet and low-density:

- Pale silver-blue band.
- CTA sentence at left/top.
- Small black CTA button.
- Link columns below.
- Status pill can appear near the bottom.
- Social icons aligned at the bottom right.

## Imagery Direction

The hero uses a real or generated scenic image that feels like a macOS wallpaper: sky, mountain horizon, sunrise, and smooth depth. It should not look like stock office photography.

For another product, choose a visual metaphor:

- AI productivity: dawn over a clean desktop.
- Finance: glassy command center over calm skyline.
- Developer tool: code window over abstract but realistic workstation.
- Healthcare/admin: calm clinical interface over soft daylight.
- Education: tablet/laptop interface over bright campus-like atmosphere.

Keep the product UI in front. The environment is atmosphere, not the subject.

## Motion And Interaction

Motion should be polished but restrained:

- Slow reveal on hero product mockup.
- Gentle shimmer/highlight passes on glossy controls.
- Subtle parallax or scale on hero background.
- Accordion open/close transitions around 150ms to 250ms.
- Product demo cards can animate status states or waveform-like elements.

Do not over-animate every card. The page should feel expensive and calm.

## Copywriting Style

The copy is short, bold, and direct:

- Lead with the strongest product promise.
- Use product-specific language, not generic "supercharge your workflow" phrasing.
- Keep subcopy to one clear sentence.
- Section titles describe what the product does in the moment.
- Feature captions explain one concrete behavior.

Recommended copy shape:

- Hero H1: "#1 [category outcome] for [audience/use case]" or "[Product] for [high-value moment]".
- Hero subcopy: "[Product] helps you [specific action] while [key differentiator]."
- Section heading: "How [product] helps during [critical workflow]".
- Feature title: "[Product] [verb phrase]".
- Feature body: one sentence explaining the behavior.

Avoid:

- Long abstract value propositions.
- Too many adjectives.
- Startup buzzword stacks.
- Claims your product cannot prove.

## AI Generation Rules

When giving this style to an AI builder, include these rules:

- Generate an original site inspired by the analyzed style; do not clone Cluely.
- Do not use Cluely assets, screenshots, logo, wordmark, or exact copy.
- Use the same design grammar: cinematic sky hero, refined serif H1, compact blue CTA, glossy product mockup, white/silver sections, sparse copy, product-led cards, and minimal FAQ/footer.
- Replace every product mockup with a mockup of the new product.
- Keep the first screen focused on the product, not a generic marketing hero.
- Use visual assets. If real assets are unavailable, generate tasteful product mockups and a scenic hero background.
- Keep cards at or below 24px radius; use 16px to 20px most often.
- Do not use decorative orbs, bokeh blobs, or purple gradient backgrounds.
- Do not make nested cards.
- Do not make a marketing-style split hero.

## Quality Checklist

Before accepting a generated page, check:

- The first viewport clearly shows the product category and product mockup.
- The H1 is serif, centered, and emotionally strong.
- The CTA is compact and blue.
- There is a cinematic visual background, not a flat gradient-only hero.
- Product UI appears in multiple sections.
- Main sections have large whitespace.
- Cards are visual-first, not paragraph-heavy.
- FAQ is simple and thin-lined.
- Footer is pale blue-gray and quiet.
- Nothing looks like copied Cluely branding or screenshots.

