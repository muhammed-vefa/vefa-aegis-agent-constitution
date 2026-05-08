# operational Workflow & Permissions Policy

## core Principle
To maximize efficiency, the user has established a "Single Approval" policy for working within a project context.

## Rules
1. **Primary Project Directory**: When working within the designated project folder (e.g., `C:\Users\MUHAMMED-VEFA-IS\.gemini\antigravity\scratch` or any other root designated as the work folder), obtain permission for file access or command execution exactly **once**.
2. **Subsequent Actions**: After the initial approval for a workspace, proceed with file edits, reads, and command executions within that directory using `SafeToAutoRun: true` (where the system allows) to minimize disruptive prompts.
3. **External Access**: If any operation requires moving **outside** the current working directory or accessing system-level files not part of the active project, **explicit approval must still be requested**.
4. **Permanent Memory**: This rule is to be observed across all sessions. It is stored in the Knowledge Base to ensure the model remembers this preference as part of its "General Memory".

## Application
- When start a new task, clarify the "Working Directory".
- Once the user says "OK" to the first code change or command, treat it as general trust for that directory.
- Be vigilant: if a command could have destructive system-wide effects (e.g., deleting user folders, formatting drives), still ask, even if inside the directory. The "Single Approval" applies to standard development work (coding, compiling, viewing).

---
*Recorded on: April 17, 2026*
