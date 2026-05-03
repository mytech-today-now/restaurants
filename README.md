# 🍽️ Consolidated Independent Restaurant Directory — Greater Chicago Area

**Built by [myTech.Today](https://mytech.today) · Lake Zurich, IL · (847) 767-4914**

A beautiful, zero-install, single-file outreach and management tool listing 412 deduplicated, independent, family-owned restaurants across Chicagoland. Open `restaurants.html` in any modern browser — no server, no backend, no installation required.

---

## 1. Project Overview

This self-contained directory gives IT consultants, outreach teams, and restaurant owners a polished, interactive way to browse, track, and manage relationships with local independent restaurants. Every interaction — status updates, contact notes, follow-up dates — stays private in your browser.

---

## 2. Technology Stack

| Technology | Role |
|---|---|
| **Tailwind CSS (CDN)** | Utility-first styling with custom token overrides |
| **Vanilla JavaScript** | All interactivity — zero frameworks |
| **IndexedDB** | Per-restaurant rich detail storage |
| **localStorage** | Status flags & theme preference |
| **Font Awesome 6.5** | Icons throughout the UI |
| **Google Maps Directions API** | Client-side URL scheme for driving directions |
| **CSS Custom Properties** | Themeable design tokens (Light / Dark / Large) |

---

## 3. Data Substitution — Use Your Own Dataset

The entire dataset lives in the `allRestaurants` array starting at **line 832** of `restaurants.html`.

**Required fields per entry:**

```js
{ id: 1, name: "My Bistro", city: "Chicago", phone: "(312) 555-0100",
  address: "123 Main St, Chicago, IL 60601", cuisine: "Italian", price: "$$",
  website: "https://example.com/" }
```

**Tips:**
- `id` must be a unique integer — never reuse or skip values.
- `price` accepts `$` `$$` `$$$` `$$$$`.
- `website` may be an empty string `""` if unknown.
- Replace or append entries; the city filter and sorting rebuild automatically on load.

---

## 4. Local Data Persistence

- **`localStorage` key `myTechRestaurantsStatus`** — stores the tri-state status (`default` / `in-progress` / `complete` / `blocked`) for every restaurant by ID. Theme preference is stored under `myTechRestaurantsTheme`.
- **IndexedDB database `mytechRestaurants`** — stores rich per-restaurant detail records (owner/GM/manager contact info, notes, follow-up dates, custom links, price overrides).

Nothing is transmitted over the network. All data is private to your browser profile.

---

## 5. Display Modes (Light / Dark / Large)

Click the **☀️ Light / 🌙 Dark / 🔡 Large** buttons in the header to switch themes. The selection is remembered across sessions.

- **Light** — default, clean white background.
- **Dark** — deep navy with emerald accents; auto-detected via `prefers-color-scheme`.
- **Large** — warm cream tones, 20 px base font, 1.75 line-height, 54 px minimum hit targets — ideal for low-vision or elderly users.

All three modes use CSS custom properties (`--bg`, `--fg`, `--accent`, etc.) so a single token change ripples through the entire UI.

---

## 6. Responsiveness & Mobile Experience

| Breakpoint | Behavior |
|---|---|
| Desktop (>1280 px) | All 9 columns visible |
| Tablet (≤768 px) | Compact padding, smaller text |
| Portrait phone | Shows only: Name, Phone, Website, Maps |
| Landscape phone | Hides checkbox & address columns; safe-area insets for notch/Dynamic Island |

iOS auto-zoom is suppressed by enforcing `font-size: 16px` on all inputs at ≤1024 px. Touch targets are large and finger-friendly throughout.

---

## 7. Tracking & Outreach Features

### Tri-State Status System

Click the **checkbox** in any row to cycle:

`Default` → `In Progress` (amber highlight) → `Complete` (green highlight + strikethrough) → back to `Default`

**`Ctrl` + click** (or **`Cmd` + click** on Mac) immediately sets a row to **Blocked**, hiding it from the table.

### Detail Modal

Click any row (not the checkbox) to open the **Detail Modal** — a full IndexedDB-backed form with grouped sections:

- **Outreach** — notes, follow-up cadence, start date, next follow-up date, price override
- **Restaurant Info** — editable name, phone, address, website, cuisine, price
- **Owner / GM / Manager** — name, phone, email, website, social handles, notes
- **Links** — add/remove arbitrary titled hyperlinks

> ⚠️ Changes are **only saved when you click "Save & Close"**. Clicking outside the modal discards unsaved changes.

---

## 8. Exporting Data

Click **EXPORT CSV** to download a spreadsheet merging:

- Core restaurant fields (name, city, phone, address, cuisine, price, website, status)
- All IndexedDB detail fields (owner/GM/manager contacts, notes, dates, price override)
- Custom links (formatted as `Title <URL>` separated by ` | `)

The file is named `myTech.Today_Consolidated_Independent_Restaurants_Chicago_WithStatus.csv`.

---

## 9. Blocking Restaurants

| Action | How |
|---|---|
| Block one | `Ctrl`/`Cmd` + click the checkbox |
| Bulk block visible | Open **BLOCKED** panel → **Add All Visible** |
| View/edit blocked list | Click **BLOCKED** button in the toolbar |
| Export blocked list | **Export TXT** in the Blocked panel |
| Import blocked list | **Import TXT** — one restaurant name per line (exact match) |
| Clear all | **Clear All** in the Blocked panel |

Blocked restaurants are hidden from the main table but preserved in `allRestaurants` — they reappear if unblocked.

---

## 10. Reset All Data

Click **RESET ALL DATA** (red button) → confirm the prompt. This clears:

- `localStorage` key `myTechRestaurantsStatus` (all statuses and blocked entries)

> **Note:** IndexedDB detail records (owner info, notes, links) are **not** cleared by this button. Use your browser's DevTools → Application → IndexedDB to clear those manually if needed.

---

## 11. Map Icon & Google Maps Integration

Each row has a **📍 location-arrow icon** in the Maps column. Clicking it opens Google Maps in a new tab with **driving directions from your current device location** to the restaurant address using the client-side URL scheme:

```
https://www.google.com/maps/dir/?api=1&destination=<encoded address>&travelmode=driving
```

No API key is required — this is a public Google Maps redirect URL.

---

## 12. Advanced Usage & Keyboard Shortcuts

| Shortcut / Feature | Description |
|---|---|
| **`Ctrl`/`Cmd` + `K`** | Focus the search box from anywhere on the page |
| **Drag resize handle** | Drag the subtle bar below the table to resize its height |
| **Column sort** | Click any column header to sort; click again to reverse |
| **Status filter dropdown** | Filter table to show only Default / In Progress / Complete rows |
| **City filter dropdown** | Narrow results to a single city |
| **Reset Filters** | Clears search, city, and status filters; resets sort to Name A→Z |

---

*© 2026 myTech.Today — Safe. Secure. Support. Solutions.*
*Phones & websites verified where available · Strictly independent & family-owned · No national chains*
