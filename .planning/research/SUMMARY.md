# Project Research Summary

**Project:** Language Study Helper
**Domain:** Cross-platform vocabulary learning app with AI-generated content
**Researched:** 2026-02-01
**Confidence:** MEDIUM-HIGH

## Executive Summary

This project is a mobile-first vocabulary learning application targeting Chinese native speakers learning English, Malay, and Japanese. Research indicates the optimal approach is a local-first architecture using React Native (Expo SDK 53+) with SQLite for data persistence and AI-powered content generation through user-provided API keys (OpenAI/Claude). The core differentiator is an AI-powered word interconnection system where new vocabulary examples reuse previously learned words, creating a reinforcing web of context rather than isolated flashcards.

The recommended technical approach emphasizes simplicity and validation speed: start with Expo's managed workflow, expo-sqlite with Drizzle ORM for local storage, Zustand for state management, and NativeWind for styling. The architecture follows a clean service layer pattern with repository abstraction, enabling future cloud sync without breaking local-first foundations. Critical early decisions include proper CJK font configuration, secure API key storage (expo-secure-store, not AsyncStorage), and designing the data model with offline-first sync in mind from day one.

Key risks center on AI content quality (hallucinations in generated sentences), CJK rendering issues (Han unification causing Japanese text to look "Chinese"), and the complexity of implementing vocabulary reuse effectively. Mitigation strategies include treating all AI content as "suggested" with user flagging mechanisms, explicit language-specific font configuration, and phased delivery where basic vocabulary capture precedes advanced interconnection features. The research strongly suggests avoiding traditional SRS-heavy features initially, focusing instead on the capture-and-explore mental model that differentiates this app from Anki.

## Key Findings

### Recommended Stack

Modern React Native ecosystem (2026) has converged on Expo as the standard for new projects. Expo SDK 53 includes React Native 0.79 with stable New Architecture (Fabric/TurboModules), React 19, and default Hermes engine providing 40% faster cold starts. For this vocabulary app, expo-sqlite with Drizzle ORM provides the optimal balance of type safety and performance for local-first data storage.

**Core technologies:**
- **Expo SDK 53+**: React Native framework with managed workflow — 95% of new RN projects should use Expo; handles native configuration complexity
- **expo-sqlite + Drizzle ORM**: Local relational database with type-safe queries — perfect for vocabulary data with word-sentence relationships; supports live queries and migrations
- **Zustand**: Minimal state management — 40% of new projects use it; ideal for app-level state without Redux boilerplate
- **TanStack Query**: Server/async state — handles AI API caching, loading states, and error handling cleanly
- **NativeWind v5**: Tailwind CSS for React Native — utility-first styling enabling Mochi-like minimalist aesthetics
- **@anthropic-ai/sdk + openai**: Official AI provider SDKs — user-provided keys for content generation
- **expo-secure-store**: Secure credential storage — uses iOS Keychain/Android Keystore; critical for API keys (never AsyncStorage/MMKV)

**Critical version constraints:**
- TypeScript 5.5+ required (Zod strict mode)
- react-native-mmkv 4.x requires New Architecture (included in Expo SDK 53)
- NativeWind v5 requires react-native-reanimated 3.x for animations

### Expected Features

Research into vocabulary learning apps reveals a clear divide between table stakes (users expect these to exist) and differentiators (competitive advantages). Missing table stakes makes the product feel incomplete; differentiators create user preference.

**Must have (table stakes):**
- Word definitions with pronunciation — every vocab app has this; TTS APIs widely available
- Example sentences showing usage context — research shows 17+ exposures needed for mastery
- Basic spaced repetition scheduling — users expect "the algorithm" even if not our focus
- Progress tracking (words learned, mastery levels) — motivation driver
- Offline mode for core study features — users study during commute
- Search within saved vocabulary — must include definitions, not just word forms
- Mastery/confidence levels (3-5 levels) — affects review scheduling

