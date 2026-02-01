# Stack Research

**Domain:** Cross-platform vocabulary learning app with AI-generated content
**Researched:** 2026-02-01
**Confidence:** HIGH (verified with official sources and 2026 ecosystem surveys)

## Recommended Stack

### Core Technologies

| Technology | Version | Purpose | Why Recommended | Confidence |
|------------|---------|---------|-----------------|------------|
| Expo | SDK 53+ | React Native framework & build system | New Architecture enabled by default, React 19 support, edge-to-edge Android, expo-router v5 improvements. The standard for new RN projects in 2026 — 95% of devs should use Expo. | HIGH |
| React Native | 0.79+ | Cross-platform mobile runtime | Bundled with Expo SDK 53. Fabric/TurboModules stable, Hermes default (40% faster cold starts, 20-30% less memory). | HIGH |
| React | 19.x | UI library | Required by Expo SDK 53, enables new concurrent features. | HIGH |
| TypeScript | 5.5+ | Type safety | Required for Zod, better DX with strict mode. All modern RN tooling expects TS. | HIGH |
| expo-router | v5 | File-based navigation | Built-in deep linking, typed routes, guards/prefetch. File-based routing is easier to maintain than React Navigation config. Ships with Expo by default. | HIGH |

### Database & Storage

| Technology | Version | Purpose | Why Recommended | Confidence |
|------------|---------|---------|-----------------|------------|
| expo-sqlite | ~15.x | Local relational database | First-party Expo support, works with Drizzle ORM, supports live queries. SQLite is perfect for vocabulary data with relationships (words-sentences linking). | HIGH |
| Drizzle ORM | 0.40+ | Type-safe SQL queries | TypeScript inference from schema, migrations built-in, Drizzle Studio for debugging. Official Expo SQLite driver support. Zero runtime overhead. | HIGH |
| react-native-mmkv | 4.x | Key-value storage | 30x faster than AsyncStorage. Perfect for user preferences, theme state, app settings. Uses Nitro Module (v4). | HIGH |
| expo-secure-store | 15.x | Secure credential storage | **API keys must go here** — uses iOS Keychain and Android Keystore. Not MMKV or SQLite. | HIGH |

### AI Integration

| Technology | Version | Purpose | Why Recommended | Confidence |
|------------|---------|---------|-----------------|------------|
| @anthropic-ai/sdk | 0.71+ | Claude API client | Official TypeScript SDK, streaming support, well-maintained. | HIGH |
| openai | 6.x | OpenAI API client | Official SDK v6 with Responses API, streaming, TypeScript-first. | HIGH |

### State Management

| Technology | Version | Purpose | Why Recommended | Confidence |
|------------|---------|---------|-----------------|------------|
| Zustand | 5.x | Client state | Minimal boilerplate, hooks-based, 40% of new projects use it. Perfect for app-level state (current language, theme, UI state). | HIGH |
| TanStack Query | 5.x | Server/async state | For AI API calls — handles caching, loading states, error handling. Not Redux for this use case. | HIGH |

### UI & Styling

| Technology | Version | Purpose | Why Recommended | Confidence |
|------------|---------|---------|-----------------|------------|
| NativeWind | v5 | Tailwind CSS for RN | Utility-first styling that works across platforms. v5 improves Tailwind alignment, animations via Reanimated. Mochi/Notion aesthetic is achievable with Tailwind utilities. | MEDIUM |
| react-native-reanimated | 3.x | Animations | Required by NativeWind v5, needed for smooth bottom sheet animations. | HIGH |
| @gorhom/bottom-sheet | 5.x | Bottom sheet component | Best-in-class bottom sheet for RN, required for linked word previews. | HIGH |
| @expo/vector-icons | (bundled) | Icons | Included with Expo, comprehensive icon sets at icons.expo.fyi. | HIGH |

### Forms & Validation

| Technology | Version | Purpose | Why Recommended | Confidence |
|------------|---------|---------|-----------------|------------|
| Zod | 3.x | Schema validation | TypeScript-first validation, works with React Hook Form. Validate API responses and user input. | HIGH |
| react-hook-form | 7.x | Form management | Minimal re-renders, works with Zod via @hookform/resolvers. | HIGH |

### Internationalization

