# 0. May 25 - GUI rewrite in Anglular/Luxiflux ready

# 1. [Run and schedule scans from Web UI. Rescan specific targets in one click.]

# 2. Handle errors properly: a failed or incomplete scan should be clearly visible in the UI

# 3. User management, roles and multiuser operations improvements 

already implemented in backend, just need UI for that

# 4. GUI improvements, including a state diagram with number of tickets in each state

# 5. Ignore "volatile" scan results 

(a regexp) or something: dumps, timestamps, cookies may differ scan to scan and the actual result is the same and should not be marked as "changed".

# 6. Add the ability to create issues from findings and have a N-to-M relationship between those two.

Optional: bug trackers integration like Jira

# 7. Discovery scans and better nmap handling, with interface to asset group creation. 

# 8. Useful statistics on Runs tab: number of addresses scanned, new hosts, disappeared hosts

# 9. Reporting and exporting reports

# 10. Assigning host/asset values and simple threat analysis