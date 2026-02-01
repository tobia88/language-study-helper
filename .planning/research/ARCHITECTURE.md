# Architecture Research

**Domain:** Vocabulary Learning App with AI-Generated Content
**Researched:** 2026-02-01
**Confidence:** MEDIUM-HIGH

## System Overview

```
+-----------------------------------------------------------------------+
|                         PRESENTATION LAYER                             |
+-----------------------------------------------------------------------+
|  +-------------+  +-------------+  +-------------+  +-------------+   |
|  | WordInput   |  | SentenceView|  | WordCard    |  | ReviewScreen|   |
|  | Screen      |  | Screen      |  | Popup       |  |             |   |
|  +------+------+  +------+------+  +------+------+  +------+------+   |
|         |                |                |                |          |
+---------+----------------+----------------+----------------+----------+
          |                |                |                |
+---------+----------------+----------------+----------------+----------+
|                       STATE MANAGEMENT (Zustand)                       |
|  +-------------+  +-------------+  +-------------+  +-------------+   |
|  | wordStore   |  |sentenceStore|  | reviewStore |  | settingsStore|  |
|  +------+------+  +------+------+  +------+------+  +------+------+   |
+---------+----------------+----------------+----------------+----------+
          |                |                |                |
+---------+----------------+----------------+----------------+----------+
|                        SERVICE LAYER                                   |
|  +------------------+  +------------------+  +------------------+      |
|  | AIService        |  | VocabularyService|  | ReviewService    |     |
|  | (generation)     |  | (CRUD + linking) |  | (SRS scheduling) |     |
|  +--------+---------+  +--------+---------+  +--------+---------+     |
+-----------+--------------------+------------------------+-------------+
            |                    |                        |
+-----------+--------------------+------------------------+-------------+
|                        DATA ACCESS LAYER                               |
|  +------------------+  +------------------+  +------------------+      |
|  | WordRepository   |  | SentenceRepo     |  | ReviewRepo       |     |
|  +--------+---------+  +--------+---------+  +--------+---------+     |
+-----------+--------------------+------------------------+-------------+
            |                    |                        |
+-----------+--------------------+------------------------+-------------+
|                        PERSISTENCE LAYER                               |
|  +------------------------------------------------------------------+ |
|  |                     SQLite (expo-sqlite)                         | |
|  |  +----------+  +-----------+  +-------------+  +-------------+   | |
|  |  | words    |  | sentences |  | word_sentence|  | reviews     |   | |
|  |  +----------+  +-----------+  | (junction)   |  +-------------+   | |
|  |                               +-------------+                     | |
|  +------------------------------------------------------------------+ |
+-----------------------------------------------------------------------+
            |
+-----------+-----------------------------------------------------------+
|                        EXTERNAL SERVICES                               |
|  +------------------+  +------------------+                           |
|  | OpenAI API       |  | Claude API       |  (User-provided keys)    |
|  +------------------+  +------------------+                           |
+-----------------------------------------------------------------------+
```

## Component Responsibilities

| Component | Responsibility | Communicates With |
|-----------|----------------|-------------------|
| **Presentation Layer** | UI rendering, user interactions, navigation | State stores (read/subscribe), Services (actions) |
| **Zustand Stores** | In-memory state, UI state, derived data | Services (for mutations), Repositories (via services) |
| **AIService** | LLM orchestration, prompt management, API calls | External AI APIs, VocabularyService |
| **VocabularyService** | Word/sentence CRUD, bidirectional linking logic | WordRepository, SentenceRepository |
| **ReviewService** | SRS scheduling, mastery tracking, next review calculation | ReviewRepository, VocabularyService |
| **Repositories** | Database queries, data mapping, SQL abstraction | SQLite database |
| **SQLite Layer** | Persistent storage, transactions, migrations | Disk storage |

## Recommended Project Structure

