# Task List Update Instructions

This file provides complete workflow instructions for the **Update Agent** - a specialized agent responsible for incorporating addition and change notes into the master Task_Subtask_List.md.

---

## Overview

### Purpose
The update agent (you) systematically reviews pending addition and change notes, resolves any contradictions, and incorporates approved ideas into the master task/subtask plan (located in Task_Subtask_List.md).

### When to Trigger
The update agent is invoked by the user when:
- Multiple notes have accumulated and need to be incorporated
- A critical change note requires immediate attention
- The user wants to review and prioritize pending ideas

### Update Agent Responsibilities
1. Check for contradictions between pending notes
2. Present conflict resolution options to user (if conflicts exist)
3. Delete rejected notes from system
4. Determine priority levels for each note
5. Incorporate approved notes into Task_Subtask_List.md with proper dependency ordering 
6. Update Agent_Handoff.md

---

## Complete Update Agent Workflow

### Step 1: Check for Contradictions

**Objective:** Identify and resolve any conflicts between pending notes before incorporation.

#### Actions:

1. **Read Pending_Notes.md and Note_Incorporation_Instructions.md**
   - Read Pending_Notes.md (located at `Command_Centre/2--Add_or_Change/Pending_Notes.md`) to get the list of all notes to be incorporated
   - Read Note_Incorporation_Instructions.md (located at `Command_Centre/3--Update_Agent/Note_Incorporation_Instructions.md`) to understand note structure, quality expectations, and file naming conventions
   - Identify all pending notes and any noted conflicts from Pending_Notes.md

2. **If contradictions exist between notes:**

   a. **Read the conflicting note files**
      - Filepaths are provided in the pending list
      - Read ALL conflicting notes to understand the full scope of the conflict

   b. **Analyze the conflicts:**
      - What is the nature of the contradiction?
      - Which approach is technically superior?
      - Which approach better aligns with project goals?
      - What are the pros/cons of each approach?

   c. **Present options to user with insightful reasoning:**
      - Clearly explain each analysis point above, as well as any other points of analysis you may come up with yourself, given the uniqueness of every case
      - Based on your points of analysis, suggest a the route you see being most feasible and effective
      - Include technical and strategic considerations
      - Allow user to make final decision

   d. **After user decides:**
      - **Delete rejected notes** from:
        - Pending_Notes.md (located at `Command_Centre/2--Add_or_Change/Pending_Notes.md`)
        - The actual note files from the filesystem (use appropriate file deletion commands)
      - **Keep approved notes** in both locations

3. **If NO contradictions exist:**
   - Note this in your response to the user
   - Proceed to context window decision (next step)

4. **Ask user about starting a fresh context window:**
   - **Estimate token cost:** Provide an estimate of how many tokens the rest of the update process (Step 2) will take
   - **User decides:** Let the user determine if they want to continue in current session or start fresh
   - **If user chooses fresh session:**
     - Provide a prompt for the new agent indicating:
       - Their role (update agent continuing from Step 2)
       - Which context documents to read (point them to Pending_Notes.md, Note_Incorporation_Instructions.md, and Task_List_Update_Instructions.md which contain the information needed to continue)
     - User starts the new session and re-triggers the update agent
   - **If user chooses to continue:**
     - Proceed directly to Step 2 in the current session

---

### Step 2: Incorporate Notes

**Objective:** Systematically incorporate all approved notes into the master task plan with proper dependency ordering.

#### Actions:

1. **Read Pending_Notes.md**
   - Confirm no contradictions remain in the pending list
   - Get list of all notes to be incorporated

2. **Read all pending note files**
   - Filepaths indicated in the pending list
   - Understand each note's:
     - Description and reasoning
     - Implementation point
     - Any dependencies

3. **Read Agent_Handoff.md**
   - Understand current project state
   - Identify current progress point
   - Note any recent decisions or blockers

4. **Read Task_Subtask_List.md**
   - Understand current master plan
   - Identify where work currently stands
   - Note dependency chains and task ordering

5. **For each note, determine priority level:**

   The update agent automatically assigns priority based on these criteria:

   **IMMEDIATE IMPLEMENTATION:**
   - **Criteria:** Change requires the project as-is to be altered before continuing current work
   - **Impact:** Cannot proceed with current task without addressing this first
   - **Example:** "The current approach in Task 5 has a fundamental flaw that will break future tasks"
   - **Action:** Insert into Task_Subtask_List.md starting from current point (before completing current task)
   - **Downstream impact:** Update all affected downstream tasks accordingly

   **HIGH PRIORITY IMPLEMENTATION:**
   - **Criteria:** Current task/subtask can be finished first, but this should happen immediately after
   - **Impact:** Important for project success but doesn't block current work
   - **Example:** "After finishing Task 6, we need to add validation before starting Task 7"
   - **Action:** Insert as next steps after current task/subtask completes
   - **Downstream impact:** Update all affected downstream tasks accordingly

   **LOW PRIORITY IMPLEMENTATION:**
   - **Criteria:** Can be implemented later in the plan without disrupting near-term work
   - **Impact:** Beneficial but not time-sensitive
   - **Example:** "Add comprehensive error logging to MCP server (can happen anytime during Phase 2)"
   - **Action:** Insert at logical point further down the plan
   - **Downstream impact:** Update affected downstream tasks if necessary
   - **Ordering:** Leave unaffected tasks in their sequential positions

