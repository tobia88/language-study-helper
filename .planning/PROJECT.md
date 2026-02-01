# Language Study Helper

## What This Is

A vocabulary capture and context-building app for language learners. When you encounter an unknown word or phrase, input it and get AI-generated content: meaning, memorization tips in your native language (Chinese), and 5 example sentences that reuse your previously learned vocabulary. Words are interconnected — tap any bolded word in a sentence to see its card.

## Core Value

**Vocabulary builds on itself** — every new word you learn gets woven into future examples, creating a web of interconnected context that reinforces retention.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] Cross-platform support (PC, web, Android/iOS via React Native)
- [ ] Language selection for input (English, Malay, Japanese)
- [ ] Word/phrase input with immediate AI generation
- [ ] AI-generated cards with: meaning, memorization tips (in Chinese), 5 example sentences with Chinese translations
- [ ] Example sentences reuse previously learned vocabulary
- [ ] Bolded learning words in sentences, clickable
- [ ] Bottom sheet preview when tapping bolded words
- [ ] Cards display all sentences that quote the word (bidirectional linking)
- [ ] 3-level mastery system (hard/good/easy)
- [ ] Easy-level words archived (excluded from future generation, but browsable)
- [ ] Vocabulary organized by language (tabs/sections)
- [ ] Local data storage
- [ ] User-provided API key for AI (OpenAI/Claude)

### Out of Scope

- Traditional flashcard review/spaced repetition — this is a capture and exploration tool, not Anki
- Cloud sync — deferred to future version
- Grammar lessons — focused on vocabulary
- Audio pronunciation — may add later
- Social features — personal learning tool

## Context

**User profile:**
- Native language: Chinese
- Learning: English, Malay, Japanese
- Usage pattern: Both quick capture (see unknown word → add it) and dedicated study sessions

**Design direction:**
- Minimal & clean aesthetic (Mochi/Notion style)
- System-follows light/dark mode
- Input field ready on app open (fast capture is priority)
- Compact cards that expand for full details
- Bottom sheet for linked word previews

**Technical approach:**
- React Native for mobile (iOS/Android)
- Web version (shared logic)
- Local storage (future: cloud sync)
- User brings own API key (OpenAI or Claude)
- AI generates all card content on-demand

## Constraints

- **Storage**: Local-first — no backend infrastructure for v1
- **AI Cost**: User-provided API keys — no server-side AI costs
- **Platform**: Must work on PC, web, and mobile from single codebase where possible

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| React Native + Web | Native mobile feel + code sharing with web | — Pending |
| User-provided API keys | No server costs, user controls AI provider | — Pending |
| Local storage first | Simpler architecture, privacy-friendly | — Pending |
| AI-generated content (not dictionary lookup) | Enables smart example generation with vocabulary reuse | — Pending |
| Skip traditional SRS review | Core value is context-building, not memorization drilling | — Pending |

---
*Last updated: 2026-02-01 after initialization*
