# Feature Research

**Domain:** Vocabulary Learning/Capture App (multilingual: English, Malay, Japanese for Chinese native speakers)
**Researched:** 2026-02-01
**Confidence:** MEDIUM-HIGH (WebSearch with multiple corroborating sources)

## Feature Landscape

### Table Stakes (Users Expect These)

Features users assume exist. Missing these = product feels incomplete.

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Word definitions with pronunciation | Every vocab app has this; users look up words to understand them | LOW | Text-to-speech APIs widely available; pronunciation critical for Japanese/Malay |
| Example sentences | Users need context to understand usage, not just definitions | MEDIUM | AI generation makes this easier; quality matters more than quantity |
| Spaced repetition scheduling | Research-backed, users expect smart review timing; "the algorithm" | MEDIUM | FSRS-5 or SM-2 algorithms are standard; intervals based on recall performance |
| Progress tracking | Users need to see mastery progress; motivation driver | LOW | Simple metrics: words learned, mastery levels, streak counts |
| Multi-device sync | Users switch between phone/tablet/desktop; data loss is unacceptable | MEDIUM | Cloud storage required; offline-first with sync is ideal pattern |
| Offline mode | Users study during commute without internet | MEDIUM | Core study features must work offline; sync when connected |
| Search within vocabulary | Users need to find specific words they've saved | LOW | Basic search functionality; should include definitions, not just word forms |
| Card flip interaction | Fundamental flashcard mechanic users understand intuitively | LOW | Show word/prompt, tap to reveal meaning/answer |
| Audio pronunciation | Users need to hear correct pronunciation, especially for tonal languages | LOW | TTS for generated content; native audio preferred but expensive |
| Mastery/confidence levels | Users expect to rate how well they know a word | LOW | 3-5 levels common; affects review scheduling |

### Differentiators (Competitive Advantage)

Features that set the product apart. Not required, but valuable.

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| **AI-generated contextual cards** | Instant card creation with meaning, tips, examples - no manual entry | MEDIUM | Core differentiator; eliminates friction of card creation |
| **Word interconnection through shared sentences** | Learned words appear in new word examples; creates web of reinforcement | HIGH | Unique approach; requires sentence generation that references vocabulary |
| **Vocabulary reuse in example sentences** | New cards reference previously learned words; multiplies exposure | HIGH | Research shows 17+ exposures needed for mastery; this accelerates it |
| **Fast capture (input ready on open)** | Minimal friction word capture; immediate value delivery | LOW | App opens to input field; no navigation required |
| **Compact cards with expand-for-details** | Progressive disclosure; shows essential info first, details on demand | MEDIUM | Mobile-first design; reduces cognitive load |
| **Bottom sheet preview for linked words** | Tap linked word to preview without leaving current card | MEDIUM | Enables exploration without losing context |
| **Knowledge map/word network visualization** | Visual representation of vocabulary connections | HIGH | WordUp does this well; shows gaps and relationships |
| **Context from real media (movies, news)** | Examples from authentic sources, not synthetic text | HIGH | Requires content licensing or curated corpus; enhances authenticity |
| **Language-specific study tips** | Tips tailored to Chinese speakers learning English/Japanese/Malay | MEDIUM | Addresses common mistakes, false friends, cultural context |
| **Browser extension for word capture** | Save words while reading web content | MEDIUM | Burning Vocabulary, Dictozo do this; extends capture surface |

### Anti-Features (Commonly Requested, Often Problematic)

Features that seem good but create problems. Explicitly do NOT build these.

| Feature | Why Requested | Why Problematic | Alternative |
|---------|---------------|-----------------|-------------|
| **Traditional SRS review sessions** | Users expect Anki-like review drills | Conflicts with "capture and explore" focus; users already have Anki for this | Lightweight review reminders; focus on organic word encounters |
| **Gamification (streaks, points, leaderboards)** | Duolingo made this expected | Shifts focus to game-playing over learning; addiction without retention | Simple progress indicators; intrinsic motivation through word connections |
| **Social features (friends, sharing)** | Community engagement seems valuable | Adds complexity; personal vocab is intimate; social comparison demotivates | Optional export to share; no social pressure |
| **Comprehensive grammar lessons** | "Complete" language learning | Scope creep; many apps do this; not differentiated | Link to external grammar resources; stay focused on vocabulary |
| **Real-time chat with AI tutor** | Conversational practice is valuable | High complexity; requires conversation state management; not core to capture | Future consideration after core is solid |
| **User-generated content marketplace** | Community decks seem valuable | Quality control nightmare; moderation burden; Anki already does this | AI-generated content ensures quality consistency |
| **Complex customization (card templates)** | Power users want flexibility | Increases onboarding friction; decision paralysis; maintenance burden | Opinionated defaults that work well; minimal customization |
| **Aggressive notifications** | Keep users engaged | Annoys users; leads to uninstalls; desperate-feeling | Gentle, optional reminders; respect user attention |
| **Premium features behind paywall** | Monetization | Fragments experience; frustrates users | Freemium with AI generation limits; core features always free |

