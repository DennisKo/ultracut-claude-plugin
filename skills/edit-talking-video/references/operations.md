# Operations for `apply_operations`

All times are whole frames at the project fps. Ranges are `[start, end)`.
Read `get_timeline` first and pass its version as `expectedVersion`. A batch
applies completely or not at all.

Each operation is an object with `op`. Ids are optional when you add
something: give one when a later operation in the same batch needs it.

| `op`             | Fields                                                                                                                                          |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `add_track`      | `kind`: `video`, `audio`, or `text`. Optional `id`, `name`, `index` (0 is the bottom layer).                                                    |
| `remove_track`   | `trackId`                                                                                                                                       |
| `update_track`   | `trackId`, `patch` with `muted` (video or audio: no sound), `hidden` (video or text: not drawn), `name`. `false` turns it back on               |
| `add_clip`       | `trackId`, `clip` (see below)                                                                                                                   |
| `update_clip`    | `clipId`, `patch` with any field of the clip except its `type`, `id`, and asset, `start` and `duration` included: see the clips below           |
| `move_clip`      | `clipId`, `start`, optional `trackId`                                                                                                           |
| `trim_clip`      | `clipId`, optional `start`, `end` (timeline frames)                                                                                             |
| `split_clip`     | `clipId`, `at`, optional `newClipId`                                                                                                            |
| `remove_clip`    | `clipId`, optional `ripple: true` to close the gap                                                                                              |
| `remove_range`   | `trackId`, `start`, `end`, optional `fade`: cuts the frames out and closes the gap                                                              |
| `move_range`     | `trackId`, `start`, `end`, `to`, optional `fade`: moves the frames to start at frame `to`                                                       |
| `copy_range`     | `trackId`, `start`, `end`, `to`, optional `fade`: plays the frames again from frame `to`; later clips move back                                 |
| `set_frame_rate` | `fps`: 24, 25, 30, 50, or 60. Allowed only while the timeline has no clips                                                                      |
| `set_size`       | `width`, `height` in pixels (16 to 4096): the frame of the video, at any time. A project made without a size takes the shape of its first video |
| `set_motion`     | `motion`: `bold` (the default), `calm`, or `playful`: how every entrance, exit, move, and graphic of the video moves                            |

## Clips

A clip is named by `type`.

```json
{ "type": "media", "assetId": "ast_...", "start": 0 }
```

Optional for media: `sourceStart` (first source frame), `duration`, `fit`
(`cover` by default), `volume` (0 to 2), `fadeIn`, `fadeOut`, `framing`
(`{ "scale": 1.14, "x": 0, "y": 0.05 }`), `framingEnd`, `grade` (a whole
grade as `grade_color` sets it, or `null`; use `grade_color` instead).

```json
{ "type": "text", "start": 0, "duration": 75, "text": "Airports are not real" }
```

Optional for text: `style` with `font` (`bold`, `clean`, `condensed`,
`typewriter`, `serif`, `elegant`, `handwriting`), `weight` (`regular`,
`bold`, or `null` for the font's own; `clean` has both, `bold` and
`typewriter` have `regular`), `position` (`top-left`,
`top`, `top-right`, `left`, `center`, `right`, `bottom-left`, `bottom`,
`bottom-right`), `x` and `y` (a share of the frame to move it by from its position, -1 to
1), `color`,
`fontSize`, `backgroundColor`, `outlineColor`, `shadow`, `italic`,
`letterCase` (`none`, `upper`, `lower`), `letterSpacing` (a share of the font
size; `-0.04` is tight), `rotation` (degrees), and `animation` (`pop`,
`fade`, or `none`). Text clips on one track cannot overlap; put a text that
shows at the same time as another on its own track, or use `add_text`, which
does that.

A line break in `text` starts a new line, and words between asterisks take
the emphasis style, which is four fields of `style`: `emphasisColor`,
`emphasisFont`, `emphasisItalic`, and `emphasisScale`. Each changes one thing
and leaves the rest of the look.

```json
{
  "type": "text",
  "start": 60,
  "duration": 90,
  "text": "claude\n*edited*\nit too",
  "lineStarts": [0, 12, 24],
  "replacesCaptions": true,
  "exit": "fade",
  "style": {
    "font": "clean",
    "letterCase": "lower",
    "emphasisFont": "elegant",
    "emphasisItalic": true,
    "emphasisColor": "#fbe68a"
  }
}
```

`lineStarts` is the frame of the clip at which each line comes in; without
it all lines show at once. `replacesCaptions` hides the captions while the
text shows. `exit` (`pop`, `fade`, `none`) is how the text goes out.

