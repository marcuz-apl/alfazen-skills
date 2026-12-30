---
name: footer-alfazen
description: Standard compact one-row Alfazen footer bar with Disclaimer/Tribute popups, landing-page inline Contact Form + Calgary Google Maps section, Alfazen Inc. copyright, and exact social links.
---

# Alfazen Footer Standard (`footer-alfazen`)

Apply this standard whenever building or redesigning a web application footer for an Alfazen project.

## Layout Contract

### 1. Compact One-Row Footer Bar (3 Parts)
Use a single slim horizontal bar across the site (`max-w-[1440px]` centered, `grid-cols-1 md:grid-cols-[1fr_auto_1fr] items-center gap-3 px-4 py-4 text-xs`) so the center text stays mathematically centered on desktop:

- **Left:** `Disclaimer`, `Tribute`, and `Contact`
  - **`Disclaimer`:** Opens an accessible modal popup (`role="dialog"`, `aria-modal="true"`, Escape & backdrop close) stating data/content disclaimer.
  - **`Tribute`:** Opens an accessible modal popup (`role="dialog"`, `aria-modal="true"`, Escape & backdrop close) with the project dedication and core promise badges (e.g., *"100% Free · Client-Side Export · Privacy-First"*).
  - **`Contact`:** Links/scrolls smoothly to `#contact` on the landing page (navigating to `/#contact` when clicked from sub-pages).
- **Center:**
  ```text
  © {year} {Product Name}, Powered by Alfazen Inc., All rights reserved.
  ```
  Compute `{year}` dynamically (`new Date().getFullYear()`).
- **Right:** 4 icon-only social buttons (`aria-label` and `title` on each, `target="_blank" rel="noreferrer"` for external URLs):
  - **Website:** `https://alfazen.org`
  - **Email:** `mailto:info@alfazen.org`
  - **LinkedIn:** `https://www.linkedin.com/in/marcuszou`
  - **Twitter / X:** `https://x.com/marcuszou`

### 2. Landing-Page-Only Inline Contact Section (`#contact`)
Render this **full-page-width 50:50 two-column section** (`grid-cols-1 md:grid-cols-2 gap-6 w-full` — spanning the full landing page content container width with **no** narrower `max-w-*` override) **only on the landing page** (`/`), positioned **immediately above the footer bar**. **Both** the Contact Form card and the Google Maps container must share the same **4:3 aspect ratio** (`aspect-[4/3]`):

- **Left column — Contact Form Card (`aspect-[4/3]`):**
  - Fields: `Name` (required), `Email` (required), `Message` (required textarea), `Send Message` submit button.
  - Provide clean inline confirmation feedback on submit (or wire to the project's email/API endpoint when configured).
- **Right column — Google Maps Embed Card (`aspect-[4/3]`, Calgary):**
  - Rounded iframe centered on Calgary, Alberta, Canada filling the 4:3 card:
    ```html
    <iframe
      title="Alfazen location map — Calgary, AB"
      src="https://maps.google.com/maps?q=Calgary,+AB,+Canada&t=&z=11&ie=UTF8&iwloc=&output=embed"
      loading="lazy"
      referrerPolicy="no-referrer-when-downgrade"
      className="h-full w-full border-0"
    />
    ```

### 3. Height, Styling & Accessibility
- Keep the footer bar at the exact compact single-row height (`py-4`, icon buttons `h-7 w-7`, total desktop height ~60–64 px).
- Support both light and dark themes cleanly with high-contrast borders and text.
- Use zero extra dependencies (reuse existing icon library such as `lucide-react`).
- Do not render the `#contact` form + map section on interior/app/studio routes unless explicitly requested.
