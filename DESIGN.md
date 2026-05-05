# Design System Inspired by Harmoni Napas

## 1. Visual Theme & Atmosphere

The Harmoni Napas design system embodies a professional yet approachable healthcare brand identity, rooted in healing, trust, and modern medical excellence. The visual language combines calming teal-green tones with sophisticated neutral grounding, evoking both the natural world (respiration, breath, wellness) and clinical precision. The aesthetic prioritizes clarity and readability, ensuring critical medical information is accessible without sacrificing warmth and human connection. Every design element reflects the brand's commitment to compassionate respiratory care delivered through advanced technology and expert physicians.

**Key Characteristics**
- Teal-green primary palette symbolizing breath, vitality, and medical trust
- Clean, minimal aesthetic with generous whitespace for focus and clarity
- Rounded, approachable button treatments softening medical formality
- Soft, muted accent backgrounds reducing cognitive load
- Typography-forward design emphasizing information hierarchy
- Subtle shadow layers adding depth without visual noise

## 2. Color Palette & Roles

### Primary

- **Teal Primary** (`#00796B`): Primary interactive elements, headings, key brand touchpoints; most frequently used across buttons, links, and navigation
- **Teal Dark** (`#004D40`): Secondary emphasis, deeper interactions, text links; used for button text and secondary interactive states
- **Teal Deep** (`#00332A`): Rarely used for highest contrast; reserved for critical emphasis or dark mode considerations

### Accent Colors

- **Teal Light** (`#A7CCC7`): Subtle accent for badges, secondary icon backgrounds, muted highlights; creates visual interest without overwhelming
- **Teal Surface** (`#E0F2F1`): Light background tint for feature sections, subtle call-to-action backgrounds; encourages visual scanning

### Neutral Scale

- **Charcoal** (`#212121`): Primary text color for body content, headings, high-contrast information; ensures readability across all surfaces
- **Gray Secondary** (`#616161`): Secondary text, descriptive content, subdued metadata; provides visual hierarchy below primary text

### Surface & Borders

- **White** (`#FFFFFF`): Card backgrounds, primary surface for layered content, button default states
- **Off-White** (`#F0F4F4`): Subtle background tint for minimal visual separation; reduces harsh contrast
- **Lightest Gray** (`#FAFAFA`): Rare use for ultra-subtle backgrounds; near-white for minimal differentiation

## 3. Typography Rules

### Font Family

**Primary:** Outfit (sans-serif) – `font-family: 'Outfit', sans-serif; font-weight: 400, 500, 700`  
**Fallback:** Arial, Helvetica Neue, sans-serif

### Hierarchy

| Role | Font | Size | Weight | Line Height | Letter Spacing | Notes |
|------|------|------|--------|-------------|-----------------|-------|
| Display (H1) | Outfit | 54px | 700 | 64.8px | 0px | Hero headings, page titles |
| Heading Large (H2) | Outfit | 39.6px | 700 | 47.52px | 0px | Section headings, major subsections |
| Heading Medium (H3) | Outfit | 25.2px | 700 | 30.24px | 0px | Card titles, subsection headers |
| Heading Small (H4) | Outfit | 18px | 700 | 21.6px | 0px | Feature labels, component headings |
| Span/Emphasis | Outfit | 28.8px | 700 | 46.08px | 0px | Highlighted statistics or key callouts |
| Body Text | Outfit | 19.8px | 400 | 31.68px | 0px | Primary paragraph content, descriptions |
| List Item | Outfit | 18px | 400 | 28.8px | 0px | Bullet points, numbered lists |
| Small/Caption | Outfit | 16.2px | 500 | 25.92px | 0px | Labels, metadata, secondary text |
| Button Text | Arial | 13.3333px | 400 | normal | 0px | Button and interactive labels |

### Principles

- **Clarity First:** Large x-height and generous line-height ensure readability even on small screens and in medical contexts
- **Weight Contrast:** Bold 700 weight headings create clear hierarchy; 400 weight body maintains approachability
- **Generous Leading:** 1.2–1.5x line-height ratios reduce cognitive load and support accessibility
- **Consistent Scale:** Each size step provides distinct visual separation without arbitrary jumps
- **Neutral Character:** Outfit's modern, geometric design avoids medical sterility while maintaining professionalism