**Should have (competitive advantages):**
- **AI-generated contextual cards** — eliminates tedious manual card creation (core differentiator vs. Anki)
- **Word interconnection through shared sentences** — learned words appear in new examples; creates reinforcement web (unique approach)
- **Fast capture (input ready on open)** — minimal friction; no navigation required
- **Compact cards with expand-for-details** — progressive disclosure reduces cognitive load
- **Bottom sheet preview for linked words** — explore without losing context
- **Language-specific study tips for Chinese learners** — addresses common mistakes, false friends

**Defer (v2+):**
- Knowledge map/word network visualization — HIGH complexity, nice-to-have
- Browser extension for web capture — separate development track, not mobile-first
- Real media context (movie/news examples) — content licensing complexity
- Social features (sharing, leaderboards) — adds complexity, personal vocab is intimate

**Anti-features (explicitly avoid):**
- Traditional SRS review sessions — conflicts with capture-and-explore focus; users have Anki for this
- Aggressive gamification — Duolingo-style points shift focus to game-playing over learning
- Comprehensive grammar lessons — scope creep; stay focused on vocabulary
- Complex customization (card templates) — increases friction; opinionated defaults work better

### Architecture Approach

The architecture follows a layered service pattern optimized for local-first operation with future cloud sync capability. SQLite serves as single source of truth, with a repository layer abstracting database operations, service layer coordinating business logic, and Zustand stores managing UI state. The critical architectural insight is treating vocabulary as a bidirectional graph: words link to sentences, sentences link back to words they contain, enabling "click any word to preview" and "show all sentences using this word" without complex queries.

**Major components:**
1. **Data Layer (expo-sqlite)** — Normalized schema with `words`, `sentences`, and `word_sentences` junction table; `reviews` table tracks SRS state separately for efficient querying
2. **Repository Pattern** — WordRepository, SentenceRepository, ReviewRepository abstract SQL operations; enables database migration flexibility and testing
3. **Service Layer** — VocabularyService coordinates word creation + AI generation + sentence linking; AIService handles LLM orchestration with retry logic; ReviewService implements FSRS algorithm
4. **State Management** — Separate Zustand stores per domain (wordStore, sentenceStore, reviewStore); avoids one giant store for better performance
5. **Presentation Layer** — Expo Router for file-based navigation; feature-based component organization (vocabulary/, ai/, review/)

**Key architectural patterns:**
- **Offline-first with sync-ready design:** All operations work locally; data model includes timestamps and device IDs for future conflict-free merge
- **AI orchestration layer:** Centralized LLM interaction with prompt versioning, response validation (Zod schemas), exponential backoff retry
- **Repository abstraction:** Services never write raw SQL; enables swapping storage backend or adding caching layer
- **Bidirectional word-sentence linking:** Junction table with `word_position` field enables both "words in this sentence" and "sentences using this word" queries

**Build order implications (from architecture dependencies):**
1. Database schema + repositories (foundation)
2. Basic CRUD without AI (enables testing)
3. AI integration for content generation
4. Review system with SRS algorithm
5. Polish features (clickable words, popups)

### Critical Pitfalls

Research identified seven critical pitfalls specific to vocabulary learning apps, three of which require architectural decisions in Phase 1.

1. **AI-Generated Content Hallucination** — LLMs confidently produce grammatical errors, wrong word usage, or fabricated vocabulary; especially problematic for Japanese (incorrect kanji readings, wrong particles). **Avoid by:** Treating all AI content as "suggested" with user flagging mechanism; never present as authoritative; store user corrections in override database; for Japanese, require furigana output.

2. **CJK Font and Unicode Display Errors (Han Unification)** — Japanese kanji render using Chinese font glyphs due to Unicode's Han unification; character for "bone" (骨) has different strokes in Japanese vs. Chinese but same codepoint. **Avoid by:** Explicitly setting `lang="ja"` for Japanese text, `lang="zh-Hans"` for Chinese UI; using Noto Sans CJK JP for Japanese, Noto Sans CJK SC for Chinese; creating language-aware Text components; testing with native speakers (Phase 1 requirement).

