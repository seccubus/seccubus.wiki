# Technical requirements for scan queue manager

## Database changes:
add "status" and "message" field to runs table
change current "timestamp" to 3: "queued_time", "start_time" and "end_time"
maybe: add pid and priority
add "preferred run window" spec to scans

status is enum, and may be: queued, running, completed, cancelled, stopped, failed, stalled, crashed

## Queue manager API should implement following calls:

1. enqueue scanner job with parameters similar to bin/do-scan (workplace and scan) and priority ("lazy", "normal" and "high")
2. list current queue entries
(question: do we need any internal representation of the queue other than runs table? if there is none, we do not need "list" api method, but we need to keep pid and priority there as well)
3. cancel the scan job

The way API works is totally irrelevant. It could be a local executable, a unix socket or a web server, either will work as long as these functions are provided.

## The queue manager backend should implement following functions:
1. Running scans.
Check for available resources (memory, cpu, sockets, scans already running, whatever limits we impose, to be defined later).
If there is enough resources, take (fifo) high priority scan from the queue and run it, repeat until no high priority scans left.
If there is enough resources and there is no high priority scans in queue, take (fifo) normal priority scan from the queue and run it, repeat until no normal scans left.
If there is enough resources and we are within "preferred scanning window" (time configured as lowest network load), take (fifo) lazy priority scan from the queue and run it, repeat until no lazy scans left.
(NB: we may have a vast distributed system with different scanning windows across the locations. thus, preferred scanning window should probably be a scan property (and do we need to add it to asset info as well?))
2. Cancelling scans
3. Checking scans health status in background

When a scan is being run, it changes status from "queued" to "running".
"running" scan may become either "completed", "stopped" (the same thing as cancelled, but for scan that already has beein started), "failed" (scan script returned failure status), "stalled" (did not show any activity within defined timeout and killed), "crashed" (the scan process disappeared without gracefully failing).

All timestamps in runs table should be updated accordingly.

Note: **EVERY (scanners/*/scan) script should be reviewed for error handling**. "just dying" on any stage is not an option. If there is an error anywhere: scan, fetching results, XML import, database import -- non-zero return status should be raised and a meaningful message should be returned.

TBD: UI requirements.


