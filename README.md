#Log Archival tool

```bash
   git clone https://github.com/saravanandhesingu/roadmap.sh-02-log-archival-tool.git
   cd log-archive
```
##Make the script executable:
```bash
chmod +x log-archive
```
##Install to system PATH (Recommended)

```bash
sudo cp log-archive /usr/local/bin/log-archive
```
##Usage
The command requires a single argument: the absolute or relative path to the target log directory.

```bash
log-archive <target-directory>
```
##Example (System Logs)

```bash
sudo log-archive /var/log
```
##Example (Application Logs):
```bash
log-archive /opt/myapp/logs
```
##Scheduling (Cron Integration)
To fulfill the requirement of running on a set schedule, integrate the script with cron.
###Open your crontab:
```bash
crontab -e
```
Add an entry to run the archival process daily at midnight

```
0 0 * * * /usr/local/bin/log-archive /var/log >> /var/log/cron_log_archive.log 2>&1
```
## Environment Setup (Test Case)

```bash
mkdir -p /tmp/test_logs
echo "test log entry" > /tmp/test_logs/app.log
echo "error log entry" > /tmp/test_logs/error.log
```

**Test Case 1: Standard Archival (Happy Path)**

**Action:** Run ./log-archive /tmp/test_logs

**Expected Outcome:** - Exit code 0.

**Terminal outputs:** Logs successfully compressed and saved to...

A new .tar.gz file is created in the ./archives directory.

**Verification Command:** ```ls -l ./archives/logs_archive_*.tar.gz```

**Test Case 2:**  Missing Argument Handling

**Action:** Run ./log-archive (without arguments)

**Expected Outcome:** - Exit code 1.

**Terminal outputs:** Usage: log-archive <log-directory>

**Verification Command:** ```echo $?``` (Should output 1).

**Test Case 3:**Invalid Directory Handling

**Action:** Run ./log-archive /path/does/not/exist

**Expected Outcome:** - Exit code 1.

**Terminal outputs:** Error: Directory '/path/does/not/exist' does not exist.

**Test Case 4:** Audit Log Verification

**Action:** Inspect the audit record after running Test Case 1.

**Expected Outcome:** A log entry containing the exact timestamp, source directory, and destination path.

**Verification Command:** ```tail -n 1 ./archives/archive_record.log```

**Test Case 5:** Archive Integrity Check

**Action:** Validate the contents of the generated tarball without extracting it.

**Expected Outcome:** The tarball contains app.log and error.log.

**Verification Command:** ```tar -tzf ./archives/logs_archive_*.tar.gz```