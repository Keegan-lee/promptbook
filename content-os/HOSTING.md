# Content OS — hosting

Two things need a home: the workflow engine, and the finished media. This file says what must be true of each, then the options.

## The workflow engine

### What must be true

- **It never sleeps.** Schedules only fire on a running machine.
- **Its data survives a rebuild:** workflows, credentials, and run history sit on a volume or in a database, not in the container.
- **Its encryption key is kept somewhere else too.** Without the key, a restored backup holds credentials nobody can open.
- **It has one public https address**, for webhooks and sign-ins.
- **Its time zone is `{{TIME_ZONE}}`**, on the instance and on each workflow.
- **Something outside it notices when it is down** (`workflows/watchdog.md`).
- **One copy runs.** Two copies of a simple setup fire every schedule twice, and posts go out twice.

### Options

| Option                                           | Good                           | Watch for                                                                                                                                 |
| ------------------------------------------------ | ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| The engine's own cloud (n8n Cloud, Make, Zapier) | No upkeep                      | Cost per run: 15-minute jobs add up. n8n Cloud limits community nodes.                                                                    |
| A container host (Fly.io, Railway, Render)       | Cheap, public address included | Sleep settings, volumes, and backups are yours                                                                                            |
| A virtual server                                 | Full control                   | Updates and security are yours                                                                                                            |
| A computer in the office, behind a tunnel        | Can run heavy media work       | Power, home internet, sleep, and the tunnel are four things that stop everything. In production this has been the main source of outages. |

### n8n on Fly.io

> A design from Fly.io's and n8n's public documentation, December 2026. Not yet run by this kit. Check setting names against both when you build.

1. **Image:** the official n8n image, pinned to a version. Never `latest`: an update must be a decision.
2. **Do not let it sleep.** In the http service: `auto_stop_machines = "off"`, `min_machines_running = 1`. Fly's defaults may stop an idle machine, and an engine that only runs schedules looks idle.
3. **One machine.** A volume belongs to one machine. Do not scale to two: check `fly scale show`, because a first deploy can create a second machine for availability.
4. **Volume** mounted at `/home/node/.n8n`. If it is not writable, the engine starts with an empty setup screen after each deploy. For more safety, use Postgres for the data; the encryption key still matters.
5. **Memory:** start at 1 GB. Large videos must not pass through the engine: let the distributor fetch them by address.
6. **Settings:** the public address for webhooks and for the editor, the time zone twice (`GENERIC_TIMEZONE` and `TZ`), the number of proxies in front (1), and pruning of old runs, so the volume does not fill up.
7. **Secrets** with `fly secrets set`, never in `fly.toml`: `N8N_ENCRYPTION_KEY`, set **before** the first start, and the database address if there is one.
8. **Region** near your team. Nothing here depends on speed.
9. **Health check** on n8n's own health path, so that Fly restarts a stuck machine. That is separate from the outside uptime check.

### Before go-live

- [ ] The encryption key is in the team's password manager. Two people can open it.
- [ ] A daily volume snapshot or database backup exists. You know how many days it is kept.
- [ ] Workflows are exported to a private repository every week. Exports hold credential **names**, not secrets: check one.
- [ ] You restored a backup to a second, stopped-schedules instance once, and the credentials opened.
- [ ] The editor needs a strong password and two-factor sign-in. Every webhook needs a key, except the health address.
- [ ] The engine was rebuilt once on purpose: workflows and credentials are still there.
- [ ] After a restart, the late limit held: nothing old went out.

### Updating

Read the release notes, back up, change the pinned version, deploy between two posting slots, then watch one full Distribute and Confirm cycle.

## Finished media

### What must be true

- The distributor can fetch each file at a **permanent, public, direct** address, with no sign-in.
- The address does not change while a post may still use it, and the file behind it does not change after approval.
- Files are found by a predictable path: `social/<YYYY-MM>/<content id>_<slug>_<ratio>_v<N>_<NN>.<ext>`. No spaces, no accents.
- Nothing private is ever in the same place: a public folder is public.

### Options

| Host                 | Public address                               | Good                                                        | Watch for                                                                                 |
| -------------------- | -------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| Dropbox              | A shared link, made direct                   | People already work there                                   | A link has to be made for each file. The engine's built-in credential may not be able to. |
| **Supabase Storage** | `…/storage/v1/object/public/<bucket>/<path>` | The address follows from the path, so no link job is needed | See below                                                                                 |
| S3, R2               | The object or CDN address                    | Cheap at scale                                              | Never a presigned address                                                                 |
| Google Drive         | Unreliable for large files                   | —                                                           | Images only                                                                               |

### Supabase Storage

> A design from Supabase's public documentation, December 2026. Not yet run by this kit.

1. **Two buckets.** `media-public`, public, for finished files only. `media-drafts`, private, for everything else. A file moves to public when it is finished, not when it is started: anyone with the address can open it, before approval too. If even a finished file must stay secret until its date, upload it on the day.
2. **Set limits on the public bucket:** allowed types (jpeg, png, mp4, pdf) and a size limit. On the free plan no file may be larger than 50 MB, which is short for video; paid plans allow far more. Check the monthly traffic allowance too: each post is fetched several times.
3. **Never overwrite.** Upload with `upsert` off. A changed file gets the next version number: the old address may stay cached, and an approved post must keep its picture.
4. **The key.** Uploads use a server-side key in the engine or the routine's secret store. The service key opens **the whole project**, so give media its own project if the main one holds customer data. Never put it in a prompt or a web page.
5. **Preview Link.** A bucket has no folder page an approver can open. Point Preview Link at the first file, and rely on Media Preview for the thumbnails.
6. **Deleting the project, or letting a free one pause, breaks every address in it.** Posts already published keep their own copy; posts still waiting do not.

### Test

Upload one image and one 60-second video. Open both addresses in a private window. Run the ranged GET from `workflows/media-public-links.md`. Upload the same name again: refused. Then send both through a `[TEST]` post.
