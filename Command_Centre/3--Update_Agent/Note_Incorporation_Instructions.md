# Note Incorporation Instructions

This file provides context and guidance for **update agents** to understand and process addition and change notes created by implementation agents.

---

## Purpose

Implementation agents create note files during development to capture implementation ideas without interrupting their workflow. As the update agent, your role is to:
- Review pending notes in Pending_Notes.md
- Understand the nature and structure of each note
- Incorporate approved notes into the Task_Subtask_List.md
- Clean up processed notes and update tracking files

**This file provides note-specific context.** For the complete update agent workflow, see: `Command_Centre/3--Update_Agent/Task_List_Update_Instructions.md`

---

## How This File Relates to Your Workflow

**Two instruction files guide your work:**

1. **Task_List_Update_Instructions.md** - Your primary workflow guide
   - Located at: `Command_Centre/3--Update_Agent/Task_List_Update_Instructions.md`
   - Contains: Complete step-by-step workflow for the update agent
   - Covers: Conflict resolution, priority determination, incorporation process

2. **This file (Note_Incorporation_Instructions.md)** - Note-specific context
   - Contains: Understanding of note types, structure, and quality expectations
   - Purpose: Helps you understand WHAT you're processing
   - Use: Read this to understand notes; follow Task_List_Update_Instructions.md for HOW to process them

**Quick reference:** When Task_List_Update_Instructions.md tells you to "read pending notes," start by reading Pending_Notes.md, then read this file to understand note structure and expectations.

---

## Understanding Note Types

Implementation agents create two types of notes:

### Addition Notes
**Nature:** Ideas that can be slotted into the plan without altering existing project state.

**Key characteristics:**
- Adds new functionality, features, or improvements
- Does NOT require changes to completed or in-progress work
- Does NOT alter current implementation approach for planned tasks
- Can be implemented alongside or after existing work

**Examples:** "Add error logging," "Add validation for edge case," "Add helper function"

**Incorporation impact:** Generally lower disruption - can often be Low Priority insertions

### Change Notes
**Nature:** Ideas that require alterations to existing project or plan.

**Key characteristics:**
- Requires modifications to completed or in-progress work
- Alters current implementation approach
- May conflict with existing architecture or design decisions
- Requires refactoring or rework

**Examples:** "Change state persistence format," "Refactor structure," "Modify architecture"

**Incorporation impact:** Generally higher disruption - may require Immediate or High Priority handling

**Why this matters:** Understanding whether a note is additive or disruptive helps you determine priority levels and anticipate downstream impacts during incorporation.

---

## Understanding Note File Locations and Naming

**File locations:**
- Addition notes: `Command_Centre/2--Add_or_Change/Addition_Notes/`
- Change notes: `Command_Centre/2--Add_or_Change/Change_Notes/`

**Naming convention:**
- Format: `[N]-Add_(description).md` or `[N]-Change_(description).md`
- `[N]` is a sequential number within each folder
- Separate numbering for addition vs. change notes

**Examples:**
- `1-Add_error-logging-to-mcp-server.md`
- `3-Change_refactor-state-persistence.md`

**Why this matters:** You need to read these note files during incorporation and delete them after successful incorporation.

---

## Understanding Note Structure

Every note file created by implementation agents MUST contain four sections:

### 1. Detailed Description
**What it contains:**
- What is being added or changed
- Technical details and specifications
- How it fits into the existing system
- Implementation considerations

**What to look for:** Completeness and clarity. Can you understand exactly what needs to be implemented?

### 2. Reasoning
**What it contains:**
- Problem being solved
- Benefits of implementation
- Impact on project goals
- Why this approach over alternatives

**What to look for:** Compelling justification that helps you determine priority level.

### 3. Conflicts/Contradictions
**What it contains:**
- Analysis of whether this conflicts with other pending notes
- Identification of conflicting notes (if any)
- Recommendation for resolution (if conflicts exist)
- "No conflicts identified" (if no conflicts)

**What to look for:** Accuracy of conflict identification. The implementation agent checked Pending_Notes.md, but you should verify during your conflict resolution step.

### 4. Implementation Point
**What it contains:**
- Where in the project plan this should be inserted
- Priority recommendation (immediate, high, or low)
- Dependencies on other tasks or notes
- Suggested ordering relative to other work

