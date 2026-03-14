# Gantt Schedule Page - Implementation Plan

## Current State
- The app (`scorecard-app-v1.1.py`) is a single-file Streamlit app with no Gantt/Schedule page
- The `deliverables` table has `planned_date` but no `start_date` or `end_date` fields
- We need to build the Gantt schedule page from scratch

## Issues to Fix (from your feedback)

### 1. Build the Gantt Schedule Page
Add a new `page_schedule()` function with a left-side task table + right-side Gantt bar chart rendered as a single unified view.

### 2. Remove "code thing" / Clean Up
- Remove the `wbs_code` column from the schedule view (keep it in deliverables page only) or any other clutter
- Keep the schedule view clean: task name, discipline, dates, status, % complete

### 3. Drag Reorder / Sort by Start Date
**Option A (Recommended):** Sort by start date within discipline subgroups automatically
**Option B:** Add a `display_order` column and use `streamlit-sortables` for drag reorder (heavier dependency)
- Start with Option A since it solves the core need with no extra dependencies

### 4. Fix Scrolling - Single Unified Scroll
- Render the entire schedule (table + Gantt bars) as one HTML component using `st.components.v1.html()`
- This gives us full control over scroll behavior - one horizontal scrollbar for everything
- The left task columns stay fixed (sticky) while the timeline scrolls horizontally
- No separate Plotly chart with its own scroll container

### 5. Fix "Today" Red Line
- Render the today line only within the visible date range (project start to project end + small buffer)
- Don't extend it to infinity which makes the chart absurdly wide

### 6. Sticky Header
- Use CSS `position: sticky; top: 0` on the header row
- The HTML component approach in #4 makes this straightforward

### 7. Resizable & Hideable Columns + Compact Layout
- Use CSS `resize: horizontal` on column headers for drag-to-resize
- Add a multi-select at the top to choose which columns to show/hide
- Default to compact column widths (tight padding, smaller font)

## DB Schema Changes
Add to deliverables table:
- `start_date TEXT` - task start date
- `end_date TEXT` - task end date
- `display_order INTEGER` - for manual ordering (future)

## Implementation Order
1. DB migration (add columns)
2. Build the HTML/CSS/JS Gantt component (unified scroll, sticky header, compact columns)
3. Sort by start date within discipline groups
4. Today line scoped to project date range
5. Column visibility toggle
6. Wire it all up in a new `page_schedule()` and add to nav
