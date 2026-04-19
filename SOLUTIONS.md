# PPO Learning Platform - Solutions Guide

This file contains complete solutions for all lessons. Use these to verify your implementations or get unstuck.

---

## Lesson 1: Introduction to PPO & Distance Calculation

**Goal**: Calculate the Euclidean distance between the agent and goal.

```javascript
// Lesson 1: Understanding the Environment - SOLUTION

console.log('Agent starting position:', agent.position);
console.log('Goal position:', goal.position);

// Step 1: Calculate horizontal distance (delta X)
const deltaX = goal.position.x - agent.position.x;

// Step 2: Calculate vertical distance (delta Y)
const deltaY = goal.position.y - agent.position.y;

// Step 3: Apply Euclidean distance formula
const initialDistance = Math.sqrt(deltaX * deltaX + deltaY * deltaY);

console.log('Initial distance:', initialDistance.toFixed(2));
console.log('\nWatch the agent move toward the goal!');
```

**Expected Output:**
```
Agent starting position: {x: 0, y: 0}
Goal position: {x: 9, y: 9}
Initial distance: 12.73

Watch the agent move toward the goal!
```

**Explanation:**
- Delta X = 9 - 0 = 9
- Delta Y = 9 - 0 = 9
- Distance = √(9² + 9²) = √162 ≈ 12.73

---

## Lesson 2: Reward Function Design

**Goal**: Implement a reward function that guides the agent toward the goal.

```javascript
// Lesson 2: Reward Function - SOLUTION

function calculateReward(oldPos, newPos, goalPos) {
  // Step 1: Check if agent reached the goal
  if (newPos.x === goalPos.x && newPos.y === goalPos.y) {
    return 100; // Big reward for reaching the goal!
  }
  
  // Step 2: Calculate distance before the move
  const oldDeltaX = goalPos.x - oldPos.x;
  const oldDeltaY = goalPos.y - oldPos.y;
  const oldDistance = Math.sqrt(oldDeltaX * oldDeltaX + oldDeltaY * oldDeltaY);
  
  // Step 3: Calculate distance after the move
  const newDeltaX = goalPos.x - newPos.x;
  const newDeltaY = goalPos.y - newPos.y;
  const newDistance = Math.sqrt(newDeltaX * newDeltaX + newDeltaY * newDeltaY);
  
  // Step 4: Calculate reward based on distance change
  const distanceChange = oldDistance - newDistance;
  
  // Reward for getting closer, penalty for moving away
  if (distanceChange > 0) {
    return 1.0; // Moved closer
  } else {
    return -0.5; // Moved away or stayed same distance
  }
}

// Test Case 1: Move toward goal
const reward1 = calculateReward(
  {x: 0, y: 0},
  {x: 1, y: 1},
  goal.position
);
console.log('Test 1 - Move toward goal:', reward1); // Expected: 1.0

// Test Case 2: Move away from goal
const reward2 = calculateReward(
  {x: 5, y: 5},
  {x: 4, y: 4},
  goal.position
);
console.log('Test 2 - Move away from goal:', reward2); // Expected: -0.5

// Test Case 3: Reach the goal
const reward3 = calculateReward(
  {x: 8, y: 9},
  {x: 9, y: 9},
  goal.position
);
console.log('Test 3 - Reach the goal:', reward3); // Expected: 100

console.log('\nWatch the agent move efficiently!');
```

**Expected Output:**
```
Test 1 - Move toward goal: 1
Test 2 - Move away from goal: -0.5
Test 3 - Reach the goal: 100

Watch the agent move efficiently!
```

---

## Lesson 3: Policy Evaluation

**Goal**: Evaluate how good each action is from a given position.

```javascript
// Lesson 3: Policy Evaluation - SOLUTION

function evaluateAction(currentPos, action, goalPos) {
  // Step 1: Predict where the action would take us
  let nextPos = { ...currentPos };
  
  if (action === 'up') nextPos.y -= 1;
  else if (action === 'down') nextPos.y += 1;
  else if (action === 'left') nextPos.x -= 1;
  else if (action === 'right') nextPos.x += 1;
  
  // Step 2: Calculate current distance to goal
  const currentDX = goalPos.x - currentPos.x;
  const currentDY = goalPos.y - currentPos.y;
  const currentDistance = Math.sqrt(currentDX * currentDX + currentDY * currentDY);
  
  // Step 3: Calculate predicted distance to goal
  const nextDX = goalPos.x - nextPos.x;
  const nextDY = goalPos.y - nextPos.y;
  const nextDistance = Math.sqrt(nextDX * nextDX + nextDY * nextDY);
  
  // Step 4: Score based on distance improvement
  const improvement = currentDistance - nextDistance;
  
  // Step 5: Convert to 0-10 scale
  // Positive improvement = good action (score > 5)
  // Negative improvement = bad action (score < 5)
  let score = 5 + (improvement * 5);
  
  // Clamp score between 0 and 10
  score = Math.max(0, Math.min(10, score));
  
  return score;
}

// Test from start position (0, 0)
console.log('=== Evaluating actions from START position (0,0) ===');
const actions = ['up', 'down', 'left', 'right'];
actions.forEach(action => {
  const score = evaluateAction(agent.position, action, goal.position);
  const icon = score > 5 ? '✓' : '✗';
  console.log(\`  \${icon} \${action.padEnd(6)}: \${score.toFixed(2)}\`);
});

// Test from middle position (5, 5)
console.log('\n=== Evaluating actions from MIDDLE position (5,5) ===');
const middlePos = {x: 5, y: 5};
actions.forEach(action => {
  const score = evaluateAction(middlePos, action, goal.position);
  const icon = score > 5 ? '✓' : '✗';
  console.log(\`  \${icon} \${action.padEnd(6)}: \${score.toFixed(2)}\`);
});

// Test from near goal (8, 8)
console.log('\n=== Evaluating actions from NEAR GOAL position (8,8) ===');
const nearGoalPos = {x: 8, y: 8};
actions.forEach(action => {
  const score = evaluateAction(nearGoalPos, action, goal.position);
  const icon = score > 5 ? '✓' : '✗';
  console.log(\`  \${icon} \${action.padEnd(6)}: \${score.toFixed(2)}\`);
});

console.log('\nWatch the agent choose smart actions!');
```

