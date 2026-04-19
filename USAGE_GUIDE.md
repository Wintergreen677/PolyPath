# Multi-Language PPO Learning Platform - Usage Guide

## Overview

The PPO Learning Platform now supports **4 programming languages**:
- 🟨 **JavaScript** (default)
- 🐍 **Python**
- ☕ **Java**  
- ⚙️ **C++**

## User Interface

```
┌─────────────────────────────────────────────────────────────────┐
│  PPO Learning Platform                   [Language: JavaScript ▼]│
│  Learn Proximal Policy Optimization                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌──────────────┐  ┌─────────────────┐  ┌─────────────────┐   │
│  │              │  │ Code Editor     │  │ Tutorial        │   │
│  │   Maze       │  │                 │  │                 │   │
│  │   [Agent]    │  │ // JS Code      │  │ Lesson 1: Intro │   │
│  │              │  │ const x = ...   │  │                 │   │
│  │              │  │                 │  │ [L1][L2][L3][L4]│   │
│  ├──────────────┤  │  [Reset] [Run]  │  │                 │   │
│  │              │  ├─────────────────┤  │                 │   │
│  │  AI Tutor    │  │ Output:         │  │                 │   │
│  │  Chat        │  │ Distance: 12.73 │  │                 │   │
│  │              │  │ ✓ Success!      │  │                 │   │
│  └──────────────┘  └─────────────────┘  └─────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

## How to Use Different Languages

### Step 1: Select Your Language

Click the language dropdown in the top-right corner:

```
┌──────────────────────┐
│ Language Selector    │
├──────────────────────┤
│ ● JavaScript         │ ← Currently selected (default)
│   Python             │
│   Java               │
│   C++                │
└──────────────────────┘
```

### Step 2: Code Updates Automatically

When you select a different language, the code editor automatically loads the starter code for that language:

#### JavaScript Example:
```javascript
// Lesson 1: Understanding the Environment

console.log('Agent starting position:', agent.position);
console.log('Goal position:', goal.position);

// TODO: Calculate horizontal distance (delta X)
const deltaX = 0; // goal.position.x - agent.position.x
```

#### Python Example:
```python
# Lesson 1: Understanding the Environment

print('Agent starting position:', agent.position)
print('Goal position:', goal.position)

# TODO: Calculate horizontal distance (delta X)
delta_x = 0  # goal.position.x - agent.position.x
```

#### Java Example:
```java
// Lesson 1: Understanding the Environment

System.out.println("Agent starting position: " + agent.position);
System.out.println("Goal position: " + goal.position);

// TODO: Calculate horizontal distance (delta X)
int deltaX = 0; // goal.position.x - agent.position.x
```

#### C++ Example:
```cpp
// Lesson 1: Understanding the Environment

cout << "Agent starting position: " << agent.position << endl;
cout << "Goal position: " << goal.position << endl;

// TODO: Calculate horizontal distance (delta X)
int deltaX = 0; // goal.position.x - agent.position.x
```

### Step 3: Complete the Exercise

1. Read the TODO comments
2. Replace `0` with the correct calculation
3. Click **"Run"** button

### Step 4: See Results

The platform will:
1. ✅ Execute your code
2. 📊 Display output in the Output section
3. 🎬 Animate the agent moving in the maze
4. ✓ Show success message

Example Output:
```
Running your code...
Agent starting position: {"x":0,"y":0}
Goal position: {"x":9,"y":9}
Initial distance: 12.73

Watch the agent move!

✓ Success!
```

## Language Switching Behavior

### What Happens When You Switch Languages?

1. **Code resets** to the starter code for the new language
2. **Output clears** for a fresh start
3. **Lesson stays the same** (if you're on Lesson 2, you stay on Lesson 2)
4. **Maze state preserved** (agent position doesn't change)

### Best Practices

✅ **DO**: Complete a lesson in one language before switching
✅ **DO**: Use language switching to compare solutions
✅ **DO**: Try the same lesson in multiple languages

❌ **DON'T**: Switch languages mid-solution (your progress will be lost)
❌ **DON'T**: Expect code from one language to work in another

## Available Features by Language

| Feature | JavaScript | Python | Java | C++ |
|---------|-----------|--------|------|-----|
| Basic syntax | ✅ | ✅ | ✅ | ✅ |
| Functions | ✅ | ✅ | ✅ | ✅ |
| Loops | ✅ | ✅ | ✅ | ✅ |
| Math operations | ✅ | ✅ | ✅ | ✅ |
| Console output | ✅ | ✅ | ✅ | ✅ |
| Async operations | ✅ | ✅ | ✅ | ✅ |
| Maze integration | ✅ | ✅ | ✅ | ✅ |

## Lesson Compatibility

All 4 lessons are available in all 4 languages:

| Lesson | JavaScript | Python | Java | C++ |
|--------|-----------|--------|------|-----|
| L1: Distance Calculation | ✅ | ✅ | ✅ | ✅ |
| L2: Reward Function | ✅ | ✅ | ✅ | ✅ |
| L3: Policy Evaluation | ✅ | ✅ | ✅ | ✅ |
| L4: Full PPO Algorithm | ✅ | ✅ | ✅ | ✅ |

## Keyboard Shortcuts

- **Ctrl/Cmd + Enter**: Run code
- **Escape**: Clear output
- **Tab**: Indent in code editor

## Troubleshooting

### Code doesn't run
- Check for syntax errors in your code
- Make sure you're using the correct language syntax
- Look at the error message in the Output section

### Wrong language showing
- Click the language dropdown and select the correct language
- The code will automatically update

### Maze doesn't animate
- Make sure your code executed successfully (check for ✓ Success!)
- The animation plays automatically after code execution
- For Lesson 4, the animation is integrated into the training loop

## Tips for Learning

1. **Start with your preferred language** - Pick the language you're most comfortable with
2. **Try all languages** - See how different languages express the same concepts
3. **Compare solutions** - Switch languages after completing a lesson to see different approaches
4. **Use the AI Tutor** - Ask questions in the chat if you get stuck
5. **Read the tutorial** - The right panel has detailed explanations

## Example: Switching Languages Mid-Lesson

### Scenario: You complete Lesson 1 in JavaScript

```javascript
// Your completed JavaScript code
const deltaX = goal.position.x - agent.position.x;
const deltaY = goal.position.y - agent.position.y;
const initialDistance = Math.sqrt(deltaX * deltaX + deltaY * deltaY);
```

### Switch to Python → See the Python version:

```python
# Python starter code (fresh, not your solution)
delta_x = 0  # goal.position.x - agent.position.x
delta_y = 0  # goal.position.y - agent.position.y
initial_distance = 0  # math.sqrt(delta_x ** 2 + delta_y ** 2)
```

**Note**: Your JavaScript solution is not automatically converted. This is intentional - it's a learning exercise to implement the same logic in different languages!

## Summary

🎯 **Quick Start**: Select language → Complete TODO → Run → Watch maze!

📚 **Learning Path**: Do all 4 lessons in one language first, then try other languages

🔄 **Comparison**: Switch languages to see different syntax for same concepts

---

**Have fun learning PPO in your favorite programming language!** 🚀
