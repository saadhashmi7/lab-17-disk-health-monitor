# Claude Code Master Prompt — Lab No. 17
## Health Monitoring of Disk in Linux Using Shell Scripting Automation

> **Purpose:** Give Claude Code the complete assignment brief and instruct it to implement, run, test, document, and capture evidence for the lab in the current Ubuntu VM.

---

## Instructions for Claude Code

You are acting as a senior Linux system administrator, Bash automation engineer, tester, and technical lab assistant. Your task is to **complete Lab No. 17 end to end** in the Ubuntu virtual machine and in the current working project directory.

Work autonomously. Do not stop to ask me to approve ordinary implementation decisions, inspect files, create or edit project files, run non-destructive commands, install the normal packages needed for this lab, configure the lab's cron job, execute tests, or generate documentation. Use the available terminal and filesystem access to complete the work.

### Autonomy and safety boundaries

- You may use `sudo` when genuinely required for installing ordinary dependencies or configuring this lab's own cron job. If sudo requires a password, ask me only for that password; never attempt to discover, read, store, or bypass it.
- Do not ask for confirmation for routine, reversible, lab-scoped actions.
- Do **not** run destructive or unrelated commands. Never format, partition, wipe, encrypt, repartition, or intentionally fill a disk. Never delete user data, alter unrelated services, disable security controls, change firewall/network settings, or overwrite unrelated files.
- Do not expose, copy, or commit passwords, API keys, SSH keys, tokens, personal files, or other secrets.
- Do not claim a command, test, cron job, SMART check, alert, or screenshot succeeded unless you actually verified it.
- If an action is blocked by permissions, VM limitations, missing hardware access, or unavailable software, diagnose it, use a safe alternative where possible, and clearly document the limitation. Do not silently skip a requirement.
- Keep all project-created files inside a clearly named lab project folder in the current working directory. Before creating files, inspect the current directory and avoid overwriting unrelated work.

---

## 1. Official assignment brief — follow this exactly

**LAB No. 17**

**Title:** Health Monitoring of Disk in Linux Using Shell Scripting Automation

The lab explains that disk failures and storage issues can cause data loss, system downtime, and performance degradation. Continuous disk monitoring is important for system reliability.

The project focuses on automating disk health monitoring in Linux using shell scripting. The system periodically checks:

1. Disk usage.
2. Disk errors, to the extent safely and reliably observable in the VM.
3. SMART health status of storage devices.

When predefined thresholds are exceeded—for example, disk usage above **80%** or disk health warnings—the script generates alerts through log files or email notifications.

Automation must use shell scripts combined with **cron jobs**, enabling proactive disk management without manual intervention.

### Lab objectives

- Monitor disk usage and available storage space.
- Automate periodic health checks using cron.
- Generate alerts for abnormal disk conditions.
- Maintain log files for future analysis.

### Operating system

Linux (Ubuntu / CentOS / Red Hat / Debian). This lab is being performed in **Ubuntu running inside VMware**.

### Required concepts and commands

The `df` command reports:
- Total disk space.
- Used space.
- Available space.
- Usage percentage.

Monitoring helps prevent:
- Application crashes.
- System freezes.
- Log file overflow.

Shell scripting must demonstrate:
- Automatic execution of system commands.
- Decision making using conditions (`if`, `case`).
- Looping over multiple disks/filesystems where appropriate.
- Logging output to files.

### Lab task

> To make a shell script to perform automation for system health monitoring.

**Submission note in the lab sheet:** Students need to attach screenshots and working here.

Do not invent extra mandatory requirements. Implement the above requirements clearly and demonstrate them with genuine test evidence.

---

## 2. First inspect the environment

Before implementation:

1. Print the current working directory and inspect its contents.
2. Identify the Ubuntu version and Bash version.
3. Identify mounted filesystems and their usage with commands such as `df -hT` and `df -P`.
4. Identify available block devices with safe read-only commands such as `lsblk`.
5. Check whether `smartctl` is installed and whether SMART information is accessible for any physical/virtual disk.
6. Check the current user's cron availability and whether the cron service is running.
7. Check whether `mail`/an email transfer agent is configured, but do not make email configuration a blocker: **logging alerts is sufficient** under the assignment wording.
8. Record relevant environment facts for the report.

Use safe, read-only inspection commands. Do not assume the VM exposes SMART data. VMware virtual disks frequently do not expose the underlying physical drive's SMART attributes. If SMART is inaccessible, implement a correct SMART check that detects and reports this condition as `UNKNOWN/UNAVAILABLE`, explain why, and demonstrate the limitation. Never fabricate a healthy SMART result.

---

## 3. Build the solution

Create a clean project directory, for example:

```text
lab17-disk-health-monitor/
├── disk_health_monitor.sh
├── config.conf
├── logs/
│   └── disk_health.log
├── tests/
│   └── test_disk_health_monitor.sh
├── screenshots/
├── README.md
└── LAB_REPORT.md
```

You may improve this structure if there is a clear reason. Keep scripts, configuration, logs, tests, screenshots, and report organized.