## 4. Component Stylings

### Buttons

#### Primary Solid Button
- **Background:** `#00796B`
- **Text Color:** `#FFFFFF`
- **Font Size:** `20.7px`
- **Font Weight:** `700`
- **Font Family:** `Outfit`
- **Padding:** `18px 35px`
- **Border Radius:** `30px`
- **Border:** `0px none`
- **Box Shadow:** `rgba(0, 121, 107, 0.3) 0px 8px 20px 0px`
- **Height:** `69px` (auto-calculated)
- **Line Height:** `33.12px`
- **Hover State:** Background `#006B62`, shadow `rgba(0, 121, 107, 0.4) 0px 10px 24px 0px`
- **Active State:** Background `#005550`, shadow `rgba(0, 121, 107, 0.2) 0px 4px 12px 0px`

#### Secondary Outline Button
- **Background:** `transparent` or `rgba(0, 0, 0, 0)`
- **Text Color:** `#00796B`
- **Font Size:** `18px`
- **Font Weight:** `700`
- **Font Family:** `Outfit`
- **Padding:** `10px 25px`
- **Border Radius:** `30px`
- **Border:** `2px solid #00796B`
- **Box Shadow:** `none`
- **Height:** `52px` (auto-calculated)
- **Line Height:** `28.8px`
- **Hover State:** Background `#E0F2F1`, border color `#004D40`
- **Active State:** Background `#A7CCC7`, text color `#004D40`

#### Ghost/Link Button
- **Background:** `transparent` or `rgba(0, 0, 0, 0)`
- **Text Color:** `#00796B`
- **Font Size:** `18px`
- **Font Weight:** `700`
- **Font Family:** `Outfit`
- **Padding:** `0px`
- **Border Radius:** `0px`
- **Border:** `0px none`
- **Box Shadow:** `none`
- **Line Height:** `28.8px`
- **Hover State:** Text color `#004D40`, text-decoration underline
- **Active State:** Text color `#005550`

#### Circular Icon Button
- **Background:** `#FFFFFF`
- **Text Color:** `#004D40`
- **Font Size:** `13.3333px`
- **Font Weight:** `400`
- **Font Family:** `Arial`
- **Padding:** `0px`
- **Border Radius:** `50%`
- **Border:** `0px none`
- **Box Shadow:** `rgba(0, 0, 0, 0.1) 0px 4px 15px 0px`
- **Height:** `55px`
- **Width:** `55px`
- **Line Height:** `normal`
- **Hover State:** Background `#F0F4F4`, shadow `rgba(0, 0, 0, 0.15) 0px 6px 18px 0px`
- **Active State:** Background `#E0F2F1`, shadow `rgba(0, 0, 0, 0.08) 0px 2px 8px 0px`

### Cards & Containers

#### Service Feature Card
- **Background:** `#FFFFFF`
- **Text Color:** `#212121`
- **Font Size:** `18px`
- **Font Weight:** `400`
- **Font Family:** `Outfit`
- **Padding:** `50px 40px`
- **Border Radius:** `16px`
- **Border:** `0px none`
- **Box Shadow:** `rgba(0, 77, 64, 0.05) 0px 10px 30px 0px`
- **Line Height:** `28.8px`
- **Hover State:** Shadow `rgba(0, 77, 64, 0.08) 0px 12px 36px 0px`, transform translateY -2px
- **Content Spacing:** Icon 24px below top padding, heading 16px below icon, description 12px below heading

#### Content Container (Hero Section)
- **Background:** `transparent` with background image overlay
- **Text Color:** `#00796B` (for headings), `#616161` (for descriptive text)
- **Font Size:** Variable per child element
- **Font Weight:** Variable
- **Font Family:** `Outfit`
- **Padding:** `80px 40px`
- **Border Radius:** `0px`
- **Border:** `0px none`
- **Box Shadow:** `none`
- **Line Height:** Variable

#### Badge Container
- **Background:** `#E0F2F1`
- **Text Color:** `#004D40`
- **Font Size:** `16.2px`
- **Font Weight:** `500`
- **Font Family:** `Outfit`
- **Padding:** `8px 16px`
- **Border Radius:** `20px`
- **Border:** `0px none`
- **Box Shadow:** `none`
- **Line Height:** `25.92px`

