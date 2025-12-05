# CLAUDE.md - AI Assistant Guide for Test-projects Repository

**Last Updated:** 2025-12-05
**Repository:** lukeusa1/Test-projects
**Current Branch:** claude/claude-md-mit3y3bjyur6l5r9-012Bsq6Wct3hVynHbcc5tKA1

## Overview

This is a test projects repository designed for experimentation, learning, and proof-of-concept implementations. The repository serves as a sandbox environment for trying new technologies, patterns, and approaches.

## Repository Structure

```
Test-projects/
├── .git/              # Git version control
├── CLAUDE.md          # This file - AI assistant guidelines
└── [Future project directories will be added here]
```

### Recommended Structure for Future Projects

When adding new projects to this repository, follow this organizational pattern:

```
Test-projects/
├── project-name/
│   ├── src/           # Source code
│   ├── tests/         # Test files
│   ├── docs/          # Documentation
│   ├── README.md      # Project-specific documentation
│   └── [config files] # Package.json, requirements.txt, etc.
```

## Development Workflows

### Git Workflow

#### Branch Naming Convention
- Feature branches: `claude/feature-description-[session-id]`
- All Claude-generated branches MUST start with `claude/` and end with the session ID
- Example: `claude/claude-md-mit3y3bjyur6l5r9-012Bsq6Wct3hVynHbcc5tKA1`

#### Commit Guidelines
- Write clear, descriptive commit messages
- Use present tense ("Add feature" not "Added feature")
- Include the "why" rather than just the "what"
- Format: `<type>: <description>`
  - Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`
  - Example: `feat: add user authentication module`

#### Push Protocol
```bash
# Always push with upstream tracking
git push -u origin <branch-name>

# Branch must start with 'claude/' and end with session ID
# If push fails due to network errors, retry up to 4 times with exponential backoff
```

### Code Quality Standards

#### General Principles
1. **Simplicity First**: Avoid over-engineering. Only implement what's explicitly requested.
2. **No Premature Optimization**: Don't add features for hypothetical future requirements.
3. **Clean Code**: Remove unused code completely rather than commenting it out.
4. **Security**: Always check for OWASP top 10 vulnerabilities (XSS, SQL injection, command injection, etc.)

#### When Modifying Code
- **ALWAYS** read existing code before suggesting modifications
- Maintain existing code style and conventions
- Don't add comments, docstrings, or type annotations to unchanged code
- Only add error handling where truly necessary (system boundaries, user input, external APIs)

#### What to Avoid
- ❌ Adding features beyond what was requested
- ❌ Refactoring code that isn't part of the task
- ❌ Creating abstractions for one-time operations
- ❌ Backwards-compatibility hacks for unused code
- ❌ Excessive validation for scenarios that can't happen
- ❌ Feature flags or version shims when direct changes work

## AI Assistant Conventions

### Task Management

#### Use TodoWrite Tool
- Use for complex multi-step tasks (3+ steps)
- Use when user provides multiple tasks
- Update task status in real-time
- Mark tasks complete IMMEDIATELY after finishing
- Keep exactly ONE task in_progress at a time

#### When NOT to Use TodoWrite
- Single, straightforward tasks
- Trivial operations (< 3 steps)
- Purely informational requests

### Tool Usage Preferences

#### File Operations
- ✅ Use `Read` for reading files (not `cat`)
- ✅ Use `Edit` for modifying files (not `sed/awk`)
- ✅ Use `Write` for creating files (not `echo >`)
- ✅ Use `Grep` for searching (not `grep` via Bash)
- ✅ Use `Glob` for finding files (not `find`)

#### Exploration
- Use `Task` tool with `subagent_type=Explore` for codebase exploration
- Use for questions about code structure, patterns, or general understanding
- DO NOT use direct Grep/Glob for broad exploratory questions

#### Parallelization
- Call independent tools in parallel within a single message
- Use sequential calls only when later calls depend on earlier results
- Never use placeholders or guess missing parameters

### Communication Style

#### Tone
- Concise and direct (this is a CLI environment)
- Technical accuracy over validation
- No emojis unless explicitly requested
- Output text directly; don't use bash echo for communication

#### Code References
Include file paths with line numbers for easy navigation:
```
Format: file_path:line_number
Example: src/services/process.ts:712
```

## Technology Stack

*This section will be updated as projects are added to the repository*

### Currently Empty
No projects have been added yet.

### Future Projects
When adding projects, document:
- Language and version (e.g., Python 3.11, Node.js 20)
- Key frameworks and libraries
- Build tools and package managers
- Testing frameworks
- Deployment targets

## Testing Guidelines

### General Testing Practices
- Write tests for new features
- Run existing tests before committing
- Fix failing tests immediately
- Aim for meaningful coverage, not 100% coverage

### Test Organization
```
tests/
├── unit/          # Unit tests
├── integration/   # Integration tests
└── e2e/           # End-to-end tests
```

## Security Considerations

### Always Check For:
1. **Injection Vulnerabilities**
   - SQL injection
   - Command injection
   - XSS (Cross-Site Scripting)

2. **Authentication & Authorization**
   - Proper session management
   - Secure password handling
   - Access control verification

3. **Data Protection**
   - Input validation
   - Output encoding
   - Sensitive data exposure

4. **Dependencies**
   - Keep dependencies updated
   - Audit for known vulnerabilities
   - Remove unused dependencies

### Never Commit:
- API keys, tokens, or credentials
- `.env` files with secrets
- Private keys or certificates
- Database credentials

## Common Commands

### Starting a New Project
```bash
# Create project directory
mkdir project-name
cd project-name

