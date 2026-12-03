# UI/UX, DESIGN SYSTEM & LOCALIZATION

## Design goal
Modern professional business software: efficient like Office-style desktop workflows, but cleaner and easier to learn than legacy accounting applications.

## Visual direction
- Desktop-first responsive web app.
- Clear sidebar navigation with expandable groups.
- Top bar with global search, notifications, help, profile and company/branch context.
- Workspace with tabs or recent pages where useful.
- Consistent page headers, actions, breadcrumbs and status indicators.
- Professional tables with sorting, filtering, pagination, column visibility and export.
- Forms grouped into logical sections.
- Keyboard shortcuts for frequent accounting operations.
- Light and dark themes.
- restrained colors and minimal decorative animation.

## UX rules
- Optimize for data-entry speed and accuracy.
- Keep destructive actions clearly separated and confirmed.
- Show validation errors beside relevant fields.
- Preserve unsaved changes warnings.
- Display document status and audit information.
- Avoid unnecessary modal stacking.
- Make empty, loading, error and success states clear.
- Ensure accessibility and keyboard navigation.

## Localization
- Arabic: native RTL layout.
- Turkish and English: native LTR layout.
- Translate all interface strings through localization files; no hardcoded UI strings.
- Support locale-aware date, number and currency display.
- Store dates/timestamps consistently; display in configured timezone.
- Do not assume all Arabic users use the same country-specific tax or date settings.
- Test table alignment, icons, forms, navigation and mixed-language content in RTL.

## Design system deliverables
Before building many screens, define tokens for typography, spacing, colors, borders, radii, elevation, icons, buttons, inputs, tables, dialogs, badges and navigation.