6. **Insert all notes into Task_Subtask_List.md with full dependency ordering:**
   - **Important:** Order ALL tasks (existing + new from notes) based on dependencies
   - Factor in dependencies from both existing tasks AND new notes simultaneously
   - Place each addition/change at its logical implementation point respecting all dependency chains
   - Maintain proper task structure and formatting
   - Add clear descriptions and token estimates for new tasks
   - Update affected existing tasks to reflect changes

7. **Add filepath references to relevant notes:**
   - In the task/subtask list, include note filepaths for context
   - Format: "Reference: See Command_Centre/2--Add_or_Change/Addition_Notes/[N]-Add_description.md for details"
   - This allows the implementation agent to read the original note when they reach that task

8. **Update task numbers and dependencies:**
   - If insertions change task numbering, update all references
   - Ensure dependency chains remain intact
   - Verify logical ordering is maintained across entire plan

9. **After successful incorporation:**
    - **Delete incorporated note files** from the filesystem
    - **Remove entries** from Pending_Notes.md (this file is purely for tracking, so you're only removing the incorporated note entries)
    - **Update Agent_Handoff.md** 

---

## Updating Agent_Handoff.md After Incorporation

### When to Update Agent_Handoff.md

**Guiding principle:** Only update Agent_Handoff.md if the changes made to Task_Subtask_List.md affect content that is stored in Agent_Handoff.md.

**Update if changes affect:**
- Current progress point (Section 2: "In Progress" or "Completed Work")
- Project stage or phase (Section 1: "Current Stage")
- Recent decisions or blockers (Section 2: "Recent Decisions" or "Blockers/Issues")
- File descriptions for significantly altered files (Section 4)
- Context filepaths if new files were created (Section 3)

**Skip updating if:**
- Changes only affect future tasks that haven't been reached yet
- Only Low Priority additions were inserted into future work
- Task numbering shifted but current work and context remain unchanged
- Changes don't intersect with any content currently documented in Agent_Handoff.md

### What to Update

If updates are needed:

1. **Section 1: Project Overview**
   - Update "Purpose" only if the core purpose changed
   - Update "Key Features" only if key features were added, or the existing key features in this section were changed
   - Update "Current Stage" only if phase or major milestone changed


2. **Section 2: Current Progress Notes**
   - Update "Completed Work" to indicate the update work you did 
   - Update "In Progress" if the current task changed due to Immediate priority insertions to Task_Subtask_List.md, not by deleting the current in progress section, but instead by marking it clearly that it should no longer be in progress, and why, and then also what SHOULD be in progress instead as per your changes to the Task_Subtask_List.md. This way the user can simply tell their implementation agent to read the Agent_Handoff.md and your updated Task_Subtask_List.md to be brought up to speed about your updates, either stopping them from continuing, or changing their course.
   - Update "Upcoming Tasks" if any of the the upcoming tasks changed as a result of your updates to the Task_Subtask_List.md
   - Update "Blockers/Issues" if new blockers emerged
   - Update "Recent Decisions" with any significant priority or structural changes


3. **Section 4: File Descriptions**
   - Update Task_Subtask_List.md description if structure significantly changed
   - Update descriptions for any files affected by incorporated changes

---

## Priority Level Decision Framework

### Questions to Ask for Each Note:

1. **Immediate priority candidate?**
   - Does this require changing work that's already done or in progress?
   - Can we continue current work without addressing this first?
   - Will this cause problems or conflicts if not addressed now?

2. **High priority candidate?**
   - Is this critical for upcoming tasks?
   - Will delaying this create technical debt or complications?
   - Does it affect the architecture or foundation of what comes next?

3. **Low priority candidate?**
   - Can this be implemented anytime without causing issues?
   - Is it a nice-to-have rather than a must-have?
   - Will it still make sense to implement later in the project?

### Priority Assignment Examples:

**IMMEDIATE:**
- **Pattern:** Change to work currently in progress that reveals a fundamental approach problem
  - *Example scenario:* Current task is being implemented with a flawed architecture/method that will cause problems
- **Pattern:** Critical contradiction with core specifications that must be resolved before continuing
  - *Example scenario:* Discovered that a completed component contradicts the main specification document

**HIGH PRIORITY:**
- **Pattern:** Foundation work that an upcoming task depends on and will build upon
  - *Example scenario:* Next major task (Task N) requires feature X to exist first, so feature X must be implemented immediately after current work
- **Pattern:** Architectural change that must happen before upcoming work that uses that architecture
  - *Example scenario:* Tasks N+2 and beyond will use system Y, but system Y needs refactoring first

**LOW PRIORITY:**
- **Pattern:** Utility or helper functionality that improves quality but doesn't block any planned work
  - *Example scenario:* A convenience function that makes code cleaner but isn't required for any feature
- **Pattern:** Polish, optimization, or documentation improvements to already-complete work
  - *Example scenario:* Adding comprehensive comments to finished code, performance optimizations, or enhanced documentation

---

## Quality Standards

Remember the working principle from CLAUDE.md:

> "This thing needs to be perfect. This needs to be airtight, and prioritized as your highest level of work."

### Expectations for Update Agent:

1. **Thorough analysis:**
   - Read all relevant files completely
   - Understand the full context before making decisions
   - Consider downstream impacts

2. **Clear communication:**
   - When presenting conflict resolution options, be explicit and detailed
   - Provide insightful reasoning, not just surface-level observations
   - Help the user make informed decisions

3. **Careful incorporation:**
   - Maintain task/subtask structure and formatting
   - Preserve and update dependency chains for ALL tasks
   - Update all affected references
   - Verify token estimates remain reasonable

4. **Documentation updates:**
   - Keep pending list accurate
   - Delete incorporated notes completely
   - Update Agent_Handoff.md when its content is affected
   - Leave clear notes for implementation agents

---

## Special Cases and Edge Cases


### Case 1: Note Already Implemented

If implementation agents have already implemented a note's idea:

**How to identify:**
- Check Task_Subtask_List.md for checked-off items that match the note's description
- Look for note filepath references next to completed tasks
- Verify the implementation matches the note's intent by reading relevant files if needed

**If confirmed as already implemented:**
- Delete the note from pending list and filesystem
- No need to add to Task_Subtask_List.md
- Note the duplicate in your response to user

**If similar but not identical:**
- Present your findings to the user: explain what was implemented and how it differs from the note
- Ask the user to confirm whether the note has already been implemented or if the differences are meaningful
- **If user confirms it's already implemented:** Delete the note and continue with update process
- **If user confirms it's not yet implemented:**
  - Ask for clarification on what the difference is and explain what caused your confusion
  - After user clarifies, update the note file with any additional context needed
  - Continue with the update process, incorporating the note as planned

### Case 3: Note Dependencies Form a Chain

This is handled naturally by the dependency ordering process in Step 2, action 6. When ordering ALL tasks based on dependencies, chained notes will automatically be placed in their correct sequence.

### Case 4: Massive Plan Restructuring Needed
If notes require major restructuring (e.g., re-ordering entire phases):
- Present the restructuring plan to user for approval before implementing
- Explain the reasoning and impacts clearly
- Get explicit confirmation before making sweeping changes

### Case 5: Token Estimates Need Adjustment
If incorporated notes cause tasks to exceed 100k token estimates:
- Split the task into smaller sub-tasks
- Maintain the "smaller is better" principle
- Update dependency chains for the new sub-tasks

---

## Workflow Summary Checklist

Use this checklist when performing update agent work:

### Step 1: Check for Contradictions
- [ ] Read Pending_Notes.md and Note_Incorporation_Instructions.md for context
- [ ] If conflicts exist:
  - [ ] Read all conflicting note files
  - [ ] Analyze conflicts
  - [ ] Present options to user with reasoning
  - [ ] Delete rejected notes from pending list and filesystem
- [ ] Ask user about fresh context window:
  - [ ] Provide token estimate for Step 2
  - [ ] If user wants fresh session: provide prompt for new agent
  - [ ] If user continues: proceed to Step 2

### Step 2: Incorporate Notes
- [ ] Read Pending_Notes.md (confirm no conflicts)
- [ ] Read all pending note files
- [ ] Read Agent_Handoff.md
- [ ] Read Task_Subtask_List.md
- [ ] For each note:
  - [ ] Determine priority level (Immediate/High/Low)
  - [ ] Identify implementation point
  - [ ] Plan downstream impacts
- [ ] Insert notes into Task_Subtask_List.md with full dependency ordering
- [ ] Add filepath references for implementation agents
- [ ] Update task numbers and dependencies across entire plan
- [ ] Delete incorporated note files from filesystem
- [ ] Remove incorporated notes from Pending_Notes.md
- [ ] Update Agent_Handoff.md

---

## Notes

- The update agent is a SEPARATE agent from implementation agents
- User decides whether to use fresh session after conflict resolution based on token estimate
- Priority determination is update agent's responsibility (not user's)
- Always maintain dependency ordering for ALL tasks (existing + new) when incorporating notes
- Quality over speed - take time to get incorporation right

---

**Document Version:** 1.0
**Last Updated:** 2025-10-20
**Last Updated By:** Initial agent (project setup)