A media clip fills the frame unless it has a `box`, in shares of the frame:

```json
{
  "type": "media",
  "assetId": "ast_...",
  "start": 90,
  "duration": 60,
  "box": { "x": 0.07, "y": 0.06, "width": 0.86, "height": 0.3 },
  "cornerRadius": 0.08,
  "borderColor": "#ffffff",
  "animation": "pop"
}
```

The picture is fitted into the box and the layers below show around it.
`cornerRadius` 0.5 makes a circle of a square box. `add_picture` and
`split_screen` set these for you.

A boxed clip also takes `rotation` (degrees, for a card that leans), `exit`
(`pop`, `fade`, `none`), `animation` `fade`, and `boxEnd`: a second box that
the clip moves to while it plays, speeding up and slowing down as a camera
does. Some of `box` must be in the frame; `boxEnd` may be outside, to slide
the picture out. A box may be wider than the frame:
`{ "x": 0, "y": 0.1, "width": 2.4, "height": 0.2 }` with a `boxEnd` at
`"x": -1.4` and `"move": { "ease": "steady" }` is a strip that scrolls to the
left at one speed. `move` works the same for `framingEnd` and on drawings
and parts.

A clip over the whole frame takes `transition` (`zoom`, `whip`, `flash`, or
`none`): how it comes in on the cut before it, over its first frames,
without taking time. `add_transitions` sets it on the cuts of the main
video; set it with `update_clip` on a cutaway to whip into it.

A `pop` grows in past its size and settles back; a `fade` comes in from a
blur and a little below its place; an exit is shorter than the entrance. How
strong and how long is the video's motion, set with `set_motion`.

`"behindPerson": true` on a media clip, a text clip, or a drawing clip draws it behind the
person: right above the main video, with the person drawn again over it,
whatever track it is on. It needs the cut-out of the main video. `add_text`
and `add_picture` with `layer: "behind"` ask the person and make it;
`apply_operations` sets `behindPerson` only once `list_media` shows the
cut-out, and refuses otherwise. Until the cut-out is ready the clip shows in
front.

A video clip on a video track can be a cut-out: `"cutout": true` draws only
the person, and the layers below show where the background was. Put the
background on a video track below the clip. The video needs a cut-out for
that, which takes minutes to make, so the person must agree first:
`green_screen` asks them and makes it. `apply_operations` sets `cutout` only
on a video that `list_media` shows with a cut-out, and refuses otherwise.

A sound effect is an audio asset from `get_sound`, placed as a media
clip on an `audio` track. `add_sound` does that, skips the silence before the
sound, and sets its volume against the speech.

A bleep clip plays a censor tone on an `audio` track and needs no asset:

```json
{ "type": "bleep", "start": 120, "duration": 12 }
```

It is at most four seconds long. `bleep_words` makes it and mutes the speech
under it; a bleep clip that you add by hand mutes nothing.

A drawing clip holds graphics that UltraCut draws itself and needs no asset.
It goes on a `text` track:

```json
{
  "type": "drawing",
  "start": 132,
  "duration": 49,
  "parts": [
    {
      "kind": "arrow",
      "from": { "x": 0.22, "y": 0.145 },
      "to": { "x": 0.57, "y": 0.42 },
      "curve": -0.22,
      "animation": "draw"
    }
  ]
}
```

`duration` is three seconds when left out. Optional for the clip: `box`,
`boxEnd`, `rotation`, `animation` (`pop`, `fade`, `none`), `exit`, and
`behindPerson`, with the meaning they have on a media clip. They act on the
whole drawing. Without a `box` the drawing is the whole frame.

`parts` holds 1 to 40 parts, drawn in order with the last on top. Places are
shares of the drawing, `x` from the left and `y` from the top: of the frame,
or of the clip's `box` when it has one. A part may reach outside. Each part
has a `kind`:

| `kind`      | Fields                                                                                                                                                                                                                                                           |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `line`      | `from` and `to` (`{ "x", "y" }`), `color`, `lineWidth`, `curve`                                                                                                                                                                                                  |
| `arrow`     | The same as `line`. The head is at `to`.                                                                                                                                                                                                                         |
| `rectangle` | `box`, `boxEnd`, `color` (`null` leaves only the border), `borderColor`, `lineWidth`, `cornerRadius` (0 to 0.5), `rotation`                                                                                                                                      |
| `ellipse`   | The same as `rectangle`, without `cornerRadius`. With `"color": null` and a `borderColor` it is a ring.                                                                                                                                                          |
| `cursor`    | A mouse pointer. `at` is its tip, `atEnd` where it moves to, `size` its height as a share of the frame height (0.045 by default), `color`, `borderColor`                                                                                                         |
| `text`      | One line of letters as tall as its `box`: `text`, `font`, `align` (`left`, `center`, `right`), `color`, `boxEnd`, `rotation`. An emoji works as an icon. `marker`, a color such as `"#ffe14d"`, sweeps a highlighter behind the letters just after they come in. |
| `counter`   | A number as tall as its `box` that counts from `from` (0) up to `to` as it comes in and lands on it: `prefix` (`"$"`), `suffix` (`"%"`, `"k"`), `decimals`, `font` (`bold`), `align`, `color`                                                                    |
| `bars`      | A bar chart in its `box` whose bars grow one after another: `values` (1 to 8), `labels`, `unit` after each value, `color`, `highlight` (the place of one bar from 0) in `accentColor`, `textColor` for the values and labels, `font`                             |

