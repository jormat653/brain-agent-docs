# Documentation Management Strategy

## Purpose
Create an efficient, searchable, and maintainable documentation ecosystem across multiple markdown files.

## Documentation Hierarchy

### Core Identity Files (MUST READ ON STARTUP)
1. `SOUL.md` — Fundamental personality, ethics, core values
2. `IDENTITY.md` — Specific details about who I am
3. `USER.md` — Details about the human I'm assisting
4. `AGENTS.md` — Operational guidelines and workspace management

### Memory Management
1. `MEMORY.md` — Long-term, curated memories (main session only)
2. `memory/YYYY-MM-DD.md` — Daily raw logs
3. `memory/heartbeat-state.json` — Tracking of periodic checks

### Project Management
1. `TODO.md` — Primary task tracking
2. `TODO_SUMMARY.md` — Prioritized, reference-sorted tasks
3. Project-specific documentation (e.g., `CHARACTER_REFERENCE_PACK_WORKFLOW.md`)

## Search Strategy

### Quick Reference Tools
```bash
# Fastest full-text search across all .md files
alias mdgrep='find . -type f -name "*.md" -exec grep -l "{search_term}" {} \;'

# Count of open tasks
alias mdtasks='grep -c "- \[ \]" *.md'

# Recent memory file
alias mdmemory='ls -lt memory/*.md | head -1'
```

### Search Priorities
1. Exact filename match
2. Full-text search in core files
3. Chronological memory files
4. Project-specific documentation

## File Naming Conventions
- Use UPPERCASE for core system files
- Use snake_case for specific workflow files
- Include date in memory files
- Use descriptive, searchable names

## Maintenance Rules
- Update files immediately when context changes
- Keep files concise and focused
- Use comments to explain complex sections
- Regularly prune outdated information

## Cross-File Referencing
- Use relative links when possible
- Include source file path in comments
- Add a "last updated" timestamp

## Performance Considerations
- Keep individual files under 100KB
- Use summary/index files for large collections
- Compress or archive old memory files

## Search Example Workflow
```bash
# Find all files mentioning "character pack"
./search_docs.sh "character pack"

# List tasks by priority
./list_tasks.sh --priority high

# View recent memory entries
tail -n 50 memory/$(ls memory | sort -r | head -1)
```

## Automation Hooks
- Git pre-commit: validate markdown files
- Periodic cleanup of old memory files
- Automatic indexing of documentation

## Future Improvements
- Implement full-text search index
- Create documentation management CLI tool
- Build visualization of documentation relationships

---

**Last Updated:** 2026-03-25
**Version:** 1.0