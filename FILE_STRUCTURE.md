# Multi-Language Architecture - File Structure

```
thread/
├── src/
│   ├── types/
│   │   └── language.ts                 # TypeScript interfaces & types
│   │
│   ├── config/
│   │   └── languages.ts                # Language configurations
│   │
│   ├── executors/
│   │   ├── index.ts                    # Executor factory
│   │   ├── JavaScriptExecutor.ts       # ✅ JavaScript implementation
│   │   ├── PythonExecutor.ts           # ⏳ Stub (ready to implement)
│   │   └── TypeScriptExecutor.ts       # ⏳ Stub (ready to implement)
│   │
│   ├── data/
│   │   ├── lessons.ts                  # 📦 Old format (kept for compatibility)
│   │   ├── lessons-multilang.ts        # ✨ New multi-language format
│   │   └── solutions.ts                # Solution code
│   │
│   ├── components/
│   │   ├── LanguageSelector.tsx        # 🆕 Language dropdown UI
│   │   ├── Maze.tsx                    # Maze visualization
│   │   ├── CodeEditor.tsx              # Code editing interface
│   │   ├── Tutorial.tsx                # Lesson content display
│   │   └── ChatBox.tsx                 # AI tutor chat
│   │
│   └── pages/
│       └── Index.tsx                   # Main application page
│
├── LANGUAGE_ARCHITECTURE.md            # 📖 Detailed architecture docs
├── REFACTORING_SUMMARY.md              # 📋 What changed & why
├── FILE_STRUCTURE.md                   # 📂 This file
└── SOLUTIONS.md                        # Student solutions guide
```

## Key Files Explained

### Core Architecture

**`src/types/language.ts`**
```typescript
// Defines all TypeScript interfaces
- SupportedLanguage = 'javascript' | 'python' | 'typescript'
- LanguageConfig (metadata for each language)
- LanguageExecutor (interface for code execution)
- ExecutionContext (what's available during execution)
- Lesson (multi-language lesson structure)
```

**`src/config/languages.ts`**
```typescript
// Central configuration
- LANGUAGES object with all language configs
- DEFAULT_LANGUAGE = 'javascript'
- getEnabledLanguages() helper
- getLanguageConfig() helper
```

**`src/executors/JavaScriptExecutor.ts`**
```typescript
// JavaScript execution implementation
- execute(code, context) method
- Handles async/await
- Captures console.log output
- Controls maze animations
- Error handling
```

**`src/executors/index.ts`**
```typescript
// Factory pattern
- executors object mapping languages to executors
- getExecutor(language) returns correct executor
- Stubs for unimplemented languages
```

### Data & Content

**`src/data/lessons-multilang.ts`**
```typescript
// New lesson format
lessons = [
  {
    id: 1,
    title: "...",           // Language-agnostic
    content: "...",         // Markdown content
    languages: {
      javascript: {
        starterCode: "...", // JS-specific code
      },
      python: {
        starterCode: "...", // Python-specific code
      },
    },
  },
]
```

### UI Components

**`src/components/LanguageSelector.tsx`**
```typescript
// Language dropdown
- Shows only enabled languages
- Calls onChange when user switches
- Integrates with shadcn/ui Select
```

## Adding a Language - File Checklist

To add Python support, touch these files:

1. ✅ `src/config/languages.ts` - Enable Python
2. ✅ `src/executors/PythonExecutor.ts` - Implement execution
3. ✅ `src/executors/index.ts` - Register executor
4. ✅ `src/data/lessons-multilang.ts` - Add Python starter code for each lesson
5. ✅ `SOLUTIONS.md` - Add Python solutions (optional)

That's it! Everything else is automatic.

## Migration Path

### Current State (Hybrid)
- Old `lessons.ts` still used by `Index.tsx`
- New architecture files exist but not integrated
- No breaking changes

### To Complete Migration
1. Update `Index.tsx` to import from `lessons-multilang.ts`
2. Add language selector to UI header
3. Update `Tutorial.tsx` to handle `languages[selectedLanguage]`
4. Update code execution to use `getExecutor(language)`
5. Test all features
6. Remove old `lessons.ts`

## Design Principles Applied

🎯 **Single Responsibility**: Each file has one clear job
🔧 **Open/Closed**: Easy to add languages without modifying existing code
🔄 **Dependency Inversion**: Components depend on interfaces, not implementations
📦 **Encapsulation**: Language logic isolated in executors
🎨 **Strategy Pattern**: Swappable execution strategies
🏭 **Factory Pattern**: Centralized executor creation

