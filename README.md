# Loopy

Plan, preview and perform loop-based songs built on a hardware synth (Yamaha reface CS, Korg minilogue xd) and a Boss looper (RC-1 or RC-5).

Open `index.html` in a browser. No build step, no dependencies.

- **Parts and layers.** A song is a list of parts. Each part starts a new loop, keeps the loop going, or undoes / redoes the last overdub (the only way a single-track Boss looper can drop a layer out). Recorded layers go down one pass each; live layers play on top and are not recorded.
- **Preview.** A Web Audio synth plays the arrangement pass by pass, so you hear the loop grow. On the RC-5 you can add the rhythm guide.
- **Cue sheet.** Pedal steps per part (press, press twice, hold), patch changes between layers on the same synth, loop length in seconds, and warnings for things the looper or synth can't do (undo with nothing to undo, more notes than the synth has voices, playing two parts at once).
- **Pattern notation.** Steps separated by spaces: notes with octave (`A2`, `F#3`), stacks (`A3+C4+E4`), chord symbols (`Am7`, `Fmaj7`, `E7:2`), `-` to hold, `.` for rest, `|` as a visible bar line.

Songs save in the browser (localStorage), or to your account when opened as a Claude artifact. Use *Pattern notation and backup* at the bottom to copy or load song JSON.
