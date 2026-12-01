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

Every change is a new version of the edit, so anything can be undone.

## What this plugin holds

- **The `edit-talking-video` skill.** It teaches Claude how to edit a talking
  video with the UltraCut tools: the order of the passes, how to cut by
  words, and how to check an edit that it cannot watch.
- **The UltraCut connector.** `.mcp.json` points at UltraCut's remote MCP
  server, `https://ultracut.app/claude/mcp`.

The plugin has no scripts, hooks, or commands. It runs nothing on your
computer and installs no packages.

## What it sends and fetches

Claude talks to one server, `https://ultracut.app/claude/mcp`, and only
after you sign in to UltraCut and allow it (OAuth). Through that server it
reads and changes the video projects in your UltraCut account: the videos
you upload, their transcripts, your edits, and your exports. The server
uses premade music and sound effects; it does not generate images, video,
or audio with AI.

Nothing else is sent anywhere. The privacy policy is at
<https://ultracut.app/privacy>.

## Getting started

1. Install the plugin and connect UltraCut when Claude asks. An UltraCut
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

- Documentation: <https://ultracut.app/docs>
- Support: <https://ultracut.app/support> or <support@ultracut.app>
