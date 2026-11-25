# Changelog

Each version, newest first. A version in RQ MOD's package is named in RQ MOD's own CHANGELOG.

## 1.0.2 (not released)

- The release zip carries cJSON's MIT notice (`licenses/cJSON/LICENSE`, from the top of Rance
  Browser's `src/core/cJSON.c`, which `rance_core` builds in); before, only CREDITS.md named cJSON.
- Built with MSYS2's UCRT64 since 1.0.1, which did not say so: the exe uses Windows' Universal C
  Runtime (`ucrtbase.dll`), which Windows 10 and 11 have (Windows 7 and 8.1 with Microsoft's update
  for it).
- Built on Rance Browser 1.5.0 (not released; its 3D, which the editor leaves out, is what changed).

## 1.0.1 (2026-11-22)

The world map's tag on Rance Browser's Flash player.

- The world map's place tag is played by Rance Browser 1.1.0's Flash player, the one its Flash tab
  plays a file with: at the game's 30 frames a second (the editor played it at the file's own 24,
  slower than the game), drawn with OpenGL as RQ MOD's engine draws a Flash file (its colour changes
  and blend modes too), and refused when the game would not play the file. The editor's own small
  player is gone: `src/flash.c` only puts the player's frame on the stage.
- Play from here's mixer is Rance Browser's (`rance_core`, where it moved), and `--mixer-check` also
  plays a Flash file's sound from memory, twice at once.
- Built on Rance Browser 1.3.0 without its 3D view (the browser's option `3d=disabled`): the 3D view
  is a library apart that the editor does not take, so its build fetches no cglm.

## 1.0.0 (2026-11-20)

The first release: in RQ MOD's package since 2.62.1 (`rq-scene-editor.exe` in the game's
`xsystem4` folder, beside `xsystem4.exe`), and as a zip of its own.

RQ Scene Editor writes RQ MOD's scene files for Rance Quest Magnum without Lua and without typing
JSON. It lists a mod's scenes and shows each one's steps with their branches; each kind of step has
fields of its own; the stage shows the selected step as the game draws it, from the game's own
pictures and font, and plays its motion; faces, pictures, music and sounds are picked by their look
and their name; conditions are built from lists; RQ MOD's own checker runs on the file as it is
typed, beside the editor's warnings for what the game's message box cannot show; and **Play** plays
the file in the running game, with the step the game plays lit in the list. Versions 0.1.0 to 0.9.0
below were built and tried on the way; none of them was released.

- `--check --strict` also exits 1 when RQ MOD would not play a file (a problem, or a file it cannot
  read), for a mod's own checks before its release.
- `--check --dir` on a mod's folder takes the files the window lists, so its `mod.json` is no longer
  checked as a scene file.
- An icon of its own, on the exe in Explorer, on the window and in the taskbar
  (`res/rq-scene-editor.png`, made into `res/rq-scene-editor.ico`).
- ▶ and Play from here make the game's sounds as a line's letters come in: each face's pair from
  the game's own table (a picture of the mod's gets the game's default pair, as in the game), in
  turn and no closer than the table's wait, only inside quotes, none for narration, a page shown
  at once or the letters a click shows whole. `--do printbeeps` prints them.
- The "+" at a hovered step's foot adds a step after it again: the click was lost between the
  press and the release, as the row stopped counting as hovered once the button was held.
- `--help` names the bottom panel's Find, the keys and the values' types among the `--do` actions.
- Built inside RQ MOD, the editor takes the engine's own scene checker and Rance Browser's readers,
  so the editor and the game check a file with the same file.

## 0.9.0 (not released)

Find, keys for Play, values with a type, and the game started again.

- **Find.** A third tab in the bottom panel looks for a text in every line, name plate, choice row,
  comment and value of the mod's scene files, the open one as it is typed. Each hit shows its file,
  its place and its field, with the text marked; a click opens the file there (a cast entry's name
  plate opens the cast). Enter goes to the next hit, **Match case** tells capitals apart, Ctrl+F
  opens it.
- **Keys for Play:** F5 plays the file in the game, F6 plays it from the selected step and
  Shift+F5 stops it, as the top bar's buttons do (their tips name the keys).
- **A type for each value for Play:** Text, Number, true or false, or none (Play sends nothing).
  A text that the game would read as a number, as true or false, or a text in single quotes goes
  in single quotes (`n='5'`), so the game gets the text; RQ MOD reads them so since 2.62.1, and
  with an older one Play says why it cannot send such a text. A number that is not one is marked
  in its field and not sent.
