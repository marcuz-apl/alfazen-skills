---
name: devkit-az
description: Full-stack Alfazen application shell & infrastructure standard for Web Apps and Desktop Editions (Tauri/Electron). Covers 2 types of 3-part Headers (Auth popup, Notifier, 10-language switcher, Auto/Light/Dark theme), animated Hero, Admin-configurable Contact Section (4:3 Contact Form with DB + SMTP/Resend/.env fallback, 4:3 city-centered Google Map, optional Newsletter), 5-link Footer with popups, and the /admin configuration panel.
---

# Alfazen DevKit Standard (`devkit-az`)

Use this skill when scaffolding or upgrading an Alfazen **Web Application** or **Desktop Edition** (Tauri, Electron) that needs the full Alfazen app shell, authentication UI, internationalization, theme automation, contact/newsletter pipeline, and `/admin` runtime configuration.

*(If you only need a lightweight static footer + contact section without Header, Hero, Auth, or `/admin`, use [`footer-az`](../footer-az/SKILL.md) instead.)*

---

## Core Principle: Everything With a Default Is `/admin`-Configurable

Every feature that ships with a default value **must** be inspectable and overridable at runtime in the **Admin Panel** at route `/admin` (or the equivalent Settings/Admin view in Desktop Editions), persisted in the project database (`site_settings` table) or local config store.

---

## 1. Header Section (2 Types of 3-Part Headers)

Use a full-width, responsive 3-part bar (`max-w-[1440px]` centered) with two selectable layouts controlled via `/admin`:

### Header Type 1 (Brand-Centered)
- **Left:** `Home` + primary feature navigation buttons (collapses into a mobile drawer/menu on narrow viewports).
- **Center:** App icon + App Name + optional **slogan** subtitle below the App Name.
- **Right:**
  1. *(Optional)* **Notifier Bell:** Icon button with unread badge and accessible popover/dropdown.
  2. **Sign In Button:** Opens an accessible modal popup (`role="dialog"`, `aria-modal="true"`, Escape & backdrop close) with switchable views for **Sign In**, **Forgot Password**, and **Sign Up** (renders user avatar/account menu once authenticated).
  3. *(Optional)* **Language Switcher:** Globe/language icon dropdown defaulting to **English**, followed by:
     - `English` (default)
     - `French`
     - `Spanish`
     - `German`
     - `Russian`
     - `Simplified Chinese`
     - `Traditional Chinese`
     - `Japanese`
     - `Korean`
     - `Vietnamese`
  4. **Theme Toggler:** Cycles `auto` → `light` → `dark` (default: `auto`).
     - In `auto` mode, resolve **`light`** between `07:00` and `19:00` local time (`hour >= 7 && hour < 19`), and **`dark`** outside those hours.

### Header Type 2 (Brand-Left)
- **Swaps the Left and Center parts of Type 1:**
  - **Left:** App icon + App Name + optional slogan.
  - **Center:** `Home` + primary feature navigation buttons.
  - **Right:** Identical right-side controls (Notifier Bell, Sign In popup, Language Switcher, Theme Toggler).

---

## 2. Hero Section (`#hero`)

- Positioned immediately below the Header on the landing page (`/`).
- **Admin Toggle:** Can be enabled or disabled in `/admin` (right-to-workspace apps typically disable the Hero section).
- **Animations:** Include subtle entrance/ambient motion (e.g., staggered fade/slide or lightweight CSS/GPU-composited transforms), strictly respecting `@media (prefers-reduced-motion: reduce)`.

---

## 3. Workspace & Feature Stage (Between Hero and Contact)

Keep the landing page (`/`), feature showcase, and full app workspaces cleanly separated:

- **Standard Landing Mode (Hero `ON`):** Render a **Feature Demonstration / Interactive Preview Stage** between `#hero` and `#contact` showcasing key capabilities and linking into the dedicated workspace routes.
- **Dedicated Workspace Routes:** Clicking the Header's **feature buttons** navigates to dedicated full-page routes (e.g., `/workspace`, `/studio`, or feature-specific views) where the real workspace lives—without rendering the landing Hero or `#contact` section unless explicitly requested.
- **Right-to-Workspace Mode (Hero `OFF` in `/admin`):** When Hero is disabled, the primary Workspace renders directly below the Header on `/`.

---

## 4. Contact Section (`#contact`, Landing Page Only)

Positioned immediately above the Footer, spanning the **full landing-page container width** (`w-full`, no narrower `max-w-*` override). Controlled by an `/admin` visibility toggle.

### 4.1 Upper Part — 50:50 Landscape Cards (`aspect-[4/3]`)
Use `grid-cols-1 md:grid-cols-2 gap-6 w-full`. Both cards **must** maintain a **4:3 landscape** aspect ratio (`aspect-[4/3]`):