```
src/
+-- app/                    # Expo Router screens
|   +-- (tabs)/             # Tab navigation
|   |   +-- index.tsx       # Word input screen
|   |   +-- sentences.tsx   # Sentence list
|   |   +-- review.tsx      # Review session
|   |   +-- settings.tsx    # Settings/API keys
|   +-- word/[id].tsx       # Word detail screen
|   +-- _layout.tsx         # Root layout
|
+-- components/             # Shared UI components
|   +-- WordCard/           # Word popup card
|   +-- SentenceCard/       # Sentence display with clickable words
|   +-- ReviewCard/         # SRS review card
|   +-- forms/              # Input forms
|   +-- ui/                 # Atomic UI components
|
+-- features/               # Feature modules
|   +-- vocabulary/
|   |   +-- hooks/          # useWord, useSentences, etc.
|   |   +-- components/     # Feature-specific components
|   |   +-- services/       # VocabularyService
|   |   +-- stores/         # wordStore, sentenceStore
|   +-- ai/
|   |   +-- services/       # AIService, prompt templates
|   |   +-- hooks/          # useAIGeneration
|   |   +-- types/          # AI response types
|   +-- review/
|   |   +-- services/       # ReviewService, SRS algorithm
|   |   +-- stores/         # reviewStore
|   |   +-- hooks/          # useReviewSession
|
+-- data/                   # Data layer
|   +-- database/           # SQLite setup, migrations
|   +-- repositories/       # Data access objects
|   +-- schemas/            # Drizzle or raw SQL schemas
|
+-- shared/                 # Cross-cutting concerns
|   +-- types/              # Shared TypeScript types
|   +-- utils/              # Utility functions
|   +-- hooks/              # Shared hooks
|   +-- constants/          # App constants
|
+-- config/                 # Configuration
    +-- api.ts              # API configuration
    +-- database.ts         # Database configuration
```

### Structure Rationale

- **app/:** Expo Router file-based routing. Keeps navigation structure clear and follows Expo conventions.
- **features/:** Domain-driven organization. Each feature contains its own services, stores, and hooks. Reduces cross-feature dependencies.
- **components/:** Truly shared UI components only. Feature-specific components stay in their feature folder.
- **data/:** Single source of truth for data access. All database interactions go through repositories.
- **shared/:** Cross-cutting utilities that genuinely need to be shared. Avoid putting feature code here.

## Data Model Architecture

### Core Entities

```
+-------------------+       +--------------------+       +-------------------+
|      words        |       |   word_sentences   |       |    sentences      |
+-------------------+       +--------------------+       +-------------------+
| id (PK)           |<----->| word_id (FK)       |<----->| id (PK)           |
| text              |       | sentence_id (FK)   |       | text              |
| target_language   |       | word_position      |       | translation       |
| meaning           |       +--------------------+       | source_word_id(FK)|
| pronunciation     |                                    | created_at        |
| learning_tips     |                                    +-------------------+
| difficulty        |
| created_at        |       +-------------------+
+-------------------+       |     reviews       |
         |                  +-------------------+
         +----------------->| id (PK)           |
                            | word_id (FK)      |
                            | stability         |
                            | difficulty        |
                            | due_date          |
                            | last_review       |
                            | review_count      |
                            | state             |
                            +-------------------+
```

### Key Relationships

1. **Word <-> Sentence (Many-to-Many)**
   - Junction table `word_sentences` enables bidirectional linking
   - `word_position` field tracks where in the sentence the word appears
   - Enables "show all sentences containing this word" and "click any word in sentence to see its card"

2. **Sentence -> Word (Source Reference)**
   - `source_word_id` tracks which word triggered the sentence generation
   - Supports "reuse previously learned vocabulary" by querying existing words

3. **Word -> Review (One-to-One)**
   - Each word has one review record tracking SRS state
   - Separate table allows efficient querying of due items

## Architectural Patterns

### Pattern 1: Repository Pattern for Data Access

**What:** Abstract database operations behind repository interfaces. Services never write raw SQL.
**When to use:** All database operations.
**Trade-offs:** Adds a layer of abstraction; worthwhile for testability and database migration flexibility.

**Example:**
```typescript
// data/repositories/WordRepository.ts
export class WordRepository {
  constructor(private db: SQLiteDatabase) {}

  async findById(id: string): Promise<Word | null> {
    const result = await this.db.getFirstAsync<WordRow>(
      'SELECT * FROM words WHERE id = ?',
      [id]
    );
    return result ? this.mapToWord(result) : null;
  }

  async findWithSentences(id: string): Promise<WordWithSentences | null> {
    const word = await this.findById(id);
    if (!word) return null;

    const sentences = await this.db.getAllAsync<SentenceRow>(
      `SELECT s.* FROM sentences s
       JOIN word_sentences ws ON s.id = ws.sentence_id
       WHERE ws.word_id = ?`,
      [id]
    );
    return { ...word, sentences: sentences.map(this.mapToSentence) };
  }
}
```

### Pattern 2: Service Layer for Business Logic