**What to look for:** Clear guidance on where to insert this in Task_Subtask_List.md. The implementation agent's recommendation helps, but you make the final priority determination.

---

## Note Quality Expectations

Implementation agents are instructed to create notes that meet these standards:

**Description quality:**
- Another agent should be able to implement from the description alone
- Should be comprehensive and unambiguous

**Reasoning quality:**
- Should be compelling enough for proper prioritization
- Should explain both what and why

**Conflict analysis quality:**
- Based on Pending_Notes.md and existing context
- Implementation agents do NOT read additional files to check conflicts
- You verify and resolve conflicts as part of your workflow

**Implementation point quality:**
- Should provide clear guidance on insertion point
- Should indicate priority level with reasoning
- You make final priority determinations during incorporation

**If notes are incomplete or unclear:** Implementation agents are instructed to ask users for clarification before creating notes, so incomplete notes should be rare. If you encounter unclear notes, you may need to ask the user for clarification during your incorporation process.

---

## Using Pending_Notes.md

**File location:** `Command_Centre/2--Add_or_Change/Pending_Notes.md`

**What it contains:**
- List of all pending notes (both addition and change)
- Brief one-sentence summary of each note
- Filepath to the detailed note file
- Identified conflicts (if any)

**How to use it:**
1. **During conflict resolution (Step 1 of your workflow):**
   - Read Pending_Notes.md to see all notes and identified conflicts
   - Use filepaths to read conflicting note files
   - Present conflict resolution options to user

2. **During incorporation (Step 2 of your workflow):**
   - Read Pending_Notes.md to get list of all notes to incorporate
   - Use filepaths to read detailed note files
   - Incorporate notes into Task_Subtask_List.md

3. **After successful incorporation:**
   - Remove incorporated note entries from Pending_Notes.md
   - Delete the actual note files from the filesystem

**Important:** Pending_Notes.md is purely a tracking file, not an instruction file. Implementation agents add entries; you remove them after incorporation.

---

## Implementation Agent Context (For Your Reference)

**What implementation agents are instructed to do:**
- Create notes during development when ideas arise
- Include all four required sections in each note
- Check Pending_Notes.md for conflicts (using existing context only)
- Add entries to Pending_Notes.md after creating note files
- Continue their work without incorporating the ideas themselves

**Why this matters to you:**
- You can expect notes to follow the four-section structure
- Conflict analysis is based on Pending_Notes.md only (not comprehensive file reads)
- Implementation agents may recommend priorities, but you make final determinations
- Notes are created to avoid interrupting implementation agents' momentum, so they rely on you to handle incorporation systematically

---

## Your Responsibilities Summary

As the update agent incorporating notes:

1. **Read Pending_Notes.md** to see what notes need processing
2. **Read this file (Note_Incorporation_Instructions.md)** to understand note structure and expectations
3. **Follow your workflow in Task_List_Update_Instructions.md** for step-by-step incorporation process
4. **Read detailed note files** using filepaths from Pending_Notes.md
5. **Verify conflicts** during your conflict resolution step
6. **Determine final priorities** (implementation agents provide recommendations, you decide)
7. **Incorporate notes into Task_Subtask_List.md** with proper dependency ordering
8. **Update Pending_Notes.md** by removing incorporated entries
9. **Delete incorporated note files** from the filesystem

---

## Quality Standards

From CLAUDE.md:
> "This thing needs to be perfect. This needs to be airtight, and prioritized as your highest level of work."

**When incorporating notes:**
- Read all note files completely to understand full context
- Verify conflict analysis provided by implementation agents
- Determine priorities based on project state and dependencies
- Maintain proper dependency ordering for ALL tasks (existing + new)
- Update Pending_Notes.md accurately after incorporation
- Delete note files completely from filesystem after successful incorporation

---

## Notes

- This file provides note-specific context for update agents
- For complete workflow instructions, always refer to Task_List_Update_Instructions.md
- Implementation agents use Note_Creation_Instructions.md (separate file)
- Pending_Notes.md is the shared tracking file both agents reference
- Note files are temporary - you delete them after incorporation

---

**Document Version:** 2.0
**Last Updated:** 2025-10-31
**Last Updated By:** File reorganization - split from Change_Notes_Instructions.md
