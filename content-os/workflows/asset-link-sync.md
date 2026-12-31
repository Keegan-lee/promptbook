# CP · Asset Link Sync

| Setting | Value                                                                                                                                                |
| ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| Trigger | Every 15 minutes                                                                                                                                     |
| Reads   | Assets with a Source File and no Public Media URL; the file host                                                                                     |
| Writes  | Assets → Public Media URL, Link Checked At, File Path, Status (Requested, Draft, or In Progress → Ready for Review), Preview, Notes; Pipeline Errors |
| Modes   | Paused, Dry Run, Live                                                                                                                                |

## Purpose

A person or a routine saves a finished file and names it on the Asset. This job finds the file and writes the link, so nobody copies links by hand. It replaces the manual `media-public-links.md` for everyday files.

## Rules

- **Exact filename only.** Never match on part of a name. Two files with the same name in the searched folders is an error, not a choice.
- Look only in the folders listed in the brief: the media root's subfolders and one inbox.
- Never fill a Public Media URL that is already there.
- Never set an Asset to Approved. Never touch a Superseded one.
- Store only a link that was just verified (step 4).

## Steps

1. Read the Settings row. Paused: stop.
2. Find Assets where Source File is set, Public Media URL is empty, and Status is not Superseded. Batch: 50.
3. For each, look up the exact filename in the listed folders.
   - **Not found:** do nothing. The file may still be uploading. After `{{ASSET_WAIT_HOURS | 24}}` hours, add one Notes line, `file <name> not found`, and one Pipeline Errors row.
   - **Found twice:** one Notes line naming both paths. Next.
4. Get the file's public address by the host's rule below, and verify it with a ranged GET: status 206 or 200, and a media content type that fits the Asset's Kind.
5. Write Public Media URL, File Path, and Link Checked At. Set Status to Ready for Review if it was earlier in the list. For an image, write the same link into Preview, so approvers see a thumbnail.
6. If the file was in the inbox, move it to `{{MEDIA_ROOT}}/social/<YYYY-MM>/`, then **verify the link again**. A host whose links break when a file moves must move first and link second.
7. Write the Last Run Summary: linked, waiting, failed, Asset ids.

## Host rules

| Host             | Public address                                                              | Watch for                                                                                                       |
| ---------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| Dropbox          | Get or create the shared link, then make it a direct download               | Creating a link that exists returns an error that carries the existing link: use it. Links follow a moved file. |
| Supabase Storage | `<project url>/storage/v1/object/public/<bucket>/<path>` in a public bucket | The address contains the path, so moving a file breaks it. File straight into the final folder and skip step 6. |
| S3, R2           | The public object or CDN address                                            | Same as Supabase. Never a presigned address.                                                                    |
| Google Drive     | `uc?export=download&id=<id>`                                                | Large files return a warning page. Not for video.                                                               |

## Test

Save one image and one video, name them on two `[TEST]` Assets, and run once: both get a link that plays in a private browser window, and a preview. Name a file that does not exist: nothing happens until the wait limit. Put two files with one name in two folders: neither is linked.