**What:** Encapsulate business logic in services. Services coordinate between repositories and external APIs.
**When to use:** Any operation involving business rules, multiple entities, or external calls.
**Trade-offs:** Clear separation of concerns; may feel like overkill for simple CRUD.

**Example:**
```typescript
// features/vocabulary/services/VocabularyService.ts
export class VocabularyService {
  constructor(
    private wordRepo: WordRepository,
    private sentenceRepo: SentenceRepository,
    private aiService: AIService
  ) {}

  async addWordWithContent(text: string, targetLanguage: string): Promise<Word> {
    // 1. Generate AI content
    const content = await this.aiService.generateWordContent(text, targetLanguage);

    // 2. Create word record
    const word = await this.wordRepo.create({
      text,
      targetLanguage,
      meaning: content.meaning,
      learningTips: content.tips,
      pronunciation: content.pronunciation,
    });

    // 3. Get existing vocabulary for sentence context
    const existingWords = await this.wordRepo.findMastered();

    // 4. Generate sentences reusing existing vocabulary
    const sentences = await this.aiService.generateSentences(
      text,
      existingWords.map(w => w.text)
    );

    // 5. Create sentences and link words
    for (const sentenceData of sentences) {
      const sentence = await this.sentenceRepo.create(sentenceData);
      await this.linkWordToSentence(word.id, sentence);
      // Also link any reused words
      await this.linkReusedWords(sentence, existingWords);
    }

    return word;
  }
}
```

### Pattern 3: AI Orchestration Layer

**What:** Centralized AI interaction with prompt versioning, retry logic, and response validation.
**When to use:** All LLM interactions.
**Trade-offs:** More setup, but essential for reliability and cost control.

**Example:**
```typescript
// features/ai/services/AIService.ts
export class AIService {
  private client: OpenAI | Anthropic;

  constructor(private config: AIConfig) {
    this.client = this.createClient(config);
  }

  async generateWordContent(word: string, language: string): Promise<WordContent> {
    const prompt = WORD_CONTENT_PROMPT
      .replace('{{word}}', word)
      .replace('{{language}}', language);

    const response = await this.callWithRetry(prompt, {
      maxTokens: 500,
      temperature: 0.7,
    });

    // Validate against expected schema
    const parsed = this.parseAndValidate(response, WordContentSchema);
    return parsed;
  }

  private async callWithRetry(
    prompt: string,
    options: CallOptions,
    retries = 3
  ): Promise<string> {
    for (let i = 0; i < retries; i++) {
      try {
        return await this.client.complete(prompt, options);
      } catch (error) {
        if (i === retries - 1) throw error;
        await this.delay(1000 * (i + 1)); // Exponential backoff
      }
    }
    throw new Error('Max retries exceeded');
  }
}
```

### Pattern 4: Zustand Store per Domain

**What:** Separate Zustand stores for each domain (words, sentences, reviews). Avoid one giant store.
**When to use:** State that needs to be shared across components within a feature.
**Trade-offs:** More files, but cleaner mental model and better performance (granular updates).

**Example:**
```typescript
// features/vocabulary/stores/wordStore.ts
import { create } from 'zustand';
import { persist, createJSONStorage } from 'zustand/middleware';
import AsyncStorage from '@react-native-async-storage/async-storage';

interface WordState {
  words: Word[];
  selectedWordId: string | null;
  isLoading: boolean;

  // Actions
  loadWords: () => Promise<void>;
  selectWord: (id: string) => void;
  addWord: (text: string, language: string) => Promise<Word>;
}

export const useWordStore = create<WordState>()(
  persist(
    (set, get) => ({
      words: [],
      selectedWordId: null,
      isLoading: false,

      loadWords: async () => {
        set({ isLoading: true });
        const words = await vocabularyService.getAllWords();
        set({ words, isLoading: false });
      },

      selectWord: (id) => set({ selectedWordId: id }),

      addWord: async (text, language) => {
        const word = await vocabularyService.addWordWithContent(text, language);
        set((state) => ({ words: [...state.words, word] }));
        return word;
      },
    }),
    {
      name: 'word-store',
      storage: createJSONStorage(() => AsyncStorage),
      partialize: (state) => ({ words: state.words }), // Only persist words, not UI state
    }
  )
);
```

## Data Flow

### Word Addition Flow

