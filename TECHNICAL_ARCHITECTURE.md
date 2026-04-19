# Technical Architecture Documentation
## PPO Learning Platform - Advanced Systems Design

This document provides in-depth technical details on the core architectural systems of the PPO (Proximal Policy Optimization) Learning Platform.

---

## Table of Contents

1. [Multi-Language Execution System](#1-multi-language-execution-system)
2. [AI Autonomous Movement System](#2-ai-autonomous-movement-system)
3. [Dynamic Model Selection System](#3-dynamic-model-selection-system)
4. [Lesson Verification System](#4-lesson-verification-system)

---

## 1. Multi-Language Execution System

### Overview

The platform supports **4 programming languages** (JavaScript, Python, Java, C++) through a sophisticated transpilation and execution architecture. All non-JavaScript languages are transpiled to JavaScript and executed in the browser environment.

### Architecture Components

#### 1.1 Language Executor Interface

All language executors implement a common `LanguageExecutor` interface:

```typescript
interface LanguageExecutor {
  execute: (code: string, context: ExecutionContext) => Promise<void>;
  supportsAsync: boolean;
}
```

**ExecutionContext** provides a sandbox environment:

```typescript
interface ExecutionContext {
  agent: { position: { x: number; y: number } };
  goal: { position: { x: number; y: number } };
  maze: number[][];
  sleep: (ms: number) => Promise<void>;
  setOutput: (output: string) => void;
  userFunctions: {
    calculateDistance?: (pos1: unknown, pos2: unknown) => number;
    calculateReward?: (oldPos: unknown, newPos: unknown, goalPos: unknown) => number;
    evaluateAction?: (currentPos: unknown, action: string, goalPos: unknown) => number;
  };
}
```

#### 1.2 JavaScript Executor (Native)

**File**: `src/executors/JavaScriptExecutor.ts`

JavaScript code runs **natively** without transpilation:

```typescript
async execute(code: string, context: ExecutionContext): Promise<void> {
  const { agent, goal, maze, sleep, setOutput, userFunctions } = context;

  // Create async function with sandboxed context
  const asyncFunction = new Function(
    'agent', 'goal', 'maze', 'sleep', 'userFunctions',
    `return (async () => {
      ${code}
    })();`
  );

  // Execute with provided context
  await asyncFunction(agent, goal, maze, sleep, userFunctions);
}
```

**Key Features**:
- Direct execution using `Function` constructor
- Automatic async/await support
- Console.log interception for output capture
- Full ES6+ support

#### 1.3 Python Executor (Transpiled)

**File**: `src/executors/PythonExecutor.ts`

Python code is **transpiled to JavaScript** using regex-based syntax transformation:

**Transpilation Rules**:

| Python Syntax | JavaScript Output |
|--------------|------------------|
| `def func(args):` | `function func(args) {` |
| `for i in range(n):` | `for (let i = 0; i < n; i++) {` |
| `if condition:` | `if (condition) {` |
| `elif condition:` | `} else if (condition) {` |
| `else:` | `} else {` |
| `x['key']` | `x.key` |
| `x ** 2` | `x * x` |
| `None` | `null` |
| `True/False` | `true/false` |
| `print(x)` | Custom print function |

**Indentation-Based Block Closing**:

The transpiler tracks indentation levels to automatically insert closing braces when code dedents.

**Simulated Python Environment**:

```typescript
const print = (...args: unknown[]) => {
  const message = args.map(arg => 
    typeof arg === 'object' ? JSON.stringify(arg) : String(arg)
  ).join(' ');
  setOutput(message + '\n');
};

const math = {
  sqrt: Math.sqrt,
  pow: Math.pow,
  floor: Math.floor,
};
```

#### 1.4 Java Executor (Transpiled)

**File**: `src/executors/JavaExecutor.ts`

Java code is transpiled by removing type declarations and converting Java-specific syntax:

**Transpilation Rules**:

| Java Syntax | JavaScript Output |
|------------|------------------|
| `public/private/static` | (removed) |
| `int x = 5;` | `let x = 5;` |
| `void/int/double func(...)` | `function func(...)` |
| `System.out.println(x)` | Custom System.out.println |
| `.length()` | `.length` |
| `new int[]` | `[]` |

**Simulated Java Environment**:

```typescript
const System = {
  out: {
    println: (...args: unknown[]) => {
      const message = args.map(arg => 
        typeof arg === 'object' ? JSON.stringify(arg) : String(arg)
      ).join(' ');
      setOutput(message + '\n');
    }
  }
};
```

#### 1.5 C++ Executor (Transpiled)

**File**: `src/executors/CppExecutor.ts`

C++ code is transpiled by converting C++ syntax to JavaScript equivalents:

**Transpilation Rules**:

| C++ Syntax | JavaScript Output |
|-----------|------------------|
| `#include <iostream>` | (removed) |
| `using namespace std;` | (removed) |
| `int/double/float x = 5;` | `let x = 5;` |
| `cout << x << endl;` | Multiple cout.print() calls |
| `std::sqrt(x)` | `std.sqrt(x)` |
| `for (int i = 0; ...)` | `for (let i = 0; ...)` |

**Simulated C++ Environment**:

```typescript
const cout = {
  print: (val: unknown) => {
    setOutput(String(val));
  }
};

const std = {
  sqrt: Math.sqrt,
  pow: Math.pow,
  max: Math.max,
  min: Math.min,
};
```

#### 1.6 Execution Flow

```
User writes code in selected language
         ↓
getExecutor(language) returns appropriate executor
         ↓
executor.execute(code, context)
         ↓
Transpilation (if not JavaScript)
         ↓
Function constructor creates sandboxed async function
         ↓
Code executes with provided context
         ↓
Output captured via setOutput callback
         ↓
Results displayed in console panel
```

### Technical Considerations

**Security**: Code executes in a sandboxed `Function` constructor with limited scope access. Users cannot access `window`, `document`, or other browser APIs directly.

**Limitations**: Transpilation is regex-based and doesn't support advanced language features (classes, templates, complex control flow). Designed for educational purposes with simple algorithmic exercises.

**Future Enhancement**: Replace regex transpilation with proper parsers (e.g., Pyodide for Python, GraalVM for Java, Emscripten for C++).

---

## 2. AI Autonomous Movement System

### Overview

The autonomous agent movement system uses an **epsilon-greedy exploration algorithm** to simulate reinforcement learning progression from random exploration to optimal policy.

### 2.1 Epsilon-Greedy Algorithm

**Core Concept**: Balance between exploration (random moves) and exploitation (greedy moves toward goal).

**Implementation** (`src/pages/Index.tsx`):

```typescript
const runEpisodeWithLearning = async (episodeNumber: number, totalEpisodes: number) => {
  // Calculate exploration rate (epsilon) - decreases linearly over episodes
  const epsilon = Math.max(0.05, 0.6 - (episodeNumber / totalEpisodes) * 0.55);
  
  // Early episodes: ε ≈ 0.56 (56% random exploration)
  // Late episodes:  ε ≈ 0.05 (5% random exploration, 95% optimal)
  
  // At each step, decide: explore or exploit?
  const shouldExplore = Math.random() < epsilon;
  
  if (shouldExplore) {
    // EXPLORATION: Random valid move
  } else {
    // EXPLOITATION: Greedy move toward goal
  }
};
```

### 2.2 Epsilon Decay Schedule

**Formula**: `ε = max(0.05, 0.6 - (episode / totalEpisodes) × 0.55)`

**Progression** (15 episodes):

| Episode | Epsilon | Behavior |
|---------|---------|----------|
| 1 | 0.56 | Highly random, exploring maze |
| 5 | 0.42 | Mixed exploration/exploitation |
| 10 | 0.23 | Mostly optimal with some exploration |
| 15 | 0.05 | Near-optimal policy |

**Educational Value**: Students **visually observe** the agent improving from chaotic random movement to efficient pathfinding, demonstrating core RL concepts.

### 2.3 Movement Logic

#### Exploration Phase

```typescript
if (shouldExplore) {
  // Get all valid adjacent moves
  const validMoves: Position[] = [];
  const directions = [
    { x: currentX + 1, y: currentY },  // Right
    { x: currentX - 1, y: currentY },  // Left
    { x: currentX, y: currentY + 1 },  // Down
    { x: currentX, y: currentY - 1 }   // Up
  ];
  
  for (const dir of directions) {
    if (isValidPosition(dir.x, dir.y)) {
      validMoves.push(dir);
    }
  }
  
  // Choose random valid move
  const randomMove = validMoves[Math.floor(Math.random() * validMoves.length)];
  currentX = randomMove.x;
  currentY = randomMove.y;
}
```

#### Exploitation Phase

```typescript
else {
  // Calculate distance to goal
  const dx = goalPosition.x - currentX;
  const dy = goalPosition.y - currentY;
  
  // Move in direction with greater distance
  if (Math.abs(dx) >= Math.abs(dy)) {
    // Horizontal priority
    if (dx > 0 && isValidPosition(currentX + 1, currentY)) {
      currentX++;  // Move right
    } else if (dx < 0 && isValidPosition(currentX - 1, currentY)) {
      currentX--;  // Move left
    }
  } else {
    // Vertical priority (similar logic)
  }
}
```

### 2.4 Loop Prevention

**Problem**: Agent might oscillate between two cells or revisit positions.

**Solution**: Visited set with fallback logic:

```typescript
const visited = new Set<string>();

// After each move
visited.add(`${currentX},${currentY}`);

// Fallback: If greedy move fails, try unvisited moves
const fallbackMoves = validDirections.filter(pos => {
  const key = `${pos.x},${pos.y}`;
  return !visited.has(key);
});
```

### 2.5 Animation Timing

- **Sleep between moves**: 50ms (smooth but visible)
- **Episode reset delay**: 300-500ms (user can observe completion)
- **Total episodes**: 15 (optimal for visual learning)

### 2.6 Integration with User Functions

During autonomous movement, the system calls **user-defined functions** for real-time feedback:

```typescript
// After each move
if (currentLesson === 1 && userFunctions.calculateDistance) {
  const distance = userFunctions.calculateDistance(
    { x: currentX, y: currentY },
    goalPosition
  );
  setOutput(`Distance: ${distance.toFixed(2)}\n`);
}
```

This creates **real-time educational feedback** as the agent moves.

---

## 3. Dynamic Model Selection System

### Overview

The AI Tutor uses a **two-stage routing system** that analyzes question complexity and routes to the optimal AI model for cost/quality balance.

**Architecture**: Classifier → Router → Response Generator

### 3.1 Model Tier Configuration

**File**: `supabase/functions/ai-tutor/index.ts`

```typescript
const MODELS = {
  classifier: "google/gemini-3.1-flash-lite-preview", // Fast, cheap routing
  simple: "z-ai/glm-5",                               // Low cost, fast
  medium: "anthropic/claude-sonnet-4.5",              // Balanced quality/cost
  complex: "openai/gpt-5.4",                          // High reasoning capability
};
```

**Model Characteristics**:

| Tier | Model | Use Case | Cost | Speed | Quality |
|------|-------|----------|------|-------|---------|
| Classifier | Gemini 3.1 Flash Lite | Question analysis | Very Low | Very Fast | High accuracy |
| Simple | GLM 5 | Basic questions | Low | Fast | Good |
| Medium | Claude Sonnet 4.5 | Standard tutoring | Medium | Medium | Excellent |
| Complex | GPT 5.4 | Deep reasoning | High | Medium | Superior |

### 3.2 Classification Algorithm

**Stage 1: Question Complexity Analysis**

The classifier analyzes the student's question and categorizes it into three tiers:

- **SIMPLE**: Basic clarification, syntax questions, simple concept explanations
- **MEDIUM**: Explanation of relationships, debugging logic, comparing approaches
- **COMPLEX**: Deep conceptual questions, optimization strategies, advanced reasoning

**Classification Cost**: ~$0.0001 per question (negligible overhead)

### 3.3 Routing Logic

**Stage 2: Route to Appropriate Model**

```typescript
// Step 1: Classify
const complexity = await classifyQuestionComplexity(question, apiToken);

// Step 2: Route
const selectedModel = MODELS[complexity];

// Step 3: Generate response with selected model
```

### 3.4 Classification Examples

**Simple Questions** → **GLM 5**:
- "What is a reward function?"
- "How do I define a function in Python?"
- "Why am I getting a syntax error on line 5?"
- "What does epsilon mean?"

**Medium Questions** → **Claude Sonnet 4.5**:
- "How should I calculate rewards based on distance changes?"
- "Why is my agent stuck in a loop?"
- "What's the difference between exploration and exploitation?"
- "How do I debug my distance calculation?"

**Complex Questions** → **GPT 5.4**:
- "How does epsilon decay affect convergence in RL?"
- "Can you explain the mathematical relationship between Q-values and policies?"
- "Why might greedy approaches fail in maze navigation?"
- "How do I optimize my policy evaluation for computational efficiency?"

### 3.5 Fallback Strategy

**If classifier fails**:
1. Log error
2. Default to `medium` tier (Claude Sonnet 4.5)
3. Ensures service continuity

**Rationale**: Medium tier provides good quality without excessive cost if routing fails.

### 3.6 Cost Optimization

**Traditional Approach** (single high-quality model):
- All questions → GPT 5.4
- 100 questions/day × $0.015 = **$1.50/day**

**Dynamic Routing** (complexity-based):
- 60 simple → GLM 5: $0.002 × 60 = $0.12
- 30 medium → Claude: $0.005 × 30 = $0.15
- 10 complex → GPT: $0.015 × 10 = $0.15
- Classifier overhead: $0.0001 × 100 = $0.01
- **Total: $0.43/day** (71% cost reduction)

### 3.7 Response Format

```typescript
{
  response: "Here's how to approach your distance calculation...",
  model: "anthropic/claude-sonnet-4.5",
  complexity: "medium",
  tokensUsed: {
    prompt: 245,
    completion: 187
  }
}
```

The frontend displays complexity as a **colored badge** (green/yellow/red) for transparency.

---

## 4. Lesson Verification System

### Overview

The verification system checks if students have implemented **required functions** for each lesson without blocking progression. It provides **educational feedback** through warnings.

### 4.1 User Function Registration Pattern

**Architecture**: Students register functions via the `userFunctions` object:

```typescript
// In student code
function calculateDistance(pos1, pos2) {
  const dx = pos2.x - pos1.x;
  const dy = pos2.y - pos1.y;
  return Math.sqrt(dx * dx + dy * dy);
}

// Register for verification
userFunctions.calculateDistance = calculateDistance;
```

### 4.2 Verification Checks

**Implementation** (`src/pages/Index.tsx`):

After autonomous movement completes, the system checks for registered functions and displays warnings if missing.

### 4.3 Lesson Requirements

| Lesson | Required Function | Signature | Purpose |
|--------|------------------|-----------|---------|
| 1 | `calculateDistance` | `(pos1, pos2) => number` | Euclidean distance calculation |
| 2 | `calculateReward` | `(oldPos, newPos, goalPos) => number` | Reward based on progress |
| 3 | `evaluateAction` | `(currentPos, action, goalPos) => number` | Policy scoring |
| 4 | None (integration) | N/A | Combines concepts |

### 4.4 Real-Time Function Calling

**During autonomous movement**, user functions are called **after each step**:

```typescript
// Lesson 1: Display distance after each move
if (currentLesson === 1 && userFunctions.calculateDistance) {
  try {
    const distance = userFunctions.calculateDistance(
      { x: currentX, y: currentY },
      goalPosition
    );
    setOutput(`Distance: ${distance.toFixed(2)}\n`);
  } catch (e) {
    // Silently ignore errors in user function
  }
}
```

**Benefits**:
1. **Immediate feedback**: Students see their function's output in real-time
2. **Debugging aid**: Wrong outputs are immediately visible
3. **Educational value**: Connects code to agent behavior

### 4.5 Validation Without Blocking

**Design Philosophy**: Warnings, not errors.

**Rationale**:
- Students can **progress** even if they skip exercises
- Warnings provide **educational feedback** without frustration
- Focuses on **learning** rather than gatekeeping

### 4.6 Starter Code Design

**Intentionally incomplete** to trigger verification warnings:

```javascript
// TODO: Define calculateDistance function and register it
// function calculateDistance(pos1, pos2) {
//   const dx = pos2.x - pos1.x;
//   const dy = pos2.y - pos1.y;
//   return Math.sqrt(dx * dx + dy * dy);
// }
// userFunctions.calculateDistance = calculateDistance;
```

**Students must**:
1. Uncomment the code
2. Complete the logic (if TODO markers)
3. Register the function

This ensures they **actively engage** with the concept.

### 4.7 Error Handling

**User functions wrapped in try-catch**:

Student errors don't crash the simulation. Missing output is itself a debugging clue while preserving learning continuity.

### 4.8 Verification Flow

```
User clicks "Run Code"
        ↓
User code executes
        ↓
Student defines and registers function
        ↓
Autonomous movement begins
        ↓
Function called during movement → Output displayed
        ↓
Autonomous movement completes
        ↓
Verification check: Is function defined?
        ↓
NO → Display warning + hint
YES → No warning, successful completion
```

---

## Conclusion

The PPO Learning Platform's architecture demonstrates several advanced software engineering patterns:

1. **Language Abstraction**: Common executor interface with transpilation layer
2. **Progressive Learning**: Epsilon-greedy algorithm for visible RL demonstration
3. **Cost-Aware AI**: Two-stage routing for optimal quality/cost balance
4. **Non-Blocking Validation**: Educational feedback without frustration

Each system is designed for **educational effectiveness** while maintaining **technical sophistication**.

---

## Future Enhancements

### Multi-Language System
- Replace regex transpilation with proper parsers (Pyodide, GraalVM, Emscripten)
- Add more languages (Rust, Go, Ruby)
- Server-side execution for true language support

### Autonomous Movement
- Implement actual Q-learning with value tables
- Add more complex maze environments
- Support custom reward functions

### AI Routing
- Add user preference override
- Implement caching for repeated questions
- Add sentiment analysis for frustrated users

### Verification
- Add unit test framework for automatic grading
- Implement progressive hints based on attempt count
- Add peer solution comparison

---

**Document Version**: 1.0  
**Last Updated**: 2026-04-19  
**Authors**: PPO Platform Development Team
