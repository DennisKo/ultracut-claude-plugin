---
name: add-music-and-sound
description: Add music and sound to a video with the UltraCut tools: a music bed by mood that sits under the voice (get_music, add_music), sound effects on words (get_sound, add_sound), a censor tone over words (bleep_words), and cuts on the beat for footage without speech (get_beats, cut_to_beat). Use when someone asks for background music, a sound effect such as a whoosh or a pop, to bleep or censor a word, or to cut a video to music. For the cut and the look of a talking video, use edit-talking-video; music asked for as part of a full edit comes last there.
---

# Add music and sound

Sound comes last, after the cut and the look of the `edit-talking-video` skill (without it, `get_guide` with topic "passes"): a later cut moves what is placed on its words, and music is laid again when the length changes.

## Music and sound

1. **Sound effects, sparingly**: `get_sound` gets a sound effect by a
   standard name (`pop`, `click`, `whoosh`, `ding`, `boom`, `riser`,
   `shutter`, `cash`, `scratch`, `buzzer`). Sounds are shared by
   everyone, so a standard one is ready in seconds.
   Then `add_sound` right away, on a word or a second: it waits by itself
   until the sound is ready, so do not call `list_media` in between. Use
   `align: "end"` for a riser. One sound on a key moment does
   more than one on every cut.
2. **A censored word**: `bleep_words` with the words, by number or as
   said. It needs no sound asset: it mutes the speech, plays a tone, and
   masks the word in the captions. The picture stays as it is.
3. **Music**: `get_music` with a `mood`; the music repeats under a
   longer video by itself. `add_music` lays it under the whole edit: it sits
   under the voice, comes up where nobody speaks, and fades at the ends. Then `add_music` right away: it waits by itself until the
   music is ready, up to 45 seconds, so do not call `list_media` in
   between. If it answers that the music is not ready yet, call it again.
   Run `add_music` again if the length changes.

`get_beats` is how you hear rhythm: it gives the tempo and the frames where
each beat falls, and says which sounds have a steady beat at all. When the
transcript notes that a video's sound is music, its words are lyrics: do not
cut it by words. For footage without speech, lay the clips, `add_music`,
then `cut_to_beat` so the cuts land on the beat, then `add_music` again
because the length changed.