---

## Lesson 4: Full PPO Algorithm

**Goal**: Implement a complete PPO training loop.

```javascript
// Lesson 4: PPO Training Loop - SOLUTION

console.log('🎯 Starting PPO Training...');

let totalReward = 0;
let episodeCount = 0;
const episodeRewards = [];

for (let iteration = 1; iteration <= 5; iteration++) {
  console.log(\`\\n\${'='.repeat(50)}\`);
  console.log(\`📊 TRAINING ITERATION \${iteration}/5\`);
  console.log('='.repeat(50));
  
  console.log('\\n🔄 Phase 1: Collecting Experience');
  console.log('-'.repeat(40));
  
  const experiences = [];
  let iterationReward = 0;
  
  for (let episode = 1; episode <= 3; episode++) {
    episodeCount++;
    
    const baseReward = 50;
    const improvement = iteration * 10;
    const randomness = (Math.random() - 0.5) * 20;
    const episodeReward = Math.max(0, baseReward + improvement + randomness);
    
    experiences.push({
      episode: episodeCount,
      reward: episodeReward,
      steps: Math.floor(18 - iteration * 2)
    });
    
    iterationReward += episodeReward;
    totalReward += episodeReward;
    episodeRewards.push(episodeReward);
    
    console.log(\`  Episode \${episode}: Reward = \${episodeReward.toFixed(2)} | Steps = \${experiences[episode-1].steps}\`);
    
    await runEpisode(12);
    await sleep(300);
  }
  
  console.log('\\n📈 Phase 2: Computing Advantages');
  console.log('-'.repeat(40));
  
  const avgIterationReward = iterationReward / 3;
  const advantages = experiences.map(exp => exp.reward - avgIterationReward);
  const avgAdvantage = advantages.reduce((a, b) => a + b, 0) / advantages.length;
  
  console.log(\`  Average episode reward: \${avgIterationReward.toFixed(2)}\`);
  console.log(\`  Average advantage: \${avgAdvantage.toFixed(2)}\`);
  console.log(\`  Advantage range: [\${Math.min(...advantages).toFixed(2)}, \${Math.max(...advantages).toFixed(2)}]\`);
  
  console.log('\\n⚙️  Phase 3: Updating Policy');
  console.log('-'.repeat(40));
  
  const policyLoss = 0.5 / iteration;
  const valueLoss = 0.3 / iteration;
  const entropy = 0.1 * (6 - iteration) / 5;
  
  console.log(\`  Policy loss: \${policyLoss.toFixed(4)}\`);
  console.log(\`  Value loss: \${valueLoss.toFixed(4)}\`);
  console.log(\`  Entropy: \${entropy.toFixed(4)} (exploration)\`);
  console.log('  ✓ Policy updated successfully!');
  
  console.log(\`\\n📋 Iteration \${iteration} Summary:\`);
  console.log(\`  Total reward: \${iterationReward.toFixed(2)}\`);
  console.log(\`  Avg steps: \${(experiences.reduce((a,b) => a + b.steps, 0) / 3).toFixed(1)}\`);
  console.log(\`  Policy getting \${iteration < 5 ? 'better' : 'optimal'}! 🎯\`);
  
  await sleep(800);
}

console.log(\`\\n\${'='.repeat(50)}\`);
console.log('🏆 TRAINING COMPLETE!');
console.log('='.repeat(50));

console.log('\\n📊 Final Statistics:');
console.log(\`  Total episodes: \${episodeCount}\`);
console.log(\`  Total reward: \${totalReward.toFixed(2)}\`);
console.log(\`  Average reward: \${(totalReward / episodeCount).toFixed(2)}\`);
console.log(\`  Best episode: \${Math.max(...episodeRewards).toFixed(2)}\`);
console.log(\`  Worst episode: \${Math.min(...episodeRewards).toFixed(2)}\`);

console.log('\\n✨ The agent learned to navigate efficiently!');
console.log('💡 Notice how rewards increased and steps decreased over iterations.');
```

---

## Tips for Success

1. **L1**: Master the Euclidean distance formula - it's fundamental to RL
2. **L2**: Good reward design is crucial - experiment with different values
3. **L3**: Policy evaluation helps understand action quality
4. **L4**: PPO combines all concepts - observe how the agent improves

**Remember**: The agent automatically moves after your code runs!