- **Left — Contact Form Card (`aspect-[4/3]`):**
  - Fields: `Name` (required), `Email` (required), `Message` (required textarea), `Send Message` submit button, and inline confirmation/error feedback.
  - **Persistence & Email Delivery:**
    - **Save to DB** is enabled by default (`contact_messages` table).
    - **Send Email via SMTP** (supporting **Resend** or **Google App Password** SMTP) is optional, configured in `/admin`, and **writes back to the local `.env` file** (always provide `.env.example` as the template `.env` is copied from).
    - `/admin` allows enabling **Save to DB**, **Send Email**, or **Both** when email credentials are configured.
- **Right — Google Maps Embed Card (`aspect-[4/3]`):**
  - Rounded iframe centered on the configured city, defaulting to **Calgary, AB, Canada**:
    ```html
    <iframe
      title="Alfazen location map"
      src="https://maps.google.com/maps?q=Calgary,+AB,+Canada&t=&z=11&ie=UTF8&iwloc=&output=embed"
      loading="lazy"
      referrerPolicy="no-referrer-when-downgrade"
      className="h-full w-full border-0"
    />
    ```

### 4.2 Lower Part — Newsletter Subscription
- Full-width horizontal strip directly below the 50:50 Contact/Map row.
- **Disabled by default**; toggled ON/OFF in `/admin`.
- Includes email input, subscribe button, validation, and storage in `newsletter_subscribers` (or configured provider).

---

## 5. Footer Bar (3-Part Compact Row)

Single slim horizontal bar across the site (`max-w-[1440px]` centered, `grid-cols-1 md:grid-cols-[1fr_auto_1fr] items-center gap-3 px-4 py-4 text-xs`):

- **Left (exact order):** `Disclaimer`, `Tribute`, `Patrons`, `Contact`, `About`
  - **Default visibility:** `Disclaimer` (**ON**) and `Contact` (**ON**); `Tribute` (**OFF**), `Patrons` (**OFF**), `About` (**OFF**).
  - **Contact auto-hide rule:** If the Contact Section is turned OFF in `/admin`, the `Contact` link in the footer is hidden automatically.
  - **Popups:** `Disclaimer`, `Tribute`, `Patrons`, and `About` each open an accessible modal popup (`role="dialog"`, `aria-modal="true"`, Escape & backdrop close).
  - **`Contact`:** Smooth-scrolls to `#contact` on `/` (or navigates to `/#contact` from sub-pages).
- **Center:**
  ```text
  © {year} {Product Name}, Powered by Alfazen Inc., All rights reserved.
  ```
- **Right:** 4 icon-only social buttons (`aria-label` and `title` on each, `target="_blank" rel="noreferrer"`):
  - **Website:** `https://alfazen.org`
  - **Email:** `mailto:info@alfazen.org`
  - **LinkedIn:** `https://www.linkedin.com/in/marcuszou`
  - **Twitter / X:** `https://x.com/marcuszou`

---

## 6. Admin Panel (`/admin`) Checklist

Protect `/admin` behind authentication/admin role check. Expose controls for every configurable default:

| Area | Setting | Default |
|---|---|---|
| **Header** | Header Layout Type (`Type 1` / `Type 2`) | `Type 1` |
| **Header** | App Slogan visibility & text | Optional / Empty |
| **Header** | Notifier Bell visibility | `ON` |
| **Header** | Language Switcher visibility & default locale | `ON` / `English` |
| **Header** | Default Theme Mode (`auto` / `light` / `dark`) | `auto` (light `07:00–19:00`) |
| **Hero** | Hero Section visibility & animations | `ON` |
| **Workspace** | Landing Mode (`Feature Stage` vs `Right-to-Workspace`) | `Feature Stage` |
| **Contact** | Contact Section visibility (also hides footer `Contact`) | `ON` |
| **Contact** | Delivery Mode (`DB` / `SMTP` / `Both`) | `DB` only |
| **Contact** | SMTP Provider (`Resend` / `Google App Password`) → writes `.env` | Unconfigured |
| **Contact** | Google Map City query | `Calgary, AB, Canada` |
| **Newsletter** | Newsletter subscription strip visibility | `OFF` |
| **Footer** | `Disclaimer` link & popup | `ON` |
| **Footer** | `Tribute` link & popup | `OFF` |
| **Footer** | `Patrons` link & popup | `OFF` |
| **Footer** | `Contact` link | `ON` |
| **Footer** | `About` link & popup | `OFF` |

---

## 7. Desktop Editions (Tauri / Electron) Notes

- Store `site_settings`, `contact_messages`, and `newsletter_subscribers` in the local SQLite/app database when offline-first; sync or post to the backend API if connected.
- Ensure external footer links and `mailto:` open via the platform shell opener (`shell.open` / `openExternal`) rather than navigating the app webview.
- Guard `.env` writes to the app's writable config directory in packaged desktop builds, falling back to `.env` in dev mode.
