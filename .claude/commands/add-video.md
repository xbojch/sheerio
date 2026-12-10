Add a new video entry to `content/videos/` given a YouTube video ID.

**YouTube video ID:** $ARGUMENTS

## Writing tone

Do not write sensationally. Do not use dashes whenever possible.

## Source check

Before creating anything, confirm the video is genuine footage. Drama farm and AI
generated channels reupload fabricated celebrity incidents, and an entry here states
the event as fact with a `date`.

Treat as suspect: a disclaimer in the description saying scenes may be dramatized,
edited or based on online reports; a title describing a dramatic incident with no
coverage anywhere else; an unofficial channel with a generic news style name; a hashtag
wall such as `#CelebrityDrama #DramaAlert #BreakingNews`.

If the video looks fabricated, do not create the entry. Report what you found and let
the user decide.

## Steps

1. Check if the video with this ID was already added. Do not add it twice. Also point out if a video with same date exists, maybe we should merge them.

2. Fetch the video metadata using the YouTube oEmbed endpoint:
   `https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=VIDEO_ID&format=json`
   Use WebFetch for this. Extract the `title` and `author_name` fields.

3. Also fetch the full YouTube page at `https://www.youtube.com/watch?v=VIDEO_ID` to find the upload date (look for `"publishDate"` or `"uploadDate"` in the page source).

4. From the title, derive:
   - A URL-friendly folder slug: lowercase, spaces and special characters replaced with hyphens, no trailing/leading hyphens, collapse consecutive hyphens. Strip apostrophes, quotes, and other punctuation before slugifying.
   - A clean display title (the raw oEmbed title is fine).
   - Relevant tags: infer 1–3 short tag strings from the people or topics mentioned in the title (e.g. `Taylor Swift`, `Eminem`, `Coldplay`, `Beyoncé`). Use spaces in tags and capitalize first letters when appropriate.
   - Use this tags when relevant to provide consistency ("Live Performance", "Interview", "Fan On Stage", "Fan POV", "Stage Guest").
   - The songs featured in the video, for the `songs` key. Only list a song when it is actually heard: a live performance, a music video, official audio, or studio/making-of footage of that track. Videos that merely talk about a song (interviews) get no `songs` key at all. List every song for medleys and multi-song sets when the set list is known, in the order they are played.
   - Use the official song title with every word capitalised (`Shape Of You`, `Castle On The Hill`), and check `content/songs/` (or https://sheerio.online/songs/) for an existing spelling first so performances group together instead of splitting into two entries.
   - DO NOT just copy Youtube titles as SLUG, come up with a short cave man style SLUG preferrably starting with `ed-sheeran-`

5. Format the publish date as `YYYY-MM-DDT08:00:00Z`.

   Also set `added_date` to today's date in the same `YYYY-MM-DDT08:00:00Z` format. This is the date the video was added to the site (not when it was published on YouTube) and it controls the Video of the Day rotation: a newer `added_date` places the video at the back of the queue, so adding a video never disrupts today's pick.

6. Create the folder `content/videos/SLUG/` and write `content/videos/SLUG/index.md` with this exact format (TOML front matter with `+++` delimiters):
   - For the `title` don't just copy the Youtube video title, create a shorter title, lose the parentheses and other characters or emojis.

```
+++
title = 'TITLE'
date = YYYY-MM-DDT08:00:00Z
added_date = TODAY-DATET08:00:00Z
draft = false
toc = false
tags = ['tag1', 'tag2']
songs = ['Song Title']
videos = ['https://youtu.be/VIDEO_ID']
[[youtube_videos]]
video = 'VIDEO_ID'
+++
DESCRIPTION
```

   Omit the `songs` line entirely when no song is performed in the video.

   The `DESCRIPTION` should be 1–2 sentences written in an enthusiastic, fan-site tone describing what happens in the video. Base it on the title and any context available from the page fetch.

7. Move the video from the "Sheerio" playlist to the "Sheerio - processed" playlist:

   ```
   ./scripts/move-to-processed-playlist.sh VIDEO_ID
   ```

   Only run this once the entry is written, never when the video was skipped (duplicate,
   fabricated). If it reports `not found in playlist`, the video was added by hand and
   was never in the playlist; mention it and carry on. If it reports `not authorized`,
   tell the user to run `make auth` and then rerun the script.

8. Report the created file path and the front matter to the user.
9. Prepare a one or two sentence post for X (Twitter) in this shape: "That time Ed Sheeran ..." ending with a full stop, then a link to the video page (https://sheerio.online/videos/{slug}/), followed by one hashtag at the end: `#EdSheeran` or `#Sheerio` (prefer `#Sheerio` for rare, early years or fan footage, `#EdSheeran` otherwise). Output it in one line, no other embelishments, like quote or line breaks. Example:

   That time Ed Sheeran kissed Rove McManus on live Australian TV. https://sheerio.online/videos/ed-sheeran-australian-tv-interview-2014/ #Sheerio