| Technology | Version | Purpose | Why Recommended | Confidence |
|------------|---------|---------|-----------------|------------|
| i18next | 24.x | i18n framework | Most popular, supports React Native, lazy loading translations. | HIGH |
| react-i18next | 15.x | React bindings | useTranslation hook for React/RN. | HIGH |
| expo-localization | ~16.x | Device locale detection | First-party Expo, detects device language settings. | HIGH |

### Date/Time

| Technology | Version | Purpose | Why Recommended | Confidence |
|------------|---------|---------|-----------------|------------|
| date-fns | 4.x | Date manipulation | Tree-shakeable, functional API, TypeScript-first. Use for mastery tracking timestamps. | HIGH |

### Development Tools

| Tool | Purpose | Notes |
|------|---------|-------|
| Expo CLI | Development, building | `npx expo start`, handles Metro bundler |
| EAS Build | Cloud builds | Replaces local Xcode/Android Studio builds |
| EAS Update | OTA updates | Push bug fixes without app store review |
| Flipper | Debugging | Profile performance, inspect network |
| Drizzle Studio | Database inspection | Via drizzle-studio-expo plugin |
| Jest | Unit testing | Default for Expo projects |
| @testing-library/react-native | Component testing | User-centric testing approach |

## Installation

```bash
# Create new Expo project with Expo Router
npx create-expo-app@latest language-study-helper --template tabs

# Core database
npx expo install expo-sqlite drizzle-orm
npm install drizzle-kit --save-dev

# Storage
npx expo install expo-secure-store
npm install react-native-mmkv

# State management
npm install zustand @tanstack/react-query

# AI SDKs
npm install openai @anthropic-ai/sdk

# UI
npm install nativewind tailwindcss
npx expo install react-native-reanimated react-native-safe-area-context
npm install @gorhom/bottom-sheet

# Forms & validation
npm install zod react-hook-form @hookform/resolvers

# i18n
npx expo install expo-localization
npm install i18next react-i18next

# Date utilities
npm install date-fns

# Dev dependencies
npm install -D jest @testing-library/react-native @testing-library/jest-native
npm install -D drizzle-kit
```

## Alternatives Considered

| Recommended | Alternative | When to Use Alternative |
|-------------|-------------|-------------------------|
| Expo (managed) | React Native CLI (bare) | Only if you need native modules not supported by Expo, which is rare in 2026 |
| expo-sqlite + Drizzle | WatermelonDB | If you need offline-first sync with remote database (overkill for local-first v1) |
| expo-sqlite + Drizzle | Realm | Legacy choice, losing mindshare to SQLite + ORM approach |
| Zustand | Redux Toolkit | Large enterprise apps with multiple teams, complex state interactions |
| Zustand | Jotai | If you prefer atomic state model, similar simplicity to Zustand |
| NativeWind | StyleSheet.create | If team doesn't know Tailwind, or needs pixel-perfect custom designs |
| NativeWind | Tamagui | If you need more comprehensive design system with theming |
| date-fns | dayjs | If you prefer chainable moment.js-like API, smaller initial bundle |
| TanStack Query | SWR | Similar capabilities, TanStack has more features and RN focus |

## What NOT to Use

| Avoid | Why | Use Instead |
|-------|-----|-------------|
| AsyncStorage | 30x slower than MMKV, deprecated patterns | react-native-mmkv for preferences, expo-sqlite for structured data |
| Moment.js | Deprecated, huge bundle size, mutable API | date-fns (functional) or dayjs (moment-like) |
| Redux (raw) | Excessive boilerplate for this app size | Zustand for client state, TanStack Query for async |
| react-native-sqlite-storage | Less maintained, no Expo first-party support | expo-sqlite with Drizzle |
| Storing API keys in MMKV/AsyncStorage | Not encrypted, security vulnerability | expo-secure-store (Keychain/Keystore) |
| Class components | Legacy pattern, hooks are standard | Functional components with hooks |
| react-test-renderer | Deprecated, doesn't support React 19 | @testing-library/react-native |
| Bare React Native (react-native-cli) | More setup, manual native config, no EAS benefits | Expo SDK 53+ unless you have specific native requirements |

## Stack Patterns by Variant

**If building for web-only (no mobile):**
- Use Next.js or Vite + React instead
- Still use Zustand, TanStack Query, Zod — they're framework-agnostic
- Replace expo-sqlite with IndexedDB or sql.js

**If adding cloud sync later:**
- Consider PowerSync or ElectricSQL for local-first sync
- Or build custom sync layer with expo-sqlite + your backend
- Architecture: SQLite stays as source of truth, sync layer handles conflicts