- **The game started again** while the editor watches is known by its process, and the editor asks
  it again for its version, its mods and the mod's functions. It used to keep the first game's
  version until a question failed.
- **The pipe.** The editor waits up to 5 s for a game busy with another program, and tries again for
  a moment when the game is between two programs, instead of saying it is not running.
- The game's folder shows one way in the status line and in the pill's tip, with back slashes; a
  folder the game names in the ANSI code page shows in its own letters.
- **For checks and agents,** `--do search=TEXT`, `findcase=on|off`, `printfound`, `foundgo=N`,
  `printsel`, `panel=find`, `key=F5|F6|shift+F5|ctrl+F`, `gamewait=version=X`, and
  `value=NAME:TYPE=VALUE` (`text`, `number`, `true`, `false`, `none`); `printvalues` gives each
  value's type and what Play sends.

## 0.8.0 (not released)

Play in the game: the file played in the running game, values for its `{name}`s, the mod's
functions.

- **Play, From here, Stop.** With the game running RQ MOD, the top bar's **▶ Play** saves the file
  and the game plays it from its first step; **▶ From here** plays it from the selected step (a
  row: its choice); **■ Stop** ends it at its next step, after the click it waits for. The editor
  speaks RQ MOD's pipe as `rqmod-ctl` does (`playscene`, `playscene status`, `playscene stop`,
  `scenefunctions`, `mods`), on a thread of its own, a little every few seconds, and waits its turn
  when another program has the pipe.
- **The step the game plays** is lit in the list as the scene goes on (a folded branch opens, the
  list follows it), and a pill beside the buttons says what the game does: not running, RQ MOD's
  version, the mod not loaded or loaded from another folder, a scene waiting to start or playing
  at a step (a click selects it), stopping, paused. Play says why it cannot play when it cannot.
