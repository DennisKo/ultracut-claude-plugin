---
name: edit-like-a-reference
description: Edit a video in the style of another video or reel with the UltraCut tools, and keep a person's brand look: read how a reference is made (get_style), carry its steps out on the person's own footage, and save or apply a preset (get_preset, set_preset, use_preset) with their colors, fonts, caption look, logo, and handle. Use when someone says "edit mine like this one", "in the style of my inspiration", or "copy this reel's look", or gives a logo or brand colors for their videos. For an ordinary edit with no reference or brand, use edit-talking-video.
---

# Edit like a reference

This skill builds on the `edit-talking-video` skill: how footage comes in, the passes of an edit, and checking with stills are there (without it, `get_guide` with topics "start" and "passes").

## Make it like a reference

When the person shows a finished video that theirs should be like ("edit
mine like this reel", "in the style of my inspiration"), do not guess how it
is made. Let UltraCut read it:

1. The reference must be in the project. For a file that `add_media`
   accepts, set `use: "reference"`. A file uploaded in the workspace
   shows in `list_media` like any video,
   and `get_style` makes it the reference: ask which file is the
   reference when it is not clear. UltraCut takes no video straight from
   Instagram, TikTok, or YouTube: the person saves the video and uploads it.
2. `get_style` with its `assetId`, right after it is added: it waits up to
   30 seconds while the reference is analyzed, and when that is not enough
   it says to call it again at once, with no wait of your own. The first
   read then takes 10 to 30 seconds, at most a minute, and costs no
   credits. The video is then a style reference: it stays off the timeline,
   and if it was put there as the project's first video, it is taken off
   and the person's footage takes its place.
3. The result starts with a prompt: an editing brief in plain words that
   says how the reference is made. It covers the structure and the hook,
   the cutting and the pace, the framing, what shows on screen and what
   for, the captions, and the sound. It is a broad description: it names
   each technique and says in words how strong it is and how often it
   comes, with no counts and no timings. It works on any footage. When the
   person asks what the style is, or wants to use it again, give them the
   prompt as it is.
4. After the prompt come the steps that carry it out, the cut and then the
   look, each with its tool and input, and with the numbers that the prompt
   leaves out. Follow them on the person's own
   footage. A step marked `measured` comes from the reference's sound,
   cuts, faces, and words. A step marked `guessed` was read from its frames
   or judged from its words by a model: use it, look at `get_stills`, and
   correct what looks wrong.
5. The structure is yours to build from the person's own transcript: pick
   their strongest line as the hook, `move_words` it to the start, and cut
   to the length and the format that the prompt names. The words, the
   titles, and the emphasis are theirs too. A step says "your own text of
   about 3 words": write a text that fits their video. Never reuse what the
   reference says or shows.
6. Steps that need pictures (cutaways, cards, logos) need uploads from the
   person. Ask for them, or leave those steps out and say so.
7. In your reply, say which parts were guessed and what was not copied; the
   result lists both.

A person can also give you such a prompt directly, with no reference in the
project. Then it is a normal brief: follow it with the tools, in the order
of the passes of the `edit-talking-video` skill.

## Preset

An account on the Ultra plan can save a preset: three colors, one of the built-in fonts, one
of the caption variants, a motion feel, a logo, and a handle. It says who the video is from. It does not say how the video
is cut. On another plan, `get_preset` says that there are none; style one video with `style`
on `add_captions` and `add_text`, and a logo with `add_picture`.

- **You rarely call anything.** A project made while the account has a
  default preset carries a copy of it. `add_captions` and `add_text` then take
  its colors and font with no option, `add_captions` with no variant gives the
  preset's caption look, and the logo shows as a small mark in a corner. Each
  result names the preset.
- **Set one up only when asked.** When the person gives a logo or colors, or
  says how their videos should look from now on, call `set_preset`. A font
  file cannot be uploaded: pick the built-in font closest to theirs and say
  which.
  Never ask for a preset before an ordinary edit, and never hold an edit up
  for one.
- **From words to jobs.** A preset has three colors, each with one job:
  `text` for the letters, `accent` for the key words, the spoken word, and
  drawings, `background` for a box behind words. "Navy and orange" is
  `accent` orange and `background` navy with white `text`: the lighter,
  stronger color is the accent, because it colors words over video.
- **From a logo.** Add the image to a project with `add_media`, wait until
  `list_media` shows it as ready, then call `set_preset` with
  `logo: { projectId, assetId }`. UltraCut measures its colors and gives
  them their jobs; say them to the person in words and change any they do
  not like.
- **An open project keeps its look.** After `set_preset`, call `use_preset`
  with the project id: it puts the preset on the project and restyles what is
  there, in one step that `undo` takes back.
- **Keep to the preset.** On a project with a preset, do not pass colors or fonts
  in `style` unless the person asks for them on this video. For a drawing,
  take the accent that `get_timeline` shows.
- **Motion is part of the look.** `motion` on `set_preset` is how texts,
  graphics, and pictures come in and move in the preset's videos: `bold`
  (UltraCut's own), `calm` for a quiet, premium brand, `playful` for a loud
  one. A project takes it with the preset; `set_motion` changes one video.
- **The mark is not a clip.** It follows every cut and gives way while a
  text at the top reaches its place. `use_preset` with `mark` moves it or
  turns it off for one project. To place the logo anywhere else, add it as
  an image and use `add_picture`.
- **With a reference reel.** Take the pace and the layout from the reel.
  Leave colors, fonts, and the logo to the preset.
