Specification for GUI rewrite
=============================

* Status: Need decision on specs and estimate from Petr
* Estimate from Petr: ?
* Milestone: [New GUI](https://github.com/schubergphilis/Seccubus_v2/milestones/New%20gui)

Why?
----
The JMVC framework is old and ackward to use (to say the least).
We would like to have the GUI rewritten using the available Perl/CGI/JSON api.

Framework
---------
* Must use the Anglue (Angular + Luxiflux) framework in the frontend_anglue branch
* Can use third party Angular elements (as long as they are free as in speech and free as in beer)

Functionality
-------------
* All current frontend functions should be included
* Should be able to get to a certain finding/issue/scan using the url path
* Workspace filter #306
* Show prio Not Set as either 99 or 0 #288
* #277
* #172
* #148
* #137
* #129
* #121

Non functions
-------------
* Should have unit tests that can be run using Travis CI
* Should be able to pack for inclusion in distros
* After the first two screens are created (manage workspaces/scans) I want to have a meeting to see if it is in line with expectations/framework use.