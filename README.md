# SOC Practice: SSH Brute Force Investigation

Hands-on exercise investigating a simulated `auth.log` with Linux command-line tools.

## Skills practiced
- Log analysis with `grep`, `sort`, `uniq`, `wc`
- Command chaining with pipes and output redirection
- Identifying brute force patterns and mapping them to MITRE ATT&CK (T1110)
- Writing an incident report

## Files
- `auth_practice.log`: simulated SSH log (synthetic data)
- `report.txt`: final incident report
- `failed.txt`, `external_failed_attempts.txt`, `alert_log.txt`: evidence collected

## Key commands
```bash
# Count failed login attempts
grep -c "Failed password" auth_practice.log

# Rank external IPs by failed attempts (filtering out the internal 10.x network)
grep -oE "from [0-9.]+" failed.txt | grep -v "from 10\." | sort | uniq -c | sort -nr

# Check whether the attacking IP ever logged in successfully
grep "185.220.101.45" auth_practice.log | grep Accepted
```

## What I learned
I worked through this without Google or AI, using `man` pages to figure out what each command and flag does. It took a while, but it was really fun, and I completely lost track of time.

I learned how to filter logs more effectively by chaining `grep` with pipes, how to run commands in sequence with `&&`, and how to redirect output into files to collect evidence and build a report.

I'm excited to keep learning and dig deeper into cybersecurity.
