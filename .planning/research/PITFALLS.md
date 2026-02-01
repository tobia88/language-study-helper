# Pitfalls Research

**Domain:** Vocabulary Learning App (Multi-language: English, Malay, Japanese with Chinese UI)
**Researched:** 2026-02-01
**Confidence:** MEDIUM (based on multiple WebSearch sources cross-referenced)

## Critical Pitfalls

### Pitfall 1: AI-Generated Content Hallucination and Language Errors

**What goes wrong:**
AI (user-provided API keys for OpenAI/Claude) generates example sentences with grammatical errors, incorrect word usage, or fabricated vocabulary. For Japanese especially, AI may produce sentences with incorrect kanji readings, wrong particles, or unnatural phrasing that native speakers would never use. For Malay, AI may confuse Indonesian variants or use archaic forms.

**Why it happens:**
LLMs are optimized to produce plausible-sounding text, not verified correct text. They hallucinate confidently. Language models have less training data for Malay than English/Chinese, leading to higher error rates. Japanese has multiple reading systems (hiragana, katakana, kanji) that AI can conflate incorrectly.

**How to avoid:**
- Implement a "confidence disclaimer" UI element for AI-generated content
- Add user-flagging mechanism for incorrect content ("Report error")
- Consider structured prompts that constrain AI output (e.g., "Generate a simple sentence using [word] with furigana readings")
- For Japanese: require AI to output furigana alongside kanji
- Store user corrections to build a local override database
- Never present AI content as authoritative — always show as "suggested" or "AI-generated"

**Warning signs:**
- Users complaining about "weird" sentences
- Japanese sentences missing particles or using wrong verb forms
- AI producing sentences that don't actually use the target vocabulary correctly

**Phase to address:**
Phase 1 (AI Integration) — must design content generation with verification UX from the start, not bolted on later.

---

### Pitfall 2: CJK Font and Unicode Display Errors (Han Unification Problem)

**What goes wrong:**
Japanese kanji display using Chinese font glyphs, making them look "foreign" or "shady" to Japanese readers. Characters that exist in both languages render incorrectly. Example: the character for "bone" (骨) has subtly different strokes in Japanese vs. Chinese, but Unicode unifies them.

**Why it happens:**
Unicode's "Han unification" assigns single codepoints to characters used across Chinese, Japanese, and Korean. The system relies on locale-appropriate fonts, but mobile apps often fail to set `lang` attributes correctly or use fallback fonts that default to Chinese glyphs.

**How to avoid:**
- Explicitly set `lang="ja"` for Japanese text, `lang="zh-Hans"` for Chinese UI, `lang="ms"` for Malay
- Use separate font configurations per language: Google Noto Sans CJK JP for Japanese, Noto Sans CJK SC for Simplified Chinese
- In React Native, create language-aware Text components that apply correct font family based on content language
- Test with native speakers who can spot "wrong-looking" characters
- Generate separate font texture atlases if using custom rendering

**Warning signs:**
- Japanese text looking "off" even though characters are technically correct
- Native Japanese users saying the app "feels Chinese"
- Mojibake (garbled characters) appearing on some devices

**Phase to address:**
Phase 1 (Foundation) — font infrastructure must be correct from the start; retrofitting is painful.

---

### Pitfall 3: Spaced Repetition Algorithm Misconfiguration

**What goes wrong:**
Implementing SM-2 with fixed parameters leads to suboptimal review scheduling. Cards pile up after breaks, creating "review debt" that discourages users. New cards all start with identical difficulty assumptions despite different actual difficulty.

**Why it happens:**
SM-2 is a 1987 algorithm that doesn't adapt to individual memory patterns. Default parameters (EF starting at 2.5, fixed initial intervals) don't account for user-specific retention. If a user takes a week-long break, hundreds of cards become "due" simultaneously.

**How to avoid:**
- Consider FSRS (Free Spaced Repetition Scheduler) instead of SM-2 — it's 20-30% more efficient and handles review delays gracefully
- If using SM-2: implement "catch-up mode" that spreads overdue reviews across multiple days
- Allow users to set desired retention rate (80% vs. 90%) rather than fixed intervals
- Implement "vacation mode" that pauses scheduling without creating debt
- Start new cards with conservative intervals and adjust based on user performance

**Warning signs:**
- Users reporting 500+ cards due after missing a few days
- Users abandoning the app after holiday breaks
- High failure rates on cards scheduled too aggressively

**Phase to address:**
Phase 2 (Review System) — algorithm choice has long-term UX implications; hard to change once users have history.

---

### Pitfall 4: Offline-First Sync Conflicts and Data Loss

**What goes wrong:**
User studies on mobile (offline), then syncs. Meanwhile, they studied on web. The sync merges incorrectly, duplicating cards or losing review history. "Last write wins" strategy causes data loss for multi-device users.

