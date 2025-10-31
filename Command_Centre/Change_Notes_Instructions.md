# Add/Change Notes Instructions

This file provides complete instructions for creating addition and change notes during project implementation.

---

## Purpose

During active development work, implementation ideas may arise that:
- Should be captured for future consideration
- Would interrupt current work if addressed immediately
- Need to be incorporated into the project plan systematically

The add/change notes system allows agents to capture these ideas without breaking workflow momentum, then have them reviewed and incorporated by the update agent when appropriate.

---

## Note Type Distinction

### Addition Notes
**When to use:** Ideas that can be slotted into the plan without altering existing project state or plan.

**Characteristics:**
- Does NOT require changes to existing completed or in-progress work
- Does NOT alter the current implementation approach for planned tasks
- May reorder task sequences if beneficial
- Adds new functionality, features, or improvements
- Can be implemented alongside or after existing work

**Example scenarios:**
- "Add error logging to the MCP server"
- "Add validation for edge case X"
- "Add helper function for Y"
- "Add documentation for feature Z"

### Change Notes
**When to use:** Ideas that DO cause hindrances or require alterations to the existing project or plan.

**Characteristics:**
- Requires modifications to existing completed or in-progress work
- Alters the current implementation approach
- May conflict with existing architecture or design decisions
- Requires refactoring or rework
- Has dependencies that affect other parts of the system

**Example scenarios:**
- "Change state persistence format from JSON to SQLite"
- "Refactor edit_prep to use class-based structure instead of functions"
- "Change command numbering system to use strings instead of integers"
- "Modify Agent_Handoff.md structure to include new section"

**Important:** When in doubt about whether an idea is an addition or a change, consider: *"Does this require going back and modifying something already built or planned?"* If yes, it's likely a change note.

---

## File Naming Convention

**Location:**
- Addition notes: `Command_Centre/Addition_Notes/`
- Change notes: `Command_Centre/Change_Notes/`

**Naming format:**
- `[N]-Add_(description).md` for additions
- `[N]-Change_(description).md` for changes

Where:
- `[N]` is a sequential number (1, 2, 3, etc.) within each folder
- `(description)` is a brief kebab-case description of the idea

**Examples:**
- `1-Add_error-logging-to-mcp-server.md`
- `2-Add_validation-for-empty-fields.md`
- `3-Change_refactor-state-persistence.md`
- `4-Add_helper-function-for-json-parsing.md`
- `5-Change_modify-command-numbering.md`

**Numbering rules:**
- Addition notes and change notes have separate number sequences
- Always use the next available number in the appropriate folder
- Check the folder for existing notes to determine the next number

---

## Required Contents in Each Note

Every addition or change note file MUST contain these four sections:

### 1. Detailed Description
A comprehensive explanation of the idea.

**What to include:**
- What is being added or changed
- Technical details and specifications
- How it fits into the existing system
- Any implementation considerations

**Quality standard:** Another agent should be able to understand and implement the idea from this description alone.

### 2. Reasoning
Explanation of why this idea is needed or beneficial.

**What to include:**
- Problem being solved
- Benefits of the implementation
- Impact on project goals or user experience
- Why this approach over alternatives

**Quality standard:** The reasoning should be compelling and clear enough that the update agent can prioritize it appropriately.

### 3. Conflicts
Analysis of whether this idea conflicts with other add/change notes.

**What to include:**
- Does it conflict with other pending notes? (Check the pending list below)
- If yes: Which notes? How do they conflict?
- If yes: Your recommendation for resolution
- If no: State "No conflicts identified"

**Important:** Agent must check for conflicts using EXISTING context only (no additional file reads beyond the pending list below). If conflicts are identified, the update agent will handle conflict resolution (see Task_List_Update_Instructions.md).

### 4. Implementation Point
Where in the project plan should this be implemented?

**What to include:**
- Specific task or phase where this should be inserted
- Whether it should be immediate, high priority, or low priority (agent's recommendation)
- Dependencies on other tasks or notes
- Suggested ordering relative to other work

**Quality standard:** The update agent should be able to determine where to insert this into the Task_Subtask_List.md with minimal guesswork.

---

## Important Rules for Creating Notes

### 1. Ask User When Unclear
If ANY of the four required sections are unclear or you lack sufficient information to complete them thoroughly, you MUST ask the user for clarification before creating the note file.

**Examples of when to ask:**
- Unsure whether the idea should be an addition or a change
- Unclear on technical implementation details
- Don't have enough context about why the idea is needed
- Uncertain about where in the plan it should be implemented
- Can't determine if conflicts exist with other notes

### 2. Check for Conflicts Using Existing Context Only
- Review the pending notes list below
- Use your existing conversation context
- Do NOT read additional files to search for conflicts
- If you identify potential conflicts, note them clearly in the Conflicts section

### 3. Keep Notes Focused
- One idea per note file
- If you have multiple related ideas, consider whether they should be:
  - One note with multiple components, OR
  - Multiple separate notes with noted dependencies

### 4. Update the Pending List
After creating a new note file:
- Add an entry to the Pending Notes List below
- Include: brief summary, filepath, conflicts (if any)
- Keep the list organized and readable

---

## Pending Notes List

**Purpose:** Track all addition and change notes that haven't been incorporated into the Task_Subtask_List.md yet.

**Format for each entry:**
```
- **[N]-Type_description** - Brief summary (1 sentence)
  - Filepath: `Command_Centre/[Addition_Notes or Change_Notes]/filename.md`
  - Conflicts: [None | List conflicting note numbers]
```

### Current Pending Notes

**Addition Notes:**
- *No pending addition notes at this time*

**Change Notes:**
- *No pending change notes at this time*

---

## For Working Agents

When you have an implementation idea during your work:

1. **Determine if it's an addition or a change** (use distinction guidelines above)
2. **Check the pending notes list** to see what's already captured
3. **Identify any conflicts** with existing pending notes
4. **Create the note file** with all four required sections
5. **Update the pending notes list** with your new entry
6. **Continue your current work** - the update agent will handle incorporation later

**When NOT to create a note:**
- The idea is trivial and can be implemented immediately without disrupting your current task (in this case add it to your to-do list considering any dependency requirements with your current subtask and implement it in your current session instance)
- The idea is already captured in an existing note

---

## For Update Agent

When incorporating notes into the project plan:

1. **Follow the complete workflow** in Task_List_Update_Instructions.md
2. **This file (Add/Change_Notes_Instructions.md) is your starting point** - read the pending notes list
3. **After incorporating notes:**
   - Delete the note files from the filesystem
   - Remove entries from the pending notes list
   - Leave this instruction section intact

---

## Notes

- This file serves dual purposes: instructions for creating notes AND tracking pending notes
- The instructions section never changes
- The pending notes list is actively maintained by working agents and update agent
- Notes are temporary - they exist only until incorporated into the plan by update agent

---

**Document Version:** 1.0
**Last Updated:** 2025-10-20
**Last Updated By:** Initial agent (project setup)
