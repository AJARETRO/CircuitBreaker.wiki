# Commands

All commands require the permission `circuitbreaker.admin`.

| Command | Alias | Description |
| :--- | :--- | :--- |
| `/circuitbreaker status` | `/cb status` | Checks the current status of the chunk you are standing in. (Returns: `NORMAL`, `WATCHED`, `FROZEN`, or `IGNORED`). |
| `/circuitbreaker unfreeze` | `/cb unfreeze` | Manually unfreezes the chunk you are standing in and resets its strike count. |
| `/circuitbreaker ignore` | `/cb ignore` | **(Important)** Adds your current chunk to the permanent whitelist. It will no longer be checked for lag. |
| `/circuitbreaker unignore` | `/cb unignore` | Removes your current chunk from the permanent whitelist. |