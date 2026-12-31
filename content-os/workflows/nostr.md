# CP · Nostr Post

> **Design. The system this kit came from has never posted to Nostr.** The parts below were checked against public documentation in December 2026, not against a live account. Prove each test before you trust it.

| Setting | Value                                                                                                                                                          |
| ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Trigger | With each Distribute run                                                                                                                                       |
| Reads   | Platform Posts with Delivery Method = Engine and Platform = Nostr; Platform Rules; Content; People                                                             |
| Writes  | The relays in the brief; Platform Posts → Upload Status, Sent At, Distributor Request ID (the event id), Platform Post URL, Published At, Notes, Error Details |
| Modes   | Paused, Dry Run, Live                                                                                                                                          |

## Choose who signs

A Nostr post is an event signed with a private key and sent to several relays. Whoever holds the key **is** the account: there is no password reset, and a leaked key cannot be changed, only abandoned.

| Option                            | Who holds the key              | Choose it when                                                                                                                                                                                                                                                                                                                           |
| --------------------------------- | ------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **The workflow engine** (default) | Your engine's credential store | You want the key on your own system                                                                                                                                                                                                                                                                                                      |
| **The distributor**               | The distributor                | It lists Nostr for your plan and you accept that it signs for you. Upload-Post's site describes text notes with a stored key. Check that the platform value is in the API documentation and works on your plan before you plan around it. The post then goes through `distribute.md` like any other channel, and this job is not needed. |

In the engine, n8n has a community node, `n8n-nodes-nostrobots` ("Nostr Write"): community nodes need a self-hosted instance. It takes the secret key as a credential and reports `[accepted]`, `[failed]`, or `[timeout]` for each relay. Pin its version, and read its code before you install it: it handles the key. A code step with a maintained Nostr library also works, if the engine allows external modules.

## Rules

- Everything in `distribute.md`, "Rules", holds: the same whole gate, the same late limit, mark before you send, one event per post.
- **The key never leaves the credential store.** Not in a node parameter, a log, an error message, or a chat.
- **A post cannot be taken back.** A deletion event asks relays to delete; they may refuse, and copies stay. Say this to every approver of this channel.
- **Sign once.** Save the signed event's id **before** you send. A retry sends **the same signed event**: relays ignore a repeat of the same id. Signing again with a new time makes a second post.

If the node you use signs and sends in one step and cannot resend a stored event, never retry automatically. Set Error and let a person look.

## Steps

1. Read the Settings row and the channel's Platform Rules row. Take due posts exactly as `distribute.md` does, for this delivery method. Run the gate; check 11 becomes "at least `{{NOSTR_MIN_RELAYS | 2}}` relays in the list".
2. Build a **kind 1** note. Content = the caption, then each media address on its own line, then the hashtags. Also add one `t` tag for each hashtag, in lower case and without `#`. Media is a public address from the Asset: a note carries no file. Pick a host that will keep it.
3. **Dry Run:** Notes line `DRY RUN: would send a note of <n> characters to <n> relays`. Stop here.
4. Set Upload Status = Sent and Sent At. Sign the event. Write its id to Distributor Request ID.
5. Send it to every relay in `{{NOSTR_RELAYS}}`, 10 seconds for each.
6. **Accepted by at least `{{NOSTR_MIN_RELAYS | 2}}` relays:** Upload Status = Posted, Published At, Platform Post URL = the note's address in the viewer from the brief, Notes line `accepted <n> of <n>: <relays that failed>`.
7. **Accepted by fewer:** send the same event once more to the relays that failed. Still fewer: Error, `accepted by <n> of <n> relays: the note is public on those`. It is public. Never sign it again.
8. Read the note back from one relay by its id. Not found: a Notes line, not an error; some relays index late.

## Setting up the channel

- Platform Rules: Platform `Nostr`, Delivery Method `Engine`, Platform ID = the public key (`npub…`), Max Caption Length `{{NOSTR_MAX_LENGTH | 1000}}` (there is no fixed limit; readers cut long notes), Reports Views off.
- Relays: 3–5, at least one of them run by somebody else than the others. Some ask for payment or an allow-list. Check each accepts notes from this key.
- The channel's owner makes the key, keeps the only backup in a password manager, and types it into the credential store themselves.
- Publish a profile (kind 0) and, if you have a domain, a NIP-05 name, so readers can tell the account is yours. A person does this once, in a Nostr app.

## Analytics

There are no view counts. Reactions and reposts can be counted from relays, but each relay sees only some of them. Leave the metrics empty at first and score nothing.

## Test

1. Make a **throwaway key**. Never test with the real one: nothing can be taken back.
2. Dry Run, then Live, one `[TEST]` note to one relay. Open it in a public viewer.
3. Add a relay address that does not answer: the post still goes Posted, with the failure in Notes.
4. Send the same signed event twice: one note, not two.
5. Search the engine's saved runs for the key. It must not be there. If it is, turn off saving run data for this workflow and throw the key away.
