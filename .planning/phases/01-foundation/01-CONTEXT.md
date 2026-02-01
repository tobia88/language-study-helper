# Phase 1: Foundation - Context

**Gathered:** 2026-02-02
**Status:** Ready for planning

<domain>
## Phase Boundary

Web app scaffolding with API configuration and local storage. User can access a working web application, configure their AI provider API key, see light/dark mode respected, and have data persist between sessions. Navigation structure and word capture are separate phases.

</domain>

<decisions>
## Implementation Decisions

### Settings experience
- Gear icon in header — always visible, provides quick access
- Opens as modal/dialog overlay — lightweight, stays in context
- AI provider selection via dropdown with icons (OpenAI/Claude/Gemini logos)
- API key validation on save — test the key when user saves, show success/error feedback

### App shell & navigation
- Top header with sections — desktop-friendly navigation pattern
- Phase 1 shows only app name in header — minimal, sections added in later phases
- Gear icon for settings in header corner
- Main area shows welcome message + setup prompt before any words exist ("Configure your API key to get started")
- Content area centered with max-width constraint (~800-1000px) for comfortable reading

### Claude's Discretion
- Theme implementation details (CSS variables, system preference detection)
- Local storage schema and structure
- Exact modal styling and animations
- Error state designs for settings validation
- Specific max-width value and responsive breakpoints

</decisions>

<specifics>
## Specific Ideas

No specific requirements — open to standard approaches

</specifics>

<deferred>
## Deferred Ideas

None — discussion stayed within phase scope

</deferred>

---

*Phase: 01-foundation*
*Context gathered: 2026-02-02*
