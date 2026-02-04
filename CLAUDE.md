# CLAUDE.md - AI Assistant Guide for ClaudeCode

This file provides essential context for AI assistants (like Claude) working on this repository.

## Repository Overview

**ClaudeCode** is a repository for Claude Code documentation, examples, and best practices. This project aims to provide resources for developers working with Claude Code - Anthropic's official CLI tool for Claude.

## Project Structure

```
ClaudeCode/
├── CLAUDE.md          # This file - AI assistant guidance
├── README.md          # Project overview and getting started (to be created)
├── docs/              # Documentation files (to be created)
│   ├── guides/        # How-to guides and tutorials
│   ├── reference/     # API and configuration reference
│   └── examples/      # Code examples and use cases
├── examples/          # Practical code examples (to be created)
│   ├── hooks/         # Custom hook implementations
│   ├── mcp-servers/   # MCP server configurations
│   └── workflows/     # Common workflow patterns
└── scripts/           # Utility scripts (to be created)
```

## Development Guidelines

### Code Style & Conventions

1. **Markdown Files**
   - Use ATX-style headers (`#`, `##`, etc.)
   - Include a single H1 title at the top of each file
   - Use fenced code blocks with language identifiers
   - Keep line length under 100 characters for readability

2. **Code Examples**
   - Always include language identifier in code blocks
   - Provide context and explanations for code snippets
   - Test all code examples before committing
   - Include comments explaining non-obvious logic

3. **File Naming**
   - Use lowercase with hyphens for file names: `my-guide.md`
   - Use descriptive, meaningful names
   - Group related files in appropriate directories

### Git Workflow

1. **Branching**
   - Main branch: `main`
   - Feature branches: `feature/<description>`
   - Documentation branches: `docs/<description>`
   - Bug fix branches: `fix/<description>`

2. **Commit Messages**
   - Use imperative mood: "Add feature" not "Added feature"
   - Keep subject line under 50 characters
   - Include detailed description in body when needed
   - Reference issues when applicable

3. **Pull Requests**
   - Provide clear description of changes
   - Include any relevant testing done
   - Link to related issues or discussions

## Key Files Reference

| File | Purpose |
|------|---------|
| `CLAUDE.md` | AI assistant guidance and project context |
| `README.md` | Project overview, installation, and quick start |
| `CONTRIBUTING.md` | Contribution guidelines (to be created) |
| `LICENSE` | Project license (to be determined) |

## Common Tasks for AI Assistants

### When Adding Documentation

1. Check existing documentation to avoid duplication
2. Follow the established markdown conventions
3. Include practical examples where applicable
4. Cross-reference related documentation
5. Update the table of contents if applicable

### When Adding Code Examples

1. Ensure examples are complete and runnable
2. Include all necessary imports/dependencies
3. Add comments explaining key concepts
4. Test the example before committing
5. Consider edge cases and error handling

### When Reviewing/Updating Existing Content

1. Preserve the original author's intent
2. Fix only what's necessary
3. Maintain consistent formatting
4. Update any related cross-references
5. Note significant changes in commit messages

## Claude Code Context

This repository focuses on Claude Code, which has the following key features:

### Core Capabilities
- Terminal-based AI assistant for software engineering
- Direct filesystem access for reading and writing files
- Bash command execution
- Git integration for version control
- Web search and fetch capabilities

### Configuration
- Settings stored in `~/.claude/` directory
- Project-specific settings in `.claude/` directories
- Environment variables for API configuration
- Custom hooks for extending functionality

### Key Concepts
1. **Tools** - Built-in capabilities (Read, Write, Edit, Bash, etc.)
2. **Hooks** - Custom shell commands triggered by events
3. **MCP Servers** - External integrations via Model Context Protocol
4. **Slash Commands** - Quick actions prefixed with `/`

## Testing Guidelines

When adding testable content:

1. **Documentation Tests**
   - Verify all links are valid
   - Ensure code blocks have correct syntax
   - Check for spelling and grammar

2. **Code Example Tests**
   - Run examples in isolated environments
   - Test with various input scenarios
   - Verify expected outputs

## Environment Setup

### Prerequisites
- Git installed and configured
- Text editor or IDE
- (Optional) Node.js for any scripting needs

### Getting Started
```bash
# Clone the repository
git clone <repository-url>
cd ClaudeCode

# Create a new branch for your work
git checkout -b feature/your-feature-name

# Make your changes and commit
git add .
git commit -m "Add your descriptive message"

# Push your changes
git push -u origin feature/your-feature-name
```

## Important Notes for AI Assistants

1. **Read before modifying** - Always read existing files before making changes
2. **Preserve intent** - Understand the purpose of code/docs before editing
3. **Minimal changes** - Make only necessary changes, avoid over-engineering
4. **Test thoroughly** - Verify changes work as expected
5. **Clear commits** - Write descriptive commit messages
6. **Ask when unsure** - Request clarification rather than guessing

## Resources

- [Claude Code Documentation](https://docs.anthropic.com/claude-code)
- [Anthropic API Reference](https://docs.anthropic.com/api)
- [Model Context Protocol](https://modelcontextprotocol.io)

---

*This CLAUDE.md file was created to help AI assistants understand and contribute to this repository effectively. Update it as the project evolves.*