**Why it happens:**
Vocabulary apps have append-only operations (add word, record review) that seem simple but have ordering dependencies. Review history is time-sensitive — merging two offline sessions requires understanding which reviews came first. React Native and Web have different storage APIs (AsyncStorage vs. localStorage) with different consistency guarantees.

**How to avoid:**
- Design data model with conflict-free merge semantics (CRDT-like)
- Include timestamps and device IDs on all operations
- Implement "review log" rather than "current state" — sync the log, derive state
- Use monotonic clocks or hybrid logical clocks for ordering
- Show sync conflicts to users and let them resolve ambiguous cases
- Implement "dry run" sync preview before applying changes

**Warning signs:**
- Users reporting "lost" review progress
- Duplicate cards appearing
- Review counts not matching between devices
- Users avoiding multi-device usage

**Phase to address:**
Phase 1 (Data Model) — sync architecture must be designed upfront; retrofitting CRDT-like semantics is extremely difficult.

---

### Pitfall 5: User API Key Security Exposure

**What goes wrong:**
User-provided API keys (OpenAI, Claude) stored insecurely are exposed through device compromise, backup extraction, or accidental logging. Keys are shared in bug reports or screenshots. Compromised keys are used to run up bills on user accounts.

**Why it happens:**
Local-first apps must store sensitive data locally. Developers use AsyncStorage (unencrypted) for convenience. API keys end up in logs, error reports, or state dumps. Users copy-paste keys into the app without understanding the security implications.

**How to avoid:**
- Store API keys in platform-specific secure storage (iOS Keychain, Android Keystore/EncryptedSharedPreferences)
- Never log API keys, even in debug mode — implement key sanitization in all logging
- Show only last 4 characters when displaying keys in UI ("sk-...xxxx")
- Implement key validation on entry (test API call) to catch typos early
- Add explicit "Key Security" documentation explaining risks
- Consider optional key rotation reminders (every 90 days)

**Warning signs:**
- API keys appearing in crash reports or logs
- Users complaining about unexpected API charges
- Keys visible in app state exports or backups

**Phase to address:**
Phase 1 (Settings/API Integration) — security must be built in from initial implementation.

---

### Pitfall 6: Passive-Only Vocabulary Testing

**What goes wrong:**
App only tests recognition (show Japanese, select English meaning) but never production (show English, produce Japanese). Users build large "passive" vocabularies they recognize but cannot use in conversation. They feel fluent but cannot speak.

**Why it happens:**
Recognition testing is easier to implement — multiple choice is simpler than free-form input. Production testing requires handling input methods, typos, and alternative correct answers. Developers prioritize shipping features over learning science.

**How to avoid:**
- Implement bidirectional cards from the start: word -> meaning AND meaning -> word
- For Japanese: include writing practice (stroke order) as a card type
- Support multiple correct answers (synonyms, alternative translations)
- Implement "typing mode" for production, not just multiple choice
- Track recognition vs. production mastery separately
- Show users their passive/active vocabulary ratio

**Warning signs:**
- Users saying they "know" words but can't use them in conversation
- High recognition scores but low production scores
- Users requesting "reverse" card direction

**Phase to address:**
Phase 2 (Card Types) — card type architecture affects all downstream features.

---

### Pitfall 7: Cross-Platform UI/Storage Inconsistencies

**What goes wrong:**
React Native + Web codebase has subtle differences: animations stutter on Android but not iOS, Web version has different keyboard handling, storage timing differs causing race conditions. Users on different platforms have different experiences of "the same" app.

**Why it happens:**
React Native Web provides abstraction but not true consistency. AsyncStorage is async; localStorage is sync. Platform-specific code paths diverge over time. Testing often focuses on one platform. Bundler and layout engine differences cause unexpected rendering.

**How to avoid:**
- Create shared Context/Providers with identical contracts but platform-specific implementations
- Use `.native.js` and `.web.js` file extensions for platform-specific code
- Implement comprehensive cross-platform test suite
- Test critical flows on iOS, Android, and Web before each release
- Use feature flags to gracefully disable broken platform-specific features
- Document known platform differences in a shared wiki

**Warning signs:**
- "Works on iOS but not Android" bug reports
- Web version feeling "different" from mobile
- Storage-related bugs that only appear on one platform
- Keyboard/input issues on specific platforms

**Phase to address:**
Phase 1 (Foundation) — cross-platform architecture decisions affect all subsequent development.

---

## Technical Debt Patterns

Shortcuts that seem reasonable but create long-term problems.

