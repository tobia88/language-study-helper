# Requirements: Language Study Helper

**Defined:** 2026-02-02
**Core Value:** Vocabulary builds on itself - every new word you learn gets woven into future examples, creating a web of interconnected context that reinforces retention.

## v1 Requirements

Requirements for initial release. Each maps to roadmap phases.

### Word Capture

- [ ] **CAPT-01**: User can input a word or phrase to learn
- [ ] **CAPT-02**: User can select target language (English, Malay, Japanese)
- [ ] **CAPT-03**: AI generates meaning/definition in Chinese
- [ ] **CAPT-04**: AI generates memorization tips in Chinese
- [ ] **CAPT-05**: AI generates 5 example sentences with Chinese translations
- [ ] **CAPT-06**: AI-generated examples include previously learned vocabulary when possible
- [ ] **CAPT-07**: User sees loading indicator during AI generation

### Word Display

- [ ] **DISP-01**: User can view word card with meaning, tips, and examples
- [ ] **DISP-02**: Word cards show compact view by default, expandable for full details
- [ ] **DISP-03**: User can browse vocabulary organized by language (tabs/sections)
- [ ] **DISP-04**: Learning words in example sentences are bolded

### Word Interconnection

- [ ] **LINK-01**: User can tap bolded word in sentence to see bottom sheet preview
- [ ] **LINK-02**: Bottom sheet shows quick card preview, tappable to navigate to full card
- [ ] **LINK-03**: Each word card displays all sentences that contain that word (bidirectional)
- [ ] **LINK-04**: User can explore vocabulary by clicking through connected words

### Mastery

- [ ] **MAST-01**: User can rate word mastery as hard, good, or easy
- [ ] **MAST-02**: Easy-rated words are archived (excluded from future AI generation)
- [ ] **MAST-03**: User can browse archived/mastered words
- [ ] **MAST-04**: User can see progress stats (total words, per language, mastery breakdown)

### Platform

- [ ] **PLAT-01**: App runs as web application accessible from browser
- [ ] **PLAT-02**: User can configure AI provider API key (OpenAI, Claude, or Gemini)
- [ ] **PLAT-03**: App follows system light/dark mode preference
- [ ] **PLAT-04**: User data stored locally in browser (IndexedDB/localStorage)

## v2 Requirements

Deferred to future release. Tracked but not in current roadmap.

### Mobile

- **MOBL-01**: App available as iOS app
- **MOBL-02**: App available as Android app
- **MOBL-03**: Data syncs between web and mobile versions

### Search & Filter

- **SRCH-01**: User can search vocabulary by text
- **SRCH-02**: User can filter by mastery level
- **SRCH-03**: User can filter by date added

### Cloud Sync

- **SYNC-01**: User can create account
- **SYNC-02**: User data syncs across devices
- **SYNC-03**: Offline changes sync when back online

### Enhanced Features

- **ENHC-01**: Audio pronunciation for words
- **ENHC-02**: User can edit AI-generated content
- **ENHC-03**: User can add custom notes to words
- **ENHC-04**: Export vocabulary as CSV/Anki format

## Out of Scope

Explicitly excluded. Documented to prevent scope creep.

| Feature | Reason |
|---------|--------|
| Traditional SRS review sessions | App is capture/exploration focused, not review drilling |
| Spaced repetition scheduling | Deferred - simple mastery is enough for v1 |
| Gamification (XP, streaks, achievements) | Dilutes focused capture experience |
| Social features (sharing, leaderboards) | Personal learning tool |
| Grammar lessons | Focused on vocabulary only |
| Pre-made vocabulary decks | User-driven capture is core value |
| Dictionary lookup (non-AI) | AI generation is the differentiator |

## Traceability

Which phases cover which requirements. Updated during roadmap creation.

| Requirement | Phase | Status |
|-------------|-------|--------|
| CAPT-01 | Phase 2 | Pending |
| CAPT-02 | Phase 2 | Pending |
| CAPT-03 | Phase 2 | Pending |
| CAPT-04 | Phase 2 | Pending |
| CAPT-05 | Phase 2 | Pending |
| CAPT-06 | Phase 2 | Pending |
| CAPT-07 | Phase 2 | Pending |
| DISP-01 | Phase 3 | Pending |
| DISP-02 | Phase 3 | Pending |
| DISP-03 | Phase 3 | Pending |
| DISP-04 | Phase 3 | Pending |
| LINK-01 | Phase 4 | Pending |
| LINK-02 | Phase 4 | Pending |
| LINK-03 | Phase 4 | Pending |
| LINK-04 | Phase 4 | Pending |
| MAST-01 | Phase 5 | Pending |
| MAST-02 | Phase 5 | Pending |
| MAST-03 | Phase 5 | Pending |
| MAST-04 | Phase 5 | Pending |
| PLAT-01 | Phase 1 | Pending |
| PLAT-02 | Phase 1 | Pending |
| PLAT-03 | Phase 1 | Pending |
| PLAT-04 | Phase 1 | Pending |

**Coverage:**
- v1 requirements: 23 total
- Mapped to phases: 23
- Unmapped: 0

---
*Requirements defined: 2026-02-02*
*Last updated: 2026-02-02 after roadmap creation*
