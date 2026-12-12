# Appu & Ardra — Wedding Invitation

A single-page wedding invitation website in plain HTML, CSS and JavaScript. No build step, no installs.

## Files

- `index.html` — the whole page (design, text, event details, scripts)
- `assets/` — the photos and illustrations
- `CHANGELOG.md` — every change made so far

## Run it locally

You need Python (python.org or the Microsoft Store on Windows; usually already on a Mac).

**Windows**
1. Unzip `appu-weds-ardra.zip` and open the `appu-weds-ardra` folder in File Explorer.
2. Click the address bar, type `cmd`, press Enter.
3. Run: `python -m http.server 8080`
4. Open http://localhost:8080 in your browser. Press `Ctrl + C` to stop.

**Mac / Linux**
1. In Terminal: `cd path/to/appu-weds-ardra`
2. Run: `python3 -m http.server 8080`
3. Open http://localhost:8080

## See it on your phone (same Wi-Fi)

Find your computer's IP (Windows: `ipconfig` → IPv4 Address; Mac: `ipconfig getifaddr en0`), then open `http://<that-ip>:8080` on the phone while the server runs. Allow Python through the Windows firewall if asked.

## Edit details

Open `index.html` in a text editor:
- Calendar times and places: the `EVENTS` object inside `<script>` near the bottom
- Page text: search for the wording you want to change
- Photos: replace files in `assets/` keeping the same names

## Add your own music

1. Get the track as an MP3 that you have the right to use: one you bought or licensed, or a royalty-free track (for example from Pixabay Music).
2. Rename it to `music.mp3` and put it in the `assets` folder.
3. That's it: it starts when guests tap the A&A seal and loops. The Music button pauses or resumes it.

Without `assets/music.mp3`, the page plays its own composed tanpura and flute piece instead.

Note: film songs (including instrumental covers) are copyrighted. For an invitation shared publicly, use a track you're licensed for or a royalty-free one.

## Add your Spotify playlist

1. In Spotify, open the playlist → ⋯ → Share → Copy link to playlist.
2. Open `index.html`, find `const SPOTIFY_PLAYLIST = '';` near the bottom, and paste the link between the quotes.
3. Save. The playlist now starts when guests tap the A&A seal, and the Music button plays or pauses it. No Spotify player is shown.

Limits: guests not logged into Spotify hear 30-second previews; iPhones often block autostart. When Spotify can't start, the page plays its own composed music instead. For guaranteed full-length autoplay everywhere, use `assets/music.mp3` (see above) and leave `SPOTIFY_PLAYLIST` empty.

## Put it online

Drag the `appu-weds-ardra` folder onto https://app.netlify.com/drop for a free `*.netlify.app` link; add your own domain in Netlify's domain settings if you like.