| Shortcut | Immediate Benefit | Long-term Cost | When Acceptable |
|----------|-------------------|----------------|-----------------|
| Hardcoding language strings | Faster development | Can't add new languages; UI text scattered | Never for user-facing strings |
| Single card type | Simpler data model | Can't add production testing, audio, images | MVP only, refactor before v1.0 |
| Storing review state (not log) | Simpler sync | Conflict resolution impossible | Never for multi-device |
| AsyncStorage for API keys | Faster implementation | Security vulnerability | Never |
| SM-2 with fixed parameters | Simpler algorithm | Poor retention, review pile-up | Acceptable if users can tune parameters |
| Shared fonts across CJK | Fewer font files | Japanese text looks wrong | Never for production |

## Integration Gotchas

Common mistakes when connecting to external services.

| Integration | Common Mistake | Correct Approach |
|-------------|----------------|------------------|
| OpenAI API | No rate limiting, users hit 429 errors | Implement client-side rate limiting + retry with backoff |
| OpenAI API | No token counting, responses cut off | Calculate token budget, truncate context if needed |
| AI generation | Unbounded response size | Set max_tokens, validate response structure |
| AI generation | No fallback for API failures | Queue generation, retry later, show "pending" state |
| AI generation | Treating output as trusted | Always validate, display as "AI-suggested" |

## Performance Traps

Patterns that work at small scale but fail as usage grows.

| Trap | Symptoms | Prevention | When It Breaks |
|------|----------|------------|----------------|
| Loading all cards into memory | Works fine initially | Slow startup, crashes | 500+ cards |
| Eager AI generation | Smooth UX for new cards | API costs explode | 100+ new words/day |
| Unbounded review queue | Fast queries | UI freezes on load | 1000+ due cards |
| Storing full sentences per card | Easy implementation | Storage bloats | 2000+ cards |
| No pagination in word list | Simple UI | Scroll lag | 500+ words |
| Syncing full state | Works for small data | Slow sync, conflicts | 1000+ cards |

## Security Mistakes

Domain-specific security issues beyond general web security.

| Mistake | Risk | Prevention |
|---------|------|------------|
| API keys in AsyncStorage | Key extraction from backups | Use Keychain/Keystore |
| API keys in logs/crash reports | Key exposure via bug reports | Sanitize all logging |
| API keys in Redux state dumps | Key in exported state | Exclude from persistence |
| No key validation | Silent failures, frustration | Validate on entry with test call |
| Full key displayed in UI | Shoulder surfing exposure | Show only last 4 characters |

## UX Pitfalls

Common user experience mistakes in vocabulary learning apps.

| Pitfall | User Impact | Better Approach |
|---------|-------------|-----------------|
| Review debt after breaks | Users abandon app | Implement vacation mode, spread catchup |
| No progress visibility | Users feel stuck | Show vocabulary growth charts, streak counts |
| Only multiple choice tests | False sense of mastery | Include production/typing tests |
| Cluttered card UI | Distraction, slow reviews | Minimalist design, focus on content |
| No example context | Words learned in isolation | Always show example sentences |
| Generic gamification | Feels childish for adults | Subtle progress indicators, optional badges |
| Forcing daily use | Guilt, abandonment | Allow flexible schedules with gentle reminders |

## "Looks Done But Isn't" Checklist

Things that appear complete but are missing critical pieces.

- [ ] **Card Display:** Often missing furigana for Japanese kanji — verify reading aids present
- [ ] **AI Generation:** Often missing error handling — verify timeout, retry, and fallback UX
- [ ] **Offline Mode:** Often missing conflict resolution — verify multi-device sync works correctly
- [ ] **Review Algorithm:** Often missing break recovery — verify review queue after 7-day gap
- [ ] **Multi-language:** Often missing correct fonts — verify with native speakers, not just character display
- [ ] **API Key Storage:** Often missing encryption — verify keys not in plain text backups
- [ ] **Card Creation:** Often missing duplicate detection — verify same word can't be added twice
- [ ] **Progress Stats:** Often missing accuracy vs. completeness — verify stats show both

## Recovery Strategies

When pitfalls occur despite prevention, how to recover.

| Pitfall | Recovery Cost | Recovery Steps |
|---------|---------------|----------------|
| AI hallucination in saved content | LOW | Add "Report Error" button, allow user edits, don't auto-trust AI |
| Wrong fonts in production | MEDIUM | Font config change, app update, cache invalidation |
| SM-2 review pile-up | LOW | Add "spread reviews" feature, one-time catchup logic |
| Sync data loss | HIGH | Implement backup export, versioned history; manual reconciliation |
| API key exposure | HIGH | User must rotate keys; add key revocation docs |
| Passive-only learning | MEDIUM | Add reverse card generation; may need data migration for existing users |
| Cross-platform inconsistency | MEDIUM | Platform-specific fixes; increase test coverage |

## Pitfall-to-Phase Mapping

How roadmap phases should address these pitfalls.

