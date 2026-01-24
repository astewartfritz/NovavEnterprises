# CLAUDE.md - AI Assistant Guide for NovavEnterprises

**Last Updated:** 2026-01-24
**Repository:** NovavEnterprises
**Status:** Early Stage Development

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Repository Structure](#repository-structure)
3. [Development Status](#development-status)
4. [Technology Stack](#technology-stack)
5. [Development Workflows](#development-workflows)
6. [Code Conventions](#code-conventions)
7. [Git Branching Strategy](#git-branching-strategy)
8. [Testing Guidelines](#testing-guidelines)
9. [Documentation Standards](#documentation-standards)
10. [AI Assistant Guidelines](#ai-assistant-guidelines)
11. [Common Tasks](#common-tasks)
12. [Important Notes](#important-notes)

---

## Project Overview

**NovavEnterprises** (Nova Enterprises) is an early-stage digital startup project currently in the initial planning and setup phase.

### Current State
- **Stage:** Initial repository setup
- **Code Base:** No implementation code yet
- **Infrastructure:** Basic git repository initialized
- **Documentation:** Minimal (README.md with project name and brief description)

### Project Goals
*To be defined as the project evolves*

---

## Repository Structure

### Current Structure

```
NovavEnterprises/
├── .git/                 # Git version control
├── README.md             # Project overview (currently incomplete)
└── CLAUDE.md            # This file - AI assistant guide
```

### Planned Structure
*This section should be updated once the project architecture is defined*

Recommendations for future organization:
```
NovavEnterprises/
├── .github/              # GitHub workflows, issue templates, etc.
├── docs/                 # Detailed documentation
├── src/                  # Source code
├── tests/                # Test files
├── scripts/              # Utility scripts
├── config/               # Configuration files
├── .gitignore           # Git ignore patterns
├── README.md            # Project overview
├── CLAUDE.md            # AI assistant guide
└── [tech-specific files] # package.json, requirements.txt, etc.
```

---

## Development Status

### Completed
- [x] Initial repository setup
- [x] Basic README created
- [x] AI assistant documentation (CLAUDE.md) created

### In Progress
- [ ] Technology stack selection
- [ ] Project architecture design
- [ ] README completion

### Planned
- [ ] Core infrastructure setup
- [ ] Development environment configuration
- [ ] CI/CD pipeline setup
- [ ] Initial codebase implementation

---

## Technology Stack

### Current Status
**No technology stack has been selected yet.**

### Decision Pending
When selecting technologies, consider documenting:
- **Language(s):** (e.g., JavaScript, Python, Go, etc.)
- **Framework(s):** (e.g., React, Next.js, Django, Express, etc.)
- **Database:** (e.g., PostgreSQL, MongoDB, Redis, etc.)
- **Infrastructure:** (e.g., AWS, Docker, Kubernetes, etc.)
- **Build Tools:** (e.g., Webpack, Vite, etc.)
- **Testing:** (e.g., Jest, Pytest, etc.)
- **CI/CD:** (e.g., GitHub Actions, CircleCI, etc.)

### Dependencies
*No dependencies defined yet*

---

## Development Workflows

### Initial Setup (For New Contributors)

1. **Clone the Repository:**
   ```bash
   git clone [repository-url]
   cd NovavEnterprises
   ```

2. **Check Current Branch:**
   ```bash
   git status
   git branch -a
   ```

3. **Install Dependencies:**
   *To be defined once technology stack is chosen*

4. **Verify Setup:**
   *To be defined once development environment is established*

### Daily Development Workflow

1. **Pull Latest Changes:**
   ```bash
   git fetch origin
   git pull origin [branch-name]
   ```

2. **Create Feature Branch:**
   ```bash
   git checkout -b claude/[descriptive-name]-[session-id]
   ```

3. **Make Changes:**
   - Write code following established conventions
   - Test changes locally
   - Document new features/changes

4. **Commit Changes:**
   ```bash
   git add [files]
   git commit -m "Clear, descriptive commit message"
   ```

5. **Push Changes:**
   ```bash
   git push -u origin [branch-name]
   ```

### Network Resilience
- For git operations, implement retry logic with exponential backoff
- Retry up to 4 times with delays: 2s, 4s, 8s, 16s
- Applies to: push, pull, fetch operations

---

## Code Conventions

### General Principles
*To be established once development begins*

**Recommended Principles:**
1. **Simplicity First:** Avoid over-engineering
2. **Readability:** Code should be self-documenting
3. **Consistency:** Follow established patterns
4. **DRY (Don't Repeat Yourself):** But avoid premature abstraction
5. **YAGNI (You Aren't Gonna Need It):** Don't add features speculatively

### Code Style
*To be defined based on chosen technology stack*

Recommendations:
- Use a linter (ESLint, Pylint, etc.)
- Use a formatter (Prettier, Black, etc.)
- Define configuration files for consistent formatting
- Consider EditorConfig for cross-editor consistency

### Naming Conventions
*To be established*

### File Organization
*To be established*

### Comments and Documentation
- **Add comments only when necessary:** Code should be self-explanatory
- **Document the "why," not the "what":** Explain decisions, not obvious logic
- **Update comments when code changes:** Stale comments are worse than no comments
- **Use JSDoc/docstrings for public APIs:** Document interfaces, parameters, return values

---

## Git Branching Strategy

### Branch Naming Convention

**AI Assistant Branches:**
```
claude/[descriptive-name]-[session-id]
```
- Must start with `claude/`
- Must end with matching session ID
- Use lowercase and hyphens
- Be descriptive of the feature/fix

**Human Developer Branches:**
*To be defined based on team preferences*

Suggestions:
```
feature/[feature-name]
bugfix/[bug-description]
hotfix/[urgent-fix]
refactor/[refactor-description]
```

### Main Branches
*To be defined*

Typical structure:
- `main` or `master`: Production-ready code
- `develop`: Integration branch for features
- `staging`: Pre-production testing

### Workflow
1. **Never commit directly to main:** Always use feature branches
2. **Branch from latest:** Always branch from the most recent version
3. **Small, focused branches:** Each branch should address one feature/fix
4. **Regular commits:** Commit logical units of work
5. **Clear commit messages:** Use imperative mood (e.g., "Add feature" not "Added feature")

### Commit Message Format

**Recommended Format:**
```
<type>: <short summary>

<detailed description (optional)>

<footer (optional): references, breaking changes, etc.>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, no logic change)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks, dependency updates

**Examples:**
```
feat: Add user authentication system

Implements JWT-based authentication with refresh tokens.
Includes login, logout, and token refresh endpoints.

Closes #123
```

```
fix: Resolve memory leak in data processing

The data processor was not properly releasing resources.
Added cleanup logic to prevent memory accumulation.
```

---

## Testing Guidelines

### Testing Strategy
*To be established once technology stack is chosen*

**Recommended Approach:**
1. **Unit Tests:** Test individual functions/components
2. **Integration Tests:** Test interactions between modules
3. **E2E Tests:** Test complete user workflows
4. **Test Coverage:** Aim for meaningful coverage, not just high percentages

### Running Tests
*To be defined*

### Writing Tests
*To be defined*

**General Principles:**
- Tests should be independent and isolated
- Use descriptive test names
- Follow AAA pattern: Arrange, Act, Assert
- Test edge cases and error conditions
- Keep tests simple and focused

---

## Documentation Standards

### Code Documentation
- **README.md:** High-level project overview, setup instructions
- **CLAUDE.md:** AI assistant guide (this file)
- **Inline Comments:** Sparingly, for complex logic
- **API Documentation:** For all public interfaces
- **Architecture Docs:** For system design decisions

### Documentation Updates
- Update documentation when code changes
- Keep CLAUDE.md in sync with repository state
- Document architectural decisions
- Maintain changelog for significant changes

### README.md Requirements
The README should include:
- Project description
- Features/capabilities
- Installation instructions
- Usage examples
- Development setup
- Contributing guidelines
- License information

---

## AI Assistant Guidelines

### When Working on This Repository

#### 1. **Always Read Before Modifying**
- Never propose changes to code you haven't read
- Understand existing patterns before adding new code
- Check for similar implementations before creating new ones

#### 2. **Use TodoWrite Tool Frequently**
- For multi-step tasks, create a todo list
- Mark tasks as in_progress when starting
- Mark completed immediately after finishing
- Keep only one task in_progress at a time

#### 3. **Minimize Over-Engineering**
- Only add what's requested or clearly necessary
- Don't add extra features, error handling, or abstraction unless needed
- Three similar lines are better than a premature abstraction
- Don't design for hypothetical future requirements

#### 4. **Security Awareness**
- Watch for command injection vulnerabilities
- Prevent XSS in web applications
- Avoid SQL injection (use parameterized queries)
- Don't commit secrets or credentials
- Follow OWASP top 10 guidelines

#### 5. **Git Operations**
- Always develop on the designated Claude branch
- Commit with clear, descriptive messages
- Push to the specified branch when complete
- Use `git push -u origin [branch-name]`
- Implement retry logic for network operations

#### 6. **Tool Usage Preferences**
- Use Read instead of `cat/head/tail`
- Use Edit instead of `sed/awk`
- Use Write instead of `echo >` or heredocs
- Use Glob for file finding instead of `find`
- Use Grep for content search instead of `grep/rg`
- Use Task tool for complex, multi-step operations
- Use Explore agent for codebase exploration

#### 7. **Code References**
When referencing code, use the pattern:
```
file_path:line_number
```
Example: "The error handling is in src/utils/errors.ts:45"

#### 8. **Communication**
- Be concise and technical
- Avoid emojis unless requested
- Don't use excessive praise or validation
- Provide objective, factual information
- Output text directly, not through bash commands

### Common Mistakes to Avoid

1. **Don't skip reading files:** Always read before editing
2. **Don't create unnecessary files:** Prefer editing existing files
3. **Don't add markdown files unprompted:** Only create docs when requested
4. **Don't batch todo completions:** Mark complete immediately
5. **Don't use placeholders in tool calls:** Wait for actual values
6. **Don't add backwards-compatibility hacks:** Delete unused code completely
7. **Don't commit without user request:** Only commit when explicitly asked

### Task Planning

For complex tasks:
1. Use TodoWrite to create a task list
2. Break down into specific, actionable items
3. Include both imperative and active forms
4. Mark items in_progress before starting
5. Mark completed immediately after finishing
6. Update the list as new tasks are discovered

---

## Common Tasks

### Adding New Features

1. Read existing code to understand patterns
2. Create todo list if multi-step
3. Implement minimal viable solution
4. Test the implementation
5. Update documentation if needed
6. Commit and push when complete

### Fixing Bugs

1. Reproduce the bug
2. Identify root cause
3. Implement minimal fix
4. Verify fix works
5. Commit with descriptive message

### Refactoring

1. Only refactor when explicitly requested
2. Maintain existing behavior
3. Keep changes focused
4. Test thoroughly
5. Document significant changes

### Setting Up New Technology

When adding a new technology to the stack:
1. Document the decision in this file
2. Add configuration files
3. Update .gitignore appropriately
4. Add setup instructions to README
5. Update CLAUDE.md with relevant conventions

---

## Important Notes

### Current Limitations

- **No Technology Stack:** Not yet defined
- **No Build System:** Not yet configured
- **No Testing Framework:** Not yet selected
- **No CI/CD:** Not yet implemented
- **Incomplete README:** Needs completion

### Critical Reminders

1. **Git Branch Naming:** Must start with `claude/` and end with session ID
2. **Push Failures:** If push fails with 403, verify branch name format
3. **Network Retries:** Implement exponential backoff for git operations
4. **No Direct Main Commits:** Always use feature branches
5. **Read Before Edit:** Never edit files without reading them first

### Future Considerations

As the project grows, this document should be updated with:
- Specific technology stack details
- Build and deployment procedures
- Environment variable configurations
- API documentation standards
- Performance optimization guidelines
- Security best practices specific to the stack
- Team communication protocols
- Release management process

---

## Maintenance

### Updating This Document

This document should be updated when:
- Technology stack is chosen or changed
- New conventions are established
- Development workflows change
- New tools are added to the project
- Repository structure evolves
- Common issues or patterns emerge

### Version History

- **2026-01-24:** Initial CLAUDE.md creation
  - Documented early-stage repository state
  - Established initial guidelines and structure
  - Created templates for future expansion

---

## Questions or Issues?

If you encounter issues or have questions:
1. Check existing documentation
2. Review git history for context
3. Consult with the development team
4. Update this document with new findings

---

**Remember:** This is a living document. Keep it updated as the project evolves. The goal is to help AI assistants work effectively and consistently with the codebase.