```
User enters word
       |
       v
+------------------+    +-----------------+    +------------------+
| WordInputScreen  |--->| wordStore.      |--->| VocabularyService|
|                  |    | addWord()       |    | .addWordWithContent|
+------------------+    +-----------------+    +--------+---------+
                                                        |
                    +-----------------------------------+
                    |
                    v
           +----------------+       +-----------------+
           | AIService      |<------| Prompt Template |
           | .generateWord  |       | (versioned)     |
           | Content()      |       +-----------------+
           +-------+--------+
                   |
                   v
           +----------------+
           | OpenAI/Claude  |  (User's API key)
           | API            |
           +-------+--------+
                   |
                   v
           +----------------+
           | Response       |
           | Validation     |
           +-------+--------+
                   |
         +---------+---------+
         |                   |
         v                   v
+----------------+   +----------------+
| WordRepository |   | SentenceRepo   |
| .create()      |   | .create()      |
+-------+--------+   +-------+--------+
        |                    |
        v                    v
+----------------------------------------+
|              SQLite Database           |
| words | sentences | word_sentences     |
+----------------------------------------+
```

### Clickable Word Flow (Bidirectional Linking)

```
User taps word in sentence
         |
         v
+------------------+
| SentenceCard     |  Parses sentence, identifies word boundaries
| component        |
+--------+---------+
         |
         v
+------------------+    +------------------+
| onWordPress(     |--->| wordStore.       |
| wordText)        |    | findByText()     |
+------------------+    +--------+---------+
                                 |
                   +-------------+
                   |
                   v
           +----------------+
           | WordCard       |  Modal/popup
           | Popup          |
           +----------------+
           Shows: meaning, tips, pronunciation
           Links: all sentences containing this word
```

### Review Session Flow

```
User opens Review tab
         |
         v
+------------------+    +------------------+
| ReviewScreen     |--->| reviewStore.     |
|                  |    | loadDueItems()   |
+------------------+    +--------+---------+
                                 |
                                 v
                        +----------------+
                        | ReviewService  |
                        | .getDueItems() |
                        +-------+--------+
                                |
                   +------------+
                   |
                   v
           +----------------+
           | ReviewRepo     |  Query: WHERE due_date <= NOW()
           | .findDue()     |  Order by: priority algorithm
           +-------+--------+
                   |
                   v
           +----------------+
           | Return words   |
           | with review    |
           | state          |
           +----------------+

User answers (correct/incorrect)
         |
         v
+------------------+    +------------------+
| ReviewCard       |--->| reviewStore.     |
| .onAnswer()      |    | recordReview()   |
+------------------+    +--------+---------+
                                 |
                                 v
                        +----------------+
                        | ReviewService  |  Calculates new S, D, R
                        | .processAnswer |  (FSRS algorithm)
                        +-------+--------+
                                |
                                v
                        +----------------+
                        | ReviewRepo     |  Updates review record
                        | .update()      |  with new stability,
                        +----------------+  next due date
```

## Scaling Considerations

| Scale | Architecture Adjustments |
|-------|--------------------------|
| 0-1k words | SQLite is plenty. Single-file database, no optimization needed. |
| 1k-10k words | Add indexes on frequently queried columns (word_id, due_date, text). Consider FTS5 for search. |
| 10k+ words | Pagination for lists. Lazy loading for sentences. Consider SQLite WAL mode for concurrent reads. |

### Scaling Priorities

1. **First bottleneck:** AI API latency. Mitigate with:
   - Loading indicators during generation
   - Caching generated content (never regenerate same word)
   - Consider batching if adding multiple words

2. **Second bottleneck:** Review query performance. Mitigate with:
   - Proper indexing on `due_date` and `word_id`
   - Denormalize review count into words table if needed
   - Pre-compute due items count for UI

## Anti-Patterns to Avoid

### Anti-Pattern 1: Storing AI API Keys in App State

**What people do:** Store user's API key in Zustand/AsyncStorage.
**Why it's wrong:** AsyncStorage is not encrypted. Keys could be extracted from device.
**Do this instead:** Use `expo-secure-store` or platform keychain for API keys. Only keep in memory during session.

### Anti-Pattern 2: Direct LLM Calls from Components

**What people do:** Call OpenAI API directly from React components.
**Why it's wrong:** No retry logic, no validation, hard to test, scattered prompt management.
**Do this instead:** Always route through AIService. Components call service methods, never API directly.

### Anti-Pattern 3: One Giant SQLite Query for Word Details

**What people do:** JOIN everything in one query to get word + sentences + review state.
**Why it's wrong:** Complex queries are slower and harder to maintain. Over-fetching data.
**Do this instead:** Fetch word first, then lazy-load sentences and review state as needed.

