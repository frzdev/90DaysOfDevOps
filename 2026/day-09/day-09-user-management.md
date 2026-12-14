# Day 09 Challenge

## Users & Groups Created
- **Users:** `tokyo`, `berlin`, `professor`, `nairobi` (all created with home directories under `/home/`)
- **Groups:** `developers`, `admins`, `project-team`

## Group Assignments
- **tokyo:** `developers`, `project-team`
- **berlin:** `developers`, `admins`
- **professor:** `admins`
- **nairobi:** `project-team`

## Directories Created
- `/opt/dev-project` — Group: `developers`, Permissions: `775` (`rwxrwxr-x`)
- `/opt/team-workspace` — Group: `project-team`, Permissions: `775` (`rwxrwxr-x`)

## Commands Used

### Task 1: Create Users (20 minutes)
Create three users with home directories and passwords (`tokyo`, `berlin`, `professor`) and verify in `/etc/passwd` and `/home/`:

```bash
sudo useradd -m tokyo
sudo useradd -m berlin
sudo useradd -m professor

sudo passwd tokyo
sudo passwd berlin
sudo passwd professor

# Verification
grep -E '^(tokyo|berlin|professor):' /etc/passwd
ls -ld /home/tokyo /home/berlin /home/professor
```

### Task 2: Create Groups (10 minutes)
Create two groups (`developers` and `admins`) and verify in `/etc/group`:

```bash
sudo groupadd developers
sudo groupadd admins

# Verification
grep -E '^(developers|admins):' /etc/group
```

### Task 3: Assign to Groups (15 minutes)
Assign `tokyo` to `developers`, `berlin` to both `developers` and `admins`, and `professor` to `admins`, then verify group memberships:

```bash
sudo usermod -aG developers tokyo
sudo usermod -aG developers,admins berlin
sudo usermod -aG admins professor

# Verification
groups tokyo
groups berlin
groups professor
```

### Task 4: Shared Directory (20 minutes)
Create `/opt/dev-project`, set group owner to `developers`, set permissions to `775` (`rwxrwxr-x`), and test creating files as `tokyo` and `berlin`:

```bash
sudo mkdir -p /opt/dev-project
sudo chgrp developers /opt/dev-project
sudo chmod 775 /opt/dev-project

# Verification & Testing
ls -ld /opt/dev-project
sudo -u tokyo touch /opt/dev-project/tokyo_test.txt
sudo -u berlin touch /opt/dev-project/berlin_test.txt
ls -la /opt/dev-project
```

### Task 5: Team Workspace (20 minutes)
Create user `nairobi` with a home directory, create group `project-team`, add `nairobi` and `tokyo` to `project-team`, create `/opt/team-workspace` owned by group `project-team` with `775` permissions, and test creating a file as `nairobi`:

```bash
sudo useradd -m nairobi
sudo groupadd project-team
sudo usermod -aG project-team nairobi
sudo usermod -aG project-team tokyo

sudo mkdir -p /opt/team-workspace
sudo chgrp project-team /opt/team-workspace
sudo chmod 775 /opt/team-workspace

# Verification & Testing
ls -ld /opt/team-workspace
groups nairobi
sudo -u nairobi touch /opt/team-workspace/nairobi_note.txt
ls -la /opt/team-workspace
```

## What I Learned
1. **Always append supplementary groups with `-aG`:** Running `usermod -G` without `-a` overwrites existing supplementary group memberships, whereas `-aG` safely adds new groups.
2. **Use `775` (`rwxrwxr-x`) for collaborative group directories:** Giving owner and group `rwx` (`7`) while restricting others to `r-x` (`5`) allows team members in the group to create and modify files without exposing write access to unrelated users on the system.
3. **Test permissions as the target user with `sudo -u`:** Running commands as a specific user (`sudo -u <username>`) and inspecting `ls -ld` / `groups` quickly confirms whether real-world access works as expected.

## Screenshots
- *Add terminal screenshots for Tasks 1–5 here before committing to `2026/day-09/`.*