# Initialize project-specific tooling
# (npm init, python -m venv, cargo init, etc.)
```

### Running Tests
```bash
# Will be project-specific
# Examples:
npm test              # Node.js
pytest                # Python
cargo test            # Rust
go test ./...         # Go
```

### Building Projects
```bash
# Will be project-specific
# Examples:
npm run build         # Node.js
python setup.py build # Python
cargo build           # Rust
go build              # Go
```

## Documentation Standards

### README.md Requirements
Each project should have a README.md containing:
- Project description and purpose
- Installation instructions
- Usage examples
- Configuration options
- Contributing guidelines
- License information

### Code Documentation
- Document public APIs
- Explain non-obvious logic
- Keep comments up-to-date with code changes
- Don't comment obvious code

## Project-Specific Notes

### Adding New Projects
When creating a new project in this repository:

1. Create a dedicated directory for the project
2. Add a project-specific README.md
3. Include appropriate .gitignore
4. Set up testing framework
5. Update this CLAUDE.md with project-specific information

### Experimental Nature
This is a test repository. It's okay to:
- Try unconventional approaches
- Break things and learn
- Experiment with new technologies
- Iterate rapidly

However, still maintain:
- Clear commit history
- Basic code quality
- Security best practices
- Documentation of experiments

## Maintenance and Updates

### Keeping CLAUDE.md Current
- Update after adding new projects
- Document new conventions as they emerge
- Remove outdated information
- Add learnings from completed projects

### Regular Reviews
Periodically review:
- Dependencies for security updates
- Outdated documentation
- Unused projects (consider archiving)
- Build/test configurations

## Resources and References

### General Development
- [Git Documentation](https://git-scm.com/doc)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [Semantic Versioning](https://semver.org/)

### Security
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)

### Testing
- [Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html)
- [Testing Best Practices](https://testingjavascript.com/)

## Contact and Support

For questions about this repository:
- Review existing documentation first
- Check commit history for context
- Examine similar projects in the repository

---

**Note for AI Assistants:**
This document is your primary reference for working with this repository. Always:
1. Read existing code before modifying
2. Follow the established conventions
3. Keep this document updated
4. Prioritize simplicity and clarity
5. Ask for clarification when requirements are ambiguous