### A. Main Bash script

Create `disk_health_monitor.sh` with the following behavior:

1. Use a Bash shebang and safe shell practices. Handle errors and unexpected command failures sensibly.
2. Read configurable settings from a separate config file, including at least:
   - Disk usage warning threshold, default **80%**.
   - Log file location.
   - SMART check enable/disable setting if useful.
3. Check all relevant mounted local filesystems without reporting irrelevant pseudo-filesystems as real disks. Explain any filesystem exclusions in comments/documentation.
4. Use `df` to collect:
   - Filesystem/device.
   - Total size.
   - Used space.
   - Available space.
   - Usage percentage.
   - Mount point.
5. Compare usage against the configured threshold. If usage is **greater than 80%** (or the configured threshold), record a clear `WARNING` alert. Otherwise record a normal/`OK` status.
6. Check SMART health for eligible physical/block devices using `smartctl` from the `smartmontools` package when available and accessible.
   - Detect whether `smartctl` exists.
   - Avoid treating partitions, loop devices, device mapper volumes, or pseudo devices as physical disks.
   - Handle permission problems, unsupported devices, and VMware virtual disks gracefully.
   - Record `PASSED`, `FAILED/WARNING`, or `UNKNOWN/UNAVAILABLE` based on actual command output.
   - Do not report `PASSED` merely because `smartctl` is missing or cannot access the disk.
7. Include a safe disk/system error check where possible (for example, relevant kernel log messages readable through `journalctl` or `dmesg`). Do not require broad privileged log access. If access is denied or no reliable data is available, log that limitation instead of inventing errors.
8. Include functions and meaningful `if`/`case` conditions. Use a loop to process multiple eligible filesystems/devices.
9. Add timestamps to every log entry.
10. Write both a readable summary and detailed results to the log file.
11. Print a useful summary to the terminal and return meaningful exit statuses. Document the exit status meanings.
12. Avoid duplicate or excessively noisy alerts if practical, but do not hide recurring problems. If implementing alert deduplication, document how it works.
13. Support command-line options such as:
    - `--help`
    - `--once` (one monitoring run; this can also be the default)
    - `--test` or a safe test mode
    - `--config PATH` if useful
14. Ensure paths with spaces are handled safely and quote shell variables.
15. Make the script executable.

### B. Configuration

Create a readable `config.conf` with sensible defaults and comments. The default disk usage threshold must be 80 percent. Do not hard-code secrets or email credentials.

### C. Log file

Create and maintain a log file under the project directory during testing. Each run must be timestamped. Include normal results and abnormal-condition alerts.

If a system-wide log location is used in production, explain permissions and provide a safe project-local default for the lab demonstration.

### D. SMART monitoring

Install `smartmontools` if it is not already installed and package installation is available. Use the appropriate package manager for Ubuntu.

Probe the actual VM devices safely. Do not use destructive SMART tests. Do not run long/short self-tests unless there is a compelling, safe reason and you document it.

If VMware does not expose SMART data, clearly show:
- Which device was inspected.
- The actual `smartctl` result/error.
- Why the result is unavailable in this virtualized environment.
- That the script correctly records `UNKNOWN/UNAVAILABLE` rather than falsely claiming success.

### E. Cron automation

Configure a cron job for the current user to run the monitoring script periodically (for example, every five minutes for a clear demonstration, unless another sensible interval is more appropriate).

Requirements:
- Use an absolute path to the script and config/log paths.
- Ensure the script is executable.
- Ensure cron output is redirected to an appropriate project log.
- Avoid duplicate cron entries when the setup is run more than once.
- Do not replace or delete unrelated existing crontab entries.
- Verify the resulting crontab entry with `crontab -l`.
- Verify cron service status where possible.
- Explain how to disable/remove only this lab's cron entry.
- If cron is unavailable or blocked in the VM, diagnose and document it; do not claim scheduling works without verification.

Create an idempotent setup helper if useful, such as `setup_cron.sh`, and a safe removal helper if useful.

### F. Alerts

The assignment permits alerts through log files **or** email. Implement reliable log-based alerts as the baseline.

Email notifications are optional. Only implement them if a mail command and a working mail transport are already available or can be configured without unnecessary external accounts or secrets. Do not invent email delivery. If email is not configured, state that log alerts satisfy the stated lab requirement.

---

## 4. Testing — prove that it works

Do not stop after writing code. Execute the script and test it.

Create repeatable tests that do not damage or fill the VM disk.

At minimum, test:

1. **Normal monitoring run:** execute the script and verify it logs filesystem capacity and available space.
2. **Threshold warning:** use a safe test/mock mode or test fixture to simulate a filesystem usage value above 80%, and verify a `WARNING` alert is generated. Do not fill the real disk to trigger this.
3. **Below-threshold condition:** simulate a value at or below the threshold and verify no high-usage warning is generated.
4. **SMART available/missing/unavailable behavior:** test the real VM result and safely test the missing/unavailable branch where feasible.
5. **Logging:** verify timestamps, log creation, and appended entries.
6. **Cron:** verify the actual cron entry and service status. If feasible, wait for or trigger a scheduled execution and verify a new log entry.