### Navigation

#### Header Navigation
- **Background:** `transparent` or `#FFFFFF`
- **Text Color:** `#212121`
- **Font Size:** `18px`
- **Font Weight:** `400`
- **Font Family:** `Outfit`
- **Padding:** `0px` (per nav item); container padding `16px 40px`
- **Border Radius:** `0px`
- **Border:** `0px none`
- **Box Shadow:** `rgba(0, 0, 0, 0.03) 0px 4px 15px 0px` (on scroll/sticky state)
- **Line Height:** `28.8px`
- **Item Spacing:** `32px` gap between nav items
- **Active Link Color:** `#00796B`
- **Hover State:** Text color `#00796B`, underline opacity 0.5

#### Logo/Brand Link
- **Background:** `transparent`
- **Text Color:** `#004D40`
- **Font Size:** `28.8px`
- **Font Weight:** `700`
- **Font Family:** `Outfit`
- **Padding:** `0px`
- **Border Radius:** `0px`
- **Border:** `0px none`
- **Box Shadow:** `none`
- **Line Height:** `46.08px`

### Inputs & Forms

#### Text Input
- **Background:** `#FFFFFF`
- **Text Color:** `#212121`
- **Font Size:** `18px`
- **Font Weight:** `400`
- **Font Family:** `Outfit`
- **Padding:** `12px 16px`
- **Border Radius:** `8px`
- **Border:** `1px solid #A7CCC7`
- **Box Shadow:** `none`
- **Line Height:** `28.8px`
- **Focus State:** Border color `#00796B`, shadow `0px 0px 0px 3px rgba(0, 121, 107, 0.1)`
- **Placeholder Color:** `#616161`

#### Text Area
- **Background:** `#FFFFFF`
- **Text Color:** `#212121`
- **Font Size:** `18px`
- **Font Weight:** `400`
- **Font Family:** `Outfit`
- **Padding:** `12px 16px`
- **Border Radius:** `8px`
- **Border:** `1px solid #A7CCC7`
- **Box Shadow:** `none`
- **Line Height:** `28.8px`
- **Min Height:** `120px`
- **Focus State:** Border color `#00796B`, shadow `0px 0px 0px 3px rgba(0, 121, 107, 0.1)`

## 5. Layout Principles

### Spacing System

The spacing system uses an 8px base unit with consistent multipliers for predictable, proportional layouts.

- **8px:** Tight spacing between related inline elements, icon-text gaps
- **16px:** Padding within components, spacing between form fields
- **20px:** Vertical spacing between content blocks
- **24px:** Horizontal margins, spacing between card groups
- **32px:** Section gaps, spacing between major content regions
- **36px:** Large vertical separation between sections
- **40px:** Container padding, horizontal breathing room
- **52px:** Large internal padding within cards or sections
- **60px:** Major section vertical spacing
- **72px:** Page-level vertical separation
- **76px:** Extended breathing room between distinct regions
- **80px:** Maximum padding for hero/featured sections

### Grid & Container

- **Max Container Width:** `1200px`
- **Grid Strategy:** 12-column responsive grid adapting to breakpoints
- **Column Width:** `~100px` per column at max width
- **Gutter Width:** `24px` between columns
- **Card Grid Spacing:** 3-column layout at desktop (`373px` card width), 1–2 columns at tablet/mobile
- **Horizontal Padding:** `40px` on all breakpoints; reduces to `20px` on mobile

### Whitespace Philosophy

Harmoni Napas embraces generous whitespace as a medical design principle—reducing cognitive load, prioritizing information, and conveying healthcare professionalism. Every section is visually separated by 60–80px vertical margins, allowing breathing room and focus. Horizontal padding of 40px ensures content never feels cramped. Cards and components include 50px internal padding, establishing hierarchy through isolation rather than visual noise.

### Border Radius Scale

- **0px:** Navigation, headers, full-width sections; clinical precision
- **8px:** Form inputs, small interactive elements; minimal softening
- **16px:** Cards, containers, medium-sized surfaces; primary softness
- **20px:** Badge backgrounds; small rounded containers
- **30px:** Buttons, pill-shaped interactive elements; approachable, non-threatening
- **50%:** Circular icon buttons; fully rounded for focal points

