---
name: plan-and-execute
description: Automatically plan and execute requirements. Creates a markdown task list with the UpdatePlan tool, and systematically executes each task while updating progress. Use when working with task planning or when you need to break down and execute complex multi-step requirements.
---

# Plan and Execute

This Skill helps you automatically plan and execute requirements. It creates a structured markdown task list with the UpdatePlan tool and systematically works through each task while keeping progress visible.

## Quick Start

1. Analyze the requirements and explore enough project context
2. Clarify unclear or ambiguous requirements with AskUserQuestion
3. Create a markdown task list by calling the UpdatePlan tool
4. Execute tasks one by one, updating the plan in real time
5. Revise the remaining plan as new context appears

## Instructions

### Step 1: Analyze the requirements

Identify the requirements from the available context. Explore the project enough to make the plan concrete and accurate. If the original requirements are unclear, incomplete, or ambiguous, call AskUserQuestion before creating the task list.

### Step 2: Create the task list

Create a structured markdown task list and pass it to UpdatePlan as the `plan` string:

```json
{
  "plan": "## Task List\n\n- [ ] Task 1 description\n- [ ] Task 2 description\n- [ ] Task 3 description"
}
```

Break down complex requirements into specific, actionable tasks. Call UpdatePlan with the full markdown task list.

### Step 3: Execute tasks systematically

For each task:
1. **Refresh the plan**: Before starting and after completing each task, re-evaluate context. Update remaining tasks when scope, order, blockers, or follow-up work changes.
2. **Mark as in progress**: Call UpdatePlan with `[>]`
3. **Execute the task**: Use appropriate tools
4. **Mark as completed**: Call UpdatePlan with `[x]`

Important rules:
- Always call UpdatePlan BEFORE starting work on a task
- Always call UpdatePlan IMMEDIATELY after completing a task
- Always pass the complete current markdown task list, not a partial diff
- Never work on multiple tasks simultaneously
- Remove tasks that are no longer relevant, add newly discovered tasks before working on them
- If you encounter errors, keep the task as `[>]` and create new tasks to resolve blockers

### Step 4: Handle task breakdown

If a task is more complex than expected:
1. Keep the current task as `[>]`
2. Call UpdatePlan with new sub-tasks indented below it:
   ```markdown
   - [>] Main task
     - [ ] Sub-task 1
     - [ ] Sub-task 2
   ```
3. Complete sub-tasks first, then mark the main task as `[x]`

### Step 5: Final verification

After all tasks are `[x]`:
1. Review the original requirements
2. Run any final checks (tests, builds, linting)
3. Call UpdatePlan with every task marked `[x]`

## Task State Symbols

- `[ ]` - Pending
- `[>]` - In progress
- `[x]` - Completed
- `[!]` - Blocked

## When to Use This Skill

Use when:
1. Complex multi-step tasks — 3+ distinct steps
2. Feature implementation — building new functionality from requirements
3. Bug fixing — need to investigate, fix, and verify
4. Refactoring — multiple files or components need changes
5. Need progress tracking — want visible progress without editing source files

Skip when:
1. Single simple task
2. Trivial changes that don't need planning
3. Informational requests without execution
4. User only wants brainstorming or high-level explanation

## Best Practices

1. Be specific with tasks: "Add login button to navbar" not "Update UI"
2. Keep tasks atomic: each independently completable
3. Update immediately: don't batch status updates
4. One task at a time: never mark multiple tasks as `[>]`
5. Handle blockers by creating new tasks to resolve them
6. Verify completion before marking `[x]`

## Advanced Usage

### Handling dependencies

Order tasks properly:
```markdown
- [ ] Create database schema
- [ ] Implement API endpoints (depends on schema)
- [ ] Build frontend forms (depends on API)
```

### Using sub-tasks

For complex tasks:
```markdown
- [>] Implement authentication system
  - [x] Set up JWT library
  - [>] Create login endpoint
  - [ ] Create logout endpoint
  - [ ] Add token refresh logic
```

### Adding notes

Add implementation notes or findings:
```markdown
- [x] Investigate performance issue
  - Note: Found N+1 query in user loader
  - Solution: Added dataloader batching
```

## Workflow Summary

1. Analyze requirements and relevant project context
2. Call AskUserQuestion if requirements are unclear or ambiguous
3. Call UpdatePlan with the structured markdown task list
4. Refresh the remaining plan before the first task
5. For each task: Update to `[>]` → Execute → Update to `[x]` → Re-evaluate remaining tasks
6. Call UpdatePlan with all tasks completed and summarize the result

This approach keeps planning and progress tracking in the UpdatePlan display, leaving source materials unchanged unless the actual task requires editing them.