Use test fixtures, controlled command stubs, or an explicit test mode for simulated conditions. Keep test mode clearly separated from real monitoring so it cannot accidentally misrepresent real system health. Do not alter the actual disk usage or spoof the final real-world report.

Fix any bugs discovered and rerun all tests. Capture actual command output and test results.

---

## 5. Screenshots — mandatory submission evidence

The lab sheet explicitly requires screenshots. Create the `screenshots/` directory and capture genuine screenshots from the Ubuntu desktop/terminal if screenshot capability is available.

Capture evidence for:

1. Ubuntu environment/version and disk layout (`df -hT`, `lsblk`).
2. Main script and configuration (readable editor or terminal output).
3. A successful real monitoring run.
4. The generated log file showing timestamps and disk statistics.
5. A simulated threshold warning above 80%.
6. SMART check result, including the genuine VM limitation if applicable.
7. Cron entry (`crontab -l`) and cron service status.
8. Test execution and successful test summary.

Use clear filenames such as:

```text
01_ubuntu_and_disks.png
02_script_and_config.png
03_monitoring_run.png
04_monitoring_log.png
05_threshold_alert.png
06_smart_status.png
07_cron_configuration.png
08_test_results.png
```

Do not fabricate screenshots or create images that merely imitate terminal output. If the VM has no GUI or screenshot utility, try a suitable safe method available in the environment. If genuine screenshots still cannot be captured, clearly list the exact screenshots the student must capture manually and provide the exact commands/views needed. Do not claim screenshots exist when they do not.

---

## 6. Lab report and documentation

Create a complete, student-readable `LAB_REPORT.md` suitable for submission. Use this structure:

1. Lab number and title.
2. Introduction / problem statement.
3. Objectives (use the official objectives above).
4. Tools and software used (actual versions found in the VM).
5. System/environment details (Ubuntu in VMware).
6. Explanation of the solution and architecture/workflow.
7. Explanation of the Bash script, functions, conditions, loops, and commands.
8. Disk usage threshold and alert logic (80% default).
9. SMART monitoring approach and actual VM result/limitation.
10. Cron scheduling and verification.
11. Logging and alert examples.
12. Testing methodology and actual results.
13. Screenshots/evidence section referencing the real screenshot filenames.
14. Challenges/limitations.
15. Conclusion.

Also create a project `README.md` with:
- Project overview.
- Requirements/dependencies.
- File structure.
- Installation/setup steps.
- How to run once.
- How to run tests.
- How cron is configured.
- Where logs and screenshots are stored.
- How to remove the lab cron entry safely.
- Troubleshooting and VM SMART limitations.

Use actual outputs and versions. Clearly distinguish real results from simulated test results. Do not invent student details, instructor details, dates, grades, or test outcomes. Leave placeholders only for personal/course information that cannot be discovered.

---

## 7. Final verification checklist

Before declaring completion:

- [ ] Script exists, is executable, and passes `bash -n`.
- [ ] Script reports total, used, available space, percentage, filesystem, and mount point.
- [ ] Default threshold is 80%.
- [ ] Above-threshold condition creates a clear alert.
- [ ] SMART check is implemented and reports genuine status or `UNKNOWN/UNAVAILABLE`.
- [ ] Safe disk/system error check is implemented or its limitation is documented.
- [ ] Multiple filesystems/devices are handled with loops.
- [ ] Conditional logic is present and explained.
- [ ] Logs are timestamped and persist across runs.
- [ ] Cron job is installed without damaging other cron entries.
- [ ] Cron configuration and service status are verified.
- [ ] Automated tests pass, including a safe simulated >80% warning.
- [ ] Genuine screenshots are captured, or missing screenshots are explicitly identified for manual capture.
- [ ] `README.md` and `LAB_REPORT.md` are complete and truthful.
- [ ] No secrets or unrelated personal files are included.
- [ ] All project files are organized inside the lab folder.

Run the final verification commands yourself. Review the files and logs before finishing.

---

## 8. How to work and what to report back

Proceed in phases without waiting for routine approvals:

1. Inspect the environment.
2. Design and implement the solution.
3. Install required ordinary dependencies where possible.
4. Configure cron safely.
5. Run real monitoring.
6. Run all safe tests and fix failures.
7. Capture screenshots.
8. Write the report and README.
9. Perform final verification.

At the end, provide a concise but complete completion summary containing:

- Absolute project folder path.
- Files created.
- Commands to run the monitor and tests.
- Cron schedule and verification result.
- Actual disk usage result.
- Actual SMART result and any VMware limitation.
- Test pass/fail results.
- Screenshot filenames captured and any that still require manual capture.
- Any remaining blockers or manual actions.

**Important:** A script being written is not the same as a lab being completed. Do not stop until implementation, execution, testing, cron verification, logging, and documentation have all been addressed. Be honest about anything the VM cannot support.