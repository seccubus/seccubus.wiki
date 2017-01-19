Let's admit the fact: we cannot expect wide adoption of Seccubus in its current state.
There are way too much barriers to entry! Just every step is too complicated for an average user.
While it might be reasonably acceptable for "internal" tool at SBP, the obvious result is lack of acceptance and thereof lack of third-party contributions. Here I try to recollect our most annoying issues. Let's try to prioritize it from here on.

### Step 0: getting the software installed
### Problem statement: it could be easier to install

While setting it up from rpm package might be relatively straightforward, there are still several manual steps which could be automated completely. And when it comes to building from the source and manual installation, documentation might have some space from the improvement.
Not really a roadblock, but just a bit annoying.
Docker-based installation, however, might be very useful!

**TODO: fix rpm install; hire a docker expert to make ready to use docker package**

### Step 1: setting up scanners
### Problem statement: setting up scanners is way too complicated

Seriously, setting up scanners is a total mess. Command line parameters for do-scan is not what a new user expects to see.
We need local scanners to be detected automatically and for remote scanners we need a separate table to keep scanner parameters in -- hostname, port, credentials. Everything else (like available policy names) should be fetched fromthe remote.

Related issues:
https://github.com/schubergphilis/Seccubus_v2/issues/373
https://github.com/schubergphilis/Seccubus_v2/issues/372
https://github.com/schubergphilis/Seccubus_v2/issues/362
https://github.com/schubergphilis/Seccubus_v2/issues/285
https://github.com/schubergphilis/Seccubus_v2/issues/299

Possible enhancements:
discovery scans and keeping track of environment

### Step 2: running scanners 
### Problem statement: everyone expects scans to be started from web UI. But we cannot do it right now!

Related: scheduler requirements
https://github.com/schubergphilis/Seccubus_v2/wiki/Schedular-requirements

### Step 3: postprocessing results
### Problem statement: we present "findings" to the user. But what user needs is vulnerabilities and risks

Related: transforms
https://github.com/schubergphilis/Seccubus_v2/wiki/Transforms

More enhancements: we need to merge results from different scans if the target is matched (tbd).
To avoid false merge for overlapping address spaces (even in the same workspace) we mark scans as either "global" (routable internet addresses, which means host is identified by IP), "local" (additional discretion is recommended like using mac addresses to distinguish hosts) and "private" (never merge those results unless explicitly instructed to do so)
TBD: how to deal with complex issues like multiple IPs per dns name, multiple dns names per IP, etc etc
more properties like mac address, bios uuid if available, etc etc
currently "finding" is identified by triple host+port+plugin, which is certainly not what we need.
findings should include: CVE, CVSS, todo: adjusted risk level

### Step 4: reporting and dashboards
### Problem statement: people need better data visualization

Also we need heuristics to help user to identify critical assets

### Step 5: remediation workflow
### Problem statement: vulnerability management program cannot be effective unless it is integrated to a natural workflow

Jira integration? Work time estimations for typical cases?