## 6. Depth & Elevation

| Level | Treatment | Use |
|-------|-----------|-----|
| Flat | No shadow | Text, icons, backgrounds with no layering |
| Subtle (sm) | `rgba(0, 77, 64, 0.05) 0px 10px 30px 0px` | Cards, containers; gentle depth for grouped content |
| Medium (md) | `rgba(0, 0, 0, 0.1) 0px 4px 15px 0px` | Circular icon buttons, secondary interactive elements |
| Elevated (lg) | `rgba(0, 121, 107, 0.3) 0px 8px 20px 0px` | Primary call-to-action buttons; maximum visual prominence |
| Navigation (xl) | `rgba(0, 0, 0, 0.03) 0px 4px 15px 0px` | Sticky/scrolled header; minimal shadow for navigation safety |

**Shadow Philosophy:**  
Shadows in Harmoni Napas are muted and intentional, using the brand's teal-green for primary elevation (reflecting trust and medical authority) and neutral blacks sparingly for secondary elements. Shadows exist to guide hierarchy and establish interactive clickability, never to overwhelm. The system favors subtle blur radius (15–30px) and low opacity (3–30%) over sharp, dramatic drops, maintaining the calm, clinical aesthetic.

## 7. Do's and Don'ts

### Do

- **Use teal-green (#00796B) for all primary interactive elements** — buttons, links, active navigation states ensure consistent brand identity and user confidence
- **Maintain minimum 16px padding inside cards** and `24px` gaps between card groups for visual breathing room
- **Apply the 30px border radius to all button styles** (except ghost buttons) for approachable, non-clinical feel
- **Use the Subtle card shadow (sm level) consistently** for all raised surfaces to maintain visual hierarchy
- **Respect the 8px base unit in all spacing values** — use 8, 16, 24, 32, 40, 52, 60, 72, 80px for proportional consistency
- **Prioritize Outfit font weight 700 for headings** and all interactive labels — bold creates clear visual hierarchy
- **Use E0F2F1 (teal light surface) for feature background tints** and secondary call-outs
- **Stack content with 60–80px vertical margins** between major sections for information separation

### Don't

- **Don't use primary teal on dark backgrounds** — reduces contrast and accessibility; use white or off-white text instead
- **Don't mix border radius values** — stick to the defined scale (0, 8, 16, 20, 30, 50%) to maintain system coherence
- **Don't apply shadows larger than lg level (20px blur)** except in rare hover/active states; excessive shadows destabilize the calm aesthetic
- **Don't use gray (#616161) as the primary text color for body content** — reserve it for secondary, descriptive, or metadata text only
- **Don't exceed 52px internal padding in cards** without strong justification; excessive padding wastes space in medical contexts
- **Don't use arbitrary font sizes outside the typography hierarchy table** — maintain the scale system (16.2, 18, 19.8, 25.2, 28.8, 39.6, 54px)
- **Don't create button heights below 48px** without accessibility review; touch targets must meet WCAG guidelines
- **Don't mix Outfit and Arial in the same text block** — use Arial only for small button text (13.3px); all other copy uses Outfit

## 8. Responsive Behavior

### Breakpoints

| Name | Width | Key Changes |
|------|-------|-------------|
| Mobile (XS) | 320–480px | Single-column card layout, 20px horizontal padding, H1 36px, navigation collapses to hamburger menu |
| Tablet (SM) | 481–768px | 2-column card grid, 24px horizontal padding, H1 42px, full navigation returns |
| Desktop (MD) | 769–1024px | 2–3 column grid, 40px horizontal padding, H1 48px, optimized spacing |
| Large (LG) | 1025–1280px | Full 3-column grid, 40px horizontal padding, H1 54px, max container width `1200px` |
| Extra Large (XL) | 1281px+ | Centered `1200px` container with sidebars, full layout with breathing room |

### Touch Targets

- **Minimum Touch Target:** `48px × 48px` for all interactive elements (buttons, icon buttons, links)
- **Circular Icon Buttons:** `55px × 55px` diameter (exceeds minimum by 7px safety margin)
- **Button Minimum Height:** `48px`; optimal `52–69px` for prominent CTAs
- **Link Padding:** `8px vertical, 12px horizontal` minimum for touch accuracy
- **Navigation Link Spacing:** `32px` gap between links to prevent accidental clicks
- **Form Input Height:** Minimum `44px` for mobile, `48px` recommended on desktop

### Collapsing Strategy

- **Hero Section:** At SM breakpoint, reduce padding from `80px 40px` to `60px 24px`; heading size reduces from 54px → 42px
- **Card Grid:** Desktop 3-column (373px) → Tablet 2-column (400px width adjusted) → Mobile 1-column (full width minus 20px padding)
- **Navigation:** Desktop flex horizontal → Tablet/Mobile hamburger menu with slide-out panel
- **Spacing Scale:** Vertical margins reduce by ~20% at MD, ~35% at SM; horizontal padding halves on XS (20px instead of 40px)
- **Icon Sizes:** Scale icons proportionally — large icons (32px) at desktop → 24px at tablet → 20px at mobile
- **Typography:** Reduce display size (H1) by ~2px per breakpoint down; body text remains 19.8px (minimum readable size)
- **Button Width:** Primary buttons shift from fixed width at LG to responsive `100% max(200px)` at SM/XS

## 9. Agent Prompt Guide

### Quick Color Reference

- **Primary CTA:** Teal Primary (`#00796B`) — all primary buttons, active links, brand-focused interactive elements
- **Secondary CTA:** Teal Outline Button — use `#00796B` border with transparent background
- **Heading Text:** Charcoal (`#212121`) — all H1–H4 text for maximum contrast and readability
- **Body Text:** Charcoal (`#212121`) — primary paragraph content at 19.8px
- **Secondary Text:** Gray Secondary (`#616161`) — metadata, descriptions, less critical information
- **Card Background:** White (`#FFFFFF`) — primary surface for grouped content
- **Subtle Background Tint:** Teal Surface (`#E0F2F1`) — feature sections, light call-outs, secondary backgrounds
- **Navigation Background:** White (`#FFFFFF`) or transparent with shadow on scroll
- **Icon Background (Badge):** Teal Light (`#A7CCC7`) — soft accent for icon containers

### Iteration Guide

1. **All buttons must use border-radius 30px** (except ghost buttons at 0px) and the lg shadow level `rgba(0, 121, 107, 0.3) 0px 8px 20px 0px` for primary solid CTAs.

2. **Typography hierarchy is non-negotiable** — strictly apply the table sizes (54px, 39.6px, 25.2px, 18px, 19.8px, 16.2px); any deviation requires design approval.

3. **Spacing always uses the 8px base unit** — multiply from the defined scale (8, 16, 24, 32, 40, 52, 60, 72, 80px); never use arbitrary values like 13px or 45px.

4. **Card padding is fixed at 50px 40px** for consistency; internal element spacing uses 8–16px gaps; card-to-card horizontal gap is 24px.

5. **Color contrast must meet WCAG AA standard** — Charcoal (#212121) on White (#FFFFFF) is the default high-contrast pair; avoid light gray text on white without review.

6. **All interactive elements (buttons, links, inputs) must have hover, active, and focus states** defined; focus states should use 3px ring with rgba(0, 121, 107, 0.1) background.

7. **Responsive breakpoints are strict** — switch layouts at 481px (SM), 769px (MD), 1025px (LG); test card grids collapsing 3 → 2 → 1 columns at these thresholds.

8. **Hero sections use full-bleed background images** with overlay gradient from rgba(0, 77, 64, 0.6) to rgba(0, 77, 64, 0.4) to ensure text readability; text positioning is top-left aligned with 80px padding.

9. **Navigation is sticky on scroll** with xl shadow `rgba(0, 0, 0, 0.03) 0px 4px 15px 0px` applied only when scrolled; logo and nav links maintain 28.8px font size (bold) and medium (500 weight) respectively.

10. **Form inputs use border-radius 8px** with 1px solid `#A7CCC7` border; on focus, border shifts to `#00796B` with 3px ring shadow; placeholder text is Gray Secondary (`#616161`).