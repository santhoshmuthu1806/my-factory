# Frontend Skill

## Purpose

The frontend skill provides the standards for building and verifying frontend
features. It is optional for backend-only work and mandatory when the BA Agent
marks frontend work as required.

## Activation

Apply this skill when the change involves:

- User interface components or pages
- HTML, CSS, or frontend styling
- Browser interaction or client-side state
- Responsive layouts
- Accessibility behavior
- Frontend assets or build configuration

## Implementation Standards

- Reuse existing components, design tokens, and layout patterns.
- Keep behavior consistent with the rest of the application.
- Use semantic HTML and appropriate labels and roles.
- Make interactive controls keyboard accessible.
- Preserve visible and programmatic focus states.
- Provide clear text for errors, status changes, and empty states.
- Support small and large viewports without clipping or layout overflow.
- Do not introduce unreadable contrast, motion that cannot be paused or
  reduced, or inaccessible custom controls.
- Keep loading, success, failure, and empty states predictable.

## Validation Checklist

- [ ] Acceptance criteria are implemented.
- [ ] No console errors or unresolved UI warnings are introduced.
- [ ] Primary flows work with keyboard and pointer input.
- [ ] Layout and interactions work at representative mobile and desktop sizes.
- [ ] Labels, headings, focus order, and assistive text are usable.
- [ ] Responsive and interactive styles do not regress existing views.
- [ ] Relevant component or end-to-end tests pass.

## Developer and Tester Handoff

The Developer Agent must note whether this skill was applied and summarize
frontend changes. The Tester Agent must verify the checklist and report evidence
for responsive behavior and accessibility.
