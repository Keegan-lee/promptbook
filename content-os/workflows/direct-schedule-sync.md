# CP · Direct Schedule Sync

> Optional, and off by default. Turn it on only when posts must go out while your own engine is down, or for a long batch prepared well ahead.

| Setting | Value                                                                                                         |
| ------- | ------------------------------------------------------------------------------------------------------------- |
| Trigger | Every 30 minutes                                                                                              |
| Reads   | Platform Posts with Upload Status = Scheduled; the distributor's schedule list and status calls               |
| Writes  | Platform Posts → Upload Status, Platform Post URL, Published At, Distributor Job Status, Error Details, Notes |
| Modes   | Paused, Live                                                                                                  |

## What you give up

A post handed to the distributor with a future time leaves the gate behind. Hold does not stop it. Changes Requested does not stop it. An edit in Airtable does not reach it. A person must cancel it at the distributor.

## Rules for handing a post over

1. The post passes the **whole gate first**: `SCHEMA.md`, "The gate", with a complete approval. Direct scheduling moves the sending, never the approval.
2. A person asks for it, post by post or batch by batch. No scheduled job hands posts over.
3. Write everything in one step: Upload Status = Scheduled, Distributor Request ID = `job:<job id>`, Scheduled DateTime equal to the distributor's time, and a Notes line saying who asked.
4. Never leave the row Pending: Distribute would send it a second time.
5. At most `{{DIRECT_SCHEDULE_DAYS | 14}}` days ahead.
6. To change or stop one: cancel it at the distributor, read the schedule list back to see that it is gone, then set the row to Pending.

## Steps

1. Read the Settings row. Paused: stop.
2. Read the distributor's schedule list once.
3. For each post in Scheduled:
   - **Its approval is no longer complete, or Hold is on, and its time is still ahead:** alert the operator at once: `<Post ID> was pulled back in Airtable but is still scheduled at the distributor for <local time>. Cancel it there.` This job does not cancel by itself.
   - **Its time has passed:** ask for the job's status. Done: Posted, live URL, Published At, as in `confirm-posts.md`. Failed: Error, with the reason, and Retry Count set to the maximum so that nothing sends it again by itself.
   - **Its time is ahead and the job is missing from the schedule list:** Error, `not found in the distributor's schedule`.
   - **The times differ:** a Notes line with both times.
4. For each job in the schedule list with no row here: one Pipeline Errors row. Somebody scheduled outside the system.
5. Write the Last Run Summary.

## Test

Schedule one `[TEST]` post an hour ahead on a test profile. Tick Hold: the alert arrives. Cancel it, confirm the list no longer shows it, and see the row handled. Schedule another and let it go out: Posted, with its live URL, and only once.
