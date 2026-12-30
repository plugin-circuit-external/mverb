# MVerb

A WCLAP port of [DISTRHO MVerb](https://github.com/DISTRHO/MVerb) by Filipe Coelho, which is made from
[MVerb](https://github.com/martineastwood/mverb) by Martin Eastwood (GPL-3.0-or-later). It is not an official build. The original's
only tag is 0.9, a pre-release of 2015. This is commit 5ae9f57 of 2026, version 1.0.0 as in its `getVersion()`.

Build: `git submodule update --init dpf`, in `dpf` the same for `dgl/src/pugl-upstream`, then `scripts/build-port.sh ../mverb` in
`circuit-forge`.

## What works

Tried by script in the kit's test page, in Chromium, WebKit and Firefox: all nine knobs by dragging, one with Ctrl (fine), by wheel and
by Shift and click (default), saving and loading the state with the editor open and after reopening. With the audio stopped by the
host: dragging a knob, saving, loading, reopening the editor.

The same drags give the same values as in the original's editor, run natively on a Mac at 100 % scaling. At 100 % the pictures are identical to the pixel
to the ones the original draws there, in all three browsers. At 200 % they differ only by fine shades, and the original draws a dark line
around the background that isn't here.

`module.wasm` was compared with the original, built natively without `-ffast-math`: all five programs, automation of every parameter
and changes of program while it plays, 30 s each at 44.1, 48, 96 and 192 kHz, are identical to the bit. The original's own Makefile uses
`-ffast-math`. That build is up to -35 dB apart wherever Size is 75 % at 48, 96 or 192 kHz, because one tap of a delay line is rounded
to 1296 samples instead of 1295. Everywhere else it is the same to -146 dB.

## What doesn't

- **The five programs can't be chosen.** (Halves, Dark, Cupboard, Stadium, Subtle.) The editor has no menu for them, and DPF's CLAP plugins
  don't offer programs to the host, in the original neither. It starts with Halves. States that name another one load correctly.

As in the original:

- Moving Size clears the delay lines, so the reverb stops for a moment.
- Shift and click sets Size to 100 % and Gain to 75 %, while the plugin's own defaults are 75 % and 100 %.

Not tested: the page in a native host, touch.

## What was changed

Nothing in the original's sources. A drag turns the knobs as far at 200 % scaling as at 100 %; in the original they need twice the distance
there, because DPF divides the mouse position by the scale factor twice (changed in the kit's copy of DPF). New are this folder, the workflow, and a line in the README. The original's workflow is gone.
