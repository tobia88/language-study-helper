# Roadmap: Language Study Helper

## Overview

This roadmap delivers a web-based vocabulary learning application where AI-generated content reinforces learning through vocabulary interconnection. We start with platform foundation (Phase 1), add AI-powered word capture (Phase 2), build card display and organization (Phase 3), implement the core differentiator of word interconnection (Phase 4), and complete with mastery tracking (Phase 5). Each phase delivers testable user value.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3, 4, 5): Planned milestone work
- Decimal phases (e.g., 2.1): Urgent insertions (marked with INSERTED)

- [ ] **Phase 1: Foundation** - Web app scaffolding with API configuration and local storage
- [ ] **Phase 2: Word Capture** - AI-powered vocabulary input and card generation
- [ ] **Phase 3: Word Display** - Card viewing, organization, and language tabs
- [ ] **Phase 4: Word Interconnection** - Clickable words, bottom sheet, bidirectional linking
- [ ] **Phase 5: Mastery** - Rating system, archiving, and progress tracking

## Phase Details

### Phase 1: Foundation
**Goal**: User can access a working web application with essential infrastructure configured
**Depends on**: Nothing (first phase)
**Requirements**: PLAT-01, PLAT-02, PLAT-03, PLAT-04
**Success Criteria** (what must be TRUE):
  1. User can open the app in a web browser and see a functional interface
  2. User can configure their AI provider API key (OpenAI, Claude, or Gemini) in settings
  3. App respects system light/dark mode preference
  4. User data persists in browser storage between sessions
**Plans**: TBD

Plans:
- [ ] 01-01: Project scaffolding and core infrastructure
- [ ] 01-02: Settings and API key configuration

### Phase 2: Word Capture
**Goal**: User can input vocabulary and receive AI-generated learning content
**Depends on**: Phase 1
**Requirements**: CAPT-01, CAPT-02, CAPT-03, CAPT-04, CAPT-05, CAPT-06, CAPT-07
**Success Criteria** (what must be TRUE):
  1. User can input a word or phrase and select target language (English, Malay, Japanese)
  2. AI generates meaning and memorization tips in Chinese
  3. AI generates 5 example sentences with Chinese translations
  4. When vocabulary exists, new examples include previously learned words when contextually appropriate
  5. User sees loading feedback during AI generation
**Plans**: TBD

Plans:
- [ ] 02-01: Word input interface and language selection
- [ ] 02-02: AI integration and card generation
- [ ] 02-03: Vocabulary reuse in generated examples

### Phase 3: Word Display
**Goal**: User can browse and explore their vocabulary collection
**Depends on**: Phase 2
**Requirements**: DISP-01, DISP-02, DISP-03, DISP-04
**Success Criteria** (what must be TRUE):
  1. User can view complete word cards with meaning, tips, and examples
  2. Cards show compact view by default and expand to reveal full details
  3. User can browse vocabulary organized by language (tabs or sections)
  4. Learning words within example sentences are visually bolded
**Plans**: TBD

Plans:
- [ ] 03-01: Card display with compact/expand views
- [ ] 03-02: Vocabulary list and language organization

### Phase 4: Word Interconnection
**Goal**: User can navigate between connected words through an interconnected vocabulary web
**Depends on**: Phase 3
**Requirements**: LINK-01, LINK-02, LINK-03, LINK-04
**Success Criteria** (what must be TRUE):
  1. User can tap any bolded word in a sentence to see a bottom sheet preview
  2. Bottom sheet shows quick card preview and is tappable to navigate to full card
  3. Each word card displays all sentences that contain that word (bidirectional)
  4. User can explore vocabulary by clicking through connected words
**Plans**: TBD

Plans:
- [ ] 04-01: Bottom sheet word preview
- [ ] 04-02: Bidirectional linking and sentence collection

### Phase 5: Mastery
**Goal**: User can track and manage vocabulary mastery progression
**Depends on**: Phase 4
**Requirements**: MAST-01, MAST-02, MAST-03, MAST-04
**Success Criteria** (what must be TRUE):
  1. User can rate word mastery as hard, good, or easy
  2. Easy-rated words are archived and excluded from future AI generation
  3. User can browse archived/mastered words separately
  4. User can view progress stats (total words, per language, mastery breakdown)
**Plans**: TBD

Plans:
- [ ] 05-01: Mastery rating system
- [ ] 05-02: Archiving and progress stats

## Progress

**Execution Order:**
Phases execute in numeric order: 1 -> 2 -> 3 -> 4 -> 5

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Foundation | 0/2 | Not started | - |
| 2. Word Capture | 0/3 | Not started | - |
| 3. Word Display | 0/2 | Not started | - |
| 4. Word Interconnection | 0/2 | Not started | - |
| 5. Mastery | 0/2 | Not started | - |

---
*Roadmap created: 2026-02-02*
*Last updated: 2026-02-02*