## Feature Dependencies

```
[Word Input/Capture]
    |
    v
[AI Card Generation] --requires--> [LLM API Integration]
    |
    v
[Card Storage] --requires--> [Database Schema]
    |
    +---> [Basic Card Display]
    |         |
    |         v
    |     [Card Expand/Collapse UI]
    |
    +---> [Search]
    |
    +---> [Mastery Tracking] --requires--> [Spaced Repetition Algorithm]
    |         |
    |         v
    |     [Progress Stats]
    |
    +---> [Word Linking] --requires--> [Vocabulary Graph Model]
              |
              v
          [Sentence Reuse in New Cards] --requires--> [LLM Context Injection]
              |
              v
          [Bottom Sheet Preview]

[Multi-language Support] --required by--> [Word Input] (language selection)
                         --required by--> [AI Generation] (language-aware prompts)
                         --required by--> [TTS] (language-specific voices)

[Offline Mode] --requires--> [Local Storage]
               --conflicts--> [Real-time AI Generation]

[Cloud Sync] --requires--> [User Authentication]
             --enhances--> [Multi-device Access]
```

### Dependency Notes

- **AI Card Generation requires LLM API:** Core feature depends on external AI service; must handle offline gracefully
- **Word Linking requires vocabulary graph:** Must build data model to track word relationships before UI
- **Sentence Reuse requires historical vocabulary access:** LLM prompt must include user's learned words
- **Offline Mode conflicts with AI Generation:** Must cache AI results; offline = read-only for new words
- **Multi-language affects many features:** Language context needed throughout; design for this early

## MVP Definition

### Launch With (v1)

Minimum viable product - what's needed to validate the core concept.

- [x] **Fast word capture** - App opens to input field, language selector, submit button
- [x] **AI card generation** - Input word/phrase, get card with meaning, tips, 3 example sentences
- [x] **Basic card display** - Compact view with expand for details
- [x] **Local storage** - Cards persisted on device
- [x] **3-level mastery** - Hard/Good/Easy rating affects card status
- [x] **Search** - Find words in your vocabulary
- [x] **Single language at launch** - Start with English (largest user base)

Why these are essential:
- Validates core value proposition: "AI generates useful vocabulary cards"
- Tests capture-first (vs review-first) mental model
- Minimal technical complexity; ship fast, learn fast

### Add After Validation (v1.x)

Features to add once core is working.

- [ ] **Multi-language support** - Add Japanese, Malay after English works
- [ ] **Word interconnection** - Link words that appear in each other's sentences
- [ ] **Sentence reuse** - New cards reference learned vocabulary
- [ ] **Cloud sync** - Cross-device access (requires auth)
- [ ] **Offline mode** - Cache cards for offline study
- [ ] **Bottom sheet preview** - Tap linked words to preview
- [ ] **Basic stats** - Words learned, mastery distribution

Triggers for adding:
- Multi-language: After English user feedback validates approach
- Word interconnection: After 100+ cards, connections become valuable
- Cloud sync: When users request multi-device access
- Offline: When mobile usage patterns require it

### Future Consideration (v2+)

Features to defer until product-market fit is established.

- [ ] **Knowledge map visualization** - Shows word network graphically (HIGH complexity)
- [ ] **Browser extension** - Capture from web browsing (separate development track)
- [ ] **Context from real media** - Movie/news examples (content licensing complexity)
- [ ] **Spaced repetition reminders** - Notification when words need review
- [ ] **Export/import** - Anki format compatibility
- [ ] **API for integrations** - Let other apps use vocabulary data

Why defer:
- Knowledge map: Nice-to-have; core value works without visualization
- Browser extension: Different platform; not mobile-first
- Real media: Licensing/curation overhead; AI-generated is sufficient
- SRS reminders: Don't want to become "another review app" initially

## Feature Prioritization Matrix

| Feature | User Value | Implementation Cost | Priority |
|---------|------------|---------------------|----------|
| Fast word capture | HIGH | LOW | P1 |
| AI card generation | HIGH | MEDIUM | P1 |
| Basic card display | HIGH | LOW | P1 |
| Local storage | HIGH | LOW | P1 |
| 3-level mastery | MEDIUM | LOW | P1 |
| Search | MEDIUM | LOW | P1 |
| Multi-language | HIGH | MEDIUM | P2 |
| Word interconnection | HIGH | HIGH | P2 |
| Sentence reuse | HIGH | HIGH | P2 |
| Cloud sync | MEDIUM | MEDIUM | P2 |
| Offline mode | MEDIUM | MEDIUM | P2 |
| Bottom sheet preview | MEDIUM | LOW | P2 |
| Progress stats | LOW | LOW | P2 |
| Knowledge map | MEDIUM | HIGH | P3 |
| Browser extension | MEDIUM | HIGH | P3 |
| Real media context | LOW | HIGH | P3 |
| SRS notifications | LOW | MEDIUM | P3 |

