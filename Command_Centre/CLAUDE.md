# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Working Principles

### Quality Standards

**"This thing needs to be perfect. This needs to be airtight, and prioritized as your highest level of work."**

- **Be extremely detailed** - No vague instructions or placeholders
- **No assumptions** - Agent must be able to execute from retrieved content alone

### When Working on Complex Problems

**Use the `mcp__Local-sequential-thinking__sequentialthinking` tool** for:
- Breaking down complex problems into steps
- Planning and design with room for revision
- Multi-step solutions that would benefit from context maintenance
- Problems where the full scope isn't initially clear
- Analysis that might need course correction
- ANY problem that you are unsure of, or is unclear
- ANY problem that you, or any other AI would be likely to make mistakes on

This tool helps maintain thought chains and can revise/branch as understanding deepens.

### Documentation Approach

- Take time to understand requirements fully before implementing
- Ask clarifying questions when unclear
- Review work for vagueness and missing details
- Quality over speed

### Efficient File Editing Strategy

**Default approach for medium/large batches of changes:**
1. Read the file once
2. Apply ALL changes in memory (terminology replacements + structural modifications)
3. Write the complete updated file back
4. Verify the changes were applied correctly

**Use individual Edit operations instead when:**
- Changes involve large sections of complex text that require significant review
- You're making only a handful of isolated changes to a file that's already in context, and individual edits would use fewer tokens than rewriting the entire file
- Changes are high-stakes (project architecture updates, production code, critical configurations)
- The file is too large to efficiently hold in memory for full rewrite
- Token cost comparison: Individual edits would use equal or fewer tokens than a full rewrite (when in doubt, prefer Edit operations)
- Edit material is complex in nature and errors would be difficult to catch
- Changes would be extremely hard to review or verify if applied alongside multiple other edits

**Mixed approach (when applicable):**
If your changes include both simple bulk replacements AND complex structural modifications:
1. First: Do bulk replacements using Read + modify + Write
2. Then: Apply complex structural changes using individual Edit operations on the rewritten file

**Rationale:** Read + modify + Write is more efficient with tokens and faster for bulk changes. Individual Edit operations provide better accuracy and reliability for complex changes. The risk of errors with full rewrites is manageable due to version control (git revert). Choose the approach that balances efficiency with the complexity and stakes of your specific changes.