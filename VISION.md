# VISION.md — To-Do App

## What Are We Building

A Kanban-based task management web app with a dark, minimal aesthetic. Built with React + TypeScript + Tailwind CSS + Vite.

## Core Experience

The user lands on a Kanban board — three columns (To Do, In Progress, Done) — with task cards they can drag between columns, click to inspect in a slide-in detail panel, or switch to a flat list view. Settings allow profile and preference configuration.

## Screens

### 1. Kanban Board (main view)
- Fixed sidebar (60px) with nav icons for Board, List, Settings + Add Task button
- Topbar (70px) with page title, task count, search input, Add Task button
- 3 columns: **To Do**, **In Progress**, **Done** — each with a 2px color-coded header line and task count
- Task cards (`#0D0D0D` bg): title, description, priority tag, category tag, due date, subtask progress bar (3px), avatar
- Priority tag: HIGH = urgent red colors; category = primary purple colors
- Tags: 9px bold uppercase, 2px radius
- "Add Task" opens a modal form (input styles: `#0F0F0F` bg, `#1A1A1A` border, 4px radius)
- Drag and drop between columns — highlight drop target with `primary-transparent` border

### 2. Task Detail Panel (slide-in from right)
- 480px wide, slides in ~300ms ease from right edge
- Board behind dims to `opacity: 0.35` (~200ms transition) — not hidden, not blurred
- Left border: `1px solid #1A1A1A`
- Close: 28×28px button (`#151515` bg, `#555555` X icon) + click on dimmed board
- Status badge at top (same color system as column headers)
- Subtasks with checkboxes: checked = primary purple fill with dark check icon; unchecked = `#0D0D0D` fill + `#333` border
- Completed subtask: strikethrough + `#666666` text
- Progress bar: 6px height
- Metadata grid: tags, due date, priority, category, assignee

### 3. List View
- Table layout: header 40px, rows 52px, `1px solid #111` row separators
- Done rows: full row `opacity: 0.45`, title strikethrough, checkbox filled `#7C3AED`
- Row hover: `#0D0D0D` background (~100ms transition)
- Click row → opens Task Detail panel
- Same search/filter as Kanban

### 4. Settings Page
- Two-level nav: global sidebar + settings-specific left nav (220px, `#0A0A0A` bg, right border `#151515`)
- Nav sections: ACCOUNT (Profile, Security, Notifications) and PREFERENCES (Appearance, Board defaults, Integrations)
- Profile page: avatar (56px), display name, email, bio fields
- Appearance: toggle switches (ON = `#A78BFA`, OFF = `#222`; knob slides ~200ms), color swatches (28×28px, `xl` radius, focus ring: `0 0 0 2px #080808, 0 0 0 3.5px #A78BFA`)
- Danger zone: isolated red section at page bottom (border: `rgba(239,68,68,0.15)`, bg: `rgba(239,68,68,0.04)`)
- Delete button: ghost style (transparent bg, red border + text — NOT filled red)

## States to Implement

- **Loading skeleton:** Pulse-animated cards matching card dimensions, shown for ~1.5s on mount
- **Empty state:** Centered message + "Add your first task" CTA per column
- **Error state:** Red inline banner below topbar
- **Overdue dates:** Past due dates displayed in `urgent` red (`#EF4444`)
- **Search active:** Real-time filter as user types — no separate search page

## Design Tokens

### Colors
| Token | Value | Usage |
|-------|-------|-------|
| `bg-primary` | `#080808` | Page background |
| `bg-surface` | `#0C0C0C` | Sidebar |
| `bg-card` | `#0D0D0D` | Cards, detail panel |
| `bg-elevated` | `#0F0F0F` | Inputs, search |
| `primary` | `#A78BFA` | Buttons, active states, progress, tags |
| `primary-transparent` | `rgba(167,139,250,0.063)` | Active nav bg, tag bg |
| `primary-on` | `#080808` | Text on primary-colored bg |
| `done` | `#7C3AED` | Done column, checkboxes |
| `done-transparent` | `rgba(124,58,237,0.063)` | Done badges |
| `urgent` | `#EF4444` | HIGH priority, overdue, errors |
| `text-primary` | `#FFFFFF` | Headings |
| `text-secondary` | `#E5E5E5` | Card titles |
| `text-muted` | `#666666` | Descriptions, completed |
| `text-disabled` | `#444444` | Due dates, subtitles |
| `border-default` | `#1A1A1A` | Dividers, panel border |

### Typography
- Font: Inter (via @fontsource/inter or Google Fonts)
- Page heading: 22px/700, letter-spacing 0.5px
- Body: 13px/400
- Badge: 10px/700
- Tag: 9px/700, letter-spacing 0.3px

### Layout
- Sidebar: 60px fixed
- Task detail panel: 480px
- Topbar: 70px
- Settings nav: 220px
- Table row: 52px height

### Icons
- Library: `lucide-react`
- Sizes: 18px (sidebar), 14px (buttons), 13px (search), 11px (inline), 16px (settings nav)
- Stroke width: 2 standard, 2.5 buttons, 3 checkbox checks

## Tech Stack

- **React 18** + **TypeScript**
- **Tailwind CSS** (configured with design tokens above)
- **Vite** (host: `0.0.0.0`, allowedHosts: `clawdbot.tail0ed876.ts.net`)
- **lucide-react** for icons
- **@fontsource/inter** for typography
- **@hello-pangea/dnd** or **dnd-kit** for drag and drop

## Design Reference Files

Pixel-accurate HTML references live at:
```
/home/jarvis/.openclaw/agents/designer/workspace/todo-app/design/
```

- `pages/kanban-board.html` — open in browser for exact pixel reference
- `pages/task-detail.html`
- `pages/list-view.html`
- `pages/settings.html`
- `styles/theme.ts` — all design tokens
- `DESIGN-SPEC.md` — full spacing, typography, color reference
- `HANDOFF-NOTES.md` — interaction details, animation specs, missing states

**The design files are the source of truth. Match them pixel-for-pixel.**

## Success Criteria

- [ ] All 4 screens implemented and visually faithful to the pixel-accurate HTML references
- [ ] Drag and drop between Kanban columns working
- [ ] Task detail panel slides in/out with board dimming correctly
- [ ] Real-time search filtering tasks across both views
- [ ] Loading skeleton on initial mount
- [ ] Empty states per column
- [ ] Overdue date highlighting in red
- [ ] Task creation modal (matching settings input styles)
- [ ] App runs on Vite dev server at `clawdbot.tail0ed876.ts.net`
- [ ] TypeScript — no `any` types, strict mode enabled
