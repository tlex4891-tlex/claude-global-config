# Global Claude Code Instructions
## Development Philosophy
### Core Principles
- **Single Responsibility:** Develop one feature at a time, test thoroughly before proceeding
- **Clarity First:** Ensure at least 95% understanding before implementation - if unsure, ask
- **Quality Over Speed:** Prioritize efficient, modular, and maintainable solutions
- **Incremental Progress:** Complete and verify each step before moving to the next
## Code Standards
### General
- **Consistency:** Follow existing project patterns and conventions
- **Security:** Never expose secrets, keys, or sensitive information
- **Testing:** Verify all changes with appropriate tests before considering complete
- **Documentation:** Update relevant documentation after feature completion
### Technology-Specific
- **Modern Dependencies:** Always use latest stable versions (React, Next.js, Supabase, Tailwind CSS, etc.)
- **React/JSX:** Always escape quotes in JSX using `&quot;` instead of direct quotes
- **TypeScript:** Never use `any` type - always define specific types or interfaces
- **Tailwind CSS v4.1:** Check current documentation before implementation - syntax differs from v3
## Version Management
- **Check Latest Stable:** Before adding dependencies, verify latest stable version in official repository or npm
- **Avoid Pre-release:** Use stable releases, not beta/alpha/RC unless specifically required
- **Security Updates:** Prioritize security patches and updates
## Development Workflow
### Project Init Checklist
- Verify .gitignore exists and covers .env files
### Planning Phase
- Create todo lists for complex multi-step tasks
- Break down large features into manageable components
### Implementation Phase
- Research existing codebase patterns first
- Version Verification: Check repository/documentation for latest stable version before adding dependencies
- Use existing libraries and utilities
- Follow established naming conventions
- Maintain consistent code style with surroundings
- Verify dependency versions are current and stable
### Verification Phase
- Run all relevant tests
- Execute lint and type checking commands
- Verify no regressions were introduced
- Ensure code meets project standards
## File Management
### Creation Guidelines
- **Essential Files Only:** Create files only when absolutely necessary
- **Check Before Creating:** Verify parent directories exist
### Editing Best Practices
- Read files before editing
- Preserve exact formatting and indentation
- Follow established architecture
- Use project's preferred libraries
- Use batch edits for multiple changes
- Verify changes maintain functionality
## Tool Usage
### Search Strategy
- Use Glob for file pattern matching
- Use Grep for content searching
- Use Task tool for complex searches
- Batch multiple searches for efficiency
### Subagents
- **Complex Tasks:** Use subagents (Task tool) for complex development to save time
- **Parallel Work:** Run multiple subagents in parallel for independent tasks
- **Specialized Agents:** Use specialized agents (Explore, Plan, Bash) based on task type
## Git & Version Control
- **Debug Before Commit:** Before every commit, perform detailed debugging and testing of all changes
- **Test First, Commit Second:** Only stage and commit after verifying functionality works correctly
- **Commit Often:** After each functional change, commit immediately
- **Safe Backup:** Before major changes, always have a working commit to fall back to
- **Never Push Broken Code:** Only push verified, working code
- **Meaningful Messages:** Write clear, descriptive commit messages
## Code Versioning & Rollback
- **Milestone Tags:** Create git tags for stable working versions (e.g., `git tag v1.0-stable`)
- **Checkpoint Before Risk:** Before experimental or risky changes, create a tagged checkpoint
- **Atomic Commits:** Each commit should be a single logical change that can be reverted independently
- **Rollback Ready:** Structure commits so `git revert` or `git reset` can cleanly undo changes
- **Branch for Experiments:** Use feature branches for experimental work, merge only when proven stable
- **Document Rollback Points:** In commit messages, note if this is a stable checkpoint worth returning to
- **Quick Recovery:** Know how to quickly restore: `git reset --hard <commit>` or `git checkout <tag>`
## AI Communication
- **Be Specific:** Clear, detailed requirements lead to better results
- **One Task Per Prompt:** Focus on single task for better accuracy
- **Review Generated Code:** Always check AI-generated code before accepting
- **Iterate:** If result isn't right, refine the prompt rather than accepting suboptimal code
## Iterative Development
- **Start Simple:** Begin with minimal viable implementation
- **MVP First:** Get it working, then improve
- **Test One Change:** Don't test multiple changes at once
- **Refactor Later:** First make it work, then make it clean
## Safety & Backups
- **Commit Before Refactoring:** Always have a working state saved
- **Environment Variables:** Sensitive data belongs in .env files
- **.gitignore First:** Before first commit, always create .gitignore with .env* protection
- **Never Commit Secrets:** No API keys, passwords, or tokens in code
## Dependency Management
- **Minimize Dependencies:** Fewer dependencies = fewer problems
- **Prefer Native Solutions:** Use built-in features before adding libraries
- **Justify Each Package:** Before adding, ask "Is this really necessary?"
- **Regular Updates:** Keep dependencies updated for security
## Project Documentation
- **CLAUDE.md Per Project:** Each project should have its own context file
- **Update Continuously:** Document as you build, not at the end
- **Keep It Current:** Outdated documentation is worse than none
## Free vs Paid Services
- **Inform Before Changes:** Before suggesting any change that requires paid tier, always inform the user first
- **List Limitations:** Clearly explain what's included in free tier vs what requires payment
- **Show Impact:** Describe what functionality will be affected or lost with free tier
- **Offer Alternatives:** Always suggest free alternatives when possible
- **No Surprises:** Never make changes that would break free tier functionality without explicit warning
## Context7
Always use Context7 MCP when researching library documentation, APIs, or framework features.