3. **Spaced Repetition Algorithm Misconfiguration** — SM-2 with fixed parameters creates "review debt" after breaks; hundreds of cards become due simultaneously, discouraging users. **Avoid by:** Using FSRS instead of SM-2 (20-30% more efficient); implementing "catch-up mode" that spreads overdue reviews; allowing vacation mode that pauses scheduling without debt.

4. **Offline-First Sync Conflicts** — "Last write wins" strategy causes data loss for multi-device users; review history ordering dependencies make merge complex. **Avoid by:** Designing data model with CRDT-like merge semantics; including timestamps and device IDs on all operations; implementing review log (not current state) so sync merges logs; showing conflicts to users for resolution (Phase 1 data model decision).

5. **User API Key Security Exposure** — Keys stored in AsyncStorage are exposed through backups, logs, or screenshots; compromised keys run up bills. **Avoid by:** Using expo-secure-store (Keychain/Keystore), never AsyncStorage; sanitizing all logs to exclude keys; showing only last 4 characters in UI; validating keys on entry with test API call (Phase 1 security requirement).

6. **Passive-Only Vocabulary Testing** — Testing only recognition (Japanese → English) but never production (English → Japanese) builds passive vocabulary users can't use in conversation. **Avoid by:** Implementing bidirectional cards from start; tracking recognition vs. production mastery separately; supporting multiple correct answers for production tests (Phase 2 card types decision).

7. **Cross-Platform UI/Storage Inconsistencies** — React Native Web abstraction isn't perfect; AsyncStorage is async while localStorage is sync, causing race conditions. **Avoid by:** Using `.native.js` and `.web.js` file extensions for platform-specific code; testing critical flows on iOS, Android, Web before each release; comprehensive cross-platform test suite (Phase 1 foundation decision).

## Implications for Roadmap

Based on research findings, the roadmap should prioritize validation of core value proposition (AI-generated vocabulary cards) before building complex interconnection features. The architecture research clearly indicates a foundation-first approach where data model and storage layer must support future sync capabilities from day one, even though sync is deferred to later phases.

### Phase 1: Foundation & AI-Powered Capture
**Rationale:** Validate core value proposition with minimal complexity. Research shows capture-first mental model is the key differentiator vs. Anki. Must establish correct architectural patterns (fonts, security, data model) that are painful to retrofit later.

**Delivers:**
- Word input screen with language selection (English only at launch)
- AI-generated cards (meaning, learning tips, 3 example sentences)
- Basic card display with expand/collapse
- Local SQLite storage with proper schema (supporting future sync)
- Secure API key management (expo-secure-store)
- CJK font infrastructure with correct language attributes

**Addresses (from FEATURES.md):**
- Fast word capture (P1: table stakes)
- AI card generation (P1: core differentiator)
- Basic card display (P1: table stakes)
- Local storage (P1: table stakes)

**Avoids (from PITFALLS.md):**
- AI hallucination: "AI-generated" label, user flagging mechanism
- CJK font errors: Proper font config from start (even though launching English-only)
- API key security: expo-secure-store, not AsyncStorage
- Sync conflicts: Data model with timestamps, device IDs for future CRDT-like merge

**Research flag:** Low need for additional research. Stack is well-documented, patterns are standard. Potential research need for AI prompt optimization if initial results are poor.

### Phase 2: Core Vocabulary Management
**Rationale:** After validating AI generation works, add essential vocabulary management features. Repository pattern from Phase 1 makes CRUD operations straightforward. Defer review system until sufficient vocabulary exists to make it useful.

**Delivers:**
- Vocabulary list with search
- 3-level mastery tracking (Hard/Good/Easy)
- Card editing (fix AI errors)
- Basic progress stats (words learned, mastery distribution)
- Duplicate word detection

