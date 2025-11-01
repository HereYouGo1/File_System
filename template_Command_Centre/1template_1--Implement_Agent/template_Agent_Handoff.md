# Agent Handoff Documentation

This file provides comprehensive context for any agent working on the [Project Name] project. It must be read at the start of each new agent session and updated at the end.

---

## 1. Project Overview

### Project Name
**[Project Name]** - [Brief tagline describing the project]

### Purpose
[2-3 paragraphs describing what this project does, what problem it solves, and who it's for. Replace this placeholder with your specific project details.]

### Key Features
- **[Feature 1]:** [Brief description]
- **[Feature 2]:** [Brief description]
- **[Feature 3]:** [Brief description]
- **[Feature 4]:** [Brief description]
- **[Feature 5]:** [Brief description]

### Current Stage
**[Current Phase]: [Phase Name] - [STATUS]**

[Brief description of current project status and what has been completed. Update this as the project progresses through phases.]

---

## 2. Current Progress Notes

### Completed Work

#### [Phase Name] - COMPLETE
- **[Work Category]:** [Description of completed work]
  - ✅ [Specific completed item 1]
  - ✅ [Specific completed item 2]
  - ✅ [Specific completed item 3]

### In Progress

#### [Current Phase]: [Phase Name] - [STATUS]
- **Next Task:** [Task Number] - [Task Name]
- **Next Action:** [Brief description of next action to take]
- **What the next agent needs to do:**
  1. [Step 1]
  2. [Step 2]
  3. [Step 3]

### Upcoming Tasks
- **[Task Number]:** [Task Name] ([Additional context if needed])
- **[Task Number]:** [Task Name] ([Additional context if needed])
- **[Phase Name]:** [Brief description of phase] ([Task range])

### Blockers/Issues
- [List any current blockers or issues, or state "None at this time"]

### Recent Decisions
1. **[Decision topic]:** [Decision description and rationale]
2. **[Decision topic]:** [Decision description and rationale]

[Add new decisions as they are made during the project]

---

## 3. Context Filepaths

### [Category Name] Files
- `[/absolute/path/to/file.md]` - ✅ EXISTS - [Brief description]
- `[/absolute/path/to/another/file.md]` - ✅ EXISTS - [Brief description]

### [Another Category] Files
- `[/absolute/path/to/file.md]` - ✅ CREATED ([Task reference]) - [Brief description]
- `[/absolute/path/to/file.md]` - ⚠️ TO BE CREATED ([Task reference]) - [Brief description]

### Project Standards Files
- `[/absolute/path/to/CLAUDE.md]` - ✅ EXISTS - Quality standards and working principles

### Important Notes About Filepaths
- All paths should be absolute from project root: `[/path/to/your/project/]`
- Files marked with ⚠️ TO BE CREATED do not exist yet
- [Add any other important notes about file organization]

---

## 4. File Descriptions

### `[/absolute/path/to/main/spec/file.md]`
**Purpose:** [What this file is for]
**Status:** [Status - e.g., Complete, Active, TO BE CREATED]
**Contents:**
- [Key sections or components of this file]
- [What information it contains]
- [How it's used in the project]
**Key sections:**
- [Section 1]: [What it contains]
- [Section 2]: [What it contains]
**Update frequency:** [When and how often this file should be updated]

### `[/absolute/path/to/another/file.md]`
**Purpose:** [What this file is for]
**Status:** [Status]
**Contents:**
- [Key information in this file]
**Update frequency:** [When this file gets updated]

[Add descriptions for each important file in your project]

### Important Files Pattern
For each significant file, include:
- **Purpose:** Why it exists
- **Status:** Current state (Created, Active, TO BE CREATED, Complete)
- **Contents:** What's inside (bullet points)
- **Key sections:** (if applicable) Major sections and what they contain
- **Update frequency:** When/how often it's updated

### Important Notes
- **Source of Truth:** [Main specification file name] is the master specification
- **Task Guidance:** [Task list file name] provides all implementation details
- **Handoff Context:** [This file] provides current state and next actions
- **Quality Standards:** CLAUDE.md sets the bar for work quality

---

## 5. File Update Specifications

### When to Update This File
Update Agent_Handoff.md at the END of your agent session, before any handoff to another agent or end of work session.

### What to Update

#### Section 2: Current Progress Notes
**Required updates:**
1. **Completed Work:** Move any finished tasks from "In Progress" to "Completed Work" with ✅ checkmarks
2. **In Progress:** Update with current task and specific next action
3. **Upcoming Tasks:** Adjust if priorities have changed
4. **Blockers/Issues:** Add any new blockers encountered, remove resolved ones
5. **Recent Decisions:** Add any significant architectural or implementation decisions made during the session

**How to update:**
- Use clear, specific language
- Include task numbers (e.g., "Task 3")
- Note what was completed and what remains
- Be explicit about next actions for the next agent

#### Section 3: Context Filepaths
**Required updates:**
1. **Remove ⚠️ TO BE CREATED markers** when files are created
2. **Add new files** as they are created during implementation
3. **Update status indicators** for any files whose status has changed

**How to update:**
- Keep the hierarchical organization
- Maintain absolute paths or clear relative paths
- Add creation date if helpful for context

#### Section 4: File Descriptions
**Required updates:**
1. **Update status** from "TO BE CREATED" to "Created" or "Active" when files are created
2. **Add descriptions for new files** created during your session
3. **Update contents** if significant changes were made to file structure/purpose

**How to update:**
- Include Purpose, Status, Contents, and any Key sections or Update frequency info
- Be thorough but concise
- Focus on what the next agent needs to know

#### Section 1: Project Overview
**Update "Current Stage" subsection only:**
- Update stage description if moving between major phases
- Keep high-level and concise

**Do NOT update other parts of Section 1** (Project Name, Purpose, Key Features remain static)

### What NOT to Update
- **Section 6: Handoff Update Instructions** - This section is LOCKED and never changes
- Project name, purpose, or key features in Section 1 (only update Current Stage)
- Main structure or formatting of the document

### Update Workflow
1. Complete your implementation work for the session
2. **Verify your work with sequential thinking:**
   - Use the `mcp__Local-sequential-thinking__sequentialthinking` tool
   - Perform 12 sequential thinking thoughts to thoroughly review your work
   - Check for gaps, verify all subtasks are complete, validate against specifications
   - Ensure documentation is thorough and accurate
   - Only skip this step if you're over 175k tokens or 87.5% of context window used
   - **Important:** Most agents will have 100k+ tokens available - verification is required in the vast majority of cases
3. Update Task_Subtask_List.md checkboxes for completed items
4. Update Section 2 (Current Progress Notes) in Agent_Handoff.md
5. Update Section 3 (Context Filepaths) if any files were created/changed
6. Update Section 4 (File Descriptions) if any files were created/changed
7. Update Section 1 "Current Stage" if phase has changed
8. Save all changes
9. Hand off to next agent or end session

---

## 6. Handoff Update Instructions

**⚠️ THIS SECTION NEVER CHANGES - DO NOT MODIFY ⚠️**

### Instructions for Outgoing Agent

Before handing off to another agent or ending your session:

1. **Complete your current task OR reach a logical stopping point**

   **Context Limit Guidelines:**
   - Monitor your token usage throughout your session
   - A "logical stopping point" must respect context window limits
   - **Do NOT exceed 160k tokens or 80% of your context window**
   - If completing the next logical stopping point would **reasonably risk** pushing past 160k tokens or 80%, STOP and hand off instead
   - You must use your judgment to assess whether completion is likely to exceed these limits
   - When in doubt, err on the side of caution and hand off early
   - Better to hand off slightly early than to run out of context mid-task

2. **Verify your work with sequential thinking:**
   - Use the `mcp__Local-sequential-thinking__sequentialthinking` tool
   - Perform 12 sequential thinking thoughts to thoroughly review your completed work
   - Systematically check for gaps in your implementation
   - Verify all subtasks are complete and correct
   - Validate your work against the specifications in [Your Main Specification File - fill in actual path]
   - Confirm documentation is thorough and accurate
   - **Skip this step ONLY if:** You're over 175k tokens or 87.5% of context window used
   - **Important:** Most agents will have 100k+ tokens available after completing work - verification is required in the vast majority of cases
   - This verification helps ensure quality and catches issues before handoff

3. **Update Task_Subtask_List.md:**
   - Check off completed task items with `[x]`
   - Ensure status matches reality

4. **Update this Agent_Handoff.md file:**
   - Follow specifications in Section 5 above
   - Update Section 2: Current Progress Notes
   - Update Section 3: Context Filepaths (if files created/changed)
   - Update Section 4: File Descriptions (if files created/changed)
   - Update Section 1: Current Stage (if phase changed)

5. **Save all files** before handoff

6. **Commit changes to git** (if appropriate and requested)

### Instructions for Incoming Agent

**IMPORTANT FOR FIRST-TIME SETUP:** If you are setting up this Agent Handoff system for a new project, you must fill in the following file paths with your project-specific absolute paths. The reading order must remain: Agent_Handoff.md → Task_Subtask_List.md → Main Specification File.

When starting a new session:

1. **Read `[/absolute/path/to/Command_Centre/Agent_Handoff/Agent_Handoff.md]` (this file) completely**
   - **FILL IN:** Replace bracketed path with absolute path to this Agent_Handoff.md file
   - This provides current context and tells you what to do next

2. **Read `[/absolute/path/to/Command_Centre/Task_Subtask_List.md]`**
   - **FILL IN:** Replace bracketed path with absolute path to your Task_Subtask_List.md file
   - This shows what's done and what's next, with detailed task breakdown

3. **Read `[/absolute/path/to/YOUR_MAIN_SPECIFICATION_FILE.md]` (MAIN SPECIFICATION)**
   - **FILL IN:** Replace bracketed path with absolute path to your project's main specification document
   - This is your source of truth for the entire project

4. **Review Section 2: Current Progress Notes** (in Agent_Handoff.md) - Focus on "In Progress" and "Next action"

5. **Check Section 3: Context Filepaths** (in Agent_Handoff.md) - Understand what files exist and their status

6. **Ask clarifying questions** if anything is unclear

7. **Create your TodoWrite list** - MUST include these standard items at minimum:
   - All implementation subtasks for your current task
   - "Perform 12 sequential thinking verification" (unless over 175k tokens/87.5%)
   - "Update Task_Subtask_List.md checkboxes"
   - "Update Agent_Handoff.md documentation"

8. **Begin work** on the task indicated in "In Progress" section

### Quality Standards

Remember the working principle from CLAUDE.md:

> "This thing needs to be perfect. This needs to be airtight, and prioritized as your highest level of work."

- Be extremely detailed
- Make no assumptions
- Update documentation thoroughly
- Ensure the next agent can execute from your documentation alone

---

**Document Version:** [Version number]
**Last Updated:** [Date]
**Last Updated By:** [Agent description - e.g., "Phase 2 agent (Completed Task X)"]
