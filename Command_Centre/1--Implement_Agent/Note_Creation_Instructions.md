# Note Creation Instructions

This file provides complete instructions for **implementation agents** to create addition and change notes during project implementation.

---

## Purpose

During active development work, implementation ideas may arise that:
- Should be captured for future consideration
- Would interrupt current work if addressed immediately
- Need to be incorporated into the project plan systematically

The add/change notes system allows agents to capture these ideas without breaking workflow momentum, then have them reviewed and incorporated by the update agent when appropriate.

---

## How This System Works

**Your role as an implementation agent:**
1. Create note files when implementation ideas arise
2. Add note summaries to the Pending_Notes.md tracking file
3. Continue your current work without interruption

**What happens next:**
- Your note summaries in Pending_Notes.md are read by the update agent
- The update agent reads your detailed note files
- The update agent incorporates approved ideas into the Task_Subtask_List.md
- The update agent removes processed notes from Pending_Notes.md

**Key files in this system:**
- **This file (Note_Creation_Instructions.md)**: Your complete guide for creating notes
- **Pending_Notes.md**: Shared tracking file where you add note summaries (located at `Command_Centre/2--Add_or_Change/Pending_Notes.md`)
- **Note_Incorporation_Instructions.md**: Instructions for the update agent (located at `Command_Centre/3--Update_Agent/Note_Incorporation_Instructions.md`, not for you to read during note creation)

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
- Addition notes: `Command_Centre/2--Add_or_Change/Addition_Notes/`
- Change notes: `Command_Centre/2--Add_or_Change/Change_Notes/`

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
- Does it conflict with other pending notes? (Check Pending_Notes.md)
- If yes: Which notes? How do they conflict?
- If yes: Your recommendation for resolution
- If no: State "No conflicts identified"

**Important:** Check for conflicts using EXISTING context only (no additional file reads beyond Pending_Notes.md). If conflicts are identified, the update agent will handle conflict resolution.

### 4. Implementation Point
Where in the project plan should this be implemented?

**What to include:**
- Specific task or phase where this should be inserted
- Whether it should be immediate, high priority, or low priority (your recommendation)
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
- Review Pending_Notes.md (located at `Command_Centre/2--Add_or_Change/Pending_Notes.md`)
- Use your existing conversation context
- Do NOT read additional files to search for conflicts
- If you identify potential conflicts, note them clearly in the Conflicts section

### 3. Keep Notes Focused
- One idea per note file
- If you have multiple related ideas, consider whether they should be:
  - One note with multiple components, OR
  - Multiple separate notes with noted dependencies

### 4. Update Pending_Notes.md
After creating a new note file:
- Add an entry to Pending_Notes.md (located at `Command_Centre/2--Add_or_Change/Pending_Notes.md`)
- Include: brief summary, filepath, conflicts (if any)
- Keep the list organized and readable
- Follow the format specified in Pending_Notes.md

---

## Workflow Summary

When you have an implementation idea during your work:

1. **Determine if it's an addition or a change** (use distinction guidelines above)
2. **Check Pending_Notes.md** to see what's already captured
3. **Identify any conflicts** with existing pending notes
4. **Ask the user for clarification** if any required section is unclear
5. **Create the note file** with all four required sections (Description, Reasoning, Conflicts, Implementation Point)
6. **Update Pending_Notes.md** with your new entry
7. **Continue your current work** - the update agent will handle incorporation later

**When NOT to create a note:**
- The idea is trivial and can be implemented immediately without disrupting your current task (in this case add it to your to-do list considering any dependency requirements with your current subtask and implement it in your current session instance)
- The idea is already captured in an existing note

---

## Quality Standards

From CLAUDE.md:
> "This thing needs to be perfect. This needs to be airtight, and prioritized as your highest level of work."

**When creating notes:**
- Be thorough in all four required sections
- Write clear, implementable descriptions
- Provide compelling reasoning
- Check Pending_Notes.md for conflicts carefully
- Update Pending_Notes.md accurately

**Remember:** The update agent relies on your notes being complete and well-structured. Take the time to create quality notes that will enable smooth incorporation into the project plan.

---

## Notes

- Note files are temporary - they exist only until incorporated into the plan by the update agent
- The update agent will delete note files after incorporation
- The update agent will remove entries from Pending_Notes.md after incorporation
- Your responsibility ends with creating the note file and updating Pending_Notes.md

---

**Document Version:** 2.0
**Last Updated:** 2025-10-31
**Last Updated By:** File reorganization - split from Change_Notes_Instructions.md