- **Values for Play.** Cast and file lists each `{name}` of the file with the value Play gives it
  (sent with the file, as the mod's `vars` would be) and the choice or call that sets it in the
  scene. The values are kept per mod and file; the stage shows them in the lines, the name plates
  and the menu's rows, as the game fills them (`{{` and `}}` as braces), and says under it which
  ones the step uses. A `{name}` given a value is no longer warned of.
- **The mod's functions.** With the game running the mod from this folder, the editor asks it
  which functions the mod names for its scene files, and RQ MOD's checker gets them: a call to
  another is a problem, as in the game. Cast and file lists the file's calls with each one's place
  and whether the mod names it.
- **What the game refuses** when Play sends a file (a mod's own id that is not there, say) is
  listed in Problems with "(the game)" until the file changes.
- **For checks and agents,** `--do game`, `pipe=NAME`, `gameplay`, `gamefrom`, `gamestop`,
  `gamewait=STATE[:SECS]` (an action that waits for the game, done again each frame),
  `printgame`, `value=NAME=TEXT` and `printvalues`. A shot asks the game nothing unless one of
  them does.

## 0.7.0 (not released)

Problems: RQ MOD's own checker in the editor, the game's message box, the game's log.

- **RQ MOD's checker runs in the editor.** The editor runs RQ MOD's own scene checker, the Lua file
  the game runs before it plays a scene file, in a Lua 5.4 of its own, on the file as it is typed.
  So the editor and the game do not disagree: a problem here is one the game gives, in its words,
  and a file with none is one the game plays. The game's names of quests, characters and items
  come from RQ MOD's names; a picture is looked for in the mod's folder. The mod's functions and a
  mod's own ids need the game running and are not checked yet.
- **The game's message box.** Warnings of the editor's own: a letter the game's font does not have
  (the game cannot show it), a page of more lines than the box shows (the rest is cut off) and a
  `{name}` that no step sets with a choice's or a call's `into` (the game shows it as written
  unless the mod gives it), in a line, a name plate or a row's text and comment.
- **The Problems panel** at the bottom lists them, unfolded when a problem comes; a click goes to
  the step, the row or the cast entry. The list marks a step with its first problem under it and a
  mark at its left, a row with its problem as its hint, a cast entry in the problem's colour; the
  fields list the place's problems under their heading. The scenes list gives each file's problems
  or warnings in place of its line count. The tab row says whether RQ MOD plays the file.
- **The game's log.** A second tab shows the lines the game writes in `logs\rqmod.log` for the open
  mod, read as they come (a new log when the game starts again); **Every line** shows the others
  too. A line naming a place of the mod's scene files opens that file at that step.
- **`--check`** gives each file's `problems` and `warnings` and the number of files RQ MOD does not
  play; with `--game` it checks the game's names, also with `--dir`, and it finds the mod's folder
  for the pictures (the nearest folder above with a `mod.json`).
- **For checks and agents,** `--do panel=problems|log|logall`, `printproblems`, `goproblem=N`,
  `logfile=PATH`, `printlog` and `loglink=N`. `--selftest` tries the checker's places and the
  editor's warnings, and a failed run keeps the lines before it.
- The face of a line whose speaker is not in the cast no longer stops the window (a drawing call
  with its last two values in the old order).

## 0.6.0 (not released)

Branches: a choice's rows, conditions built from checks, labels and go-tos.

- **A choice's rows have fields of their own.** A row is selected in the list like a step (or with
  › in the choice's fields): its text and comment, **Shown if**, **Does** (goes on after the
  choice, its own steps, a go-to to a label, or an end with its value: clear, fail, abandon or
  escape), its colour and its sound (with Pick... and ▶). A row that is only a text stays a text
  in the file until something else is given to it, and goes back to one when the rest is taken
  away. Up, Down, Copy and Delete work on the selected row, a choice keeping one row at least;
  **+ Add step** on a row puts the step into its own steps, or after the choice when the row ends
  or goes to a label. The list shows each row's condition in words and where it goes.
- **The condition builder.** An `if` and a row's **Shown if** are a list of checks, each picked
  from a list: a flag set, a variable (is, is not set, at least, at most, from ... to), the mod's
  function with its values, a quest cleared, a character recruited or in the party, an item owned,
  the gold, a chance. **Not** turns a check around; **+ Check** and **+ Group** add to a group,
  and a group is All of, Any of, Not all of or None of. A group left with one check gives way to
  that check, and an `if` keeps one check at least. Flags, variables and functions offer the names
  the file already uses; quests, characters (with their faces) and items come from RQ MOD's names
  by name or number, and a mod's own id is typed. A check the builder does not show stays as its
  JSON. In a narrow row the value goes on the line under the check's kind. The list writes an `if`
  in words ("If 50% chance", "If not flag mymod:met").
- **Labels and go-tos.** A go-to picks one of the file's labels, each with its place; a go-to whose
  label the file does not have is red in the list and in its fields. Renaming a label moves the
  go-tos that lead to it, when no other label had that name; a name another label has is refused.
- **The stage** draws the selected row under the cursor (the game's own hover picture) and marks a
  row with a condition "if".
- **For checks and agents,** `--do cond=OP:PATH[:ARG]`, `does=...`, `label=NAME` and `printfile`;
  `select=` and `printstep` take a row's place (`steps[2].choice[1]`). `--selftest` tries the
  builder's changes.

## 0.5.0 (not released)

Pickers: the game's pictures, music and sounds by their look and their names.

- **Pick... beside every picture.** A window of the game's own pictures, in tabs as a scene uses
  them: the faces and the standing pictures by character (RQ MOD's names; the faces also by the
  game's own name plates), the backgrounds (the wallpapers among them, from 5500), the small scene
  CGs, the scene CGs, the game's other CGs by hundreds, and the pictures in the mod's own folder by
  folder. A search by number or name, a larger picture under the mouse, and the pick shown at the
  bottom with what it writes where; a double click or **Use** writes it, one step to undo. It opens
  on the value the field holds.
- **Faces and the cast.** For a line's speaker the file's cast shows above the faces; a face the
  cast has writes the cast's name, and **Add to the cast as...** puts another face into the cast
  with a name and writes that name. A cast entry's face has a Pick... of its own.
- **The scene CGs** (the game's event pictures, its adult scenes among them) show only when asked,
  once a session; the picker never opens on them.
- **Tracks and sounds** in a list, the tracks with their names, each with ▶ to hear it before
  picking it; a track that does not loop says so. The window's title says which: a track or a
  sound.
- A GIF or a moving WebP in the mod's folder shows its kind in the picker: the game moves it, the
  editor does not draw it.
- **For checks and agents,** `--do picker[=KEY]` opens a picker and `find`, `ptab`, `group`,
  `tile`, `showscene`, `use` and `addcast` drive it; `printstep` prints the step and the cast as
  JSON; `mouse=X,Y`, `mdown` and `mup` reach the window as a mouse does. A shot waits a few frames
  after its last actions, so a tab or a scroll they set shows.

## 0.4.0 (not released)

The stage moves: a step's motion, and the scene played on from a step, without the game.

- **▶ plays a step.** On the stage, ▶ plays the selected step's motion from the stage before it:
  - the game's transitions, as RQ MOD's engine draws them (its shaders, and the effects it draws in
    C written again as shaders); an effect it does not draw plays as its crossfade through a blur,
    27 shakes the screen, and 0 or no time shows the new screen at once;
  - a background sliding out and in (`background_in`, `background_out`) with the game's jingle;
  - a picture set's effects: the crossfade, 1 (the screen cleared, then waves for a second), 7001
    and 7002 (the game's shape shrinking over the screen, then a crossfade), with the jingle;
  - shakes of the screen, the face and the portrait in the game's modes, the flash, black and
    white;
  - the letters coming in one after another at the text speed (`speed`, or the player's), each
    fading in, and the click mark turning;
  - the world map: the game's map, its jingle, the place's tag (the game's Flash file, playing) and
    the place's name.
- **Play from here.** The scene plays on from the selected step: a click or Space shows the rest of
  a page, then the next; a choice waits for a click on its menu and goes on with that row; an `if`
  asks which way it goes; `goto` and labels are followed and `end` ends it; the music changes as
  the game's music command changes it (at once, or the old track falling while the new one rises),
  starting with the track the steps before put on; sounds and jingles play several at once. A
  mod's function and the event flags are passed by and named under the stage. The step playing is
  marked in the list. Escape or Stop ends it.
- **Effects, shakes and places by name.** Beside an effect's number, the engine's list of effects
  in words (a picture set's own three); beside a shake's mode, what it does ("Up and down, 20
  pixels, 0.1 s"); the world map's step picks one of the game's 40 places by name, or a point of
  the mod's own with its name. A row hovered in an effect's or a shake's list plays the step with
  it on the stage, over and over.
- **For checks and agents,** `--do` drives the stage (`play`, `playon`, `clock=MS`, `click`,
  `pick=ROW`, `answer=then|else`, `preview=EFFECT`, `print`), and `frame` lets a run go through a
  scene between frames; `--mixer-check` checks the sounds' mixing without a sound device.

## 0.3.0 (not released)

The stage as the game draws it, from the game's own pictures.

- **The game's screen.** The stage is no longer a sketch. It draws the screen from the game's own
  pictures, at the game's places and in the game's order:
  - the wallpaper, the scene CG, the background in its frame, the small picture and the portrait;
    `cg`, `black`, `white` and `clear` empty the layers as the game does, and `set` puts the game's
    mask picture under its layers;
  - the game's message box for each kind of line, with the say, think and narrate frames, the wide
    frames of a `page` line (three lines, no face) and the stage directions' frame with its edge;
  - the face in its frame, the name plate in the game's bold yellow, shrunk to fit as the game
    shrinks it, the AUTO, SKIP and CONFIG buttons and the click mark;
  - the page in the game's font and colours, at the game's place and line height, an opening quote
    hanging left of the lines, and an apostrophe drawn as the game's box draws it (’);
  - a choice's menu in the game's look, at its place, with its buttons and separators, over an empty
    box.

  Measured against shots of the game, the text falls within a pixel or two of where the game puts
  it. Motion (effects, slides, shakes) does not show yet.
- **Name plates from the game.** A face's plate shows the name the game gives that face, read from
  the game's own code, so a face the game shows without a plate has none here either. Without the
  game's code, the first word of the character's name stands in.
- **The line limit per box.** A page's line count, in its field and on the stage, is checked
  against the box its line uses: 4 lines, or 3 in the wide frames of a `page` line.
- **For checks and agents,** `--do stage` draws the stage alone over the whole window; at
  `--size 1024x768 --scale 1` it is the game's screen pixel for pixel.

## 0.2.0 (not released)

Each kind of step with fields of its own, and a sketch of the stage.

- **Fields for every kind.** The selected step is edited in fields made for its kind; its JSON
  stays under them, folded, for what the fields do not cover yet:
  - a line (`say`, `think`, `narrate`): who speaks, picked from the cast with their faces, a face
    by its CG number or a picture in the mod's folder; each page in a text box that wraps, with its
    line count, red past the box's 4 lines; pages added and removed;
  - a picture (`background`, `portrait`, `cg` and the others): a CG number or a file of the mod,
    with a small picture beside the field and what it is; the effect and its time, with the
    game's default shown in the empty field;
  - `set` with its five layers; `music` with its fade; `sound` and `jingle`, with a Play button and
    a warning for a number the game does not have;
  - a choice's rows, its comment and its place on the screen; a condition as JSON on one line;
    `else` added or removed; a label (a name given twice is marked); `goto` with the file's labels
    to pick from; `end` with its value and buttons for the game's quest results; `flag`, `unflag`,
    `call`, `cmd` and a note.
- **Typing shows at once.** The list and the stage follow a field as it is typed, and one undo
  takes back what was typed in a field, not each letter. Save, undo and redo first close what is
  being typed.
- **A sketch of the stage.** Above the fields, the scene as it stands at the selected step: the
  background and the pictures each step before it has set, the message box with the speaker's face
  and name, and the page in the game's own font, broken into lines where the game breaks it (a
  page longer than the box shows its 5th line in red). A choice shows its menu. Play, in a later
  version, shows the truth; this is a sketch.
- **The list shows more.** A line shows the speaker's face, their name and its first page, with a
  mark for each further page; a picture step a small copy of its picture; `music`, `sound` and
  `jingle` a Play button and the track's name.
- **Moving steps by dragging** them in the list, also into a branch (`then`, `else`, a choice's
  rows) or out of one; a step is never moved into its own branches. A **+** between two rows adds
  a step there.
- **The cast** in the Cast and file tab: each entry with its face, its name plate and the lines
  that use it. An entry is added, renamed (its lines follow) and removed while no line uses it.
  **Plays once** gives the file its `once` flag (`<mod>:<file>-seen`, which can be renamed). The faces are named from RQ MOD's names for the
  game's pictures, an expression under its character.
- **Music and sounds** play from the game's own files.
- **For checks and agents,** `--do` gained `page=N`, `json`, `cast=NAME`, `castadd` and
  `move=FROM|LIST|INDEX`.

## 0.1.0 (not released)

The editor's skeleton: the window, the files, and writing them back.

- **The window.** A top bar (the mod, the file, Save, Undo, Redo, the look), the mod's scene files
  and the file's labels on the left, the steps in the middle, the selected step on the right, and
  the file's problems and a status line at the bottom. Two looks, Copandon (dark, the default) and
  Parchment (light), switched in the top bar and remembered.
- **The game and its mods.** The game folder is found from where the program sits, or asked for
  once and remembered; a folder that is not Rance Quest Magnum's is refused. The mods are the
  folders in the game's `mods` folder with a `mod.json`; a mod's folder elsewhere opens by hand.
- **The scene files.** Every `.json` under the mod's `scenes` folder, and any other `.json` in the
  mod's folder that is a scene file, with its line count or why it cannot be read. New scene writes
  `scenes/<name>.json` with `$schema`, `format` and no steps.
- **Reading as RQ MOD reads.** A byte-order mark skipped, at most 4 MB, no zero byte, no field
  twice in one object, at most 200 levels deep, and the loader's own messages ("not valid JSON at
  line 2, column 1"). A file in a newer format opens read-only.
- **The steps.** Each step summed up in a sentence, with a coloured tag for its kind, and the steps
  under it (`then`, `else`, a choice's rows) as a tree that folds. Add a step of any of the 35
  kinds, copy, move up and down, delete; a step is edited as its JSON, and JSON that does not read
  is not applied. Double-click a `goto` to reach its label.
- **One layout.** Every file is written in the editor's layout, so that a change moves only its own
  lines. A file laid out another way keeps its values and is rewritten after one notice.
- **Undo and redo**, 300 changes deep, each one selecting the step it changed. A file changed on
  disk is read again, or, with unsaved changes, the editor asks which to keep. Saving writes a new
  file and moves it over the old one.
- **For checks and agents:** `--check` (the round trip on a folder or a game's mods), `--format`,
  `--shot` with `--do` (the window's buttons pressed before the shot) and `--selftest`. These runs
  print a failure and exit 3 instead of opening a dialog.
