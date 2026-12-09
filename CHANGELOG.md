## v0.14.0

 - `lotion.players` and `lotion.player.on('create', cb)` ( after construction, before `start()` ), so plugins such as
   sound players find every player without patching the prototype.
 - event `seek`, `{t, prev, jump, wrap}`, fired once a seek is done ( `waiting` already updated ).
 - mute with a host: the mute button is hidden and the `m` key is ignored, like speed; the host calls `mute(on)`
   so `muted` follows its own control.


## v0.13.0

 - reader speed: `player.speed(x)` ( event `speed` ), multiplied with the work's `rate()` on the player's own clock;
   `rate()`, `at` and `drive` keep meaning the work's rate. With a host it is only recorded ( the host has its own ).
   Control bar speed menu ( 0.5–2× ), keys `<` / `>`; hidden when a host is set.
 - mute: `player.mute(on)`, `player.muted`, event `mute`, key `m`, a control bar button ( off by default ). The player
   only records it; sound players follow it.
 - `controls` option and `player.control(name, show)`: show / hide `speed`, `mute`, `captions`, `fullscreen`;
   `controls: false` hides the bar.


## v0.12.0

 - waiting: `player.waiting` tells whether the work is waiting for the reader: `{kind: 'loop', span: [a, b]}` while
   its own `loop(a, b)` is in effect, playing and inside the section; `{kind: 'pause', t}` after the work itself calls
   `pause()` / `play(false)`; `null` otherwise, including a reader's pause ( control bar, stage tap, space, `toggle()` ).
   Event `wait` fires on change. Decided the same way with a host. For sound ( sfx 0.0.6 ): works that wait with
   `p.pause()` now keep their `loop: true` music and ambience playing ( ducked timeline ) during the wait instead of
   going silent.
 - `toggle()` now counts as a reader's action ( still through `play()`, so plugins hooking `play`, like sfx 0.0.5, keep
   working ); `encode()` pauses as the reader.


## v0.11.1

 - captions: a single list `[[t0, t1, text], ...]` now takes a language instead of the empty key `''`:
   `captionLang`, else the page's `<html lang>`, else `und`. It shows in `player.captionLangs`, `player.caption.lang`
   and `window.CAPTIONS`, so hosts and `.vtt` writers know the language. `lotion.doc.draft` names a single list by
   its `lang` the same way.


## v0.11.0

 - aspects: a work can have several layouts, such as landscape and portrait for phones. `lotion.aspect(aspects,
   prefer)` declares them, as sizes `{landscape: [1920, 1080], portrait: [1080, 1920]}` or names, and returns the
   current one: `?aspect=` in the url, else `prefer`, else ( on a page opened on its own ) the one closest to the
   window's ratio, else the first. `lotion.byAspect({…})` picks a value for the current aspect, like `lotion.t`.
   Player options `aspects` / `aspect`; the current aspect's size replaces `width` / `height`; `player.aspect`,
   `player.aspects`, `data-aspect` on the root. The timeline is shared by all aspects.
 - event `aspectchange` `{aspect, from}` when the window turns closer to another aspect ( own page only ), and
   `player.reload({aspect, lang, t})` to reload at the current time, keeping the language and an interactive work's
   state.
 - render protocol: `window.ASPECT`, `window.ASPECTS` ( sizes ); the block loader sets them from `aspect` /
   `aspects` too. cli `--aspect xx|all`: `out.<aspect>.<ext>`, `out.<lang>.<aspect>.<ext>` with `--lang all`; the
   viewport takes the current aspect's size unless `--width` / `--height` are given.
 - prompt: a section on writing two layouts.


## v0.10.1

 - control bar: the progress bar now spans the full width of the player, on the line between the stage and the bar
   ( thin, thicker with the knob on hover or while dragging; chapter ticks cut the line ). The chapter name moves to
   its own `.lotion-chapter` ( ellipsis when too long ), so long names no longer resize the progress bar.
   `.lotion-time` shows only the time. `.lotion-bar` keeps its class and holds everything, now 56px tall.


## v0.10.0

 - loops, as an authoring tool. player option `loop: true` loops the whole work ( past the end back to 0, backward
   past 0 to the end ). `player.loop(a, b)` loops a section while playing, such as a beat repeated while waiting for
   the reader; `loop(false)` cancels, `loop()` reads it, event `loop`. A section takes precedence over `loop: true`.
   Wraps carry the overshoot, count as jumps for `at`, and come after the `at` at the boundary reached; times passed
   again fire every lap. `?render` without a host does not loop.
 - host: `host.loop([a, b] | null)` receives the work's sections, `drive.loop([a, b] | null)` reports the one in
   effect. With a host, the host's clock applies both kinds of loop.
 - demo: the interactive demo loops 4.5 - 5 s ( the cloud trembles ) while waiting for the drag.


