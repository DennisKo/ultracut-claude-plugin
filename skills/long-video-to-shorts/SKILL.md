---
name: long-video-to-shorts
description: Turn a long video, such as a podcast, an interview, a talk, or a stream, into several short clips with the UltraCut tools: find the moments that hold up on their own (get_moments), make each one a vertical project of its own, framed on whoever speaks (create_shorts), then finish and report each. Use when someone asks for clips, highlights, shorts, reels, or the best moments of a long recording, or for a short about one topic in it. To edit one talking video as it is, use edit-talking-video, which also holds the basics this skill relies on.
---

# Turn a long video into shorts

This skill builds on the `edit-talking-video` skill: how footage comes in, how to cut by words, and how to check a short with stills are there (without it, `get_guide` with topics "start" and "passes").

## Shorts from a long video

When the footage is long (a podcast, an interview, a talk, a stream) and the
person wants clips, highlights, shorts, or the best moments, do not read the
whole transcript first: an hour of talk is about 40,000 tokens.

1. **`get_moments`.** A model reads the transcript and gives the stretches
   that work alone, best first: each with a score, its time and length, its
   word numbers, a title, the sentence that opens it, and why it works. Pass
   `about` when the person asked for a topic, and `minSeconds` and
   `maxSeconds` when they asked for a length. The first search of a video
   takes about half a minute; after that it is instant.
2. **Choose.** Take the highest scores: as many as the person asked for, or
   three to five when they gave no number. Read the opening sentence of
   each. When it leans on something said before it ("he goes", "for
   example", "the company"), read the moment with `get_transcript` and its
   `words` widened by a few sentences, and start at the sentence that names
   the person or the thing.
3. **`create_shorts`**, once, with every moment you chose. Each becomes a
   vertical project of its own with the same footage, cut to its stretch,
   one clip for each camera shot, each framed on the face it shows. A face
   that is small in the picture, as in a side-by-side layout, is zoomed in
   on, and a shot without a face (a slide, a screen) shows whole. A shot
   with several faces, such as both people of a podcast side by side, is
   cut where the speaker changes, and each part shows the one who talks.
   Name each short by its title. The long project is not changed.
4. **Finish each short** in its own project, by its `projectId`, with the
   passes of the `edit-talking-video` skill: `tighten_pauses`, `cut_words` with `fillers`,
   `add_captions`, then `get_stills`. Word numbers are those of the long
   video, and `get_transcript` in a short shows its own words with the rest
   folded away. Who talks is measured from the voices and from which
   mouth moves with each voice. Where the result of `create_shorts` says
   that nothing says who talks, the largest face shows: when `get_stills`
   shows the wrong person there, set `framing` on that clip with
   `update_clip`.
5. **Report.** Name each short with its title, its length, and why it was
   picked. Export only the ones the person wants.

Each tool also works alone. `get_moments` finds the hook of an ordinary
edit: `move_words` with `repeat: true` then plays that line at the start as
a teaser. `create_shorts` takes any words, so "make a short of the part
about pricing" is `get_moments` with `about`, or `get_transcript`, and then
one call.

A score is a model's reading of the text: how well the stretch would hold a
stranger. It is not a forecast of views. Say "these read as the strongest",
never "these will go viral".
