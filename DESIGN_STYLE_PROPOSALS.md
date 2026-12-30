# MeetFlow design direction

**Status:** Coastal teal selected by the user. The accompanying dark palette and other styling details are proposals awaiting review.

[View the light and dark design](design-exploration/more-colors.html). The preview is a static illustration of a meeting-review screen; use its Light and Dark buttons to compare appearances.

## Color palette

Coastal teal combines neutral surfaces with a restrained teal accent. Keep most of the interface neutral and reserve the accent for primary actions, links, selected navigation and other meaningful cues.

| Role | Light | Dark (proposed) | Example use |
|---|---|---|---|
| Page background | `#F0F5F4` | `#151E1E` | Canvas behind meeting content |
| Surface | `#FFFFFF` | `#202C2B` | Review card and transcript panel |
| Primary text | `#1E302E` | `#EEF5F3` | Meeting title and action text |
| Secondary text | `#536A66` | `#B5C9C4` | Date, duration and speaker metadata |
| Border | `#D2E0DD` | `#405451` | Card outlines and dividers |
| Accent | `#15665F` | `#75C9BA` | Primary action and links |
| Accent tint | `#E2F0ED` | `#304A46` | Selected navigation background |
| Primary button text | `#FFFFFF` | `#142B28` | Label on the filled accent button |

Example: a **Product planning** page has a neutral canvas, outlined review and transcript panels, and a single teal **Approve action** button. In dark mode the background and cards become deep charcoal-teal, while a lighter teal keeps the primary action visible.

Status labels must communicate meaning without color alone: for example, **Needs review**, **Done**, or **Processing failed**. Success, warning and error colors still need selection and contrast verification. Verify all text, borders, focus indicators and interactive states against the WCAG 2.2 AA target during implementation; these proposed values have not been formally verified.

## Typography and component styling

Typography, sizes, spacing, corners, controls, motion and the behavior for selecting light or dark appearance remain open for user confirmation. The preview uses system fonts and illustrative styling; it does not establish those choices as final.

The web interface must support the eventual selected UI languages and an English fallback. Meeting transcripts and AI-generated meeting content remain English-only in the MVP.