**If AI response times are slow:**
- Use streaming responses from both OpenAI and Claude SDKs
- TanStack Query handles streaming with `useInfiniteQuery` or custom streaming hooks
- Consider local caching of generated content in SQLite

## Version Compatibility

| Package A | Compatible With | Notes |
|-----------|-----------------|-------|
| expo@53.x | react-native@0.79, react@19.x | Bundled together, don't mix versions |
| drizzle-orm@0.40+ | expo-sqlite@15.x | Use `dialect: 'sqlite', driver: 'expo'` in config |
| nativewind@5.x | tailwindcss@3.x, react-native-reanimated@3.x | v5 requires Reanimated for animations |
| react-native-mmkv@4.x | react-native@0.74+ | Requires New Architecture |
| @gorhom/bottom-sheet@5.x | react-native-reanimated@3.x | Peer dependency |
| Zustand@5.x | react@18+ | Uses native useSyncExternalStore |
| Zod@3.x | typescript@5.5+ | Requires strict mode |

## Metro Configuration

For Drizzle with Expo, add SQL file support:

```javascript
// metro.config.js
const { getDefaultConfig } = require('expo/metro-config');

const config = getDefaultConfig(__dirname);
config.resolver.sourceExts.push('sql');

module.exports = config;
```

## Project Structure Recommendation

```
language-study-helper/
├── app/                    # Expo Router pages
│   ├── (tabs)/            # Tab navigation
│   │   ├── index.tsx      # Home/capture screen
│   │   ├── vocabulary.tsx # Vocabulary list
│   │   └── settings.tsx   # Settings
│   ├── card/[id].tsx      # Card detail (dynamic route)
│   └── _layout.tsx        # Root layout
├── src/
│   ├── components/        # Reusable UI components
│   ├── db/
│   │   ├── schema.ts      # Drizzle schema definitions
│   │   ├── migrations/    # SQL migrations
│   │   └── client.ts      # Database client
│   ├── hooks/             # Custom React hooks
│   ├── services/
│   │   ├── ai/           # AI provider abstraction
│   │   └── storage/      # MMKV/SecureStore wrappers
│   ├── stores/           # Zustand stores
│   ├── types/            # TypeScript types
│   └── utils/            # Utility functions
├── assets/               # Images, fonts
├── locales/              # i18n translation files
├── drizzle.config.ts     # Drizzle Kit config
├── tailwind.config.js    # NativeWind config
└── app.json              # Expo config
```

## Sources

### Official Documentation (HIGH confidence)
- [Expo SDK 53 Documentation](https://docs.expo.dev/) - SDK features, expo-router, expo-sqlite, expo-secure-store
- [Drizzle ORM - Expo SQLite](https://orm.drizzle.team/docs/connect-expo-sqlite) - Integration guide
- [TanStack Query - React Native](https://tanstack.com/query/latest/docs/framework/react/react-native) - RN-specific setup
- [NativeWind v5](https://www.nativewind.dev/v5) - Installation and configuration
- [React Native Testing](https://reactnative.dev/docs/testing-overview) - Testing best practices
- [i18next React Documentation](https://react.i18next.com/) - Setup and usage

### npm Packages (HIGH confidence)
- [@anthropic-ai/sdk](https://www.npmjs.com/package/@anthropic-ai/sdk) - v0.71.2
- [openai](https://www.npmjs.com/package/openai) - v6.16.0
- [react-native-mmkv](https://github.com/mrousavy/react-native-mmkv) - v4.1.1
- [Zustand](https://github.com/pmndrs/zustand) - v5.0.6
- [Zod](https://www.npmjs.com/package/zod) - v3.x

### Ecosystem Research (MEDIUM confidence)
- [Why React Native Still Leads in 2026](https://adevs.com/blog/why-react-native-still-leads-cross-platform-development-in-2026/) - Market analysis
- [Best SQLite Solutions for RN 2026](https://vibe.forem.com/eira-wexford/best-sqlite-solutions-for-react-native-app-development-in-2026-3b5l) - Database comparison
- [State Management in 2026](https://www.nucamp.co/blog/state-management-in-2026-redux-context-api-and-modern-patterns) - Zustand vs Redux trends
- [Expo Monorepo Example](https://github.com/byCedric/expo-monorepo-example) - pnpm + Turborepo setup

---
*Stack research for: Cross-platform vocabulary learning app*
*Researched: 2026-02-01*
