# Multi-Language Architecture

This document describes the modular architecture for supporting multiple programming languages in the PPO Learning Platform.

## Overview

The platform is designed to support multiple programming languages (JavaScript, Python, TypeScript, etc.) with a clean, modular architecture that makes adding new languages straightforward.

## Architecture Components

### 1. Language Configuration (`src/config/languages.ts`)

Central configuration for all supported languages:

```typescript
export const LANGUAGES: Record<SupportedLanguage, LanguageConfig> = {
  javascript: {
    id: 'javascript',
    displayName: 'JavaScript',
    enabled: true,  // Currently implemented
  },
  python: {
    id: 'python',
    displayName: 'Python',
    enabled: false,  // Not yet implemented
  },
};
```

### 2. Language Executors (`src/executors/`)

Each language has its own executor implementing the `LanguageExecutor` interface:

- **JavaScriptExecutor.ts**: Executes JavaScript code using `Function` constructor
- **PythonExecutor.ts** (future): Will use Pyodide or server-side execution
- **TypeScriptExecutor.ts** (future): Will use TypeScript compiler

### 3. Lesson Content (`src/data/lessons-multilang.ts`)

Lessons store language-specific content:

```typescript
{
  id: 1,
  title: 'Introduction to PPO',
  content: '# Common markdown content...',  // Language-agnostic
  languages: {
    javascript: {
      starterCode: '// JS code...',
      solution: '// JS solution...',
    },
    python: {
      starterCode: '# Python code...',
      solution: '# Python solution...',
    },
  },
}
```

### 4. Language Selector Component (`src/components/LanguageSelector.tsx`)

UI component for switching between languages. Only shows enabled languages.

### 5. Type Definitions (`src/types/language.ts`)

TypeScript types for the entire language system.

## Adding a New Language

To add support for a new language (e.g., Python):

### Step 1: Enable in Configuration

```typescript
// src/config/languages.ts
python: {
  id: 'python',
  name: 'python',
  displayName: 'Python',
  fileExtension: '.py',
  monacoLanguage: 'python',
  enabled: true,  // Change to true
},
```

### Step 2: Create Executor

```typescript
// src/executors/PythonExecutor.ts
import { LanguageExecutor, ExecutionContext } from '@/types/language';

export class PythonExecutor implements LanguageExecutor {
  supportsAsync = true;

  async execute(code: string, context: ExecutionContext): Promise<void> {
    // Implementation using Pyodide or server-side Python
    // Must handle context variables: agent, goal, maze, sleep, etc.
  }
}
```

### Step 3: Register Executor

```typescript
// src/executors/index.ts
import { PythonExecutor } from './PythonExecutor';

const executors: Record<SupportedLanguage, LanguageExecutor> = {
  javascript: new JavaScriptExecutor(),
  python: new PythonExecutor(),  // Add here
};
```

### Step 4: Add Lesson Content

```typescript
// src/data/lessons-multilang.ts
{
  id: 1,
  title: 'Introduction to PPO',
  languages: {
    javascript: { /* existing */ },
    python: {
      starterCode: `# Lesson 1: Understanding the Environment

print('Agent starting position:', agent['position'])
print('Goal position:', goal['position'])

# TODO: Calculate distance
delta_x = 0  # goal['position']['x'] - agent['position']['x']
delta_y = 0  # goal['position']['y'] - agent['position']['y']
distance = 0  # math.sqrt(delta_x**2 + delta_y**2)

print(f'Initial distance: {distance:.2f}')
`,
    },
  },
}
```

## Key Design Principles

1. **Separation of Concerns**: Lesson content, execution logic, and UI are independent
2. **Easy Extension**: Adding a language requires minimal changes
3. **Type Safety**: TypeScript ensures correct usage across the system
4. **Graceful Degradation**: Disabled languages don't show in UI
5. **Modularity**: Each component has a single, clear responsibility

## Current Status

- ✅ JavaScript: Fully implemented and tested
- ⏳ Python: Architecture ready, execution not implemented
- ⏳ TypeScript: Architecture ready, execution not implemented

## Future Enhancements

- Server-side execution for Python/other languages
- Syntax highlighting based on selected language
- Language-specific hints and error messages
- Code validation before execution
- Multi-language solution comparison