## v0.9.0

 - interaction: a work can be interactive. The frame is `seek(t, state)`; player options `interactive` and `state`.
   `player.state`, `set(key, value)` / `set({...})` ( merge, redraw at once, fire `state` ), `reset()`, `redraw()`.
   Interactive elements take the class `lotion-hit` ( `lotion.hit(el)` ): clicks on them do not toggle playback, and the
   css stops scrolling, selection and the long-press menu on them.
 - player: `rate(r)`: fractional, or negative to play backward ( stops at 0 ); playback follows it. `at(t, fn)` calls
   `fn({t, dir})` when playback passes `t` ( jumps do not count; rules in README > Interaction ) and returns a canceller.
   `emit(name, data)` for custom events; new events `play`, `pause`, `rate`, `state`, `emit`.
 - player: `host = {play, pause, seek, rate}` hands the work's playback requests to an embedding page that owns the
   clock; it drives the player through `player.drive` ( `play`, `pause`, `seek(t, {jump})`, `rate` ). With a host,
   `?render` keeps interaction and `at` callbacks.
 - render protocol: `?state=<JSON>` merges into the initial state, `window.STATE`. Without a host, `?render` runs no
   `at` callbacks. cli: `--state '<json>'`.
 - demo: `web/src/pug/interactive` ( button, drag, slider, rewind, slow motion, long press, two languages ).


## v0.8.0

 - languages: a work can declare the languages it supports and pick its text and assets by the current one, decided
   when the page loads ( `?lang=xx` in the url, else a preferred language, else the first; `zh-TW` / `zh-Hant`
   match `zh`, `en-US` matches `en` ). `lotion.lang(langs, prefer)` decides it before any player exists,
   `lotion.t({zh, en})` returns the current language's value ( falling back to the default ). player options
   `langs` / `lang`, state `player.lang` / `player.langs`; the root element gets a `lang` attribute.
   Works that declare no languages behave as before.
 - captions start in the current language when `captionLang` is not given
 - document: `doc` can be `{lang: markdown}`, and a page can hold one `<script type="text/markdown" class="lotion-doc"
   lang="…">` per language ( `id="lotion-doc"` still works ). `player.doc` is the current language's,
   `player.docs` all of them.
 - render protocol: `window.LANG`, `window.LANGS`, `window.DOCS`; `window.DOC` follows the current language. The
   block loader exposes `lang` / `langs` from a block's interface.
 - cli: `--lang xx` renders in a language ( `video` / `captions` then write only its captions ); `--lang all` renders
   every language into `out.<lang>.<ext>`.


## v0.7.0

 - player: `cover` option, the title frame. Before playback starts, and whenever the player is paused at 0, the stage
   shows the frame at `cover` while the time stays 0; playing draws from 0. Opening on a title screen used to mean
   `start: <t>`, which moved the playback time itself. `start` keeps its meaning ( open mid-way ). Not used in
   `?render`.


## v0.6.0

 - document ( experimental ): a work can carry a Markdown document describing it, for search, review, translation and
   agents. `spec/document.md` fixes where it lives ( player option `doc`, an embedded
   `<script type="text/markdown" id="lotion-doc">`, or `index.md` ), npm style refs for things it uses
   ( `@plotdb/lotitor@0.0.1:style/p-sumi-e` ), optional front matter ( `kind` covers linear, loop, infinite and
   interactive works; extensions go in `ext` keyed by package ), and that readers ignore what they do not know.
   `player.doc`, `lotion.doc.draft()`, `lotion doc <src> <out.md>`; render protocol: `window.DOC`, `window.CHAPTERS`.
   The spec ships in the package.


## v0.5.0

 - player: captions. `captions: [[t0, t1, text, meta?], ...]` or `{lang: [...]}`, drawn outside the stage in a
   bottom safe area, styled by css variables; readers turn them on / off with the `CC` button, the `c` key or
   `showCaptions(on)`; `captionsBurned: true` starts them off for scenes that already show the narration.
   Not drawn in `?render` unless `burnCaptions` ( or `?render&captions` ).
 - player: events `on` / `off` ( `time`, `chapter`, `caption`, `captions` ) and state `chapter`, `caption`,
   `captionsOn`, `captionLang`
 - chapters may carry a third element, `meta` ( such as `{description, thumb}` ), passed through in `player.chapter`
 - `lotion.vtt.parse` / `stringify`: WebVTT to and from the caption format
 - cli: `lotion video` writes captions as `.vtt` next to the mp4 ( shifted by `--from` ); `lotion captions` exports
   them alone. render protocol: `window.CAPTIONS`