**Priority key:**
- P1: Must have for launch - validates core concept
- P2: Should have, add after initial validation
- P3: Nice to have, future consideration

## Competitor Feature Analysis

| Feature | Anki | Duolingo | WordUp | Heylama | Our Approach |
|---------|------|----------|--------|---------|--------------|
| Card creation | Manual (tedious) | Preset content | Preset English words | Quick add with auto-fill | AI-generated from any input |
| Example sentences | User adds | Preset, simplified | Movie/TV clips | Auto-generated | AI-generated, reusing learned vocab |
| Spaced repetition | Best-in-class FSRS | Basic gamified | Yes | Yes | Simple 3-level (not our focus) |
| Word connections | None | None | Knowledge Map | None | Words linked through shared sentences |
| Multi-language | User responsibility | Preset courses | English only | Multi-language | Designed for CJK learners |
| Capture speed | Slow (many fields) | N/A (preset) | Search only | Fast | Fastest (input ready on open) |
| Card UI | Customizable/cluttered | Gamified | Rich with media | Minimal | Compact + expand for details |

**Key differentiators vs competitors:**
1. **vs Anki:** AI generation eliminates tedious manual card creation
2. **vs Duolingo:** Focus on capture, not gamified curriculum
3. **vs WordUp:** User's own vocabulary, not preset list; word interconnection
4. **vs Heylama:** Sentence reuse creates reinforcement network; multilingual from start design

## Sources

### Vocabulary App Landscape
- [Best Vocabulary Learning Apps 2026](https://brighterly.com/blog/best-vocabulary-learning-apps/) - Feature overview
- [Heylama Guide to Vocabulary Apps](https://www.heylama.com/blog/guide-to-vocabulary-flashcard-apps) - Quick capture features
- [Best Japanese Learning Apps 2026](https://bitflap.app/flips/articles/best-japanese-learning-apps-2026/) - Asian language considerations

### Spaced Repetition & Mastery
- [Spaced Repetition Wikipedia](https://en.wikipedia.org/wiki/Spaced_repetition) - Algorithm fundamentals
- [Vocabulary.com Science](https://www.vocabulary.com/membership/science-of-vocabulary/) - Mastery level design
- [How to Optimize Vocabulary Learning](https://vocabgenerator.com/blog/how-to-optimize-vocabulary-learning-with-spaced-repition-tools) - Best practices

### Word Capture Extensions
- [Burning Vocabulary](https://burningvocabulary.com/) - Browser extension for word capture
- [Dictozo](https://dictozo.com/) - Save and highlight words
- [Vocabely](https://vocabely.com/) - Instant word capture features

### AI & Context Learning
- [WordUp AI Features](https://www.wordupapp.co/blog/The-Power-of-AI-in-Contextual-Learning-for-Vocabulary-Building) - AI in vocabulary apps
- [5 Best Vocabulary Builder Apps 2026](https://emergent.sh/learn/best-vocabulary-builder-apps) - AI-powered features

### Why Apps Fail
- [5 Reasons Mobile Learning Apps Fail](https://www.teachthought.com/technology/apps-fail/) - Common mistakes
- [App User Retention Strategies](https://userpilot.com/blog/app-user-retention/) - Retention problems
- [The Problem with Learning Apps](https://medium.com/@marinajaneiko/the-problem-with-learning-apps-b5c7a94fb919) - Design pitfalls

### UI/UX Design
- [Modern Flashcard App UI Design 2025](https://medium.com/@prajapatisuketu/modern-flashcard-app-ui-ux-design-2025-4545294a17b4) - Card UI patterns
- [Creative Cards UX Case Study](https://medium.com/@lugaozhu/ux-case-study-creative-cards-a-vocabulary-learning-app-design-f218715ada2c) - Vocabulary app design

### Vocabulary Research
- [Vocabulary Learning During Reading](https://pmc.ncbi.nlm.nih.gov/articles/PMC9285746/) - Contextual learning research
- [Teaching Networks of Words](https://textproject.org/professional-development-vocabulary-instruction/teaching-networks-of-words) - Word connection pedagogy
- [Effective Vocabulary Instruction](https://pmc.ncbi.nlm.nih.gov/articles/PMC8753997/) - Multiple exposures research

---
*Feature research for: Vocabulary Capture and Context-Building App*
*Researched: 2026-02-01*
