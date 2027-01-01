# Habitly

A clean, modern, responsive daily habit tracking dashboard built with pure **HTML5** and **CSS3** for the **CodGen Frontend Development Internship — Week 1**.

**Developer:** Bhumika Sood  
**Live Demo:** [https://bhumikasood05.github.io/Habitly/](https://bhumikasood05.github.io/Habitly/)  
**Repository:** [https://github.com/bhumikasood05/Habitly](https://github.com/bhumikasood05/Habitly)

---

## Features

- **Branded Header:** Custom SVG Habitly logo, responsive navigation links, and static current date pill.
- **Summary Statistics:** Three overview cards with pure CSS visual indicators:
  - **Done Today:** `3/5` (segmented progress bar)
  - **Best Streak:** `12 days` (conic-gradient ring & progress bar)
  - **This Week:** `78%` (conic-gradient ring & progress bar)
- **Daily Habit Cards (5 Core Habits):**
  1. Reading Books (`8 day streak` · `85%`)
  2. Drinking Water (`12 day streak` · `100%`)
  3. Exercise (`5 day streak` · `65%`)
  4. Meditation (`6 day streak` · `60%`)
  5. Learning Coding (`9 day streak` · `80%`)
  
  Each card includes an icon, habit name, description, streak badge, progress bar, and static completion button.
- **Weekly Consistency Chart:** Pure CSS 7-day bar chart averaging `78%`.
- **Responsive Design:** Optimized for mobile (`360px`), tablet (`768px`), and desktop (`1280px`) with zero horizontal overflow.

## Strict Tech Stack

- **HTML5** (semantic markup, accessible ARIA labels)
- **CSS3** (CSS Custom Properties, Grid, Flexbox, conic-gradient progress rings)
- **No JavaScript**, no CSS frameworks (no Bootstrap/Tailwind), no backend or APIs.

## Design System (CodGen Specs)

| Token | Value |
| :--- | :--- |
| Navy | `#0B1F3A` |
| Teal | `#14B8A6` |
| Background | `#F8FAFC` |
| Surface | `#FFFFFF` |
| Border Radius | `12px` |
| Font | `Inter`, system sans-serif fallback |
| Spacing System | `8px` scale |

## Project Structure

```text
Habitly/
├── index.html
├── css/
│   └── style.css
├── assets/
│   └── images/
│       └── habitly-logo.svg
└── README.md
```

## Footer Credit

Built with the CodGen Frontend Internship | [codgen.in](https://codgen.in)
