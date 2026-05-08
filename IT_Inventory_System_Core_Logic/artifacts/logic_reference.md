# IT Inventory System - Core Patterns

## Search Algorithm
- **Space-separated**: AND logic (all terms must match).
- **Dash-separated**: OR logic (one of terms must match).
- **PR- Protection**: Keep whole.
- **Priority**: Exact PC No > Substring Serial > Content.

## CUPS 2.2 Management
- **Operations**: Use `stop-printer` and `start-printer` for Pause/Resume.
- **Location Update**: Requires 3-step wizard simulation. Must use `OP`, `PRINTER_LOCATION`, `PRINTER_INFO` in uppercase and send `Continue` as button.

## UI UX
- **Search X**: Every search bar must have a `.clear-btn` triggering `app.clearSearch()`.
