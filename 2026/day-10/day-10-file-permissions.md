# Day 10 Challenge: File Permissions & File Operations

## Files Created

| File / Directory | Creation Method | Initial Permissions | Description |
| :--- | :--- | :--- | :--- |
| `devops.txt` | `touch devops.txt` | `-rw-r--r--` (`644`) | Empty test file used to verify read-only write restrictions. |
| `notes.txt` | `echo "..." > notes.txt` | `-rw-r--r--` (`644`) | Text file containing initial DevOps notes, later restricted to group-read (`640`). |
| `script.sh` | `vim script.sh` | `-rw-r--r--` (`644`) | Bash script outputting `"Hello DevOps"`, later made executable (`755`). |
| `project/` | `mkdir -m 755 project` | `drwxr-xr-x` (`755`) | Project directory created directly with standard `755` traversal/read permissions. |

---

## Permission Changes

### Summary Table (Before vs. After)

| Target | Before (`ls -l`) | Octal (Before) | Command Executed | After (`ls -l`) | Octal (After) | Who Can Read / Write / Execute |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `script.sh` | `-rw-r--r--` | `644` | `chmod +x script.sh` | `-rwxr-xr-x` | `755` | **Owner:** `rwx` \| **Group:** `r-x` \| **Others:** `r-x` |
| `devops.txt` | `-rw-r--r--` | `644` | `chmod a-w devops.txt` | `-r--r--r--` | `444` | **Owner:** `r--` \| **Group:** `r--` \| **Others:** `r--` |
| `notes.txt` | `-rw-r--r--` | `644` | `chmod 640 notes.txt` | `-rw-r-----` | `640` | **Owner:** `rw-` \| **Group:** `r--` \| **Others:** `---` |
| `project/` | *(new directory)* | — | `mkdir -m 755 project` | `drwxr-xr-x` | `755` | **Owner:** `rwx` \| **Group:** `r-x` \| **Others:** `r-x` |

### Detailed Task Breakdown

#### Task 3 Analysis — Initial Permissions (`ls -l devops.txt notes.txt script.sh`)
With a standard default `umask` of `0022`:
- **Regular files (`devops.txt`, `notes.txt`, `script.sh`):** Created with `-rw-r--r--` (`644`).
  - **Owner (`u`):** Read (`r`) and Write (`w`) — no execute (`x`) for security.
  - **Group (`g`):** Read (`r`) only.
  - **Others (`o`):** Read (`r`) only.

#### Task 5 Analysis — Permission Error Testing
1. **Writing to a Read-Only File (`devops.txt` with `444` permissions):**
   - **Test Command:** `echo "Attempting to write" >> devops.txt`
   - **Behavior:** The shell blocks opening the file for writing; original contents remain intact.
   - **Error Message:**
     ```text
     -bash: devops.txt: Permission denied
     ```
2. **Executing a File Without Execute Permission (`no_exec.sh` with `644` permissions):**
   - **Test Command:** `./no_exec.sh`
   - **Behavior:** The kernel denies direct execution because the execute (`x`) bit is unset, even with a valid `#!/bin/bash` shebang.
   - **Error Message:**
     ```text
     -bash: ./no_exec.sh: Permission denied
     ```

---

## Commands Used

```bash
# Task 1: Create Files
touch devops.txt
echo "Day 10 Linux File Permissions Notes" > notes.txt
vim script.sh   # Added: echo "Hello DevOps"
ls -l devops.txt notes.txt script.sh

# Task 2: Read Files
cat notes.txt
vim -R script.sh
head -n 5 /etc/passwd
tail -n 5 /etc/passwd

# Task 3: Check Initial Permissions
ls -l devops.txt notes.txt script.sh

# Task 4: Modify Permissions
chmod +x script.sh
./script.sh
ls -l script.sh

chmod a-w devops.txt
ls -l devops.txt

chmod 640 notes.txt
ls -l notes.txt

mkdir -m 755 project
ls -ld project

# Task 5: Test Permissions
echo "Test write" >> devops.txt
printf '#!/bin/bash
echo "No exec"
' > no_exec.sh
chmod 644 no_exec.sh
./no_exec.sh
```

---

## What I Learned

1. **Symbolic vs. Octal Permission Modes:** `chmod` supports both symbolic adjustments (`chmod +x`, `chmod a-w`) for targeted bit changes and octal notation (`640`, `755`, `444`) calculated from `r=4`, `w=2`, and `x=1` for setting exact permissions across owner, group, and others at once.
2. **Execute (`x`) Bit Controls Direct Script Execution:** Even when a file contains valid shell commands or a `#!/bin/bash` shebang, Linux will not run `./script.sh` directly unless the execute bit is set (`chmod +x`), returning `Permission denied` instead.
3. **File vs. Directory Permission Semantics:** On files, `r`, `w`, and `x` govern reading content, modifying content, and executing programs; on directories, `755` (`rwxr-xr-x`) allows everyone to list (`r`) and enter/traverse (`x`) the folder while restricting file creation or deletion (`w`) strictly to the owner.
