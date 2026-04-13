# FASTLANDER - Make Landing Pages Fast.

Allows Claude (Opus, Sonnet) to copy existing landing pages, and develop, edit them as per developers request.
Download and provide landing page you want to copy as Single Page -> MHTML. -> inlcude assets and additional changes in the prompt, attach fastlander.md in the prompt aswell.
---

## 1. Project Goal

You are an **expert-level Frontend Architect**.

Your task is to analyze the provided **MHTML reference file** and extract the **design structure** of the website (layout, spacing, component placement, hierarchy).

Then, using Claude 4.6 capabilities, you must **rebuild a landing page** based on that extracted structure.

---

## 2. Source Assets

You must use the following local assets to build the project:

- **Reference MHTML:** `@`
- **Fonts:** Use the downloaded font located at: `@`
- **Content:** Use the website content located at: `@`
- **Brand Identity:** Use the brand identity located at: `@`

---

## 3. Structural Abstraction (CRITICAL RULE)

You are ONLY allowed to extract the following from the provided MHTML:

- Design structure
- Section layout
- Spacing
- Placement
- Component hierarchy

### STRICT RESTRICTION
You are **strictly forbidden** from using ANY of the following from the MHTML:

- Brand identity
- Fonts
- Colors
- Design theme
- Do not use "em-dashes" at all throughout this project.

All of those must be taken **exclusively** from the asset paths provided above.

### IMPORTANT
Maintain **absolute spacing consistency** with the original MHTML structure.

---

## 4. Visual & Aesthetic Rules

### Icons & Images
- Do **not** use AI-generated images or icons.
- Use standard high-quality icon libraries (example: **Lucide**, **Untitled UI**).

### Glassmorphism
- Apply glassmorphism effects where appropriate to modernize the landing page.

### Background Grain
- Generate a CSS-based grain texture in the background.
- The grain must match the **provided brand identity**.

### Background Gradients
- If the MHTML contains gradients, replicate the gradient structure.
- Recolor gradients strictly using the **brand identity** assets.

---

## 5. Motion Design & Animations

All animations must be implemented using **Framer Motion** and modern CSS.

### Required Animations

#### Section Reveals
- Implement scroll-based reveal animations.
- Use **blur-in / blur-out** transitions as sections enter and leave the viewport.

#### Text Scroll Animations
- Animate text on scroll.
- Ensure text animations match the section reveal motion style.

#### Button Interactions
- Implement modern SaaS-style animations:
  - Hover effects
  - Click / tap feedback
  - Smooth transitions

#### Interactive Cards
- Cards must animate on hover/click using:
  - 3D tilt effects OR
  - Elevation / lift animations
  - Smooth motion-based interactivity

---

## 6. Responsiveness

The layout must be responsive across all screen types:

- Desktop
- Laptop
- Tablet
- Mobile

### Mobile Rules
- You are allowed to restructure sections for mobile if needed.
- Mobile layout must remain visually consistent and high quality.

---

## 7. Legal Pages Generation

You must generate the following pages as templates:

- **Terms of Use**
- **Privacy Policy**
- **Imprint**

### Content Rules
- If legal content is not provided in the content asset path, generate standard boilerplate text.
- All legal pages must match the global brand styling.
