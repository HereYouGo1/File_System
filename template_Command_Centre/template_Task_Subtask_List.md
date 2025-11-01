# [Project Name] - Implementation Task List

This document tracks all tasks and subtasks for the complete [Project Name] project implementation.

---

## **PHASE 1: [Phase Name]**
*[Brief description of what this phase accomplishes and why it's first]*

### ☐ Task 1: [Task Name]
- **Description:** [What this task accomplishes]
- **Actions:**
  - [ ] [Specific action item 1]
  - [ ] [Specific action item 2]
  - [ ] [Specific action item 3]
- **Estimated tokens:** ~[X-Y]k
- **Dependencies:** [None (foundational) | Task X (what dependency provides)]
- **Status:** [Not started | In progress | ✅ Completed]

---

### ☐ Task 2: [Task Name]
- **Description:** [What this task accomplishes]
- **Actions:**
  - [ ] [Specific action item 1]
  - [ ] [Specific action item 2]
  - [ ] [Specific action item 3]
- **Estimated tokens:** ~[X-Y]k
- **Dependencies:** Task 1 ([what dependency provides])
- **Status:** [Not started | In progress | ✅ Completed]

---

### ☐ Task 3: [Task Name with Subtasks]
- **Description:** [What this task accomplishes]
- **Subtasks:**
  - [ ] **3.1: [Subtask Name]**
    - [Detailed description of what this subtask does]
    - [Specific deliverables or actions]
  - [ ] **3.2: [Subtask Name]**
    - [Detailed description]
    - [Specific deliverables or actions]
  - [ ] **3.3: [Subtask Name]**
    - [Detailed description]
    - [Specific deliverables or actions]
- **Estimated tokens:** ~[X-Y]k
- **Dependencies:** Task 2 ([what dependency provides])
- **Status:** [Not started | In progress | ✅ COMPLETE]
- **Notes:** [Any special notes about this task, like numbering systems, key considerations, etc.]

---

## **PHASE 2: [Phase Name]**
*[Brief description of what this phase accomplishes and its relationship to Phase 1]*

### ☐ Task 4: [Task Name]
- **Description:** [What this task accomplishes]
- **Actions:**
  - [ ] [Specific action item 1]
  - [ ] [Specific action item 2]
  - [ ] [Specific action item 3]
- **Estimated tokens:** ~[X-Y]k
- **Dependencies:** Phase 1 complete ([why this dependency matters])
- **Status:** [Not started | In progress | ✅ Completed]

---

### ☐ Task 5: [Task Name]
- **Description:** [What this task accomplishes]
- **Actions:**
  - [ ] [Specific action item 1]
  - [ ] [Specific action item 2]
- **Estimated tokens:** ~[X-Y]k
- **Dependencies:** Task 4 ([what dependency provides])
- **Status:** [Not started | In progress | ✅ Completed]

---

[Continue with remaining tasks...]

---

## **Summary**

- **Total Tasks:** [X]
- **Phase 1 Tasks:** [X] ([brief phase description])
- **Phase 2 Tasks:** [X] ([brief phase description])
- **[Phase N] Tasks:** [X] ([brief phase description])
- **Estimated Total Tokens:** ~[X-Y]k across all tasks
- **Individual Task Range:** [X-Y]k tokens each (Task X is largest at [X-Y]k due to [reason])

---

## **Granularity Guidelines**

**Token Limits:**
- Subtasks should be estimated to take approximately **90-100k tokens maximum** (smaller is better)
- **Preference:** Split large tasks into two smaller sub-tasks rather than exceeding the 100k token limit
  - Example: Two 60k token subtasks are strongly preferred over one 120k token subtask

**Exception:**
You may keep a subtask slightly larger than 100k tokens (e.g., 110k) if splitting it would create unnecessary context duplication AND the subtask meets both criteria:
1. It's low-risk (unlikely to cause problems)
2. It's nearly certain to complete within the larger token limit

**Reasoning:**
- Ensures tasks get completed within the context window available
- Provides buffer context room in case the sub-task doesn't go as according to plan
- Ensures the agent has enough room to update the Agent Handoff file for the next agent
  - **Available for subtask:** ~90k - 115k tokens
  - Task execution: ~90-100k tokens (target) → ~115k tokens (hard cap)
  - Updating handoff file: ~5-15k tokens (estimated)

**Important:** Smaller subtasks are always preferable - break work down as granularly as practical to minimize risk of context issues

---

## **Dependency Ordering**

- Tasks and subtasks must be ordered logically based on dependencies
- Ensures optimal development sequence at both task and subtask levels
- Each task should clearly state what it depends on and why

---

## **Task Status Indicators**

- **☐** - Not started
- **☑** - In progress (optional, or use note in Status field)
- **✅** - Completed

**Checkbox Format:**
- `- [ ]` for incomplete items
- `- [x]` for complete items
- Agents can check these off by editing `- [ ]` to `- [x]`

---

## **Notes**

- All tasks are dependency-ordered - complete in sequence
- Within each phase, tasks build on previous work
- Checkbox format allows easy tracking as implementation progresses
- Token estimates include safety margins for unexpected complexity
- Update this file as tasks are completed by checking off items
- Add notes to tasks as needed to capture important decisions or context
