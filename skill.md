---
name: file-structure-skill
description: Automatically audit and reorganize a codebase's files and folders into a clean, intuitive, human-readable structure without breaking imports, routes, or builds.
---

# File Structure Skill

Use this skill when asked to clean up, organize, or restructure a codebase so any developer or user can immediately understand where everything lives.

## Core Principles
1. **Clarity over cleverness**: Group files by domain/feature or clear responsibility (`src/`, `components/`, `services/`, `utils/`, `assets/`, `tests/`, `docs/`).
2. **Shallow, predictable nesting**: Avoid deeply nested folders (aim for 2–4 levels max).
3. **Consistent naming**:
   - Folders: `kebab-case` (e.g. `user-auth`, `api-routes`)
   - Components/Classes: match project convention (`PascalCase` or `kebab-case`)
   - Utilities/Scripts: `kebab-case` or `camelCase` consistently across the repo
4. **Zero broken references**: Every move or rename MUST update all imports, exports, relative paths, HTML `<script>`/`<link>` tags, config entries, and test paths.

## Workflow
1. **Scan & Map**: List all files and folders (excluding `node_modules`, `.git`, `dist`, `build`, `.next`). Identify the tech stack, entry points, and current pain points (orphan files, mixed concerns, unclear names).
2. **Plan**: Propose a clean target tree grouping related files together, keeping root clean (only config, `README.md`, entry points).
3. **Move & Update References**:
   - Use `git mv` where possible to preserve history.
   - Update all import/require paths, asset URLs, and config references.
4. **Verify**:
   - Run the project's test suite, linter, and build command.
   - Confirm no broken imports or missing files remain.
5. **Document**: Add or update a brief directory overview in `README.md` if helpful.
