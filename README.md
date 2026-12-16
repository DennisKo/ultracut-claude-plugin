# UltraCut for Claude

UltraCut is a video editor that Claude runs for you. Upload a video of a
person talking, say what you want, and get back a finished, captioned video
as an MP4.

Because UltraCut transcribes the speech, Claude edits by words instead of
frames. It can:

- remove filler words, silences, and long pauses
- cut mistakes and retakes, reorder sentences, and turn a long take into a
  short under a minute
- add captions that follow every cut, zooms on the speaker, titles, labels,
  pictures, and split screens
- lay premade music and sound effects under the video
- check the result with still frames, then export an MP4

On the free plan, UltraCut adds a small **ultracut.app** watermark in a
top corner of each exported MP4. Paid plans remove the watermark.

## What this plugin holds

- **Four skills** that teach Claude to use the UltraCut tools:
  - `edit-talking-video`: the core. The order of the passes, how to cut by
    words, captions, zooms, titles, pictures, and how to check an edit that
    it cannot watch.
  - `long-video-to-shorts`: find the best moments of a podcast, an
    interview, or a talk, and make each one a short.
  - `edit-like-a-reference`: edit in the style of another video or reel,
    and keep a brand's colors, fonts, and logo in a preset.
  - `add-music-and-sound`: premade music, sound effects, bleeps, and cuts
    on the beat.
- **The UltraCut connector:** UltraCut's remote MCP server,
  `https://ultracut.app/claude/mcp`.

The plugin holds nothing else. It runs nothing on your computer and adds no
packages to it.

## What it sends and fetches

Claude talks to one server, `https://ultracut.app/claude/mcp`, and only
after you sign in to UltraCut and allow it. Through that server it
reads and changes the video projects in your UltraCut account: the videos
you upload, their transcripts, your edits, and your exports. The server
uses premade music and sound effects; it does not generate images, video,
or audio with AI.

## What the connector can change

- It can create projects, edit timelines, and save MP4 exports in your
  account. You can undo timeline edits.
- You can upload files in the workspace, including a video you attached
  in the chat: Claude cannot pass an attachment to UltraCut. With `add_media`, UltraCut
  fetches a file from a public HTTPS link you supply and saves a copy
  in your project. The site that hosts the file receives the request.
- `delete_media` deletes a file and its clips from the project. Undo can
  restore them only if the file was on the timeline. Existing exports stay.
- `set_preset` can overwrite a saved preset. You cannot undo this change.
- `green_screen` can use account credits for a cutout after you agree.

The connector cannot publish your video, send it to another person, make
payments, or change account access. Anyone you give an export link to
can use it while it is valid. See <https://ultracut.app/privacy>.

## Other AI models that UltraCut uses

UltraCut's server passes some of your content to other AI models, which
write part of what Claude gets back. They run on UltraCut's accounts, not
yours, and none of them trains on your content.

- **Scribe, run by ElevenLabs,** writes the transcript of the speech in
  every video you upload. Claude edits by that transcript.
- **Claude Haiku, run by Anthropic** and called through Cloudflare AI
  Gateway, writes:
  - the one-sentence description of each shot of your videos and of each
    picture you upload, from frames of it (what `get_shots` shows);
  - the color look that suits each video and picture you upload, with the
    reason, from one frame of it shown in every look (the look that
    `grade_color` adds unless Claude names another);
  - the moments of a long video, with their titles and reasons, from its
    transcript and what you asked the moments to be about (`get_moments`);
  - how a reference video is laid out, from its frames, and what its
    opening line, format, and ending are, from its words (`get_style`).
- **Claude Sonnet, run by Anthropic** and called through Cloudflare AI
  Gateway, writes up to four next steps that a video most likely needs,
  each with the fact behind it (what `get_ideas` gives and the workspace
  shows as buttons). It reads the names of your files, the descriptions of
  their shots, what is said in them, their colors, what the edit has and
  lacks, and its latest changes.

Every other result, such as an edit, a timeline, or an export, comes from
UltraCut's own code, not from a model.

## Getting started

1. Add the plugin and connect UltraCut when Claude asks. An UltraCut
   account is free to start.
2. Ask Claude to open the UltraCut workspace, and upload your video there.
3. Ask for the edit, for example:
   - "Turn my video into a tight short under one minute."
   - "Remove the ums and the long pauses from my video."
   - "Add word-by-word captions and zoom in at the cuts."
   - "Export my video."

The workspace needs an app that shows connector apps, such as Claude on the
web or the desktop app. Where it does not show, give Claude a public link
to the video file instead.

## Help

- Support: <https://ultracut.app/support> or <support@ultracut.app>
