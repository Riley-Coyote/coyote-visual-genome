# Design Review Workflow Setup

This document describes the automated design review workflow that has been integrated into your Claude Code setup, based on Patrick Ellis's [claude-code-workflows](https://github.com/OneRedOak/claude-code-workflows) repository.

## What's Been Implemented

### 1. Design Review Agent
- **Location**: `.claude/agents/design-review-agent.md`
- **Purpose**: Comprehensive design review specialist with expertise in UX, visual design, accessibility, and front-end implementation
- **Features**:
  - Live environment testing with Playwright MCP
  - 7-phase review process (Preparation, Interaction, Responsiveness, Visual Polish, Accessibility, Robustness, Code Health)
  - Evidence-based feedback with screenshots
  - Priority-based issue categorization (Blocker, High, Medium, Nitpick)

### 2. Design Review Slash Command
- **Location**: `.claude/slash-commands/design-review.md`
- **Command**: `/design-review`
- **Purpose**: Complete a design review of pending changes on the current branch
- **Features**:
  - Analyzes git diff for visual changes
  - Provides structured feedback with screenshots
  - Categorizes issues by priority

### 3. Design Principles
- **Location**: `.claude/context/design-principles.md`
- **Purpose**: Comprehensive design checklist inspired by top-tier companies (Stripe, Airbnb, Linear)
- **Coverage**:
  - Core design philosophy & strategy
  - Design system foundation (tokens & components)
  - Layout, visual hierarchy & structure
  - Interaction design & animations
  - Specific module design tactics
  - CSS & styling architecture
  - General best practices

### 4. Style Guide
- **Location**: `.claude/context/style-guide.md`
- **Purpose**: Brand-specific design tokens and component specifications
- **Coverage**:
  - Brand colors (primary, neutral, semantic)
  - Typography scale and weights
  - Spacing system
  - Border radius and shadows
  - Component specifications
  - Responsive breakpoints
  - Accessibility guidelines

### 5. CLAUDE.md Integration
- **Location**: `CLAUDE.md` (workspace root)
- **Purpose**: Integrates design review workflow into Claude Code's memory
- **Features**:
  - Quick visual check process
  - Comprehensive design review triggers
  - Agent and slash command documentation
  - Workflow integration guidelines

## How to Use

### For Quick Visual Checks
After implementing any front-end change:
1. Identify what changed
2. Navigate to affected pages using Playwright
3. Verify design compliance against principles and style guide
4. Capture screenshots for evidence
5. Check for console errors

### For Comprehensive Design Reviews
Use either:
- **Slash Command**: Type `/design-review` in Claude Code
- **Agent**: Mention `@agent-design-review` in your request

### Example Usage
```
"Review the design changes in this PR"
"Run a design review on the current changes"
"Check the accessibility of the new login form"
```

## Requirements

### Playwright MCP Server
The design review workflow requires the Playwright MCP server for live environment testing. Make sure you have:
1. Playwright MCP server configured in your Claude Code setup
2. Access to browser automation tools
3. Live preview environment for your front-end changes

### Git Integration
The slash command requires:
1. Git repository with proper branch setup
2. Access to git diff and status commands
3. Origin/HEAD reference for change comparison

## Customization

### Design Principles
Edit `.claude/context/design-principles.md` to:
- Add your specific design philosophy
- Include company-specific guidelines
- Modify the checklist for your use case

### Style Guide
Edit `.claude/context/style-guide.md` to:
- Update brand colors and typography
- Add your component specifications
- Include your design tokens

### Agent Behavior
Edit `.claude/agents/design-review-agent.md` to:
- Modify review phases
- Adjust priority categories
- Customize communication style

## Troubleshooting

### Agent Not Found
If `@agent-design-review` doesn't work:
1. Check that `.claude/agents/design-review-agent.md` exists
2. Restart Claude Code to reload agents
3. Verify the agent configuration syntax

### Slash Command Not Working
If `/design-review` doesn't work:
1. Check that `.claude/slash-commands/design-review.md` exists
2. Verify the command configuration syntax
3. Ensure you're in a git repository

### Playwright Issues
If browser automation fails:
1. Check Playwright MCP server configuration
2. Verify browser installation
3. Test with a simple navigation command

## Resources

- **Original Repository**: [OneRedOak/claude-code-workflows](https://github.com/OneRedOak/claude-code-workflows)
- **Video Tutorial**: [Patrick Ellis' YouTube Channel](https://www.youtube.com/watch?v=xOO8Wt_i72s)
- **Playwright MCP**: [Microsoft Playwright MCP](https://github.com/microsoft/playwright-mcp)

## Support

For issues with this setup:
1. Check the original repository for updates
2. Review the video tutorial for detailed walkthrough
3. Verify your Claude Code configuration
4. Test with simple examples first

