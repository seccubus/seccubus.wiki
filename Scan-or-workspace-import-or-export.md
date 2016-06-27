Scan/workspace import/export specification:
===========================================

* Status: proposal
* Estimate: ?
* Milestone: [here](https://github.com/schubergphilis/Seccubus_v2/milestones/Transforms)

Front end
---------
Allows scans to be imported from their original format:
* Nessus
* NMap
* IVIL
Allows a user to select if notifications need to be sent and transforms need to be run.

Allow findings to be exported in IVIL format

Back end
--------
Scanners that support import will have a file scanners/*/import
Take the file from the user, save it in temporary location
Run import API call which will call scanners/*/import -w <workspacename> -s <scanname> <filename> to import the file into the right scan 