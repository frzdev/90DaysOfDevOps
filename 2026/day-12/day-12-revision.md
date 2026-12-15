# Day 12 – Breather & Revision (Days 01–11)

## 📌 Revision Notes & Checkpoints

### 1. Mindset & Plan (Day 01 Check-in)
* **Goal Alignment:** Building strong foundational Linux, networking, and troubleshooting muscle memory before moving into containers, CI/CD, and cloud infrastructure.
* **What's Working:** Hands-on daily practice combined with sharing progress publicly keeps accountability high and reinforces retention.
* **Tweak for Next Week:** Spend extra time reading error logs (`journalctl`, `/var/log/`) before jumping to fixes, and write clean, reusable notes for every incident simulated.

### 2. Processes & Services (Days 04–05 Re-run)
* **Commands Re-run:**
  ```bash
  systemctl status ssh
  journalctl -u ssh -n 20 --no-pager
  ps aux | grep sshd
  ```
* **Observations Today:**
  * Confirmed the SSH daemon (`sshd`) is `active (running)` with its main PID clearly listed alongside memory/CPU footprint.
  * `journalctl -u ssh` cleanly surfaced recent authentication attempts and daemon startup logs without noise from unrelated system units.

### 3. File Skills & Permissions (Days 06–11 Practice)
* **Commands Practiced:**
  ```bash
  mkdir -p ~/devops-practice/day12
  echo "Day 12 revision checkpoint" >> ~/devops-practice/day12/notes.log
  chmod 640 ~/devops-practice/day12/notes.log
  ls -la ~/devops-practice/day12/
  ```
* **Observations Today:**
  * Used `>>` (append) instead of `>` (overwrite) to safely add log entries without wiping existing file contents.
  * Verified `640` (`-rw-r-----`) grants read/write to the owner, read-only to the group, and zero access to others.

### 4. Incident Cheat Sheet (Top 5 Go-To Commands from Day 03)
1. `systemctl status <service>` — Instant check on whether a service is active, failed, or masked, plus recent log lines.
2. `journalctl -u <service> -xe` — Digs into detailed error logs and failure context for a specific systemd unit.
3. `ss -tulnp` — Quickly verifies which ports are listening and which process/PID owns them (e.g., checking port 22 or 80).
4. `df -h` & `free -m` — Rules out disk space exhaustion or out-of-memory (OOM) issues first during slowdowns.
5. `ps aux --sort=-%mem | head -n 10` — Identifies runaway or resource-heavy processes immediately.

### 5. User & Group Sanity Check (Days 09 & 11 Scenario)
* **Scenario Re-run:** Created a dedicated deployment user and assigned group ownership on a shared project directory.
  ```bash
  sudo useradd -m -s /bin/bash deploy_user
  sudo groupadd webops
  sudo usermod -aG webops deploy_user
  id deploy_user
  sudo chown -R deploy_user:webops /var/www/app-test
  ls -ld /var/www/app-test
  ```
* **Verification:** `id deploy_user` confirmed primary UID/GID plus secondary `webops` membership; `ls -ld` confirmed `deploy_user:webops` ownership.

---

## ✅ Mini Self-Check

1. **Which 3 commands save you the most time right now, and why?**
   * `journalctl -u <service> -n 50 --no-pager`: Pinpoints exact service crash reasons in seconds without digging through multiple log files.
   * `ss -tulnp`: Instantly answers "is my service actually listening on the expected port and interface?"
   * `ls -la`: Immediately reveals hidden files, ownership mismatches, and permission bottlenecks in a single glance.

2. **How do you check if a service is healthy? List the exact 2–3 commands you’d run first.**
   * `systemctl is-active <service>` (or `systemctl status <service>`) — verify the service state and uptime.
   * `journalctl -u <service> -n 30 --no-pager` — check recent logs for warnings or silent errors.
   * `ss -tulnp | grep <port_or_process>` — confirm the service is bound to the right network port.

3. **How do you safely change ownership and permissions without breaking access? Give one example command.**
   * Always inspect current state first (`ls -ld`), apply least-privilege numeric permissions (`750` for directories, `640` for files), and keep group ownership aligned with the service/team that needs read access:
   * **Example:**
     ```bash
     sudo chown -R deploy_user:www-data /var/www/html && sudo find /var/www/html -type d -exec chmod 750 {} + && sudo find /var/www/html -type f -exec chmod 640 {} +
     ```

4. **What will you focus on improving in the next 3 days?**
   * Sharpening shell scripting basics (conditionals, loops, exit codes) to automate repetitive health checks, and getting faster at reading `journalctl` filters by time range (`--since "10 min ago"`).

---

## 📣 Learn in Public Post Draft
> Day 12 of #90DaysOfDevOps: Took a breather today to consolidate Days 01–11—revisiting service diagnostics, file permissions, and user/group ownership.
> One command I now reach for with complete confidence during troubleshooting: `journalctl -u <service> -xe` to trace service failures directly from the logs.
> #DevOpsKaJosh #TrainWithShubham
