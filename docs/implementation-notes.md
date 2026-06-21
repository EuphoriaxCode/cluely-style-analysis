# Implementation Notes

These notes translate the visual analysis into practical build guidance for a web app or AI code generator.

## Recommended Stack

The observed site is consistent with a modern React/Next/Tailwind-style implementation. For a similar project, use:

- React or Next.js.
- Tailwind CSS or CSS variables with utility-like spacing.
- A high-quality serif display font plus a neutral sans-serif.
- Real screenshots or generated product mockups.
- Responsive image handling.
- Subtle scroll/reveal animation.

## Page Shell

Use a simple page shell:

```tsx
<main>
  <Hero />
  <WorkflowCards />
  <OutputSection />
  <DifferentiatorGrid />
  <Integrations />
  <Stats />
  <FAQ />
  <FooterCTA />
</main>
```

Avoid wrapping every section in cards. Sections should usually be full-width bands with constrained inner content.

## CSS Variable Starter

```css
:root {
  --font-display: "EB Garamond", "Cormorant Garamond", Georgia, serif;
  --font-sans: "Geist", "Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  --ink: #040406;
  --near-black: #0b0c0e;
  --panel: #2e3038;
  --panel-deep: #1c1d22;
  --white: #ffffff;
  --mist: #f9fafb;
  --silver: #dde2ee;
  --silver-strong: #bbc5dd;
  --blue: #3388ff;
  --blue-light: #80b5ff;
  --muted: #5e616e;
  --radius-card: 20px;
  --radius-display: 24px;
}
```

## Hero Recipe

```css
.hero {
  min-height: 780px;
  position: relative;
  overflow: hidden;
  color: white;
  background:
    linear-gradient(180deg, rgba(73, 168, 253, 0.15), rgba(255, 255, 255, 0.0)),
    url("/your-generated-hero-background.png") center top / cover no-repeat;
}

.hero-inner {
  width: min(1120px, calc(100% - 32px));
  margin: 0 auto;
  text-align: center;
  padding-top: 96px;
}

.hero h1 {
  font-family: var(--font-display);
  font-size: clamp(40px, 6vw, 78px);
  line-height: 0.98;
  font-weight: 300;
  letter-spacing: 0;
  margin: 0 auto 16px;
  max-width: 760px;
}

.hero p {
  max-width: 520px;
  margin: 0 auto 18px;
  font-size: 14px;
  line-height: 1.45;
}
```

## Button Recipe

```css
.primary-cta {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  height: 32px;
  padding: 0 14px;
  border-radius: 999px;
  color: white;
  background: linear-gradient(180deg, #80b5ff 0%, #3388ff 97%);
  box-shadow: 0 6px 14px rgba(4, 4, 6, 0.18);
  font: 500 13px/1 var(--font-sans);
}
```

## Product Mockup Recipe

```css
.product-mockup {
  width: min(980px, calc(100% - 32px));
  margin: 38px auto 0;
  border-radius: 24px;
  overflow: hidden;
  background: linear-gradient(180deg, #2e3038 0%, #1c1d22 100%);
  border: 1px solid rgba(255, 255, 255, 0.14);
  box-shadow:
    0 28px 80px rgba(4, 20, 42, 0.32),
    0 8px 24px rgba(4, 20, 42, 0.18);
}
```

## Feature Card Recipe

```css
.feature-card {
  min-height: 420px;
  border-radius: 20px;
  overflow: hidden;
  background: radial-gradient(92% 126% at 50% 100%, #dde2ee 59%, #bbc5dd 100%);
  box-shadow:
    -18px -9px 33px rgba(255, 255, 255, 0.5),
    10px 20px 20px rgba(121, 140, 182, 0.2),
    15px 15px 39px rgba(178, 194, 221, 0.9),
    inset 2px 2px 1px rgba(255, 255, 255, 0.56);
}
```

## Responsive Notes

- Use `clamp()` for hero type, but do not scale every text size with viewport width.
- Keep body text readable at 14px to 16px.
- On mobile, crop the hero mockup rather than shrinking every UI label until unreadable.
- Stack feature cards and reduce section padding to 80px to 100px.
- Ensure the CTA and nav never overlap the H1.

## Build Pitfalls

- A flat blue gradient hero will look cheaper than the reference style.
- Generic icon cards will miss the product-led feel.
- Oversized CTAs will break the refined OS-control mood.
- Too much purple, navy, beige, or black will move away from the analyzed style.
- Copying the reference layout exactly will make the site feel derivative; keep the grammar, change the metaphor and product story.

