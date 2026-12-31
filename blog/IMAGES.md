# Blog images

The rules every post's images follow. The writer reads them on every run; the reviewer checks against them. The interview (`KICKOFF.md`, Block H) sets the values in `{{…}}`.

## What a post needs

|                    | Default                                                                                                                                                        |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Cover              | One, `{{COVER_SIZE \| 1200x630}}` or the master ratio the site crops from, with alt text. Whether the site makes its own social image from it is in the brief. |
| Images in the body | At least `{{BODY_IMAGES_MIN \| 0}}`, at most `{{BODY_IMAGES_MAX \| 4}}`. One that shows something, or none.                                                    |
| Alt text           | One plain sentence that says what the image shows. Not the title, no keywords.                                                                                 |
| Credit             | Kept as data for every image that is not your own, and printed on the page when the licence asks for it.                                                       |
| Missing cover      | `{{MISSING_COVER \| note}}`. `note`: the draft goes to the reviewer with `needs cover`. `block`: no Draft Ready without one.                                   |

## Where an image comes from, in order

1. **Your own:** real photos of your work, product screenshots, charts from the post's own sources. Always first. A picture of the real thing beats any stock photo.
2. **An open archive:** Wikimedia Commons, a museum, a government library. Best for real places, objects, and history. Read the licence on the file's own page: public domain and CC0 need no credit; CC BY and CC BY-SA need one. CC BY-SA also asks that a changed version is shared the same way: use it unedited, or not at all. Skip "non-commercial" and "no derivatives".
3. **A free stock library:** Unsplash, Pexels, or the one in the brief. Good for general subjects. Follow its API rules: Unsplash asks that you show the image from its own address and call its download-registration address when you use one. Whether you may instead copy the file to your own storage depends on its terms: read them at build time and write the answer in the brief.
4. **An illustration in the house style** (`{{IMAGE_STYLE}}`), when a photo would say nothing or would mislead.
5. **A generated image**, only when the brief allows it, for a subject that cannot be mistaken for evidence. Never a real person, never an event as if it were photographed, never a real place shown wrongly. Label it where your rules or a platform's ask for it.

Never: another publication's image, a search engine's result, a watermark, a paid library's preview.

## Choosing one

- It shows the subject of **this** post. A generic office photo is worse than none.
- **No recognisable faces** in stock photos, unless the brief says otherwise. No other company's logo, no readable third-party sign, no plates or documents.
- **One photo, one post.** Search the site for its id before you use it. The same stock photo on two posts looks careless.
- A real place is that place. If you cannot confirm it from the file's own page, do not caption it as such.
- Look at the image itself before you use it. A title is not proof of what it shows.

## Credit

Keep these with every image that is not your own, in the CMS's image fields or the file's front matter:

| Field                     | Holds                                                                        |
| ------------------------- | ---------------------------------------------------------------------------- |
| `alt`                     | the alt text                                                                 |
| `creator`                 | who made it                                                                  |
| `sourceName`, `sourceUrl` | the library and the image's own page                                         |
| `license`, `licenseUrl`   | the licence and its text                                                     |
| `sourceId`                | the library's id for it, for the one-photo rule and for the day someone asks |
| `sourceKind`              | `own`, `archive`, `stock`, `illustration`, `generated`                       |

Print the credit when the licence requires it. Printing it for stock too costs nothing and is a good default.

## Files

- Resize before you upload: at most twice the size it is shown at. A 6 MB cover slows every visit.
- Name files `<slug>_<cover or NN>_v<N>.<ext>`. A changed image is a new version.
- Upload with a script or a connector, into the same dataset or repository as the draft. Then **read it back** and open it.
- Library keys live in the secret store or in a small workflow that searches for the writer (`../content-os/workflows/media-jobs.md`, "CP · Photo Search"). Never in a prompt.

## Checks before Draft Ready

- [ ] Cover and alt text present, or `needs cover` noted.
- [ ] Every image that is not your own has its credit fields.
- [ ] No image is used on another post.
- [ ] No face, logo, or readable sign that the rules exclude.
- [ ] Each image opens, at the right size, in the preview.

## Maps

Optional, for sites whose posts are about real places. Give the map a place name, latitude, longitude, a zoom, and the **source of the coordinates**. Load the live map on a click and show a static picture before that: it is faster, and readers without scripts still see the place. Follow the map provider's credit rules. Never type coordinates from memory.