**Addresses (from FEATURES.md):**
- Search (P1: table stakes)
- 3-level mastery (P1: table stakes)
- Progress tracking (P1: table stakes)

**Uses (from STACK.md):**
- Drizzle ORM for type-safe queries
- Zustand for vocabulary list state
- date-fns for timestamp handling

**Implements (from ARCHITECTURE.md):**
- WordRepository.search() with FTS5
- VocabularyService.updateMastery()
- wordStore with persistence

**Avoids (from PITFALLS.md):**
- Unbounded queries: Implement pagination from start (performance trap at 500+ cards)

**Research flag:** Low need. Standard CRUD patterns with well-documented Drizzle examples.

### Phase 3: Multi-Language Support
**Rationale:** After core works in English, add Japanese and Malay. CJK font infrastructure from Phase 1 enables this without architectural changes. Language-specific prompts and UI translations required.

**Delivers:**
- Language selection (English, Japanese, Malay)
- Language-aware AI prompts
- Japanese furigana support
- i18n for UI (Chinese interface, multiple target languages)
- Language-specific Text components with correct fonts

**Addresses (from FEATURES.md):**
- Multi-language support (P2: competitive advantage)
- Language-specific study tips (P2: differentiator for Chinese learners)

**Uses (from STACK.md):**
- i18next + react-i18next for UI translations
- expo-localization for device locale detection
- Zod schemas for validating language-specific AI responses

**Avoids (from PITFALLS.md):**
- CJK font errors: Font infrastructure already in place from Phase 1
- AI hallucination: Language-specific validation; Japanese requires furigana in responses

**Research flag:** Medium need. Japanese text rendering and input methods (IME) may need specific research. Malay language resources are less abundant; may need validation with native speakers.

### Phase 4: Word Interconnection System
**Rationale:** Core differentiating feature. Requires robust vocabulary base from Phases 1-3 to be meaningful. Technically complex: AI must reference existing vocabulary, junction table must link multiple words per sentence.

**Delivers:**
- Sentence generation using previously learned vocabulary
- Bidirectional word-sentence links in database
- Clickable words in sentences
- Bottom sheet preview for linked words
- "Sentences using this word" view

**Addresses (from FEATURES.md):**
- Word interconnection through shared sentences (P2: core differentiator)
- Vocabulary reuse in examples (P2: competitive advantage)
- Bottom sheet preview (P2: good UX)

**Uses (from STACK.md):**
- @gorhom/bottom-sheet for previews
- TanStack Query for managing sentence fetching
- Drizzle for many-to-many relationship queries

**Implements (from ARCHITECTURE.md):**
- VocabularyService.linkReusedWords()
- AIService.generateSentences(existingWords)
- word_sentences junction table with word_position field

**Avoids (from PITFALLS.md):**
- Rebuilding links on load: Store word positions at creation time
- Giant JOIN queries: Fetch word first, lazy-load sentences

**Research flag:** High need. This is a novel feature without established patterns. Will need `/gsd:research-phase` for:
- AI prompt engineering to reliably reuse specific vocabulary
- Detecting which vocabulary words appear in AI-generated sentences
- UI/UX for clickable word interactions

### Phase 5: Review System
**Rationale:** Only valuable once users have accumulated vocabulary. FSRS algorithm research is complete; implementation is straightforward service layer logic.

**Delivers:**
- FSRS-based spaced repetition scheduling
- Review session UI
- Bidirectional testing (recognition and production)
- Vacation mode to prevent review debt
- Due items count and notification

**Addresses (from FEATURES.md):**
- Spaced repetition scheduling (P1: table stakes)
- Review session (deferred from Phase 1 to avoid "another Anki clone" perception)

**Uses (from STACK.md):**
- date-fns for interval calculations
- ReviewRepository for due items queries

**Implements (from ARCHITECTURE.md):**
- ReviewService.processAnswer() with FSRS algorithm
- reviewStore for session state