### Anti-Pattern 4: Storing Full Sentences in Word Record

**What people do:** Put example sentences as JSON array in the words table.
**Why it's wrong:** Breaks normalization. Cannot query by sentence. Cannot reuse sentences across words.
**Do this instead:** Separate sentences table with many-to-many junction table.

### Anti-Pattern 5: Rebuilding Word-Sentence Links on Every Load

**What people do:** Parse sentences to find words each time they're displayed.
**Why it's wrong:** Slow, inconsistent (word forms may not match), duplicated logic.
**Do this instead:** Compute and store word positions in junction table during sentence creation.

## Integration Points

### External Services

| Service | Integration Pattern | Notes |
|---------|---------------------|-------|
| OpenAI API | REST via fetch/axios | User provides key. Store in secure storage. Validate key on entry. |
| Claude API | REST via fetch/axios | Same as OpenAI. Support both, let user choose. |

### Internal Boundaries

| Boundary | Communication | Notes |
|----------|---------------|-------|
| Components <-> Stores | Zustand hooks (useWordStore) | Read via selectors, write via actions |
| Stores <-> Services | Direct method calls | Services are singletons, injected at app init |
| Services <-> Repositories | Direct method calls | Repositories handle SQL, return typed objects |
| AIService <-> External API | HTTP requests | Wrapped with retry, timeout, error handling |

## Build Order Implications

Based on the architecture and dependencies, recommended build order:

### Phase 1: Foundation (Build First)
1. **Database schema and migrations** - Everything depends on this
2. **Repository layer** - Data access abstraction
3. **Basic Zustand stores** - State management foundation

### Phase 2: Core Vocabulary (Build Second)
4. **Word CRUD** - Add, view, list words (no AI yet)
5. **Sentence CRUD** - Manual sentence entry for testing
6. **Word-Sentence linking** - Junction table logic

### Phase 3: AI Integration (Build Third)
7. **AIService foundation** - API key handling, client setup
8. **Word content generation** - Meaning, tips, pronunciation
9. **Sentence generation** - With vocabulary reuse

### Phase 4: Review System (Build Fourth)
10. **Review data model** - SRS state tracking
11. **FSRS algorithm** - Scheduling logic
12. **Review session UI** - Due items, answer flow

### Phase 5: Polish (Build Last)
13. **Clickable words** - Bidirectional navigation
14. **Word popup cards** - Modal UI
15. **Mastery indicators** - Progress visualization

**Rationale:** Each phase builds on the previous. Database and repositories enable everything. Basic CRUD enables AI integration testing. AI must work before review makes sense. Polish features depend on all core functionality.

## Sources

- [PowerSync: React Native Local Database Options](https://www.powersync.com/blog/react-native-local-database-options) - SQLite library comparison (MEDIUM confidence)
- [Vibe Forem: Best SQLite Solutions for React Native 2026](https://vibe.forem.com/eira-wexford/best-sqlite-solutions-for-react-native-app-development-in-2026-3b5l) - Current SQLite recommendations (MEDIUM confidence)
- [InnovationM: Offline-First Architecture with React Native](https://www.innovationm.com/blog/react-native-offline-first-architecture-sqlite-local-database-guide/) - Offline-first patterns (MEDIUM confidence)
- [DEV.to: Production-Grade AI Web App Architecture 2026](https://dev.to/art_light/building-a-production-grade-ai-web-app-in-2026-architecture-trade-offs-and-hard-won-lessons-4llg) - AI orchestration layer (MEDIUM confidence)
- [FSRS Wiki: Spaced Repetition Algorithm](https://github.com/open-spaced-repetition/fsrs4anki/wiki/spaced-repetition-algorithm:-a-three%E2%80%90day-journey-from-novice-to-expert) - FSRS algorithm details (HIGH confidence - official repo)
- [Zustand GitHub](https://github.com/pmndrs/zustand) - State management patterns (HIGH confidence - official repo)
- [DEV.to: State Management with Zustand](https://dev.to/ajmal_hasan/simplifying-state-management-in-react-native-with-zustand-41f2) - Zustand best practices (MEDIUM confidence)
- [GitHub: WordSage](https://github.com/nz-m/WordSage) - Example vocabulary app structure (MEDIUM confidence)

---
*Architecture research for: Vocabulary Learning App with AI-Generated Content*
*Researched: 2026-02-01*
