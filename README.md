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
grep -c "Failed password" auth_practice.log
grep -oE "from [0-9.]+" failed.txt | grep -v "from 10\." | sort | uniq -c | sort -nr
grep "185.220.101.45" auth_practice.log | grep Accepted

## What I learned
It was a long journey into investigating every command without using google or AI, and try to figure out what each of the flags do.
Anyways, it was pretty funny and I lost my time perspective.
I've learned how to filter in a more effective way using grep and the pipes, how to execute a command after a previous one using &&
and how to create file with the result of a command to create reports and get what I need in a handy way.

I'm excited to keep learning and keep digging more into cybersecurity world.
Bye now!