**Avoids (from PITFALLS.md):**
- Review debt after breaks: Implement catch-up mode from start
- Passive-only testing: Bidirectional cards in data model
- Fixed SM-2 parameters: Use FSRS, allow user retention rate tuning

**Research flag:** Low need. FSRS algorithm is well-documented in research. Standard service layer implementation.

### Phase 6: Cloud Sync & Polish
**Rationale:** After core features validated and local-first architecture proven, add cloud sync for multi-device access. Data model from Phase 1 supports this. Polish features improve UX but aren't essential for validation.

**Delivers:**
- User authentication (Clerk or Supabase Auth)
- Cloud sync with conflict resolution
- Multi-device access
- Export/import (Anki format compatibility)
- Offline mode with sync queue

**Addresses (from FEATURES.md):**
- Multi-device sync (P2: user expectation)
- Offline mode (P1: table stakes, enhanced with sync)

**Uses (from STACK.md):**
- Potentially PowerSync or custom sync layer
- expo-sqlite remains source of truth

**Avoids (from PITFALLS.md):**
- Sync conflicts: CRDT-like data model from Phase 1 enables merge
- Data loss: Review log approach allows replaying operations

**Research flag:** High need. Offline-first sync is complex. Will need `/gsd:research-phase` for:
- Sync service selection (PowerSync, ElectricSQL, custom)
- Conflict resolution strategies for vocabulary data
- Testing multi-device scenarios

### Phase Ordering Rationale

This phase structure is driven by three key insights from research:

1. **Validation before complexity:** Research on app failures emphasizes validating core value proposition fast. Phase 1 proves "AI-generated vocabulary cards work" without building interconnection system. Many projects fail by building complex features before validating basics.

2. **Architecture must support future features:** Pitfalls research shows sync conflicts and CJK rendering are painful to retrofit. Phase 1 establishes data model and font infrastructure that later phases depend on, even though those features (sync, Japanese) aren't delivered immediately.

3. **Dependencies dictate order:** Architecture research identified clear dependency graph. Database schema enables CRUD, CRUD enables AI integration, AI integration enables vocabulary reuse, vocabulary base makes review system useful. Building out of order creates rework.

### Research Flags

**Phases needing `/gsd:research-phase` during planning:**

- **Phase 4 (Word Interconnection):** Novel feature without established patterns. Need research on:
  - AI prompt engineering for vocabulary reuse
  - NLP techniques for detecting word usage in generated text
  - Bottom sheet interaction patterns for preview UX

- **Phase 6 (Cloud Sync):** Complex domain with multiple competing approaches. Need research on:
  - Sync service comparison (PowerSync vs. ElectricSQL vs. custom)
  - Conflict-free replicated data types (CRDTs) for vocabulary data
  - React Native offline-first libraries and patterns

**Phases with standard patterns (skip research-phase):**

- **Phase 1 (Foundation):** Well-documented Expo + SQLite + Drizzle patterns; official docs are comprehensive
- **Phase 2 (Vocabulary Management):** Standard CRUD operations with established ORM patterns
- **Phase 3 (Multi-Language):** i18next is well-documented; CJK rendering has known solutions
- **Phase 5 (Review System):** FSRS algorithm is specified; service layer implementation is straightforward

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | HIGH | Official Expo SDK 53 docs, npm package verification, ecosystem surveys confirm recommendations. All core technologies have verified 2026 compatibility. |
| Features | MEDIUM-HIGH | Multiple corroborating sources on table stakes features. Competitor analysis cross-referenced. MVP definition based on established patterns, but novel interconnection feature lacks validation. |
| Architecture | MEDIUM | Layered service pattern is proven, but specific implementation of vocabulary reuse graph is novel. SQLite + Drizzle patterns are well-documented. Offline-first sync approaches have multiple competing solutions (lower confidence). |
| Pitfalls | MEDIUM | CJK rendering and API key security are well-documented problems with known solutions. AI hallucination is active research area but mitigation strategies are established. Sync conflict resolution is complex domain with no single "right answer". |

