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