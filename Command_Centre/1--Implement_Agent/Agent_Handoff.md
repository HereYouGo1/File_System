# Agent Handoff Documentation

This file provides comprehensive context for any agent working on the [Project Name] project. It must be read at the start of each new agent session and updated at the end.

---

## 1. Project Overview

### Project Name
**Planning_Project_Instructions.md Creation** - Transform agents into project planning experts

### Purpose
This project creates a comprehensive instruction document called `Planning_Project_Instructions.md` that will be written specifically for AI agents (not for the user). The document's purpose is to transform any agent who reads it into a project planning EXPERT by incorporating proven analysis principles throughout every workflow phase.

The resulting document will guide agents through an 11-step project planning workflow that takes vague user ideas and transforms them into bulletproof implementation plans. By incorporating 8 Core Analysis Principles and mandatory gap detection at each stage, the document ensures agents produce thorough, unambiguous specifications that eliminate the need for interpretation or gap-filling during implementation.

This is a critical infrastructure project that will serve as the foundation for all future project planning work, ensuring consistently high-quality planning outputs across all projects.

### Key Features
- **8 Core Analysis Principles:** Complete specification, reasoning-first, example-driven, proactive error prevention, hierarchical information architecture, explicit sequencing, direct imperative communication, and cognitive load reduction
- **11-Step Workflow:** From extracting the core idea through creating implementation-ready task lists, with each step building on the previous
- **Master Checklists:** Each workflow section includes a comprehensive checklist of must-haves and best practices
- **Mandatory Gap Detection:** Every section includes gap detection as a checklist item, ensuring nothing falls through the cracks
- **Document Dependency Chain:** Clear understanding of how Summary → PRD → Architecture → Specification → Task List cascade information forward

### Current Stage
**Phase 1: Research and Planning - IN PROGRESS**

Project just initiated. First agent is setting up workflow documentation (Agent_Handoff.md and Task_Subtask_List.md) before beginning research phase on PRD, Architecture, and Specification document best practices.

---

## 2. Current Progress Notes

### Completed Work

#### Initial Setup Phase - COMPLETE
- **Documentation Setup:** Created comprehensive project documentation
  - ✅ Updated Agent_Handoff.md Section 1 with project overview
  - ✅ Created Task_Subtask_List.md with complete 16-task breakdown across 3 phases
  - ✅ Prepared handoff documentation for next agent

### In Progress

#### Phase 1: Research Phase - READY TO START
- **Next Task:** Task 1 - Research PRD (Product Requirements Document) Best Practices
- **Next Action:** Begin comprehensive research on what constitutes an optimal PRD
- **What the next agent needs to do:**
  1. Review Task_Subtask_List.md Task 1 for complete requirements
  2. Conduct research on PRD best practices (core components, structure, industry standards)
  3. Document findings for use in Phase 2 (implementation into New_Project_Setup_Files.md)

### Upcoming Tasks
- **Task 2:** Research Project Architecture Document Best Practices (can be done in parallel with Task 1)
- **Task 3:** Research Project Specification Document Best Practices (can be done in parallel with Tasks 1 & 2)
- **Phase 2:** Implement research findings into New_Project_Setup_Files.md (Tasks 4-7)
- **Phase 3:** Create Planning_Project_Instructions.md document (Tasks 8-16)

### Blockers/Issues
- None at this time

### Recent Decisions
1. **Task Structure:** Created 3-phase approach with 16 tasks total. Phase 1 (research) tasks can run in parallel; Phase 2 and 3 tasks are sequential.
2. **Token Estimates:** All tasks kept well under 100k token limit (10-40k each) to ensure completion within context windows with buffer for handoff documentation.
3. **Research First Approach:** Decided to complete all research (Tasks 1-3) before implementing into New_Project_Setup_Files.md to ensure comprehensive understanding of document dependency chain.

---

## 3. Context Filepaths

### Source Specification Files
- `/Users/chrishamlin/CodingProjects/File_System/New_Project_Setup_Files.md` - ✅ EXISTS - Complete specification for creating Planning_Project_Instructions.md
- `/Users/chrishamlin/CodingProjects/File_System/Command_Centre/New_Project_Prompt_(alter_template_each_project).md` - ✅ EXISTS - Initial prompt that kicked off this project

### Project Management Files
- `/Users/chrishamlin/CodingProjects/File_System/Command_Centre/Agent_Handoff/Agent_Handoff.md` - ✅ CREATED (Setup Phase) - Project context and handoff documentation
- `/Users/chrishamlin/CodingProjects/File_System/Command_Centre/Task_Subtask_List.md` - ✅ CREATED (Setup Phase) - Complete 16-task breakdown across 3 phases

### Output Files (To Be Created)
- `/Users/chrishamlin/CodingProjects/File_System/Command_Centre/Planning_Project_Instructions.md` - ⚠️ TO BE CREATED (Task 8) - Final output document

### Project Standards Files
- `/Users/chrishamlin/CodingProjects/File_System/CLAUDE.md` - ✅ EXISTS - Quality standards and working principles

### Important Notes About Filepaths
- All paths are absolute from project root: `/Users/chrishamlin/CodingProjects/File_System/`
- Files marked with ⚠️ TO BE CREATED will be created during implementation phases
- New_Project_Setup_Files.md is the master specification - read it thoroughly before starting work
- Task_Subtask_List.md contains all 16 tasks with detailed action items

---

## 4. File Descriptions

