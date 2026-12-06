

| SHULOBH DESIGN SYSTEM  •  TOKEN ARCHITECTURE & REFERENCE Shulobh Design System Tokens Primary Typeface: Kalpurush  \|  Bilingual & Accessible UI Foundations  \|  Version 1.0 |
| :---- |

**Overview:** This document defines the foundational design tokens for the Shulobh Design System, standardized on the Kalpurush typeface across headings, body copy, labels, and tabular UI elements. Tokens provide a single source of truth that synchronizes design specifications with front-end stylesheets, component libraries, and accessibility benchmarks.

| Font Standard — KalpurushAll text styles in this document and across Shulobh product surfaces specify 'Kalpurush' as the primary font family. Because Bengali and mixed Bengali-Latin scripts have taller vertical ascenders, descenders, and conjunct glyphs than Latin-only faces, line heights and vertical spacing tokens are calibrated to prevent clipping and crowding. |
| :---- |

**01  Typography Tokens (Kalpurush)**

Typography tokens decouple visual hierarchy from raw point/pixel values. The scale uses a controlled ratio suited to Kalpurush's open counterforms and clear legibility on both high-DPI and standard displays.

**1.1 Font Family & Weight Tokens**

| Token Name | Value / Family | Usage Scope |
| :---- | :---- | :---- |
| **\--font-family-primary** | 'Kalpurush', sans-serif | Default UI copy, headings, navigation, forms, and editorial text |
| **\--font-family-display** | 'Kalpurush', sans-serif | Hero titles, section headers, and high-impact callouts |
| **\--font-family-mono** | 'Kalpurush', monospace | Token identifiers, codes, reference numbers, and aligned metrics |
| **\--font-weight-regular** | 400 (Regular) | Body paragraphs, descriptions, and secondary labels |
| **\--font-weight-medium** | 500 (Medium) | Subtitles, active tab labels, and table headers |
| **\--font-weight-semibold** | 600 (SemiBold) | Buttons, badges, card titles, and form field labels |
| **\--font-weight-bold** | 700 (Bold) | Page headings, display titles, and primary emphasis |

**1.2 Type Scale, Line Height & Tracking Tokens**

| Token Prefix | Font Size | Line Height | Font / Weight | Role |
| :---- | :---- | :---- | :---- | :---- |
| **\--text-display-lg** | 28 pt (37 px) | 1.25 (35 pt) | Kalpurush / Bold | Landing banners and primary title blocks |
| **\--text-h1** | 22 pt (29 px) | 1.30 (28.6 pt) | Kalpurush / Bold | Top-level view or document headings |
| **\--text-h2** | 17 pt (23 px) | 1.32 (22.4 pt) | Kalpurush / Bold | Major section headings |
| **\--text-h3** | 14 pt (19 px) | 1.35 (18.9 pt) | Kalpurush / SemiBold | Sub-sections, card headers, and panels |
| **\--text-body-lg** | 12 pt (16 px) | 1.45 (17.4 pt) | Kalpurush / Regular | Lead paragraphs and long-form reading |
| **\--text-body-md** | 10.5 pt (14 px) | 1.45 (15.2 pt) | Kalpurush / Regular | Standard UI copy, tables, and lists |
| **\--text-body-sm** | 9.5 pt (13 px) | 1.40 (13.3 pt) | Kalpurush / Medium | Helper text, captions, and metadata |
| **\--text-caption** | 8.5 pt (11 px) | 1.35 (11.5 pt) | Kalpurush / Medium | Timestamps, micro-labels, and footers |

**02  Color Tokens**

Color tokens separate semantic intent from hex values so themes can evolve without breaking component contracts. Text and surface pairs are selected to maintain strong contrast for Kalpurush strokes.

**2.1 Brand & Accent Tokens**

