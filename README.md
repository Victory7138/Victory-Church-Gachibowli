# Victory Church Gachibowli

Website for Victory Church Gachibowli, Hyderabad.

It is a single static page: plain HTML, CSS and JavaScript in `index.html`. There is no build step and nothing to install.

## View it locally

Open `index.html` in a web browser.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The whole site: styles, page content, pop-ups and script |
| `gallery.json` | List of photos and videos shown in the gallery |
| `assets/Victory_Church_Logo.png` | Logo in the header |
| `assets/church_bg.mp4` | Hero background video (used first) |
| `assets/church_bg_fallback.mp4` | Backup hero video |
| `assets/church_bg_hd.mp4` | HD video, not used by the page |

## Page sections

Header menu, Hero, Service Times, Upcoming Events, Prayer, Watch Online, Address, Plan Your Visit (map and reviews), Quick-link tiles, Footer.

Pop-ups: Events calendar, Photo Gallery, New Visitor Form, Prayer Request.

## Common updates

All in `index.html`:

- **Service times:** the `#services` section, plus the `#prayer` section for prayer meetings.
- **Monthly events:** the four cards and the banner in `#events`, and the full list in the `eventsModal` pop-up. Also update the month in the pop-up title.
- **Visitor and prayer forms:** these are Google Forms embedded in the `visitorModal` and `prayerModal` pop-ups.
- **YouTube, WhatsApp, Instagram links:** in the header LIVE button, `#online`, the tiles and the footer.

## Photo gallery

The gallery is read from `gallery.json`. Every visitor sees the same list.

To add or remove photos and videos:

1. Upload the photo or video to Google Drive and set sharing to **Anyone with the link can view**.
2. Copy the file's link (a single file, not a folder).
3. On GitHub, open `gallery.json`, click the pencil (Edit) icon, and add an entry. Newest first is a good habit.
4. Click **Commit changes**. GitHub Pages updates the site within a few minutes.

Example `gallery.json` with two items:

```json
[
  {
    "type": "photo",
    "url": "https://drive.google.com/file/d/FILE_ID/view?usp=sharing",
    "caption": "Sunday worship"
  },
  {
    "type": "video",
    "url": "https://drive.google.com/file/d/FILE_ID/view?usp=sharing",
    "caption": "Revival meeting highlights"
  }
]
```

- `type` is `photo` or `video`.
- `url` is a Google Drive file link, or a direct link to an image or video file.
- `caption` is optional.
- Separate entries with a comma, but put no comma after the last one. If the file is not valid JSON, the gallery shows a "could not be loaded" message.
- To remove an item, delete its `{ ... }` block.

Only people with write access to this GitHub repository can change the gallery.

## Google Maps photos

The gallery can also show up to 10 photos of the church from Google Maps, using the Google Places API. Each photo is credited to the person who took it, as Google requires.

This section stays hidden until both settings below are filled in.

### One-time setup (Google Cloud)

1. Go to the Google Cloud Console and create a project, or pick an existing one.
2. Turn on **billing** for the project. Google charges per request after its monthly free allowance; check the current prices on Google's Maps Platform pricing page.
3. Enable two APIs: **Maps JavaScript API** and **Places API (New)**.
4. Create an **API key** (APIs & Services > Credentials).
5. Restrict the key:
   - Application restriction: **Websites**, and add `https://victory7138.github.io/*`.
   - API restriction: only **Maps JavaScript API** and **Places API (New)**.
6. Optional but recommended: set a daily quota limit or a budget alert so costs cannot run away.

### Find the church's Place ID

Open Google's "Place ID Finder" page (search for "Google Maps Place ID Finder"), search for "Victory Church Gachibowli", and copy the Place ID (it starts with `ChIJ`).

### Turn it on

In `index.html`, near the top of the `<script>` section, fill in:

```js
const GOOGLE_MAPS_API_KEY = "your key here";
const GOOGLE_PLACE_ID = "ChIJ...";
```

Commit the change. The key is visible in the page code; that is normal for a website key and is why the website restriction in step 5 matters.

The photos are requested only when someone opens the gallery, once per visit, to keep usage low.

Note: the gallery loads `gallery.json` over the web, so it does not work when `index.html` is opened directly from disk. Test it on GitHub Pages or with a local web server.
