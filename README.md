# Niche Hub Player

A simple one-page video player. `index.html` loads a playlist from `videos.json` and plays each clip in the browser.

## Run it locally

You need [Node.js](https://nodejs.org/) installed so `npx` is available.

1. Open a terminal in this folder (the folder that contains `index.html` and `videos.json`).
2. Start a local server:

   ```bash
   npx serve .
   ```

3. Open the URL it prints, usually `http://localhost:3000`.

Opening `index.html` by double-clicking it will not work. The page has to be served over HTTP so it can load `videos.json`.

The starter playlist uses example placeholders, so the player will show a short note instead of a real video until you add scan links.

## Replace the example videos

Open `videos.json` and swap each example object in the `videos` list for a real pick from your scan.

Keep the same fields:

- `title` — name shown in the player and playlist
- `creator` — account handle, such as `@name`
- `date` — date of the post
- `tags` — short labels, such as `["BBC", "PAWG"]`
- `postUrl` — the original post on X
- `streamUrl` — the direct HD video link from the scan
- `thumbnailUrl` — optional preview image URL, or `""` if you do not have one

For a real entry:

1. Remove `"example": true`, or set it to `false`.
2. Put the real post link in `postUrl`.
3. Put the real HD stream link in `streamUrl`. The player treats any URL that still contains `EXAMPLE_HD_STREAM` as a placeholder.
4. Update `updatedAt` at the top of the file if you want the page to show a new date.

Save the file, refresh the browser, and click a playlist item to play it.

`videos.json` must stay valid JSON: use double quotes, commas between items, and no trailing comma after the last item.
