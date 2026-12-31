# CP · Media jobs

Three small jobs that a routine calls when it makes media. Each is a webhook in the workflow engine. Install only the ones you need.

They exist because of three limits: an agent's sandbox may not be able to upload to your file host, an editor's export link expires within a day, and a photo library's key should not sit in a prompt.

## Rules for all three

- **A key on every webhook.** Header authentication, checked before anything else. No key: `401`, nothing done.
- **Allow-lists.** Accept only the source hosts, file types, and folders in the brief. Filenames match `^[A-Za-z0-9._-]{1,120}$`, with no path in them.
- Fetch only `https` addresses. Refuse private, local, and link-local addresses, and check again after a redirect: otherwise the webhook can be used to read your own network.
- **Never overwrite.** If the name exists, answer with an error. A new version is a new name. A post that was approved must not change its picture afterwards.
- Limits: `{{MEDIA_ITEMS_MAX | 40}}` items a call, a size limit per file, a time limit per call.
- The answer lists each item: name, public address, or the reason it failed. Never a token.

## CP · Render

HTML in, images out, saved to the file host.

1. Input: `{"items": [{"filename": "…_01.png", "html": "…", "width": 1080, "height": 1350}]}`.
2. Render each with an HTML-screenshot service. Self-hosted: Gotenberg or a browser container. Hosted: any screenshot API. No scripts, and no network access except the font and image hosts in the brief.
3. Save under `{{MEDIA_ROOT}}/social/<YYYY-MM>/`, make the public link (`asset-link-sync.md`, "Host rules"), verify it, and answer.

Set `<meta charset="utf-8">` and wait for fonts to load: missing accents and a fallback font are the usual faults. The routine that sent the HTML then **opens every image** and runs the media checklist in the curation notes.

## CP · Export to Storage

Copies a finished export from an editor (for example Descript) to the file host before its download link expires.

1. Input: `{"items": [{"filename": "…_v1.mp4", "url": "…"}]}`, from the editor's export hosts only.
2. Copy server to server where the host can fetch by address. Otherwise stream it; do not hold a large video in the engine's memory.
3. Check the size and the content type, then answer as above. Large files finish later: `asset-link-sync.md` writes the link when the file is complete.

Run it straight after the export.

## CP · Photo Search

Keeps a stock library's key in the engine.

1. Input: a search phrase, an orientation, and a count of 10 at most.
2. Search the library in the brief. Return for each photo: id, image address, page address, creator, licence, and the credit line to print.
3. When a photo is chosen, call the library's **download-registration** address, if its terms ask for one (Unsplash does). Searching is not using.
4. The caller writes the id, creator, and licence on the Asset's Credit field.

## Test

Call each without the key: `401`. Send a filename with `../` in it, an `http` address, and an address on your own network: all refused. Send the same filename twice: the second is refused. Then one real item, end to end, with the link opened in a private browser window.
