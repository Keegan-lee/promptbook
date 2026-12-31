# Content OS — attribution

Which post brought this visitor, and did they become a lead? Optional: posts go out the same without it.

> The link tags are plain web practice. **Reading them in HubSpot is a design this kit has not run in production.** It was checked against HubSpot's public documentation in December 2026.

## The job

1. Every link in a post carries tags that say which post it came from.
2. The website keeps those tags until the visitor fills in a form.
3. The CRM or analytics tool stores them on the contact.
4. Once a month a person reads the result, by post and by piece.

Steps 2 and 3 are where it usually breaks: links tagged perfectly, and a form that drops the tags.

## Link tags

Turn them on in Block I. One formula builds them, so nobody types a tag.

| Tag            | Value                                                                                                  | Example    |
| -------------- | ------------------------------------------------------------------------------------------------------ | ---------- |
| `utm_source`   | The channel's Distributor Key, lower case. A personal account adds its owner's short name.             | `linkedin` |
| `utm_medium`   | `{{LINK_MEDIUM \| social}}` for every post. Keep it to the words your analytics tool groups as social. | `social`   |
| `utm_campaign` | The Content ID, lower case: every post of one piece shares it                                          | `ac-c0042` |
| `utm_content`  | The Post ID, lower case                                                                                | `ac-p0123` |

**Link Tags** (Platform Posts, formula). `{Source Key}` is a formula or a lookup that returns the channel's key from the map in the brief (`LINK_SOURCE_MAP`):

```
IF({Post ID}, "utm_source=" & {Source Key} & "&utm_medium={{LINK_MEDIUM | social}}&utm_campaign=" & LOWER(ARRAYJOIN({Content ID})) & "&utm_content=" & LOWER({Post ID}), "")
```

Rules:

- Distribute adds the tags when it builds the request: before any `#`, with `?` or `&` as needed, and never twice.
- Tag only your own site. Never add tags to somebody else's link.
- **Never tag links inside your own site.** That starts a new visit and wipes out where the visitor came from.
- No names, emails, or CRM ids in a tag: they end up in other companies' logs.
- Ids beat titles: a title changes, and a report then splits in two. Keep a list of Content ID and Title beside the report.
- Check the length: a tagged link must still fit the caption limit. Some networks count every link as a fixed length, others count each character.
- Some places strip or block links (Instagram captions, some X plans). Then the network itself is all you will ever know. Use one tagged link in the profile, and say so in the report.
- A short-link service must pass the tags on. Test it.

## HubSpot

**What HubSpot does by itself.** With its tracking code on the site, it reads the tags of a visitor's first page and sets Original Traffic Source and its two drill-down fields, and Latest Traffic Source. These depend on its cookie: consent choices and blockers leave gaps, and a visitor whose tags were missing on the first page counts as direct from then on.

**What it does not do.** It does not keep the four tags as they were, on the contact. Without that you can see "social", but not which post.

**So:**

1. Create ten text properties on Contact: `First` and `Last` for each of Source, Medium, Campaign, and Content, plus First and Last Landing Page. Creating properties needs an admin.
2. On the site, a small script stores the tags of the first visit, and of the latest tagged visit, **only after the visitor consents** where your consent rules ask for it. Keep them `{{TAG_KEEP_DAYS | 90}}` days.
3. Every form gets hidden fields for the ten properties, filled by the script. Embedded HubSpot forms can hold hidden fields. A form of your own sends them through the forms API, together with HubSpot's visitor cookie, so that the visit history joins the contact.
4. Never overwrite a First property that has a value.
5. Report: contacts created, grouped by First Campaign, then by First Content. Content ID leads back to the piece in Airtable.

**HubSpot's own "campaigns".** They are a separate record type, not the same thing as `utm_campaign`, and need a paid marketing plan. HubSpot's help pages say the campaigns tool closes on 1 February 2027 and moves to Marketing Studio. Do not build on it. The properties above work on any plan that allows custom properties; check how many yours allows.

**Bringing numbers back into Airtable** is optional. If you do: one monthly job, read-only on the CRM, writes the **count** of contacts for each Content ID. Never copy a contact.

## Another tool

- **Google Analytics 4** or a privacy-friendly analytics tool reads the same tags with no extra fields. It answers "which post brought visits", and conversions only when you record them as events.
- **Another CRM:** the same ten properties and the same hidden fields.

## Reading it honestly

- It counts the clicks you can see. People who read a post and type your address later show up as direct.
- Compare pieces with each other. Do not report the total as "what social brought in".
- Under about 20 leads a month, look at months, not weeks.
- Clicks counted by a network and visits counted by your site never match: previews, bots, and blockers.

## Test

1. Open a tagged link in a private window, accept the consent banner, visit a second page, and submit the form as a test contact. All ten properties are right.
2. Come back through another post's link and submit again: First is unchanged, Last is new.
3. Refuse consent: no stored tags, and the form still works.
4. Delete the test contact.