| Pitfall | Prevention Phase | Verification |
|---------|------------------|--------------|
| AI Hallucination | Phase 1: AI Integration | User can flag errors; "AI-generated" label visible |
| CJK Font Errors | Phase 1: Foundation | Native speaker review; lang attributes in HTML/React |
| SRS Algorithm Issues | Phase 2: Review System | Test 7-day break scenario; review queue manageable |
| Sync Conflicts | Phase 1: Data Model | Multi-device test with offline edits |
| API Key Security | Phase 1: Settings | Keys not in logs; secure storage verified |
| Passive-Only Testing | Phase 2: Card Types | Both recognition and production tests exist |
| Cross-Platform Issues | Phase 1: Foundation | CI tests on iOS, Android, Web |

## Sources

### Vocabulary Learning and Flashcard Design
- [Language Mentoring: 7 Mistakes to avoid when learning vocabulary](https://www.languagementoring.com/how-to-learn-vocabulary/)
- [Heylama: Guide to vocabulary flashcard apps](https://www.heylama.com/blog/guide-to-vocabulary-flashcard-apps)
- [Disputant Medium: Making Better Anki Flashcards](https://disputant.medium.com/how-to-make-better-anki-flashcards-principles-for-high-yield-questions-d58cc7244a7c)
- [Louis Li: Effectively Using Anki Flashcards for Language Learning](https://louisrli.github.io/blog/2023/06/13/effectively-using-anki-flashcards-for-language-learning/)

### Spaced Repetition Algorithms
- [RemNote: The FSRS Spaced Repetition Algorithm](https://help.remnote.com/en/articles/9124137-the-fsrs-spaced-repetition-algorithm)
- [Anki FAQs: What spaced repetition algorithm does Anki use?](https://faqs.ankiweb.net/what-spaced-repetition-algorithm)
- [LessWrong: The History of FSRS for Anki](https://www.lesswrong.com/posts/G7fpGCi8r7nCKXsQk/the-history-of-fsrs-for-anki)
- [Borretti: Effective Spaced Repetition](https://borretti.me/article/effective-spaced-repetition)

### Japanese/CJK Technical Issues
- [Your Code Displays Japanese Wrong](https://heistak.github.io/your-code-displays-japanese-wrong/)
- [Wikipedia: Japanese language and computers](https://en.wikipedia.org/wiki/Japanese_language_and_computers)
- [True Language: Software Localization Challenges for Chinese and Japanese](https://www.truelanguage.com/challenges-of-software-localization-for-china-and-japan/)
- [Lingoport: CJK Languages & IME](https://lingoport.com/i18n-term/cjk-languages-ime/)

### React Native Offline-First
- [JavaScript Plain English: Building Offline-First React Native Apps (2026)](https://javascript.plainenglish.io/building-offline-first-react-native-apps-the-complete-guide-2026-68ff77c7bb06)
- [LogRocket: Creating an offline-first React Native app](https://blog.logrocket.com/creating-offline-first-react-native-app/)
- [Dev.to: Building Offline-First Sync in React Native](https://dev.to/cathylai/building-offline-first-sync-in-react-native-a-practical-approach-mynexthome-4im6)

### Cross-Platform Challenges
- [Techloy: Common Challenges in Cross-Platform App Development 2026](https://www.techloy.com/common-challenges-in-cross-platform-app-development-and-how-to-overcome-them-in-2026/)
- [Dev.to: Mobile App Stack Regrets for 2026](https://dev.to/sherry_walker_bba406fb339/mobile-app-stack-regrets-for-2026-what-developers-learned-from-cross-platform-challenges-36ge)

### AI Hallucination
- [OpenAI: Why language models hallucinate](https://openai.com/index/why-language-models-hallucinate/)
- [MIT Sloan: Addressing AI Hallucinations and Bias](https://mitsloanedtech.mit.edu/ai/basics/addressing-ai-hallucinations-and-bias/)
- [Wikipedia: Hallucination (artificial intelligence)](https://en.wikipedia.org/wiki/Hallucination_(artificial_intelligence))

### API Key Security
- [LegitSecurity: API Key Security Best Practices](https://www.legitsecurity.com/aspm-knowledge-base/api-key-security-best-practices)
- [Google Cloud: Best practices for managing API keys](https://docs.cloud.google.com/docs/authentication/api-keys-best-practices)
- [OpenAI: Best Practices for API Key Safety](https://help.openai.com/en/articles/5112595-best-practices-for-api-key-safety)

### User Retention
- [StriveCloud: Duolingo gamification explained](https://www.strivecloud.io/blog/gamification-examples-boost-user-retention-duolingo)
- [UserPilot: App User Retention Strategies](https://userpilot.com/blog/app-user-retention/)
- [Propel: Duolingo's Customer Retention Strategy 2026](https://www.trypropel.ai/resources/duolingo-customer-retention-strategy)

---
*Pitfalls research for: Vocabulary Learning App (Multi-language)*
*Researched: 2026-02-01*