| Token Name | Hex Value | Semantic Role |
| :---- | :---- | :---- |
| **\--color-brand-primary** | **■** \#134E4A | Primary actions, active states, and structural anchors |
| **\--color-brand-primary-hover** | **■** \#0F3D3A | Hover and pressed states for primary controls |
| **\--color-brand-primary-subtle** | **■** \#F0FDFA | Tinted surfaces, highlight rows, and pill backgrounds |
| **\--color-accent-warm** | **■** \#B45309 | Secondary highlights, key markers, and callout accents |
| **\--color-accent-warm-subtle** | **■** \#FFFBEB | Warm notice and advisory surface tint |

**2.2 Neutral Surface, Text & Border Tokens**

| Token Name | Hex Value | Semantic Role |
| :---- | :---- | :---- |
| **\--color-surface-page** | **■** \#FFFFFF | Primary page and modal background |
| **\--color-surface-subtle** | **■** \#F8FAFC | Alternating table rows, sidebars, and recessed cards |
| **\--color-surface-muted** | **■** \#F1F5F9 | Disabled controls and secondary container fills |
| **\--color-text-primary** | **■** \#1E293B | High-contrast primary text for Kalpurush copy |
| **\--color-text-secondary** | **■** \#475569 | Supporting descriptions, labels, and secondary metadata |
| **\--color-text-muted** | **■** \#64748B | Placeholders, hints, and non-critical annotations |
| **\--color-border-default** | **■** \#CBD5E1 | Standard dividers, table rules, and input outlines |
| **\--color-border-strong** | **■** \#94A3B8 | Focused or emphasized structural borders |

**2.3 Semantic Feedback Tokens**

| Token Name | Hex Value | Semantic Role |
| :---- | :---- | :---- |
| **\--color-status-success** | **■** \#15803D | Confirmation messages, completed states, and valid badges |
| **\--color-status-warning** | **■** \#B45309 | Cautionary alerts and pending review states |
| **\--color-status-danger** | **■** \#B91C1C | Error states, destructive actions, and validation failures |
| **\--color-status-info** | **■** \#0369A1 | Informational banners and neutral status indicators |

**03  Spacing, Layout & Corner Radius Tokens**

Consistent spatial tokens keep padding, gaps, and container radii predictable across cards, forms, and data tables.

**3.1 Spacing Scale (4 pt Base Unit)**

| Token Name | Value | Typical Application |
| :---- | :---- | :---- |
| **\--space-1** | 4 pt (4 px) | Tight icon-to-label gap and compact badge padding |
| **\--space-2** | 8 pt (8 px) | Inline element spacing and compact form row gaps |
| **\--space-3** | 12 pt (16 px) | Standard internal padding for buttons, inputs, and list items |
| **\--space-4** | 16 pt (21 px) | Default card padding and stacked element spacing |
| **\--space-6** | 24 pt (32 px) | Section breaks and container gutters |
| **\--space-8** | 32 pt (43 px) | Major layout divisions and page-level margins |

**3.2 Border Radius & Elevation Tokens**

| Token Name | Value | Usage Guidance |
| :---- | :---- | :---- |
| **\--radius-none** | 0 pt | Sharp rectangular grids, full-bleed rules, and flat bars |
| **\--radius-sm** | 3 pt | Chips, tags, checkboxes, and compact inputs |
| **\--radius-md** | 6 pt | Standard buttons, text fields, and small cards |
| **\--radius-lg** | 10 pt | Feature cards, dialogs, and summary containers |
| **\--radius-full** | 9999 pt | Pill badges and circular avatars |
| **\--shadow-sm** | 0 1px 2px rgba(15, 23, 42, 0.06) | Subtle lift for cards and sticky toolbars |
| **\--shadow-md** | 0 4px 12px rgba(15, 23, 42, 0.10) | Dropdown menus, popovers, and floating panels |

**04  Token Governance & Implementation Notes**

**▪  Prefer Semantic Over Raw Values:** Use semantic tokens (such as \--color-text-primary or \--space-4) in components rather than hardcoding hex colors or arbitrary spacing numbers.

**▪  Verify Kalpurush Rendering:** Test new UI components with Kalpurush in both regular and bold weights to ensure ascenders, matras, and diacritics have sufficient clearance.

**▪  Version Changes Deliberately:** Deprecate existing token names with a clear migration note before removing them so downstream teams are never caught off guard.