# Day 11 Challenge

## Files & Directories Created
- `devops-file.txt`
- `team-notes.txt`
- `project-config.yaml`
- `app-logs/`
- `heist-project/`
  - `vault/gold.txt`
  - `plans/strategy.conf`
- `bank-heist/`
  - `access-codes.txt`
  - `blueprints.pdf`
  - `escape-plan.txt`

## Ownership Changes
- `devops-file.txt`: `<current-user>:<current-group>` -> `tokyo:<current-group>` -> `berlin:<current-group>`
- `team-notes.txt`: `<current-user>:<current-group>` -> `<current-user>:heist-team`
- `project-config.yaml`: `<current-user>:<current-group>` -> `professor:heist-team`
- `app-logs/`: `<current-user>:<current-group>` -> `berlin:heist-team`
- `heist-project/` (and contents recursively): `<current-user>:<current-group>` -> `professor:planners`
- `bank-heist/access-codes.txt`: `<current-user>:<current-group>` -> `tokyo:vault-team`
- `bank-heist/blueprints.pdf`: `<current-user>:<current-group>` -> `berlin:tech-team`
- `bank-heist/escape-plan.txt`: `<current-user>:<current-group>` -> `nairobi:vault-team`

## Commands Used
- `ls -l ~`
- `touch devops-file.txt team-notes.txt project-config.yaml`
- `mkdir app-logs bank-heist`
- `mkdir -p heist-project/vault heist-project/plans`
- `touch heist-project/vault/gold.txt heist-project/plans/strategy.conf`
- `touch bank-heist/access-codes.txt bank-heist/blueprints.pdf bank-heist/escape-plan.txt`
- `sudo useradd -m tokyo berlin professor nairobi`
- `sudo groupadd heist-team planners vault-team tech-team`
- `sudo chown tokyo devops-file.txt`
- `sudo chown berlin devops-file.txt`
- `sudo chgrp heist-team team-notes.txt`
- `sudo chown professor:heist-team project-config.yaml`
- `sudo chown berlin:heist-team app-logs`
- `sudo chown -R professor:planners heist-project/`
- `sudo chown tokyo:vault-team bank-heist/access-codes.txt`
- `sudo chown berlin:tech-team bank-heist/blueprints.pdf`
- `sudo chown nairobi:vault-team bank-heist/escape-plan.txt`
- `ls -l`, `ls -ld`, and `ls -lR` for verification

## What I Learned
1. **Owner vs. Group:** The **owner** is the individual user account associated with a file or directory, while the **group** is a shared collection of users that can be granted common access permissions without opening access to everyone on the system.
2. **`chown` vs. `chgrp`:** `chown` changes the file owner (and can also change the group via `chown owner:group` or `chown :group`), whereas `chgrp` specifically updates the group ownership; both target users and groups must already exist on the system and typically require `sudo`.
3. **Recursive updates (`-R`) & DevOps impact:** Using `chown -R` applies ownership changes across a directory and all nested files and subdirectories, which is essential for clean deployments, shared team workspaces, log directories, and container or CI/CD permissions.

## Screenshots
- ![Task 1-4 Ownership Changes](./screenshots/task-1-4-ownership.png)
- ![Task 5-6 Recursive and Practice Challenge](./screenshots/task-5-6-ownership.png)
