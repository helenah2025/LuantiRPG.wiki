To ensure clarity and maintainability, please follow these guidelines:
# 1. Attribution Requirement
If you wish to be recognized for your work, **you must attribute your contributions yourself**. Do not expect others to add attribution for you.
* **How to attribute**:
  - Add a copyright statement in the **header section** of any file you create or modify:
    ```lua
    -- Copyright (C) 20XX [Your Name] <Your Email Address>
    ```
  - Place this copyright statement **above all license comments** in the file.
  - Omit this step if you do not require attribution.
# 2. Code Comments
All code must be **briefly and clearly commented** to explain its purpose.
* **Rules for comments:**
  - Use ```--``` for single-line comments.
  - Be **concise**: Avoid essays; 1–2 lines per logical block is ideal.
  - **Do not** state the obvious (e.g., ```-- sets health to 100```).
  - **Do** explain complex logic or non-intuitive workarounds.
  - Examples:
    ```lua
    -- Good:  
    -- Validates player teleport cooldown  
    if os.time() > player.last_teleport + 30 then  
        teleport_player(player)  
    end  

    -- Bad (redundant):  
    -- Check if 30 seconds passed since last teleport
    ```
# 3. Contribution Workflow
## A. Bug Reports & Feature Requests
* Submit via **GitHub Issues**. Include:
  - A clear title (e.g., ```[Bug]: Player stats reset on relog```).
  - Steps to reproduce (for bugs) or use-case justification (for features).
  - Luanti/LuantiRPG version and relevant logs.
## B. Code Submissions
1. **Fork** the repository and create a **new branch** for your changes.
2. **Commit rules**:
   - Use descriptive commit messages (e.g., ```Fix: NPC pathfinding edge-case```).
   - Ensure all modified files include your **copyright statement** (if attributing).
   - Verify code has **brief comments** for key sections.
3. Open a **Pull Request (PR)** targeting the ```main``` branch.
   - Link related issues (e.g., ```Closes #123```).
   - Summarize changes in the PR description.
# 4. Code Review
  - All PRs will be reviewed by **trusted contributors** with write access.
  - Reviewers will check for:
    - Adherence to attribution/commenting rules.
    - Code correctness and performance.
    - Consistency with project architecture.
  - Address review feedback via **new commits** (do not squash until approved).
# 5. License Agreement
By contributing, you agree to license your work under the **GNU General Public License Version 3**. Ensure third-party code complies with the **GNU General Public License Version 3**.