## v0.4.2

 - animate, size: `clip-path: inset()` ( reveals ) becomes one svg clipPath whose rect moves by smil, instead of one
   appearance per inset ( lotitor's sumi-ink trial: html variants 68 to 35 )


## v0.4.1

 - bug fix:
   - vector / animate: box-shadow and text-shadow are reordered to "offsets blur spread color", since computed style
     puts the color first and satori then drew a broken path, so shadows were missing


## v0.4.0

 - features:
   - `lotion.animate(opt)` / `player.animate(opt)` ( experimental, in `vector.js` ): convert a whole animation into one
     animated svg. each element becomes a `<g>` nested as in the dom; its motion ( position and transform as a matrix,
     opacity, blur ) is sampled per frame and written as css keyframes, simplified to the points linear interpolation
     needs; each distinct appearance is drawn once by satori and switched by visibility. inline svg is walked
     natively: groups animate, leaves keep their markup with numeric attributes as smil `<animate>`, definitions are
     written once, and text uses fonts embedded once. `mix-blend-mode` now works at any depth.
   - demo: the `/vector/` page converts the whole animation and plays the animated svg
   - animate, size: numeric tracks are written once per element instead of once per appearance ( positions of svg
     leaves join the group matrix, inheritable values such as `stroke-dashoffset` animate on the group );
     css gradient masks moved by `mask-position` / `mask-size` ( wipes ) become one svg mask with a moving rect, so
     the content is drawn once; paths drawn progressively ( each `d` a prefix of a longer one ) become the full path
     revealed by a dash animation. the code-only sumi-ink trial drops from 3.2 MB to 1.5 MB.
 - tweaks:
   - vector: inline svg keeps a content-based placeholder `src` until fonts are ready


## v0.3.0

 - features:
   - `player.encode(opt)` / `lotion.encode(opt)`: render to mp4 in the browser ( snapdom capture, WebCodecs encode via
     mediabunny ), both libraries loaded on demand by dynamic `import()`; urls configurable in `lotion.libs`
   - demo: export button
   - `dist/vector.js` ( experimental ): `lotion.vector(el)` / `player.vector(t)` convert the current frame to a vector svg
     with satori. layout is taken from the browser and each element becomes an absolutely positioned node; web fonts
     are collected from `@font-face` by the characters in use, woff2 decompressed, subset with HarfBuzz and variable
     fonts pinned to the used weight. root-level `mix-blend-mode` is composed as svg layers; inline svg is embedded
     with its computed styles, referenced external defs and fonts.
   - `lotion.lib(name)`: load an on-demand dependency listed in `lotion.libs`
   - demo: `/vector/` compares the player with its converted svg side by side; the block demo loads `vector.min.js`


## v0.2.1

 - features:
   - cli: `video --workers N` renders with N browsers in parallel, splitting frames into contiguous ranges and joining
     the encoded parts without re-encoding. each part first renders the 3 preceding frames and discards them, since a
     freshly opened page that jumps straight to a frame rasterizes its first frames slightly differently; with this the
     output matches a single worker frame for frame. about 2.7x faster with 4 workers on an 8-core ( 4 performance ) mac.


## v0.2.0

 - breaking:
   - remove audio generators ( `audio/`, `lotion bgm | sfx | mix | beats` ); the commands now only print a notice.
     they moved to the authoring toolkit `@plotdb/lotitor` ( not public yet )
   - move `prompt/explainer.md` and `prompt/ui-loop.md` to `@plotdb/lotitor`
 - features:
   - `prompt/lotion.md`: how to write a lotion animation, independent of form and style
     ( split from `prompt/explainer.md` )
 - tweaks:
   - cli: when `playwright` is missing, print how to install it instead of a node stack trace


## v0.1.0

 - features:
   - player: show a loading screen until `start()` ( `loading` option: `true` / custom html / `false` );
     the stage is hidden, the control bar disabled, and `seek` / `play` ignored meanwhile
   - player: `player.ready`, a promise resolved by `start()`
   - block loader: wait for the interface's `ready` before exposing the render protocol
 - tweaks:
   - player: under `?render`, expose `window.seek` / `window.DURATION` at `start()` instead of construction,
     so the cli never renders a scene still being prepared
   - demo: simulate asynchronous preparation ( `?loading=<ms>`, default 1500 ) to show the loading screen
   - cli: locate `audio/` both next to `cli.js` ( published by `fedep publish`, dist flattened ) and one level up
     ( in the repo ), so audio commands work in either layout
 - docs:
   - document the loading behavior in README and `prompt/explainer.md`


## v0.0.1

 - init release
   - runtime: spring, track, vis, bump, typing, color and DOM helpers
   - runtime: player with timeline, chapters, keyboard control, fullscreen and render protocol
   - block player: `@plotdb/block` runtime bundled with a loader, supporting registry and packed modes
   - cli: `frames`, `sheet`, `video` ( optional motion blur ), `cues` and `bundle`
   - audio: `bgm` ( bassline synthesizer ), `beats`, `sfx` and `mix`
   - prompts: `ui-loop.md` and `explainer.md`
   - demo pages in `web/`