### `/Users/chrishamlin/CodingProjects/File_System/New_Project_Setup_Files.md`
**Purpose:** Master specification document that provides complete instructions for creating Planning_Project_Instructions.md
**Status:** EXISTS - Complete specification document
**Contents:**
- 8 Core Analysis Principles that must be incorporated throughout the workflow
- Complete 11-step workflow (Steps 1-11) from extracting core ideas to creating task lists
- Document requirements including master checklists and mandatory gap detection
- Research requirements for Steps 8, 9, and 10 (PRD, Architecture, Specification)
- Document dependency chain explanation
**Key sections:**
- Core Analysis Principles to Incorporate (8 principles)
- Document Requirements (what Planning_Project_Instructions.md must contain)
- Project Planning Workflow (11 steps across 4 phases)
- Document Dependency Chain (Summary → PRD → Architecture → Specification → Task List)
**Update frequency:** Will be updated in Phase 2 (Tasks 4-7) with research findings

### `/Users/chrishamlin/CodingProjects/File_System/Command_Centre/New_Project_Prompt_(alter_template_each_project).md`
**Purpose:** Initial prompt file that provides quick start instructions for kicking off this project
**Status:** EXISTS - Initialization guide
**Contents:**
- Task overview and file to create
- Step-by-step quick start instructions
- Files to read and in what order
- Workflow initialization steps
**Update frequency:** Static - not updated during project

### `/Users/chrishamlin/CodingProjects/File_System/Command_Centre/Agent_Handoff/Agent_Handoff.md`
**Purpose:** Comprehensive context documentation for agent handoffs between sessions
**Status:** ACTIVE - Updated at end of each agent session
**Contents:**
- Section 1: Project Overview (project name, purpose, key features, current stage)
- Section 2: Current Progress Notes (completed work, in progress, upcoming tasks, blockers, decisions)
- Section 3: Context Filepaths (organized list of all relevant files with status)
- Section 4: File Descriptions (detailed descriptions of each file)
- Section 5: File Update Specifications (how to update this file)
- Section 6: Handoff Update Instructions (locked instructions for agent handoffs)
**Update frequency:** Updated at the END of each agent session before handoff

### `/Users/chrishamlin/CodingProjects/File_System/Command_Centre/Task_Subtask_List.md`
**Purpose:** Complete task breakdown for the entire Planning_Project_Instructions.md creation project
**Status:** CREATED - Ready for agents to execute
**Contents:**
- 16 tasks organized into 3 phases
- Phase 1: Research Phase (Tasks 1-3 - PRD, Architecture, Specification research)
- Phase 2: Implement Research into New_Project_Setup_Files.md (Tasks 4-7)
- Phase 3: Create Planning_Project_Instructions.md (Tasks 8-16)
- Each task includes: Description, Actions/Subtasks, Estimated tokens, Dependencies, Status
- Granularity guidelines (90-100k token max per task)
- Dependency ordering explanation
**Key sections:**
- Phase breakdowns with detailed task specifications
- Summary (total tasks, estimates, breakdown)
- Granularity Guidelines (token limits and reasoning)
- Dependency Ordering rules
**Update frequency:** Task checkboxes updated as work progresses; task descriptions remain static

### `/Users/chrishamlin/CodingProjects/File_System/Command_Centre/Planning_Project_Instructions.md`
**Purpose:** Final output document that transforms agents into project planning experts
**Status:** TO BE CREATED - Will be created in Task 8 (Phase 3)
**Contents (when created):**
- Table of Contents with deep linking
- 8 Core Analysis Principles overview
- All 11 workflow steps with comprehensive instructions
- Master checklists for each workflow section (including gap detection)
- Good vs. bad examples throughout
- Quick Reference section
- Forward-looking guidance in Steps 7-10
**Update frequency:** Created in Phase 3, progressively built from Tasks 8-16

### `/Users/chrishamlin/CodingProjects/File_System/CLAUDE.md`
**Purpose:** Project-wide quality standards and working principles for Claude Code
**Status:** EXISTS - Project standards document
**Contents:**
- Working Principles (quality standards, "this needs to be perfect")
- When to use sequential thinking tool for complex problems
- Documentation approach guidance
- Efficient file editing strategy
**Update frequency:** Static for this project - provides standards to follow

### Important Notes
- **Source of Truth:** New_Project_Setup_Files.md is the master specification
- **Task Guidance:** Task_Subtask_List.md provides all implementation details
- **Handoff Context:** Agent_Handoff.md provides current state and next actions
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
   - **Important:** This is NOT meant to be a victory lap or a pat on the back. The intent here is find areas you might have made mistakes in, or left ambiguous, were done with less than perfect quality, and any gaps you might have left, whether they be created by you, or simply ones that you spotted along the way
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
   - Validate your work against the specifications in New_Project_Setup_Files.md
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

When starting a new session:

1. **Read `/Users/chrishamlin/CodingProjects/File_System/Command_Centre/Agent_Handoff/Agent_Handoff.md` (this file) completely** - This provides current context and tells you what to do next
2. **Read `/Users/chrishamlin/CodingProjects/File_System/Command_Centre/Task_Subtask_List.md`** - This shows what's done and what's next, with detailed task breakdown
3. **Read `/Users/chrishamlin/CodingProjects/File_System/New_Project_Setup_Files.md` (MAIN SPECIFICATION)** - This is your source of truth for the entire project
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

**Document Version:** 1.1
**Last Updated:** 2025-10-31
**Last Updated By:** Setup Agent (Completed initial documentation setup - fixed placeholder file paths - ready for Task 1)
