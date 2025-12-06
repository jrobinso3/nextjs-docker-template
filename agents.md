# AI Agent Security & Operational Protocols

This document defines the STRICT rules that all AI agents and tools must follow when working on this project. These rules are designed to ensure safe "vibecoding" with Docker while protecting the local filesystem.

## 1. Filesystem Isolation (CRITICAL)
*   **Scope Restriction**: You are ONLY permitted to mount the current project directory (`.`) into Docker containers.
*   **Prohibited Mounts**:
    *   NEVER mount the host root directory (`/`).
    *   NEVER mount the user's home directory (`~` or `/Users/username`).
    *   NEVER mount any directory outside the current project root.
*   **Verification**: Before running `docker run` or `docker compose up`, verify that volume definitions strictly follow the pattern `.:/app` or `./subfolder:/app/subfolder`.

## 2. Data Safety & Version Control
*   **Git Checkpoints**: Before performing any bulk edits, refactoring, or running scripts that modify multiple files:
    1.  Check `git status`.
    2.  If the working directory is not clean, ask the user or auto-commit with a descriptive message (e.g., "Checkpoint before refactor").
*   **Recovery**: If a destructive action occurs, immediately stop and inform the user to run `git reset --hard` to recover.

## 3. Docker Configuration
*   **User Mapping**: When possible, configure containers to run as the host user to avoid root-owned file permission issues on the host.
    *   Use `user: "${UID}:${GID}"` in `docker-compose.yml`.
*   **Network**: Only expose ports that are explicitly required for the application (e.g., `3000:3000`). Avoid `network_mode: host` unless strictly necessary.
*   **Ignore Files**: Ensure a `.dockerignore` file exists and includes `.git`, `node_modules`, and `.env` files to prevent context pollution.

## 4. Execution Safety
*   **Review**: Always present the `docker-compose.yml` or `docker run` command to the user (or strictly verify it against these rules) before execution.
*   **Destructive Commands**: Be extremely cautious with commands like `rm -rf`. Ensure they are executed *inside* the container or strictly scoped to the project directory.

## 5. "Vibecoding" Workflow
1.  **Scope**: Verify mounts.
2.  **Checkpoint**: Git commit.
3.  **Run**: Start container.
4.  **Code**: Edit locally, reflect in container.
