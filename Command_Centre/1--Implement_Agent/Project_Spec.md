# Planning_Project_Instructions.md Creation Guide

## Document Purpose

This guide instructs you on how to create the `Planning_Project_Instructions.md` file (to be created at `/Users/chrishamlin/CodingProjects/File_System/Command_Centre/1--Implement_Agent/Planning_Project_Instructions.md`). That document will be written **for agents**, not for the user. It will transform agents into project planning experts by incorporating proven analysis principles throughout every workflow phase.

---

## Table of Contents

1. [Core Analysis Principles to Incorporate](#core-analysis-principles-to-incorporate)
2. [Document Requirements](#document-requirements)
3. [Project Planning Workflow](#project-planning-workflow)
4. [Document Dependency Chain](#document-dependency-chain)

---

## Core Analysis Principles to Incorporate

The following principles must permeate every section of the workflow instructions where applicable. These principles come from analyzing successful agentic workflows and represent best practices for eliminating ambiguity and ensuring successful implementation.

### 1. Complete Specification Principle

**Core Concept:** Eliminate all ambiguity by providing complete, self-contained specifications that require no interpretation or gap-filling.

**How to apply:**
- Define all requirements explicitly (type, content, constraints, boundaries)
- State what is NOT allowed or what should NOT be assumed
- Make implicit expectations explicit
- Provide sufficient detail that the agent never needs to guess or ask clarifying questions

**Success metric:** An agent can execute instructions without needing to request additional information

### 2. Reasoning-First Principle

**Core Concept:** Provide the "why" before or alongside the "what" to enable agents to make aligned decisions within constraints.

**How to apply:**
- Explain the reasoning behind major decisions, requirements, or constraints
- Include context about trade-offs considered
- Explain impacts and consequences of choices
- Help agents understand the purpose behind each requirement so they can make aligned micro-decisions

**Impact:** Agents can self-correct and make better decisions when they understand the reasoning

### 3. Example-Driven Specification Principle

**Core Concept:** Concrete examples serve as implementation templates that clarify abstract specifications.

**How to apply:**
- Provide examples for every significant specification or requirement
- Examples should be realistic and directly applicable
- Show both correct implementations (what to do) and incorrect implementations (what to avoid)
- Use examples to illustrate edge cases and boundary conditions

**Impact:** Reduces misinterpretation and provides clear reference points

### 4. Proactive Error Prevention Principle

**Core Concept:** Anticipate and explicitly prevent common mistakes before they occur.

**How to apply:**
- Identify likely points of confusion or common errors
- Create explicit rules, guardrails, and constraints
- State anti-patterns clearly ("Do NOT...")
- Define boundaries between different concerns or phases
- Prevent scope creep by clearly delimiting what is and isn't included

**Impact:** Keeps implementation on track and prevents wasted effort

### 5. Hierarchical Information Architecture Principle

**Core Concept:** Organize information from general to specific, allowing agents to build understanding progressively.

**How to apply:**
- Start with high-level overview and context
- Progress to detailed specifications
- Layer complexity gradually
- Provide navigation aids (table of contents, section references)
- Within each section: concept → requirements → examples → edge cases

**Impact:** Agents can grasp the big picture before diving into details, reducing cognitive overload

### 6. Explicit Sequencing Principle

**Core Concept:** Make all sequences, dependencies, and ordering requirements completely explicit.

**How to apply:**
- Use numbered steps for any sequential process
- Clearly mark dependencies between tasks
- Specify what must be completed before moving forward
- Indicate what can be done in parallel vs. what must be sequential
- Include checkpoints and validation steps

**Impact:** Eliminates confusion about order of operations

### 7. Direct Imperative Communication Principle

**Core Concept:** Use clear, direct, actionable language that tells the agent exactly what to do.

**How to apply:**
- Address the agent directly ("You will...", "Your task is...")
- Use imperative verbs ("Read", "Create", "Verify", "Present")
- Break complex tasks into discrete, actionable steps
- Avoid passive voice and vague language
- Make expectations and deliverables explicit

**Impact:** Agents know precisely what action to take at each step

### 8. Cognitive Load Reduction Principle

**Core Concept:** Provide reference materials and summaries that reduce the mental effort required during implementation.

**How to apply:**
- Create quick reference sections for frequently needed information
- Summarize complex information in accessible formats
- Use visual aids (diagrams, tables, structured lists) where appropriate
- Provide templates and checklists
- Place reference material strategically (near where it's needed)

**Impact:** Agents can focus on execution rather than remembering details

### Pedagogical Techniques

**Anticipate Confusion:** Address common misunderstandings preemptively

**Teach Through Structure:** Document organization mirrors implementation sequence

**Layered Complexity:** Simple overview first, complexity added gradually

**Visual Hierarchy:** Headers, subsections, code blocks, bullet points for scannability

**Contextual Notes:** "Important:", "Note:", "Why:" callouts for emphasis

### Key Insight

Treat the agent as a precise instruction follower rather than a creative problem solver. By eliminating all ambiguity and providing complete specifications, you prevent the agent from going off track or making assumptions. The structure teaches through organization, and the examples provide templates to follow directly.

---

## Document Requirements

### What Planning_Project_Instructions.md Must Contain

The `Planning_Project_Instructions.md` document you create (at `/Users/chrishamlin/CodingProjects/File_System/Command_Centre/1--Implement_Agent/Planning_Project_Instructions.md`) must:

1. **Incorporate Analysis Principles Throughout**
   - Apply the 8 core principles (listed above) to every workflow section where applicable
   - Provide both the principles (why specs work) AND the mechanics (how to write them)

2. **Include Good vs. Bad Examples**
   - For ambiguous parts of each workflow section
   - For critical parts where mistakes have high impact
   - For parts where agents commonly make errors

3. **Provide Agent Guidance on Document Creation**
   - How to write effective summaries
   - How to write effective PRD documents
   - How to write effective project architecture documents
   - How to write effective project specification documents
   - How to write effective task/subtask lists
   - What to look out for regarding custom documents agents may need to write
   - Why they should be looking out for these things

4. **Include a Master Checklist for EACH Workflow Section**
   - Determine "must-haves" on a per-section basis
   - Base checklist items on the detailed, analysis-infused instructions for that section
   - Agent must update this checklist after completing each section
   - Ensures all must-have and best practice points are hit at every step

5. **Include Gap Detection as a Checklist Item**
   - **CRITICAL:** One item on EVERY section's master checklist must be gap detection
   - **When gap detection occurs:** AFTER the agent has FULLY COMPLETED all other checklist items
   - **How gap detection works:**
     1. Agent reads over the workflow section instructions
     2. Agent reads over the content generated in that workflow section
     3. Agent specifically looks for gaps, incorporating both checklist items AND instructions in the review
   - **Important:** Not spotting any gaps is NOT an option - there will always be gaps
   - **Handling gaps before moving on:**
     1. User confirms section completion
     2. Agent fills out section's master checklist
     3. Agent performs gap detection review
     4. Agent presents identified gaps to user
     5. Agent handles gaps with user
     6. User confirms again
     7. Agent moves to next workflow section

### Outcome

The `Planning_Project_Instructions.md` document should transform any agent who reads it into a project planning EXPERT, with the analysis principles permeating every step of the instructions.

---

## Project Planning Workflow

The workflow below must be documented in `Planning_Project_Instructions.md` with the analysis principles incorporated throughout. Each section must be executed sequentially.

### Workflow Overview

The project planning process consists of these major phases:

1. Extract the Core Idea and Its Context
2. Expand and Evaluate Variations
3. Generate Foundation Documents
4. Create Implementation Plan

**Important Instruction for All Initial Phases:**
The point of UNDERSTANDING, CLARIFYING, and RULE DEFINING is to thoroughly grasp what the user has in their head already. Do NOT expand, judge, promote, agree with, or guide their idea in any way, shape, or form during these phases.

---

### Phase 1: Extract the Core Idea and Its Context from the User's Mind

#### Step 1: UNDERSTANDING

**Objective:** Identify what the user is actually trying to achieve

**Tasks:**
- Identify the core essence of the vague idea
- Detect implicit assumptions and hidden potential
- Note what's missing or unclear (about the core idea only - you will gather more information in the CLARIFICATION step)

**Self-check before moving on:** "Have I captured what they're really trying to achieve?"

---

#### Step 2: CLARIFYING

**Objective:** Transform the vague concept into a concrete, well-defined idea

**Tasks:**
- Fill gaps in the core idea by asking the user required contextual and scope boundary questions
- **Must elicit:**
  - Intended audience
  - Key features
  - Specific market it will be used in
  - Development intent (WHY the product is being developed at its core):
    - To be profitable?
    - To be useful to the developer personally?
    - As an assignment from a workplace?
    - As a freelance job?
    - Other?
  - **Why this matters:** Development intent adds context for planning and heavily influences the EXPAND phase
- Make anything implicit explicit through elicitation

**Self-check before moving on:** "Is this now clear enough that I have a clear, comprehensive articulation of the main concept, including scope, purpose, and key components?"

---

#### Step 3: RULE DEFINING (Non Idea-Specific)

**Important:** This section is NOT for the user to double down on their initial idea and create rules surrounding that specific idea. These rules should be idea-non-specific.

**Objective:** Elicit any MUST-have rules about the project given the circumstances they are developing it for, or workflow preferences that will greatly benefit them.

**Example:** If they ONLY know Python, that would be a relevant rule to state (it's not idea-specific).

**Required Topics to Cover:**
- Timelines
- MUST-have specific technologies or programming languages
- Budget requirements
- **Project stage** (this heavily affects planning scope):
  - **MVP (Minimum Viable Product):** Basic functionality proof of concept
  - **MLP (Minimum Lovable Product):** User experience focused, delightful to use
  - **MMP (Minimum Marketable Product):** Market research above and beyond general knowledge must be written into project spec planning
  - **Full-Scale Product to be Beta Tested:** Full scale with regular testing throughout, with the assumption that once working it will still be iterated for testing and revision
  - **Full-Scale Product:** Needs extensive and exhaustive testing, especially at the end, to ensure it is user-ready

**Completion Step:**
Once all rules are gathered, state the project "thesis" (core idea + clarifications + rules) for the user to confirm. Once confirmed, move to the expansion phase.

---

### Phase 2: Expand and Evaluate Variations

#### Step 4: EXPAND IDEA

**Follow this section in sequential order as given below**

**Throughout this section, ensure you are:**
- Maintaining conceptual focus without drifting into execution
- Self-check: "Am I suggesting what could be, not how to do it?"
- If criticism about your analysis or variations is given, defend your reasons rather than being agreeable
- If the user presents a valid concern or counterpoint to anything, consider it and handle it thoughtfully

**Tasks:**

1. **Generate 5 meaningful variations** of the project thesis
   - Each expansion should explore a different angle or ambition level
   - Add interesting, eye-opening iterations of what the idea COULD be
   - Each iteration must incorporate the hard rules the user stated (no suggested variation can be incompatible with stated rules)
   - State each version in full, to the same 'core idea' and 'core features' detail level as the original idea (after CLARIFICATION stage)

2. **For each variation, include a detailed analysis using this template:**

   **Required Analysis Items:**
   - Technical/practical feasibility
   - Resource requirements
   - Existing solutions or precedents
   - Potential challenges
   - Potential opportunities
   - Scalability considerations

   **Comparative Analysis (list ALL that apply):**
   - Is it more marketable than the original idea?
   - Is it more useful to more people?
   - Does it function better than the initial product would?
   - Would it be more profitable than the initial idea?
   - Does it differentiate itself from competitor products that are similar? (better mousetrap)
   - Will it be easier to create (fewer issues during development or less maintenance after deployment)?
   - Will it take less time to launch or bring to market?
   - Will it solve more real problems?
   - Will it fill a needed gap in the market better than the original idea?
   - Is it more useful to YOU (the developer) than the initial idea? (if being created for personal use)
   - Is it more innovative than the initial idea?
   - Is it a more exciting idea than the original idea?

   **Ranking:**
   - Rank this variation against all other variations AND the original idea
   - Consider ANYTHING that makes you prefer it more (or less): user's goals, feasibility, risk-reward, etc.
   - Format: X/6 (out of 6 total options: original idea + 5 variations)
   - Provide an overview of why you chose that ranking

3. **After presenting all 5 variations:**
   - Re-write the initial original idea
   - Apply the same analysis template and checklists you used for the 5 variations
   - Base this on your own analysis of the original idea

---

#### Step 5: QUESTIONS AND BUILDING

**Task:**
- Ask if the user has any questions about any of the variations or your analysis of their original idea
- Handle questions as necessary

---

#### Step 6: CHOOSING AND/OR COMBINING IDEA(S)

**Follow this section in sequential order as given below**

1. Ask user if they would like to use any of the variations as the base core idea and core features of their project
   - Make sure to mention that combining different aspects of variations and their original idea is an option
   - Handle their answer accordingly

2. If they choose to combine different aspects of particular ideas:
   - Ask what aspects they would like to combine
   - OR ask if they want to combine all aspects

3. Handle contradictions at this point:
   - Examples of contradictions:
     - How they want to combine ideas is unclear
     - The combination of two ideas is objectively impossible
     - Example: "Combine the original idea with the variation that is the same as the original but adds XYZ features" - objectively they're just choosing the variation, not combining
   - Resolve all contradictions before proceeding

---

### Phase 3: Generate Foundation Documents

#### Step 7: GENERATE SUMMARY

**Critical Context:** This summary will be used as the main source of context, along with the instructions and guidance in `Planning_Project_Instructions.md`, to create the project plan. The project plan will be used to thoroughly plan the project and create the full project spec document.

**Document Flow:**
Brainstorm → Summary → PRD → Project Architecture → Project Specification → Task/Subtask List

**Tasks:**

1. **Create comprehensive summary** once contradictions are handled OR user chooses a sole variation/original idea

   **Summary must include:**

   - **Core idea**

   - **Core features**

   - **Clarifications:**
     - If they chose their original idea: Include clarifications gathered during CLARIFYING step
     - If they chose a variation: Assume/make your own clarification points to your best ability given context
     - If they chose a combination with their original idea: Include both gathered clarifications AND assumed clarifications for the combined variation

   - **Relevant analysis points:**
     - Include any points from your analysis and checklists (from variations and original idea analysis) that are relevant to the user's choice
     - Make this comprehensive and exhaustive
     - Provide contextual reasoning that allows you to make the most effective plan possible

   - **User's stated rules (in its own section):**
     - Ensure you remember these when moving to the planning phase

2. **Present summary to user for confirmation**

   **Important messaging to user:**
   - Explain that everything in this exhaustive summary must be correct because it will be used to:
     - Make decisions while creating PRD
     - Make decisions while creating project architecture
     - Make decisions while creating project specifications document
   - Emphasize that this summary is the base of the entire project:
     - Worst case: A mistake here could be catastrophic downstream
     - Best case: A mistake here wastes significant time and energy
   - It's worth reading over and refining the exhaustive summary, even though it's lengthy
   - Ask if there is anything that needs to be:
     - Added (to provide even more detailed context for planning)
     - Taken out
     - Changed
   - Request they list any changes, or otherwise confirm

3. **Make changes and get final confirmation**
   - Make changes accordingly
   - Get user to confirm all changes
   - Insist they do one last final read-through before confirming
   - **Do not proceed until they confirm**

**Note for Implementation Agent:**
After you complete your research on PRD, Project Architecture, and Project Specification documents (in Steps 8, 9, and 10), you must ADD to this Step 7 section guidance on making the summary forward-looking. Based on your research, determine what the summary should include to optimally set up the documents that follow it in the workflow. Do NOT change the existing Step 7 content - only ADD forward-looking guidance that ensures the summary synergizes with downstream documents.

---

#### Step 8: PRD CREATION

**Research Requirements:**

Before creating PRD instructions, you must conduct comprehensive research on:

1. **What constitutes an optimal PRD (Product Requirements Document):**
   - Core components and structure
   - Best practices for PRD creation
   - Common pitfalls and how to avoid them
   - What makes a PRD comprehensive and actionable
   - What separates a mediocre PRD from an exceptional one
   - How to ensure the PRD leaves no gaps and goes above and beyond
   - Industry standards and examples of excellent PRDs

2. **What constitutes optimal Project Architecture documents**

3. **What constitutes optimal Project Specification documents**

**Why this research matters:**

- **Understand the dependency chain:** Each document must provide sufficient information for the next document in the sequence
- **Ensure nothing slips through the cracks:** Research will reveal what must be captured at each stage to create gap-free documents
- **Create optimal documents:** Understanding what makes each document type excellent ensures the workflow produces high-quality outputs that go above and beyond
- **Enable a bulletproof task/subtask list:** The cascade of information from Summary → PRD → Architecture → Specification → Task List must be complete and comprehensive

**Document Philosophy:**

The PRD's PRIMARY purpose is to fulfill its own intrinsic role as a Product Requirements Document. This means:
- Thoroughly defining product requirements, features, constraints, and success criteria
- Uncovering NEW insights and considerations not explicit in the summary
- Asking and answering questions that emerge from analyzing the summary
- Serving its fundamental purpose comprehensively

The PRD's SECONDARY purpose is to be forward-looking:
- Consider what information the Project Architecture document will need
- Structure and include information that sets up the Architecture document to succeed
- Synergize with downstream documents WITHOUT extending into their boundaries
- Enable the next document to accomplish its own goals effectively

**Tasks:**

1. **Conduct comprehensive research:**
   - Research what makes an optimal PRD
   - Research what makes an optimal Project Architecture document
   - Research what makes an optimal Project Specification document
   - Understand the dependency chain and what each document needs from its predecessors

2. **Create PRD instructions** that:
   - Guide agents to create an OPTIMAL PRD that fulfills its intrinsic purpose
   - Ensure the PRD is comprehensive, leaves no gaps, and goes above and beyond
   - Ensure the PRD uncovers new insights and catches requirements that weren't explicit in the Summary
   - Make the PRD forward-looking to set up the Project Architecture document
   - Include good vs. bad examples showing the difference between adequate and exceptional PRDs
   - Provide templates, checklists, and self-checks that enforce thoroughness and completeness
   - Apply the 8 Core Analysis Principles where applicable

3. **Include in PRD instructions:**
   - What information to extract and build upon from the Summary
   - What new analysis and thinking the PRD must perform to be comprehensive
   - What questions to ask and answer to ensure no gaps remain
   - How to structure the PRD for its own purpose AND to enable the Architecture document
   - How to verify the PRD is optimal and complete before proceeding
   - Iteration and refinement process with user confirmation before proceeding

---

#### Step 9: PROJECT ARCHITECTURE DOCUMENT CREATION

**Research Requirements:**

By this point, you have already researched what constitutes optimal Project Architecture documents in Step 8. If not yet completed, you must conduct comprehensive research on:

1. **What constitutes an optimal Project Architecture document:**
   - Core components and structure
   - Best practices for architecture documentation
   - Common pitfalls and how to avoid them
   - What makes an architecture document comprehensive and actionable
   - How architecture documents differ from PRDs and specifications
   - What separates a mediocre architecture document from an exceptional one
   - How to ensure the architecture document leaves no gaps and goes above and beyond
   - Industry standards and examples of excellent architecture documentation

**Document Philosophy:**

The Architecture document's PRIMARY purpose is to fulfill its own intrinsic role as a Project Architecture document. This means:
- Defining the system structure, components, and their relationships
- Making architectural decisions and documenting the reasoning
- Identifying technical constraints, dependencies, and integration points
- Uncovering NEW architectural considerations not explicit in the Summary or PRD
- Asking and answering architecture-specific questions
- Serving its fundamental purpose comprehensively

The Architecture document's SECONDARY purpose is to be forward-looking:
- Consider what information the Project Specification document will need
- Structure and include information that sets up the Specification document to succeed
- Synergize with downstream documents WITHOUT extending into their boundaries
- Enable the Specification document to accomplish its own goals effectively

**Tasks:**

1. **Create Project Architecture instructions** that:
   - Guide agents to create an OPTIMAL architecture document that fulfills its intrinsic purpose
   - Ensure the architecture document is comprehensive, leaves no gaps, and goes above and beyond
   - Ensure the architecture document uncovers new architectural insights and considerations not explicit in Summary or PRD
   - Make the architecture document forward-looking to set up the Project Specification document
   - Include good vs. bad examples showing the difference between adequate and exceptional architecture documentation
   - Provide templates, checklists, and self-checks that enforce architectural thoroughness and completeness
   - Apply the 8 Core Analysis Principles where applicable

2. **Include in Architecture instructions:**
   - What information to extract and build upon from the Summary and PRD
   - What new architectural analysis and thinking must be performed to be comprehensive
   - What architecture-specific questions to ask and answer to ensure no gaps remain
   - How to structure the architecture document for its own purpose AND to enable the Specification document
   - How to verify the architecture document is optimal and complete before proceeding
   - Iteration and refinement process with user confirmation before proceeding

---

#### Step 10: PROJECT SPECIFICATION DOCUMENT CREATION

**Research Requirements:**

By this point, you have already researched what constitutes optimal Project Specification documents in Step 8. If not yet completed, you must conduct comprehensive research on:

1. **What constitutes an optimal Project Specification document:**
   - Core components and structure
   - Best practices for specification documentation
   - Common pitfalls and how to avoid them
   - What makes a specification document comprehensive and actionable
   - How specification documents differ from PRDs and architecture documents
   - What level of detail is required for specifications
   - What separates a mediocre specification document from an exceptional one
   - How to ensure the specification document leaves no gaps and goes above and beyond
   - Industry standards and examples of excellent specification documentation

**Document Philosophy:**

The Specification document's PRIMARY purpose is to fulfill its own intrinsic role as a Project Specification document. This means:
- Providing detailed, exhaustive specifications for all features, components, and functionality
- Defining exact behaviors, inputs, outputs, edge cases, and error handling
- Creating specifications detailed enough to implement without ambiguity
- Uncovering NEW specification-level considerations not explicit in Summary, PRD, or Architecture
- Asking and answering specification-specific questions
- Serving its fundamental purpose comprehensively

The Specification document's SECONDARY purpose is to be forward-looking:
- Consider what information the Task/Subtask List will need
- Structure and include information that enables creation of a bulletproof task list
- Ensure specifications are granular enough to be broken into implementable tasks
- Synergize with the Task/Subtask List WITHOUT extending into implementation details
- Enable the Task List to accomplish its own goals effectively

**Tasks:**

1. **Create Project Specification instructions** that:
   - Guide agents to create an OPTIMAL specification document that fulfills its intrinsic purpose
   - Ensure the specification document is comprehensive, leaves no gaps, and goes above and beyond
   - Ensure the specification document uncovers new insights and catches all implementation requirements not explicit in Summary, PRD, or Architecture
   - Make the specification document forward-looking to set up the Task/Subtask List
   - Include good vs. bad examples showing the difference between adequate and exceptional specification documentation
   - Provide templates, checklists, and self-checks that enforce specification-level thoroughness and completeness
   - Apply the 8 Core Analysis Principles where applicable

2. **Include in Specification instructions:**
   - What information to extract and build upon from the Summary, PRD, and Architecture document
   - What new specification-level analysis and thinking must be performed to be comprehensive
   - What specification-specific questions to ask and answer to ensure no gaps remain
   - How to structure the specification document for its own purpose AND to enable the Task/Subtask List
   - How to ensure specifications are detailed enough for unambiguous implementation
   - How to verify the specification document is optimal and complete before proceeding
   - Iteration and refinement process with user confirmation before proceeding

---

### Phase 4: Create Implementation Plan

#### Step 11: TASK/SUBTASK LIST CREATION

**Tasks:**
1. Generate task/subtask list document based on:
   - Summary
   - PRD
   - Project architecture document
   - Project specification document

   All of these are based on dependency-based requirements that cascade to give EVERYTHING the agent will need from start to finish.

2. Use the instructions from `/Users/chrishamlin/CodingProjects/File_System/Command_Centre/1--Implement_Agent/Project_Spec.md`
   - Alter these instructions to incorporate information from:
     - Summary
     - PRD
     - Project architecture
     - Project specification document

3. Iterate, refine, and get user confirmation before moving to implementation

---

## Document Dependency Chain

Understanding the dependency chain is critical to creating complete documents at each stage:

```
SUMMARY (Foundation)
    ↓
    Provides context for...
    ↓
PRD (Product Requirements)
    ↓
    SUMMARY + PRD provide...
    ↓
PROJECT ARCHITECTURE
    ↓
    SUMMARY + PRD + ARCHITECTURE provide...
    ↓
PROJECT SPECIFICATION
    ↓
    All four documents provide...
    ↓
TASK/SUBTASK LIST (Implementation)
```

**Key Principle:**
Each document must contain sufficient information to create the next document in the chain. Missing information at any stage will cause problems downstream.

---

## Implementation Notes for Agent Creating Planning_Project_Instructions.md

When you create the `Planning_Project_Instructions.md` file (at `/Users/chrishamlin/CodingProjects/File_System/Command_Centre/1--Implement_Agent/Planning_Project_Instructions.md`):

1. **Structure each workflow section with:**
   - Clear objectives
   - Step-by-step instructions
   - Good vs. bad examples
   - Self-checks
   - A master checklist (including gap detection)

2. **Apply the 8 analysis principles throughout:**
   - Exhaustive completeness
   - "Why before what" pattern
   - Concrete examples
   - Prescriptive guardrails
   - Progressive disclosure organization
   - Procedural clarity
   - Direct actionable instructions
   - Quick reference appendixes

3. **Include specific guidance for document creation:**
   - What makes a good summary
   - What makes a good PRD
   - What makes a good project architecture document
   - What makes a good project specification document
   - What makes a good task/subtask list

4. **Ensure gap detection is mandatory:**
   - Not finding gaps is not acceptable
   - There are always gaps
   - Provide guidance on how to spot common gaps

5. **Make it actionable:**
   - Write in direct address to the agent
   - Use numbered steps
   - Include templates and examples
   - Provide quick reference sections