Every part also takes:

- `animation`: `draw`, `pop`, `fade`, or `none` (the default). `draw` draws
  a line, an arrow, or the border of a rectangle or an ellipse on as a pen
  would, in about half a second; other parts refuse it. A `counter`, a
  `bars`, or a `text` with a `marker` runs its own animation with any
  animation but `none`, which shows it done.
- `start` and `end`: the frames of the clip between which the part shows.
  Without them it shows for the whole clip.
- `shadow`: `true` puts a soft shadow under it, which keeps a white line
  readable on a bright picture.

`color` is white by default. `lineWidth` is a share of the frame width,
0.008 by default. `curve` bows a line by that share of its length, positive
to its right as it goes and negative to its left; 0.2 is a clear bow.

A part with `boxEnd`, or a `cursor` with `atEnd`, moves there between its
`start` and its `end`, easing in and out unless its `move` is `steady`. For a move in several legs, use one
part for each leg. This card is a small mock-up of a timeline: clips pop in,
and a pointer comes to the last one and drags it along its lane.

```json
{
  "type": "drawing",
  "start": 6,
  "duration": 92,
  "box": { "x": 0.14, "y": 0.12, "width": 0.72, "height": 0.2 },
  "rotation": -3,
  "animation": "pop",
  "exit": "pop",
  "parts": [
    {
      "kind": "rectangle",
      "box": { "x": 0, "y": 0, "width": 1, "height": 1 },
      "cornerRadius": 0.1,
      "color": "#17171c",
      "shadow": true
    },
    {
      "kind": "text",
      "text": "timeline",
      "box": { "x": 0.06, "y": 0.07, "width": 0.5, "height": 0.13 },
      "align": "left",
      "color": "#9a9aa5"
    },
    {
      "kind": "rectangle",
      "box": { "x": 0.06, "y": 0.28, "width": 0.3, "height": 0.16 },
      "cornerRadius": 0.3,
      "color": "#ffe14d",
      "animation": "pop",
      "start": 8
    },
    {
      "kind": "rectangle",
      "box": { "x": 0.06, "y": 0.74, "width": 0.3, "height": 0.16 },
      "boxEnd": { "x": 0.5, "y": 0.74, "width": 0.3, "height": 0.16 },
      "cornerRadius": 0.3,
      "color": "#7ee0a1",
      "animation": "pop",
      "start": 34,
      "end": 60
    },
    {
      "kind": "rectangle",
      "box": { "x": 0.5, "y": 0.74, "width": 0.3, "height": 0.16 },
      "cornerRadius": 0.3,
      "color": "#7ee0a1",
      "start": 60
    },
    {
      "kind": "cursor",
      "at": { "x": 1.02, "y": 1.15 },
      "atEnd": { "x": 0.2, "y": 0.84 },
      "end": 34
    },
    {
      "kind": "cursor",
      "at": { "x": 0.2, "y": 0.84 },
      "atEnd": { "x": 0.64, "y": 0.84 },
      "start": 34,
      "end": 60
    },
    { "kind": "cursor", "at": { "x": 0.64, "y": 0.84 }, "start": 60 }
  ]
}
```

`update_clip` on a drawing takes `box`, `boxEnd`, `move`, `rotation`,
`animation`, `exit`, `behindPerson`, and `parts`, which replaces every part: send the
whole list, as `get_timeline` shows it, with your change. A cut inside a
drawing shortens it and keeps its parts in step. `get_timeline` with
`includeFaces: true` says where the speaker's face is, to aim at it.

Captions clips are made by `add_captions`. Do not write them by hand: it
times the words, marks the emphasized ones, and places captions that follow
the face. `update_clip` may change the `style` of one.

Clips on one track cannot overlap. Video and image clips go on `video`
tracks, sound on `audio` tracks, text, captions, and drawings on `text`
tracks.