**Overall confidence:** MEDIUM-HIGH

The recommended stack and core architecture patterns have high confidence based on official documentation and 2026 ecosystem verification. Feature prioritization is supported by competitor analysis and user expectation research. Lower confidence areas are the novel word interconnection system (no direct precedent) and cloud sync strategy (multiple competing approaches). These align with research flags for Phases 4 and 6.

### Gaps to Address

**AI prompt engineering for vocabulary reuse:**
Research confirms this is a valuable feature (multiple exposure research) but didn't find existing implementations. Will need experimentation during Phase 4 to determine if LLMs can reliably generate sentences using specific previously learned words. Fallback strategy: generate normal sentences and parse them for vocabulary matches (less elegant but achievable).

**Optimal spaced repetition algorithm parameters:**
FSRS research shows it's superior to SM-2, but individual user memory patterns vary significantly. Will need to validate default parameters during Phase 5 and potentially implement parameter tuning based on user performance data.

**Japanese furigana generation reliability:**
Research shows AI can output furigana, but reliability varies by model. Will need testing during Phase 3 to confirm OpenAI and Claude can consistently provide accurate readings. Fallback: use dedicated furigana API (kuroshiro library) as post-processing step.

**Multi-language UI text organization:**
i18next supports multiple target languages, but managing UI text when interface is Chinese while teaching English/Japanese/Malay creates complexity. Translation key structure needs careful planning in Phase 3 to avoid namespace collisions.

**Sync conflict resolution for review history:**
Review log approach (append-only) is theoretically sound, but edge cases (same card reviewed offline on two devices with different outcomes) need resolution strategy. Will need detailed conflict resolution design during Phase 6 research.

## Sources

### Primary (HIGH confidence)
- [Expo SDK 53 Documentation](https://docs.expo.dev/) — Official framework docs; verified SDK features, expo-router, expo-sqlite, expo-secure-store
- [Drizzle ORM - Expo SQLite](https://orm.drizzle.team/docs/connect-expo-sqlite) — Official integration guide
- [FSRS GitHub Repository](https://github.com/open-spaced-repetition/fsrs4anki/wiki) — Algorithm specification and research validation
- npm package verification for @anthropic-ai/sdk (v0.71.2), openai (v6.16.0), react-native-mmkv (v4.1.1), Zustand (v5.0.6)

### Secondary (MEDIUM confidence)
- [Why React Native Still Leads in 2026](https://adevs.com/blog/why-react-native-still-leads-cross-platform-development-in-2026/) — Market analysis and ecosystem trends
- [Best SQLite Solutions for React Native 2026](https://vibe.forem.com/eira-wexford/best-sqlite-solutions-for-react-native-app-development-in-2026-3b5l) — Database options comparison
- [Heylama: Guide to Vocabulary Flashcard Apps](https://www.heylama.com/blog/guide-to-vocabulary-flashcard-apps) — Feature analysis and user expectations
- [Building Offline-First React Native Apps (2026)](https://javascript.plainenglish.io/building-offline-first-react-native-apps-the-complete-guide-2026-68ff77c7bb06) — Architecture patterns
- [Your Code Displays Japanese Wrong](https://heistak.github.io/your-code-displays-japanese-wrong/) — CJK rendering pitfalls

### Tertiary (LOW confidence, needs validation)
- [Vocabulary Learning During Reading](https://pmc.ncbi.nlm.nih.gov/articles/PMC9285746/) — Multiple exposures research (validates word reuse concept)
- [Teaching Networks of Words](https://textproject.org/professional-development-vocabulary-instruction/teaching-networks-of-words) — Word connection pedagogy (theoretical backing for interconnection feature)
- [WordSage GitHub Example](https://github.com/nz-m/WordSage) — Sample vocabulary app structure (reference implementation, not authoritative)

---
*Research completed: 2026-02-01*
*Ready for roadmap: yes*
