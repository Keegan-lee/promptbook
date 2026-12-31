# CP · Watchdog

> Design, not yet run in production in this form. It answers failures that were: an engine that lost its network for hours while its own error handler was down with it, and approved posts nobody noticed had not gone out.

| Setting | Value                                                                                  |
| ------- | -------------------------------------------------------------------------------------- |
| Trigger | Every 15 minutes, plus a daily list at `{{WATCHDOG_TIME \| 08:00}}` in `{{TIME_ZONE}}` |
| Runs    | **Outside the workflow engine's host**                                                 |
| Reads   | The engine's health address; Platform Posts; People                                    |
| Writes  | Nothing in the base except its Settings row. It alerts.                                |
| Modes   | Paused, Live                                                                           |

## Purpose

Tell a person that the system has stopped. Every other alert in this kit comes from the engine, so none of them can say "the engine is down".

## Part 1: is the engine up?

Use an uptime service, not a job you wrote.

1. In the engine, make one workflow, `CP · Health`: a webhook that answers `200` with the time and nothing else. It is the one webhook with no key, and the only one: it reads nothing, writes nothing, and says nothing about the system.
2. In `{{UPTIME_SERVICE}}`, check `{{HEALTH_URL}}` every 5 minutes. Alert after two failures in a row, to the operator's and the backup operator's Alert Address.

A health check proves the host answers. It does not prove that schedules run: an engine can serve webhooks while its scheduler is stuck. Part 2 covers that.

## Part 2: are posts going out?

Run this from something that does not share the engine's host: an Airtable automation on a schedule (it already has the data), or an agent routine.

Every 15 to 60 minutes, find posts where Approval = Approved, Is Approval Complete = 1, Hold is off, Upload Status = Pending, and Scheduled DateTime is more than `{{OVERDUE_MINUTES | 45}}` minutes ago. The number must be larger than two Distribute intervals and smaller than `{{MISSED_AFTER_MINUTES | 120}}`, so that a person can act before the post goes Missed.

- One or more, and the newest `Gate:` line explains each: no alert. They are held for a reason.
- Otherwise alert the operator once: `<n> approved posts are overdue, the oldest <Post ID> since <local time>. The engine may be down.` Repeat every two hours at most.

## Part 3: the daily list

One message, to the operator and the approvers:

- **Needs approval in the next 24 hours:** Post ID, channel, local time, Preview Link.
- **Incomplete approvals:** Post ID and the missing field.
- **Approved yesterday:** Post ID, who, and how (Airtable or Assistant). With a shared login this list is how a wrong approval is noticed.
- **On hold, Missed, or in Error:** Post ID and the reason.

`{{APPROVAL_WARNING_HOURS | 4}}` hours before a post's time, send one extra warning if it still has no complete approval. Send nothing on a day with nothing to say, except on Mondays: one line, `Watchdog is running`.

## Test

1. Stop the engine. The uptime alert arrives within 15 minutes, to both operators.
2. Start it, then switch off only `CP · Distribute` with one approved `[TEST]` post due. The overdue alert arrives before the post is marked Missed.
3. Set the operator's Away Until to tomorrow: the next alert also reaches the backup.
