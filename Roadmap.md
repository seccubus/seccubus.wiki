Current roadmap looks like this:


1.  [GUI rewrite] in Anglular/Luxiflux

# 1. Run and schedule scans from Web UI. Rescan specific targets in one click.

What we need is simple queue manager daemon, which would also track scan states:
NEW/QUEUED/COMPLETED/FAILED/STALLED (should update, but did not)/CRASHED (process died or reboot occured)
and priorities (NORMAL/HIGH)

# 2. Handle errors properly: a failed or incomplete scan should be clearly visible in the UI

See above, should solve that as well

# 3. User management, roles and multiuser operations improvements 

already implemented in backend, just need UI for that

# 4. GUI improvements, including a state diagram with number of tickets in each state

Dashboard. We will discuss dashboards later.

# 5. Ignore "volatile" scan results 

(a regexp) or something: dumps, timestamps, cookies may differ scan to scan and the actual result is the same and should not be marked as "changed".

# 6. Add the ability to create issues from findings and have a N-to-M relationship between those two.

Done.
Optional: bug trackers integration like Jira

# 7. Discovery scans and better nmap handling, with interface to asset group creation. 

# 8. Useful statistics on Runs tab: number of addresses scanned, new hosts, disappeared hosts

mini-dashboard?

# 9. Reporting and exporting reports

# 10. Assigning host/asset values and simple threat analysis

# 11. Add scanner UI wizard, pre-populate scanners with locally available ones.