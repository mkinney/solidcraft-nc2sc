# Changelog

Each release has a section `## [x.y.z]`; the release workflow publishes that section as the
release notes and refuses a tag without one.

## [Unreleased]

## [0.3.1] - 2026-12-30

**Please update if your programs use G51 (scaling) on FANUC, Haas or Centroid**

0.3.0 can pass a program that goes on after a scaling from a place that is not known. It gives only a
warning, on the first move after the `G50`, and no error. If you opened such a program with 0.3.0 to
check it, open it again.

An example for FANUC and Haas:

```gcode
G51 X0. Y0. Z0. P2.
G0 X1. Y1. Z5.
G50
G0 X2. Y3.
G91 G28 Z0.
```

At the `G50` the tool is at Z10, but the program wrote Z5. We found no source that says from which of
the two the control goes on. So the last line may go to another place than the simulated one. It is an
error now ([nc2sc#117](https://github.com/mkinney/nc2sc/issues/117),
[the rule](https://github.com/mkinney/nc2sc/blob/main/docs/decisions/117-axis-open-after-scaling.md)).

**Which programs get an error now**

Those where a scaling moved an axis, `G50` ended it, the next moves leave that axis out, and then,
before a G90 move names it, comes one of these:

- the axis in G91, such as `G91 G28 Z0.` or `G91 G1 Z-1.`;
- an arc in a plane with that axis;
- a drilling cycle, when the axis is Z;
- a `G51` or `G68` that gives no centre for that axis, such as `G51 X0. Y0. P2.` on Haas.

On Centroid this holds for a mirror too, because it is a `G51` with a negative I or J. A `G28` with no
axis does not make the axis known.

**The repair is one line** before the line with the error: a G90 move that names the axis, with your
own safe value, for example for Z:

```gcode
G90 G0 Z20.
```

If the lines after it need G91, write `G91` again. A program that already has such a move passes as
before.

**What is the same as in 0.3.0**

- It needs SolidCraft 0.77.0 or later.
- The controls, and what is not checked: see the
  [notes of 0.3.0](https://github.com/mkinney/solidcraft-nc2sc/releases/tag/v0.3.0).

**Known gap**

After a rotation or a mirror ends (`G69`, `G50.1`, `G100` on Haas), and after a scaling starts, when the
first move leaves an axis out, there is still only a warning. After these, name X, Y and Z in a G90 move
([nc2sc#238](https://github.com/mkinney/nc2sc/issues/238)).

It is not a safety check: a program with no finding can still be wrong. Check every program with the
control's own graphics and an air cut.

## [0.3.0] - 2026-12-30

**Please update: 0.2.0 can pass these wrong programs**

The report of 0.2.0 has no error for the six kinds of wrong program below: for the first three it
has no message at all, for the last three only a warning. If you opened such a program with 0.2.0 to
check it, open it again.

1. A cut at a height that the tool length offset may not give, such as a tool that cuts with no G43
   of its own after a tool change. Now an error or a warning, by the control and the case
   ([all cases](https://github.com/mkinney/nc2sc/blob/main/docs/usage.md#feed-and-tool-length),
   [nc2sc#154](https://github.com/mkinney/nc2sc/issues/154),
   [nc2sc#216](https://github.com/mkinney/nc2sc/issues/216)).
2. Words after a `;`, such as `G1 Z-1. F100. ; GOTO 10` or `X5. ; G0 Z5.`: 0.2.0 left them out. On
   FANUC and Haas, where a `;` starts no comment, this is now an error. On Mach3, Mach4, Mazak and
   Grbl, where we found no manual page that says it does, it is now a warning
   ([nc2sc#204](https://github.com/mkinney/nc2sc/issues/204)).
3. An S below zero in a line that cuts nothing: now an error on LinuxCNC, PathPilot and Haas, a
   warning on the others ([nc2sc#160](https://github.com/mkinney/nc2sc/issues/160)).
4. A comment with no closing bracket on FANUC: the control skips the next lines up to a `)`, but
   0.2.0 ran them, with a warning only. Now an error
   ([nc2sc#204](https://github.com/mkinney/nc2sc/issues/204)).
5. A variable that a call with `/` sets (`/M98 P50`), used later in a line without `/`: with the
   block delete switch on, it has another value. 0.2.0 gave only the warning that each block with
   `/` gets. Now an error ([nc2sc#160](https://github.com/mkinney/nc2sc/issues/160)).
6. On Haas, a lead-in move of G41 or G42 with G0: one Haas manual takes G0 there, another names G1
   only. 0.2.0 gave a warning. Now an error: use G1
   ([nc2sc#108](https://github.com/mkinney/nc2sc/issues/108)).

No simulator replaces the control's own graphics and an air cut.

**A right program can now get an error:** on FANUC and Haas a note after a `;` with a letter and a
number, such as `; tool T8`, is read as words. Put the note in round brackets.

**What else is new**

- It needs SolidCraft 0.77.0 or later, the newest stable release when this version was made, and is
  tested with it. With an older SolidCraft, update SolidCraft first.
- Programs of up to 1,000,000 moves open. Before, a program was cut short after 250,000, with an
  error. The other limits are the same, 16 MiB of text among them
  ([nc2sc#221](https://github.com/mkinney/nc2sc/issues/221)).
- New on FANUC and Haas: IF, WHILE and GOTO are followed, so a program that steps down in a loop can
  be checked. Only the lines that the run comes to are checked, and the report says so. Functions
  such as SIN, SQRT, ATAN and FIX are worked out, and G65 calls with values are run, on Centroid too,
  when the macro is in the same program. Before, each of these was an error
  ([nc2sc#202](https://github.com/mkinney/nc2sc/issues/202),
  [nc2sc#205](https://github.com/mkinney/nc2sc/issues/205),
  [nc2sc#10](https://github.com/mkinney/nc2sc/issues/10)).
- Refused on purpose: an M code that nc2sc does not know; two M codes on one line, such as
  `T1 M6 M3`, for Haas, Centroid and Mach4, whose manuals allow one; IF, WHILE, GOTO and functions on
  the other controls; G65 on the controls but FANUC, Haas and Centroid; system variables; a variable
  that has no value yet; and each variable on Grbl, grblHAL, Mach3, Mach4 and Mazak.
- An A axis is refused in the plugin: a bar in an indexed A axis is checked on the command line only.
- Clamps, a vise and the travel of the machine are not checked in the plugin.
- Laser, waterjet and wire EDM programs are not for this plugin: it opens 3-axis milling programs only.
- It asks for no permission. It is not a safety check: a program with no finding can still be wrong.

**Known gaps**

- On Haas a lead-out with G0 (`G40 G0 X...`) gives no message. The lead-in with G0 is an error now;
  the newer Haas manual asks for G01 at the lead-out too. Use G1 for both
  ([nc2sc#235](https://github.com/mkinney/nc2sc/issues/235)).
- After a scaling, a rotation or a mirror ends, an axis that the next move leaves out can stand in
  another place than we think, and there is only a warning
  ([nc2sc#117](https://github.com/mkinney/nc2sc/issues/117),
  [nc2sc#238](https://github.com/mkinney/nc2sc/issues/238)).
- A call with `/` is checked for the variables that it sets, not for what else it changes with the
  switch on, such as the position or the tool. The warning for blocks with `/` stands for it.
- With IF, WHILE and GOTO one way through the program is checked: that of the values that the program
  sets.
- On FANUC and Haas a note after a `;` with no number in it is only a warning, and the control may
  stop there. On Mach3, Mach4, Mazak and Grbl a move lost after a `;` is only a warning.
- A rapid that is not straight is looked at with the same rate on each axis; a machine with other
  rates takes another way. The rapids of G28, G30 and G53 are looked at along the straight line only.
- For Okuma and SINUMERIK a program with no M2 or M30 gives no message, and for SINUMERIK a program
  with no G90 gives none either. For LinuxCNC, PathPilot, FANUC, Haas and Centroid a program that ends
  with `%` and has no M2 or M30 gives no message.

## [0.2.0] - 2026-12-24

**Please update: 0.1.0 can miss the mistake that crashes the machine**

The report of 0.1.0 has no error for the eight kinds of wrong program below on many controls, and in
most cases no message at all. If you opened a program with 0.1.0 to check it, open it again.

1. A drilling cycle that starts below its R level: on FANUC and Haas the tool goes to the hole at
   rapid before it goes up, through the part ([nc2sc#166](https://github.com/mkinney/nc2sc/issues/166)).
2. `G53 Z0` in G91: the tool may not go up to machine zero, and the next rapid goes through the part
   ([nc2sc#167](https://github.com/mkinney/nc2sc/issues/167)).
3. A rapid in two axes: on many machines it is not a straight line, so the tool can hit the part
   beside that line ([nc2sc#168](https://github.com/mkinney/nc2sc/issues/168)).
4. A cut before the program gives the tool a Z, such as right after a tool change: 0.1.0 left the cut
   out, and the machine makes it at the height where the tool is
   ([nc2sc#169](https://github.com/mkinney/nc2sc/issues/169)).
5. An M code that jumps or moves something, such as M96 on Haas, and words that nothing in their line
   uses: 0.1.0 passed over them ([nc2sc#170](https://github.com/mkinney/nc2sc/issues/170)).
6. A program that does not give G90 or G17: the control takes the mode that is in force, which can be
   another one ([nc2sc#171](https://github.com/mkinney/nc2sc/issues/171)).
7. An arc whose start and end are not at the same distance from its centre, on FANUC, Haas and
   Centroid: the control may stop, or cut another curve
   ([nc2sc#172](https://github.com/mkinney/nc2sc/issues/172)).
8. Text that a control can read in another way: `X1E1`, a comment with no closing bracket, a Ctrl-Z,
   or a program with no M2, M30 or closing `%` ([nc2sc#173](https://github.com/mkinney/nc2sc/issues/173)).

Now each of them is an error or a warning in the report, except in the cases that
"Known gaps" below names. No simulator replaces the control's own graphics and an air cut.

**A right program can now get an error:** nc2sc does not know an M code that the builder of your
machine added. On FANUC that is most M codes, such as M10 or M48. Look the code up in the manual of
your machine:

- It moves nothing, does not jump or call a program, and changes nothing for what comes after it, such
  as a code for a chip conveyor: open a copy of the program without that code. The report is then for
  the copy. Do not change the program for the machine.
- Any other code, or you are not sure: nc2sc cannot check what comes after it, and a copy without the
  code does not help. A mirror image, for example, moves nothing itself, but the cuts after it are on
  the other side: the report of the copy can have no error, and the machine cuts something else. The
  same is true for a code that changes an offset or the spindle.

Thanks for the independent audit that found these.

**What else is new**

- New: a long program (we test up to 250,000 moves) opens in SolidCraft 0.68 and later too. If it is
  very long, the design shows a coarser part and fewer points of the path, and the report says so. The
  checks still use every move.
- New: macro variables with `+ - * /` and brackets are run (`#1=[#2+1.5]`, `G1 X#1`) for LinuxCNC,
  PathPilot, FANUC, Haas and Centroid. Before, each such line was an error.
- Found now too: a cut with no feed (no F, or F0), and a cut after the tool length offset is cancelled. Each
  is an error or a warning, by what the control's manual says. A length offset with another number than
  the tool (`T1` with `G43 H2`) is a note.
- Found now: one P that two codes of a line can take, and an H, a P of G30 or a number of turns that is
  not a whole number.
- Fixed: in drilling cycles in G91 on LinuxCNC and PathPilot, R is counted from where the tool is. On
  Haas and grblHAL there is a warning where R can be read in two ways.
- Fixed: **Cancel** works during the cut too. A cut that would take hours, and a program with more than
  1,000,000 errors, end with an error that says so.
- Refused on purpose: an M code that nc2sc does not know (above); two M codes on one line, such as `T1 M6 M3`, for Haas, Centroid and Mach4, whose
  manuals allow one; IF, WHILE, GOTO and G65; functions and system variables; a variable with no value.
- Known gaps: a call with `/` that sets a variable is run as with the block delete switch off, with a
  warning ([nc2sc#160](https://github.com/mkinney/nc2sc/issues/160)). Some cuts whose tool length offset
  is not known give no message ([nc2sc#154](https://github.com/mkinney/nc2sc/issues/154)). A rapid
  that is not straight is looked at with the same rate on each axis; a machine with other rates takes
  another way. The rapids of G28, G30 and G53 are looked at along the straight line only. For Okuma and
  SINUMERIK a program with no M2 or M30 gives no message, and for SINUMERIK a program with no G90 gives
  none either. A program that ends with `%` and has no M2 or M30 gives no message.
- Clamps, a vise and the travel of the machine are not checked in the plugin.
- Laser, waterjet and wire EDM programs are not for this plugin: it opens 3-axis milling programs only.
- It asks for no permission. It is not a safety check: a program with no finding can still be wrong.

## [0.1.0] - 2026-12-24

- First release. Opens a 3-axis milling program (`.nc`, `.tap`, `.ngc`) in SolidCraft as the part
  that it cuts: the machined part as a mesh body, the toolpath as sketches coloured by tool, and a
  timeline group for each operation.
- The import report lists what it found wrong in the program and what it assumed, with the line. A
  program with errors is opened too, so that you can see where it goes wrong.
- You choose the control that the program is for: FANUC, Haas, LinuxCNC, Tormach PathPilot,
  Centroid CNC12, Grbl, grblHAL, Mach3, Mach4, Mazak (EIA/ISO programs), Okuma OSP or SINUMERIK.
- It asks for no permission. It is not a safety check: a program with no finding can still be wrong.
