## Project Overview

- DAW: Waveform Free 14
- Genre: Dark, rolling drum & bass
- Tempo: 174 BPM
- Key: F minor
- Time signature: 4/4
- Length: 64 bars (approximately 1 minute, 28 seconds)
- Difficulty: Beginner
- Cost: $0
- Estimated production time: 3–5 hours

### Software Used

- Waveform Free — Sequencing, arrangement and mixing
- Vital — Synthesizing melodies and basslines
- Kilohearts Essentials — Sound processing
- Valhalla Supermassive — Atmospheric effects
- Voxengo SPAN — Frequency analysis
- SampleRadar — Drum samples
- Attracktive — Optional atmospheric layers
- Surge XT — Optional sound design experiments

### Objectives

- Build our own drum beat from individual samples.
- Create a dark, atmospheric melody.
- Synthesize an aggressive Reese bass from scratch.
- Create a separate sub-bass.
- Understand how effects transform sounds.
- Create tension through automation.
- Arrange two buildups, two drops and a breakdown.
- Mix and export a complete original track.

All settings are starting points, not absolute rules.

---

# 1. Understand the Waveform Interface

Before creating anything, familiarize yourself with
the main sections of your open Edit.

| Interface Area | Purpose |
|---|---|
| Central timeline | Arrange clips over time |
| Track names | Organize instruments and sounds |
| Track plugin chains | Instruments and audio effects |
| Right-hand browser | Find samples, plugins and presets |
| Left-hand Actions panel | Context-specific editing controls |
| Bottom transport | Playback, recording, BPM and position |
| Master track | Combined output of all tracks |
| Tempo track | Controls the speed of the song |
| Marker track | Labels different song sections |

## Useful Keyboard Shortcuts

These assume Waveform's default keyboard mappings.

| Shortcut | Action |
|---|---|
| Space | Play / stop |
| Ctrl + S | Save |
| Ctrl + Z | Undo |
| G | Insert MIDI clip |
| T | Insert track |
| D | Duplicate selected clips |
| / | Split selected clip at cursor |
| Q | Toggle snapping in MIDI editor |
| I | Set loop In marker |
| O | Set loop Out marker |
| B | Show / hide browser |
| M | Show / hide mixer |
| V | Show / hide plugin chains |
| F5 | Zoom to fit |

Shortcuts can also be customized in Settings.

---

# 2. Configure the Project

## 2.1 — Set the Tempo

- [x] Open your First DnB Beat Edit.
- [x] Position the playhead at the beginning.
- [x] Click the BPM readout in the bottom transport.
- [x] Set the BPM property to 174.
- [x] Leave the time signature at 4/4.
- [x] Save the Edit.

## 2.2 — Organize Tracks

Your blank project should already contain eight tracks.

Rename them by selecting their track headers and
editing their names in the Actions/Properties panel.

| Track | Name | Instrument |
|---|---|---|
| 1 | Kick | Micro Drum Sampler |
| 2 | Snare | Micro Drum Sampler |
| 3 | Hi-Hats | Micro Drum Sampler |
| 4 | Melody | Vital |
| 5 | Reese Bass | Vital |
| 6 | Sub Bass | Vital |
| 7 | FX | Vital |
| 8 | Atmosphere | Attracktive (optional) |

Assign colors if desired:

- Drums: Orange
- Melody: Blue
- Bass: Purple
- FX: Green

## 2.3 — Understand Plugin Chains

Waveform processes each track's plugins from left
to right through its track plugin chain.

For example:

MIDI Clip
    → Vital
    → Distortion
    → Equalizer
    → Compressor
    → Volume & Pan
    → Master

To add a plugin:

1. Search for its name in the right-hand browser.
2. Select the Plugins category if needed.
3. Drag the plugin into the track's plugin chain.
4. Position instruments before audio effects.
5. Keep Volume & Pan near the end of the chain.

Double-click a plugin to open its interface.

You can reorder plugins by dragging them.

---

# 3. Create Your First Drum Beat

We will start by building a complete musical loop
at bars 17–24, where our first drop will eventually
be located.

Later, we'll build the introduction around it.

## 3.1 — Select Drum Samples

Open your Samples bookmark in the browser.

Navigate into:

SampleRadar DnB Essentials → Drum Hits

Listen to individual samples and choose:

- [ ] One punchy kick.
- [ ] One sharp, powerful snare.
- [ ] One closed hi-hat.
- [ ] One open hi-hat (optional).

Don't worry about selecting the perfect sounds.

We can replace or modify them later.

## 3.2 — Load the Kick Sampler

- [ ] Select the Kick track.
- [ ] Search for Micro Drum Sampler in the browser.
- [ ] Drag it into the Kick track's plugin chain,
      before Volume & Pan.
- [ ] Double-click it to open the instrument.
- [ ] Initialize its pads if prompted.
- [ ] Select an empty pad.
- [ ] Drag your chosen kick WAV from the browser
      directly onto that pad.
- [ ] Click the pad to hear the sample.

Important:

Use Micro Drum Sampler, not the premium Drum Sampler.
The Micro version is included in Waveform Free.

This is a one-shot sampler. Every time a MIDI note
triggers the pad, the sample plays through to its end.

## 3.3 — Set Up the Other Drum Tracks

Repeat the previous process for:

- [ ] Snare track.
- [ ] Hi-Hats track.

For convenience, use the same MIDI note/pad on each
of the three samplers, ideally note 36.

Record the note assigned to the pad.

The MIDI note in your clip must match the note
that triggers your loaded sample.

You should now have three independently controllable
drum instruments.

This separation gives us more control over effects,
mixing and sidechain compression.

---

# 4. Program the Drum Pattern

## 4.1 — Understand Musical Time

Each bar contains four beats.

Each beat contains four sixteenth notes.

One bar therefore contains 16 steps.

    Beat:   1           2           3           4
    Step:   01 02 03 04 05 06 07 08 09 10 11 12 13 14 15 16

At 174 BPM, each bar lasts approximately 1.38 seconds.

## 4.2 — Create the Kick Pattern

- [ ] Right-click the Kick track at the start of bar 17.
- [ ] Select Insert Step Clip.
- [ ] Double-click the clip to open its editor.
- [ ] Ensure the pattern contains 16 steps.
- [ ] Find the row corresponding to your loaded pad.
- [ ] Click its row name to test that it plays the kick.
- [ ] Disable any unwanted hits on other rows.

Enable steps:

- Step 1
- Step 11

## 4.3 — Complete the Drum Pattern

Create identical one-bar Step clips on the Snare
and Hi-Hats tracks.

Enable their steps according to this grid:

    Beat:   1           2           3           4
    Step:   01 02 03 04 05 06 07 08 09 10 11 12 13 14 15 16

    Kick:   X  .  .  .  .  .  .  .  .  .  X  .  .  .  .  .
    Snare:  .  .  .  .  X  .  .  .  .  .  .  .  X  .  .  .
    Hats:   X  .  X  .  X  .  X  .  X  .  X  .  X  .  X  .

X = trigger a sample
. = silence

This is our basic two-step DnB rhythm.

## 4.4 — Loop the Pattern

- [ ] Set the playhead at bar 17 and press I.
- [ ] Set the playhead at bar 18 and press O.
- [ ] Enable Loop in the transport.
- [ ] Press Space to play.

Listen to the drums repeating together.

Once satisfied, extend the Step clips by dragging
their right trim handles, or duplicate them into
additional bars.

Create eight bars, from bar 17 up to bar 25.

## 4.5 — Humanize the Beat

Velocity represents how strongly a MIDI note plays.

Rather than making every hit equally loud, use
subtle velocity variation.

| Sound | Target MIDI Velocity |
|---|---|
| Main kick | 110–120 |
| Main snare | 110–125 |
| Primary hi-hats | 80–95 |
| Secondary hi-hats | 45–65 |
| Ghost snares | 25–45 |

Use the Step editor's velocity controls or convert
a Step clip to a MIDI clip for more detailed editing.

Alternate loud and quiet hi-hat hits.

On every second bar, experiment with adding a quiet
ghost snare on step 12.

Create an independently editable clip or pattern
variation before changing repeated bars.

Optional:

- Add a closed hi-hat on step 16 every second bar.
- Move a quiet MIDI hit slightly off-grid.
- Add an open hi-hat just before the next bar.

### Checkpoint

- [ ] Kick and snare form a recognizable DnB rhythm.
- [ ] Hi-hats create forward movement.
- [ ] The beat has some dynamic variation.
- [ ] The eight-bar loop plays continuously.

---

# 5. Process the Drums

Now we modify our samples rather than accepting
their original sounds as-is.

## 5.1 — Process the Kick

Add these plugins after Micro Drum Sampler:

Micro Drum Sampler
    → Kilohearts Filter
    → Kilohearts Distortion
    → Volume & Pan

### Filter

Start with:

- Type: Peak
- Frequency: 300 Hz
- Gain: -3 dB
- Q: Approximately 1

This can reduce muddy midrange frequencies.

If the kick already sounds clean, use a smaller cut.

### Distortion

- Type: Soft Clip or a gentle saturation-like mode
- Drive: Approximately +3 dB
- Mix: 20–35%

Adjust the output gain if necessary.

Listen to how distortion changes the attack and
harmonic content of the kick.

Toggle the effect on and off for comparison.

## 5.2 — Process the Snare

Add:

Micro Drum Sampler
    → Kilohearts Filter
    → Kilohearts Distortion
    → Kilohearts Reverb
    → Volume & Pan

### Filter

- Type: High-pass
- Cutoff: Approximately 100 Hz

### Distortion

- Drive: +2–4 dB
- Mix: 20–30%

### Reverb

- Decay: Approximately 0.5 seconds
- Mix: 8–12%

Our snare should sound crisp and slightly spacious,
but not distant.

## 5.3 — Process the Hi-Hats

Add:

Micro Drum Sampler
    → Kilohearts Filter
    → Kilohearts Chorus (optional)
    → Volume & Pan

### Filter

- Type: High-pass
- Cutoff: Approximately 300 Hz

### Chorus

- Mix: Approximately 10%
- Depth: Low
- Rate: Slow

Try panning the hats slightly left or right.

### Educational Experiment

Solo each drum track.

Change a filter cutoff while the sample plays.

Listen to which parts of the sound disappear.

Then increase distortion and observe how the
character changes.

Remember:

- Filters remove or emphasize frequencies.
- Distortion creates additional harmonics.
- Reverb creates the perception of space.
- Chorus creates thickness and movement.

---

# 6. Create a Dark Atmospheric Melody

## 6.1 — Understand Our Musical Scale

We are using the F minor scale.

Available notes:

F, G, Ab, Bb, C, Db, Eb

Waveform may display flats as sharps:

- Ab = G#
- Bb = A#
- Db = C#
- Eb = D#

This means we can stay within these seven notes
and generally produce a coherent melody.

## 6.2 — Load Vital

- [ ] Select the Melody track.
- [ ] Search for Vital in the plugin browser.
- [ ] Drag Vital into the track's plugin chain.
- [ ] Double-click Vital.
- [ ] Load or initialize a default patch.

We will build the sound ourselves.

## 6.3 — Understand Vital's Main Sections

| Section | Purpose |
|---|---|
| Oscillators | Generate raw waveforms |
| Filters | Shape frequency content |
| Envelopes | Change parameters over a note's lifetime |
| LFOs | Repeatedly modulate parameters |
| Effects | Add distortion, reverb, chorus, etc. |
| Voices | Control polyphony and monophonic playback |

An oscillator is the source of the sound.

Everything else changes how that sound behaves.

## 6.4 — Build the Melody Synth

### Oscillator 1

- Wavetable: Basic Shapes
- Waveform: Sawtooth
- Unison voices: 5
- Detune: Approximately 10–15%
- Level: Approximately 70%

Select the sawtooth waveform by moving the
wavetable position until its shape is visible.

### Oscillator 2

- Wavetable: Basic Shapes
- Waveform: Sine
- Pitch: +12 semitones
- Level: Approximately 20%

### Oscillator 3

- Disabled

### Filter 1

- Enabled
- Type: Low-pass
- Cutoff: Approximately 1.5 kHz
- Resonance: Low, approximately 15%

Route both active oscillators through Filter 1.

If the cutoff is displayed in a different unit,
adjust it by ear until the sound is slightly muted.

### Envelope 1

- Attack: 100 ms
- Decay: 700 ms
- Sustain: 50%
- Release: 500 ms

This produces a softer, evolving synth sound.

## 6.5 — Create a MIDI Clip

- [ ] Select an empty region of the Melody track
      from bar 17 up to bar 21.
- [ ] Press G to insert a MIDI clip.
- [ ] Double-click its header.
- [ ] Open the Piano Roll in the Detail Editor.
- [ ] Set the snap grid to 1/16.
- [ ] Select the Pencil tool.

The piano roll works like this:

- Horizontal axis = Time
- Vertical axis = Musical pitch
- Note width = Duration
- Velocity = Playing intensity

Click or draw with the Pencil tool to add notes.
Drag notes to reposition them.
Drag their right edges to change their duration.

## 6.6 — Program the Melody

Use the following original four-bar melody.

Note:

Different DAWs label MIDI octaves differently.
MIDI note numbers are included for reference.

The pitch names below use C4 = MIDI 60 (middle C).
If Waveform uses a different octave convention,
choose the equivalent pitch.

| Relative Bar | Start Beat | Note | MIDI | Length |
|---|---|---|---|---|
| 1 | 1 | F4 | 65 | 1 beat |
| 1 | 2.5 | C5 | 72 | 0.5 beats |
| 1 | 3 | Ab4 | 68 | 1.5 beats |
| 2 | 1 | Eb5 | 75 | 2 beats |
| 2 | 3.5 | C5 | 72 | 0.5 beats |
| 3 | 1 | Db5 | 73 | 1.5 beats |
| 3 | 3 | Ab4 | 68 | 1 beat |
| 3 | 4 | G4 | 67 | 0.5 beats |
| 4 | 1 | C5 | 72 | 1 beat |
| 4 | 2.5 | Eb5 | 75 | 0.5 beats |
| 4 | 3 | F4 | 65 | 2 beats |

Relative bar 1 corresponds to actual project bar 17.

Beat 2.5 means halfway between beats 2 and 3.

Leave the remaining spaces silent.

Duplicate the clip to fill eight bars.

Play the melody alongside the drums.

## 6.7 — Add Atmospheric Effects

Add the following plugins after Vital:

Vital
    → Kilohearts Filter
    → Kilohearts Delay
    → Valhalla Supermassive
    → Volume & Pan

### Kilohearts Filter

- Type: High-pass
- Cutoff: Approximately 180 Hz

This prevents the melody from occupying the
low-frequency space reserved for our bass.

### Kilohearts Delay

- Sync: On
- Delay time: 3/16, if available
- Feedback: 20–30%
- Mix: 15–20%

### Valhalla Supermassive

Starting settings:

- Mode: Gemini
- Mix: 25%
- Delay: Approximately 400–500 ms
- Feedback: 50%
- Warp: Approximately 40%
- Density: 70%
- Modulation depth: Low

Use your ears rather than obsessing over the numbers.

Experiment with:

- Increasing Warp.
- Increasing Feedback.
- Switching between modes.
- Increasing Density.
- Adjusting the Mix.

Be careful with very high feedback settings.

The goal is an atmospheric sound that surrounds
the melody without overwhelming it.

## 6.8 — Add Synth Modulation

Inside Vital:

- [ ] Select LFO 1.
- [ ] Create a smooth sine or triangle shape.
- [ ] Set the rate to a two-bar cycle.
- [ ] Drag LFO 1 onto the filter cutoff.
- [ ] Apply a small amount of modulation.

Play a sustained note.

The sound should gradually brighten and darken
as the LFO moves the filter.

### Checkpoint

- [ ] Melody plays correctly.
- [ ] Delay creates rhythmic reflections.
- [ ] Supermassive creates atmospheric depth.
- [ ] Filter modulation creates subtle movement.
- [ ] Melody and drums sound coherent together.

---

# 7. Create a Filthy Reese Bass

This is where things get interesting.

A Reese bass is created by layering and slightly
detuning oscillators.

Their interaction creates a shifting, growling
texture that works particularly well in DnB.

## 7.1 — Build the Raw Reese Sound

Load and initialize Vital on the Reese Bass track.

### Oscillator 1

- Wavetable: Basic Shapes
- Waveform: Sawtooth
- Unison voices: 3
- Detune: 10–15%
- Fine pitch: -7 cents
- Level: Approximately 70%

### Oscillator 2

- Wavetable: Basic Shapes
- Waveform: Sawtooth
- Unison voices: 3
- Detune: 10–15%
- Fine pitch: +7 cents
- Level: Approximately 70%

### Oscillator 3

- Disabled

### Voices

- Polyphony / Voices: 1

This makes the bass monophonic, meaning only one
note plays at a time.

### Filter 1

- Enabled
- Type: Low-pass
- Cutoff: Approximately 500 Hz
- Resonance: Approximately 20%
- Route both oscillators through Filter 1.

### Envelope 1

- Attack: 5 ms
- Decay: 300 ms
- Sustain: 75%
- Release: 50 ms

Create a temporary MIDI clip containing a sustained
F at MIDI note 41 (approximately 87.3 Hz).

Play it.

## 7.2 — Understand Detuning

The two oscillators are producing nearly the same
frequency, but not exactly.

Their waveforms repeatedly move in and out of phase.

This creates fluctuations in amplitude and a
characteristic moving texture.

Experiment:

- [ ] Set both oscillators to the same fine pitch.
- [ ] Listen to the result.
- [ ] Detune them by +/- 7 cents.
- [ ] Listen again.
- [ ] Increase the detuning.
- [ ] Compare one unison voice against three voices.

You are now hearing the underlying mathematics
of interfering waveforms.

## 7.3 — Make the Reese Move

Inside Vital:

- [ ] Select LFO 1.
- [ ] Choose or draw a triangle-shaped curve.
- [ ] Enable tempo synchronization.
- [ ] Set the rate to 1/4.
- [ ] Drag LFO 1 onto Filter 1's cutoff.
- [ ] Increase modulation depth until the sound
      becomes noticeably rhythmic.

Experiment with modulation speeds:

| Rate | Character |
|---|---|
| 1/2 | Slow movement |
| 1/4 | Rhythmic pulsing |
| 1/8 | Aggressive wobbling |
| 1/16 | Rapid mechanical movement |

Try changing the LFO shape as well.

A rounded curve creates smoother movement.

A sharp curve creates more mechanical movement.

## 7.4 — Add Distortion Inside Vital

Open Vital's Effects section.

Enable Distortion.

Starting settings:

- Type: Soft Clip
- Drive: Approximately 10 dB
- Mix: Approximately 40–50%

Enable the Compressor effect if desired.

- Mode: Multiband
- Compression: Moderate
- Output: Adjust to avoid excessive loudness

Listen to the difference between the raw oscillator
sound and the processed bass.

## 7.5 — Add External Effects

Create this plugin chain in Waveform:

Vital
    → Kilohearts Distortion
    → Kilohearts Filter
    → Waveform Compressor
    → Volume & Pan

### Kilohearts Distortion

- Drive: Approximately +3–5 dB
- Mix: 25–40%

### Kilohearts Filter

- Type: High-pass
- Cutoff: Approximately 120 Hz

This removes much of the Reese's deepest frequencies
so we can create a dedicated sub-bass.

### Waveform Compressor

For now, leave it bypassed.

We will configure sidechaining later.

## 7.6 — Program the Bassline

Replace the temporary sustained note with a
four-bar MIDI clip.

Start it at project bar 17.

Use a sixteenth-note grid.

The following notes use C4 = MIDI 60.

| Relative Bar | Start Step | Note | MIDI | Length in Steps |
|---|---|---|---|---|
| 1 | 1 | F2 | 41 | 6 |
| 1 | 9 | F2 | 41 | 3 |
| 1 | 13 | Ab2 | 44 | 3 |
| 2 | 1 | Eb2 | 39 | 8 |
| 2 | 11 | F2 | 41 | 4 |
| 3 | 1 | Db2 | 37 | 6 |
| 3 | 9 | Db2 | 37 | 3 |
| 3 | 13 | C2 | 36 | 3 |
| 4 | 1 | F2 | 41 | 4 |
| 4 | 7 | F2 | 41 | 2 |
| 4 | 11 | Eb2 | 39 | 2 |
| 4 | 15 | F2 | 41 | 2 |

Leave all remaining steps silent.

Duplicate the clip to create eight bars.

Play the bass alongside the drums and melody.

## 7.7 — Make Your Bass More Disgusting

Save your current Vital patch before experimenting.

Try the following, one modification at a time:

### Experiment A — Different Waveform

Change Oscillator 2 from sawtooth to square.

Listen for the difference in harmonic character.

### Experiment B — More Aggressive Distortion

Increase distortion drive gradually.

Compare low, medium and extreme settings.

### Experiment C — Metallic Bass

Add Kilohearts Comb Filter after Vital.

- Start with a low Mix.
- Sweep its frequency control.
- Listen for metallic, resonant textures.

### Experiment D — Mechanical Bass

Add Kilohearts Frequency Shifter.

- Start around 10–30 Hz of frequency shift.
- Use a low Mix.
- Increase the shift to create stranger harmonics.

Unlike pitch shifting, frequency shifting moves
frequencies by a fixed number of Hz.

This can create deliberately inharmonic sounds.

### Experiment E — Digital Destruction

Add Kilohearts Bitcrush.

- Reduce bit depth moderately.
- Reduce sample rate gradually.
- Blend the processed sound with the original.

Try to create grit while preserving musical clarity.

Remove or bypass experiments that make the bass worse.

## 7.8 — Save Your First Custom Patch

Save your favorite Vital patch as:

First Reese - 01

Create additional variations:

- First Reese - 02 - Metallic
- First Reese - 03 - Digital
- First Reese - 04 - Wobble

Use Vital's preset saving functionality, exporting
copies to your Presets directory where appropriate.

---

# 8. Create a Dedicated Sub-Bass

The Reese provides aggression and texture.

The sub-bass provides physical weight.

We want independent control over both.

## 8.1 — Create a Clean Sub Synth

Load and initialize Vital on the Sub Bass track.

### Oscillator 1

- Wavetable: Basic Shapes
- Waveform: Sine
- Unison voices: 1
- Level: Approximately 70%

### Oscillators 2 and 3

- Disabled

### Voices

- Voices: 1

### Envelope 1

- Attack: 5 ms
- Decay: 100 ms
- Sustain: 100%
- Release: 50 ms

Disable all unnecessary effects.

No distortion, chorus, reverb or delay.

## 8.2 — Program the Sub-Bass

- [ ] Copy the Reese Bass MIDI clips.
- [ ] Paste them onto the Sub Bass track at bar 17.
- [ ] Open each copied MIDI clip.
- [ ] Select all its notes.
- [ ] Transpose them down 12 semitones.

The primary F note should now be MIDI note 29.

Its fundamental frequency is approximately 43.65 Hz.

Some of the lower notes in our pattern extend down
to approximately 32.7 Hz.

If those notes are barely audible on your headphones,
do not simply boost their volume.

Experiment with moving individual low notes up an
octave on the sub track if necessary.

## 8.3 — Process the Sub-Bass

Add:

Vital
    → Kilohearts Filter
    → Waveform Compressor
    → Volume & Pan

### Filter

- Type: Low-pass
- Cutoff: Approximately 120 Hz

Keep the signal centered and mono-compatible.

A single, undetuned sine oscillator is already a
suitable starting point.

### Checkpoint

Play the Reese by itself.

Then play the sub by itself.

Then play both together.

Observe how the combined sound is fuller without
requiring the distorted bass to dominate the low end.

---

# 9. Visualize the Bass With Voxengo SPAN

This is where we bring some data analysis into
the production process.

## 9.1 — Install SPAN on the Master

- [ ] Search for SPAN in the browser.
- [ ] Drag it into the Master track's plugin chain.
- [ ] Double-click it to open the analyzer.

SPAN measures the frequencies present in our
audio signal without altering the sound.

## 9.2 — Examine a Sine Wave

Solo the Sub Bass track.

Play the F note.

Look for a dominant frequency around 43.65 Hz.

The sine wave should have a relatively simple
frequency spectrum.

## 9.3 — Examine the Reese Bass

Solo the Reese Bass track.

Observe the more complex spectrum.

You'll see numerous additional frequency peaks
created by the sawtooth oscillators and distortion.

Toggle the distortion plugin on and off.

Notice how additional harmonics appear or become
more prominent when distortion is enabled.

## 9.4 — Examine the Filters

While playing the Reese:

- Bypass the high-pass filter.
- Observe the low-frequency content.
- Enable the high-pass filter.
- Observe the reduction in deep frequencies.

Repeat this exercise with the Sub Bass low-pass filter.

## 9.5 — Understand the Frequency Spectrum

| Frequency Range | General Character |
|---|---|
| 20–60 Hz | Deep sub-bass |
| 60–120 Hz | Bass weight |
| 120–250 Hz | Bass body and warmth |
| 250–500 Hz | Lower midrange |
| 500 Hz–2 kHz | Midrange character |
| 2–5 kHz | Presence and attack |
| 5–10 kHz | Brightness |
| 10–20 kHz | Air and high-frequency detail |

These ranges are approximate.

Different instruments occupy overlapping frequencies.

Do not try to make every instrument occupy a
completely isolated frequency band.

---

# 10. Sidechain the Bass to the Kick

The kick and bass compete for low-frequency space.

Sidechain compression temporarily reduces the
bass volume when the kick hits.

## 10.1 — Configure the Sub Bass Compressor

Open the built-in Waveform Compressor on the
Sub Bass track.

- [ ] Enable the compressor.
- [ ] Locate the sidechain source selector in
      the plugin's header.
- [ ] Select the Kick track as the sidechain input.

Starting settings:

- Ratio: 4:1
- Attack: 1 ms
- Release: 80 ms
- Output gain: 0 dB
- Threshold: Adjust by ear

Aim for approximately 3–5 dB of gain reduction
when the kick hits.

The compressor should remain largely inactive
between kick hits.

## 10.2 — Configure the Reese Compressor

Repeat on the Reese Bass track.

Aim for approximately 2–3 dB of gain reduction.

Toggle both compressors off and on.

Listen for the difference in clarity and impact.

If you cannot find a sidechain selector, confirm
that you are using Waveform's built-in Compressor,
rather than a plugin without a sidechain input.

## 10.3 — Alternative: Volume Automation

If sidechaining is unavailable or difficult:

- Automate bass volume downward briefly at each kick.
- Restore the original volume immediately afterward.

This accomplishes a similar ducking effect manually.

### Checkpoint

At this point you should have:

- [ ] A complete eight-bar drum loop.
- [ ] An original atmospheric melody.
- [ ] A custom Reese bass patch.
- [ ] A clean sub-bass.
- [ ] Frequency separation between bass layers.
- [ ] A kick that cuts through the bass.

Congratulations. We have our core drop.

Save the project.

---

# 11. Arrange the Complete Track

So far, we have created the core musical material.

Now we turn it into a song.

Disable playback looping before arranging.

## 11.1 — Song Structure

| Bars | Section | Duration |
|---|---|---|
| 1–8 | Intro | 11 seconds |
| 9–16 | Buildup | 11 seconds |
| 17–32 | First Drop | 22 seconds |
| 33–40 | Breakdown | 11 seconds |
| 41–48 | Second Buildup | 11 seconds |
| 49–64 | Second Drop | 22 seconds |

## 11.2 — Arrangement Map

| Track | Intro | Build | Drop 1 | Break | Build | Drop 2 |
|---|---|---|---|---|---|---|
| Kick | - | - | X | - | - | X |
| Snare | - | Roll | X | - | Roll | X |
| Hi-Hats | Partial | X | X | - | X | X |
| Melody | X | X | X | X | X | X |
| Reese Bass | - | - | X | - | - | X |
| Sub Bass | - | - | X | - | - | X |
| FX | - | X | X | Optional | X | X |
| Atmosphere | Optional | X | Optional | X | X | Optional |

X = active
- = silent

## 11.3 — Extend the First Drop

Your existing core loop occupies bars 17–24.

- [ ] Select the eight bars of clips.
- [ ] Duplicate or copy them to bars 25–32.
- [ ] Verify that the entire drop occupies
      bars 17 up to 33.

This gives us a 16-bar first drop.

## 11.4 — Atmospheric Intro (Bars 1–8)

Copy the eight-bar Melody clips into bars 1–8.

- [ ] Keep the melody throughout the intro.
- [ ] Add hi-hats starting at bar 5.
- [ ] Leave the kick silent.
- [ ] Leave the snare silent.
- [ ] Leave both bass tracks silent.

The objective is to establish atmosphere.

## 11.5 — First Buildup (Bars 9–16)

Continue the melody and hi-hats.

Create new snare Step clips.

Program progressively faster snare rolls:

| Bars | Enabled Steps in Each Bar |
|---|---|
| 9–10 | 1, 5, 9, 13 |
| 11–12 | 1, 3, 5, 7, 9, 11, 13, 15 |
| 13–14 | All 16 steps |
| 15–16 | All 16 steps, increasing intensity |

Gradually increase snare velocities from approximately
50 toward 110.

Remove the final two steps of the snare roll in
bar 16.

Trim or remove the other active notes during that
same final half-beat.

Ideally, everything briefly pulls back immediately
before the drop. Effect tails may still remain.

## 11.6 — First Drop (Bars 17–32)

At bar 17, all core elements arrive together.

- [ ] Full drum pattern.
- [ ] Reese bassline.
- [ ] Sub-bass.
- [ ] Atmospheric melody.

Reduce the melody slightly so that the bass
becomes the focal point.

Every fourth or eighth bar, introduce a small
variation in the drums or bass rhythm.

Try cutting the final two beats of drums in bar 32
to emphasize the approaching breakdown.

## 11.7 — Breakdown (Bars 33–40)

Remove all drum and bass clips.

- [ ] Copy the melody into this section.
- [ ] Increase its atmospheric character.
- [ ] Optionally add an evolving Attracktive pad.

The contrast between this calm section and the
previous drop creates musical tension.

## 11.8 — Second Buildup (Bars 41–48)

Copy our first buildup into this section.

Introduce additional intensity:

- [ ] Faster final snare roll.
- [ ] Additional noise riser.
- [ ] Increasing reverb or delay.
- [ ] Brief silence before the drop.

## 11.9 — Second Drop (Bars 49–64)

Copy the first drop into this section.

Modify it to avoid sounding identical.

Try at least three of the following:

- [ ] Change the Reese bass LFO rate.
- [ ] Add additional ghost snares.
- [ ] Change the bass rhythm every fourth bar.
- [ ] Transpose a few melody notes up an octave.
- [ ] Add occasional open hi-hats.
- [ ] Briefly remove the bass before a snare.
- [ ] Add a short drum fill every four bars.

Remember to update the sub-bass rhythm whenever
you change the Reese's rhythm.

End by cutting the drums and bass and allowing
the atmosphere to decay.

---

# 12. Create a Noise Riser

Instead of downloading a premade riser,
let's synthesize one ourselves.

## 12.1 — Build the Noise Synth

Load a fresh instance of Vital onto the FX track.

Initialize the patch.

- Disable Oscillators 1, 2 and 3.
- Enable the Sample/Noise oscillator.
- Select a white-noise source.
- Route the noise directly to the output/effects.

Envelope 1:

- Attack: 0 ms
- Sustain: 100%
- Release: 100 ms

Create a sustained MIDI note across bars 13–16.

End the note half a beat before bar 17.

It should sound like sustained wind or static.

## 12.2 — Add Filtering

Add Kilohearts Filter after Vital.

- Type: Low-pass
- Initial cutoff: 200 Hz

We will gradually open the filter.

## 12.3 — Automate the Cutoff

Waveform provides a green A icon on each track.

This controls automation selection.

- [ ] Drag the A icon onto Kilohearts Filter.
- [ ] Select its cutoff frequency parameter.
- [ ] Locate the automation curve on the track.
- [ ] Double-click the curve to add points.

Create these automation points:

| Position | Cutoff |
|---|---|
| Beginning of bar 13 | 200 Hz |
| Beginning of bar 15 | 2 kHz |
| Near the end of bar 16 | 10 kHz |

Use the selected point's Value control in the
Actions panel for more precise adjustments.

The noise should gradually become brighter
as the filter opens.

## 12.4 — Automate the Riser Volume

Select the Volume parameter using the A icon.

Create another rising curve:

- Bar 13: Very quiet
- Bar 15: Moderately audible
- End of bar 16: Clearly audible

Keep it quieter than the full drop.

## 12.5 — Add Atmospheric Processing

Add Kilohearts Reverb.

- Decay: Approximately 2 seconds
- Mix: 20–25%

The riser should gain a sense of space.

Copy the noise clip to bars 45–48.

Recreate the filter and volume automation there,
including a low starting cutoff for the second riser.

---

# 13. Experiment With Reversed Audio

This introduces audio manipulation rather than
MIDI sequencing.

## 13.1 — Reverse a Snare

- [ ] Select an unused audio track or create one.
- [ ] Drag a snare WAV directly onto its timeline.
- [ ] Select the resulting Audio clip.
- [ ] Find the Reverse action or property.
- [ ] Enable Reverse.

The snare should now swell toward its original
attack rather than decaying away from it.

Position it so the reversed sound ends just before
the first or second drop.

## 13.2 — Create a Reverb Swell

- [ ] Add Supermassive to the reversed snare.
- [ ] Increase Mix and Feedback moderately.
- [ ] Experiment with timing its arrival before
      a section transition.

We have now made a transition out of an otherwise
ordinary percussion sample.

---

# 14. Automate Musical Expression

Automation allows a static instrument to become
dynamic over the course of a track.

## 14.1 — Melody Filter Sweep

Add another Kilohearts Filter to the Melody track.

Use low-pass mode.

Automate its cutoff:

| Position | Frequency |
|---|---|
| Bar 9 | 500 Hz |
| Bar 13 | 2 kHz |
| End of bar 16 | 10 kHz |
| Bar 17 | 10 kHz |

Keep the filter open during the earlier intro,
unless you deliberately want it filtered.

Repeat during the second buildup.

## 14.2 — Reverb Contrast

Automate Supermassive's Mix parameter.

| Section | Mix |
|---|---|
| Intro | 35% |
| Buildup | Increase toward 50% |
| Drop | 15–20% |
| Breakdown | 40–50% |

Create automation points at the beginning and end
of each section to control the transitions.

A wetter sound tends to feel more distant.

A drier sound tends to feel more immediate.

This contrast can make the drop more impactful.

## 14.3 — Bass Modulation Variation

Select an exposed Vital modulation parameter
or macro in Waveform's automation selector.

If available, automate the LFO rate:

- First drop: 1/4
- Second drop: Alternating 1/4 and 1/8
- Occasional short phrase: 1/16

If the desired Vital parameter is not exposed,
automate a Vital macro assigned to modulation depth,
or automate the external filter instead.

## 14.4 — Distortion Automation

Automate the external Kilohearts Distortion drive
or Mix parameter.

Try gradually increasing aggression during the
second drop.

Compensate for any resulting loudness increases.

The objective is changing texture, not simply
making the bass louder.

---

# 15. Add an Optional Atmospheric Layer

Use Attracktive on your Atmosphere track.

## 15.1 — Choose a Sound

Browse available sounds for:

- Dark pads
- Evolving textures
- Cinematic atmospheres
- Soft plucks
- Distant synthetic sounds

Load one that complements our melody.

## 15.2 — Program Simple Chords

Try these four chords.

Pitch notation uses C4 = MIDI 60.

| Bar | Chord | Notes |
|---|---|---|
| 1 | F minor | F3, Ab3, C4 |
| 2 | Eb major | Eb3, G3, Bb3 |
| 3 | Db major | Db3, F3, Ab3 |
| 4 | F minor | F3, Ab3, C4 |

Make each chord approximately one bar long.

Use this layer primarily during the intro
and breakdown.

## 15.3 — Modify the Preset

Instead of using the preset unchanged:

- Reduce its filter cutoff.
- Increase its envelope attack.
- Increase its release moderately.
- Add subtle Supermassive reverb.
- High-pass the lowest frequencies.
- Reduce its volume beneath the main melody.

This provides a richer harmonic background
without competing for attention.

---

# 16. Mix the Track

Mixing is the process of balancing the individual
sounds into a coherent whole.

Start with volume adjustments before introducing
additional effects.

## 16.1 — Open the Mixer

- [ ] Press M to show the Mixer.
- [ ] Loop a full section of the drop.
- [ ] Disable any temporary solo settings.

## 16.2 — Initial Volume Settings

These are approximate starting fader positions.

| Track | Starting Level |
|---|---|
| Kick | -8 dB |
| Snare | -8 dB |
| Hi-Hats | -18 dB |
| Melody | -16 dB |
| Reese Bass | -12 dB |
| Sub Bass | -12 dB |
| FX | -20 dB |
| Atmosphere | -22 dB |

Actual loudness depends on the original sample
or synthesizer output.

Treat these as rough initial values.

## 16.3 — Mix in Layers

1. Balance kick and snare.
2. Introduce the sub-bass.
3. Introduce the Reese bass.
4. Adjust the hi-hats.
5. Introduce the melody.
6. Introduce atmospheric layers.
7. Introduce transition effects.

The drums and bass should remain central.

The melody and atmosphere support them.

## 16.4 — Use SPAN to Investigate Problems

Look for excessively dominant frequencies.

Potential problems:

- Too much deep bass.
- Excessive lower-midrange energy.
- Harsh upper-midrange frequencies.
- Extremely bright hi-hats.

Use the analyzer as a diagnostic tool,
not as a rigid target curve.

Trust your ears alongside the data.

## 16.5 — Check Headroom

Watch the Master output meter.

Aim for peaks around -6 dBFS before limiting.

If the output is clipping:

- Reduce track input or output gain.
- Adjust excessively loud plugins.
- Avoid simply adding a limiter to conceal clipping.

Check for excessive levels inside individual
plugin chains as well.

## 16.6 — Optional Gentle Limiting

Add Kilohearts Limiter or Waveform's available
built-in limiter to the Master chain.

Keep SPAN after the limiter if you want it to
analyze the final processed output.

Suggested settings:

- Ceiling / output limit: Approximately -1 dB
- Gain: Increase conservatively
- Gain reduction: Ideally no more than 1–3 dB

This is optional.

Our goal is a clean first track, not maximum
commercial loudness.

## 16.7 — Final Mixing Checklist

- [ ] Kick remains audible.
- [ ] Snare sounds punchy.
- [ ] Sub-bass does not overpower everything.
- [ ] Reese bass has a clear, interesting texture.
- [ ] Melody remains audible.
- [ ] Atmosphere adds depth rather than clutter.
- [ ] Transition effects do not overpower the drop.
- [ ] Master output does not clip.
- [ ] Track sounds reasonable at low volume.
- [ ] Track sounds reasonable on headphones and speakers.

---

# 17. Export the Track

## 17.1 — Define the Export Region

- [ ] Position the playhead at bar 1.
- [ ] Press I to set the In marker.
- [ ] Position the playhead at bar 65.
- [ ] Press O to set the Out marker.

The region now contains all 64 bars.

## 17.2 — Render the Audio

Navigate to:

File → Export: Render to a file...

Use Simple mode if prompted.

Select:

- Render: Whole Mix
- Range: Marked Region
- Format: WAV
- Sample rate: 44,100 Hz or 48,000 Hz
- Sample size / bit depth: 24-bit
- Normalize: Off
- Include Tails: On
- Output: Stereo

Set the destination to:

D:\Music Production\Exports\

Name the file:

First DnB Beat - v01.wav

Click Render.

## 17.3 — Preserve the Project

- [ ] Save the Waveform Edit.
- [ ] Save your favorite custom Vital patches.
- [ ] Keep the original sample files available.
- [ ] Use the Browser's Edit asset consolidation
      option if external project audio needs to
      be copied into the project folder.
- [ ] Back up the project directory.
- [ ] Listen to the exported WAV outside Waveform.

You have now produced your first original DnB track.

---

# 18. Bonus Creative Experiments

Once the first track is finished, make a copy
of the Edit before experimenting further.

## Sound Design Experiments

| Experiment | What You'll Learn |
|---|---|
| Increase oscillator detuning | Wave interference |
| Change sawtooth to square | Harmonic structure |
| Increase LFO speed | Rhythmic modulation |
| Alter envelope attack | Transient shaping |
| Add Comb Filter | Metallic resonance |
| Add Frequency Shifter | Inharmonic sound design |
| Add Bitcrush | Digital degradation |
| Increase Supermassive Warp | Atmospheric transformation |
| Change distortion order | Nonlinear signal processing |
| Resample a synth to WAV | Audio-based sound manipulation |

## Production Experiments

- [ ] Create a half-time variation of the drum beat.
- [ ] Create a more aggressive second drop.
- [ ] Create a darker alternative melody.
- [ ] Layer two snare samples.
- [ ] Create an entirely synthesized kick in Vital.
- [ ] Reverse and manipulate percussion samples.
- [ ] Create three different bass patches.
- [ ] Chop your own rendered bass into audio segments.
- [ ] Build a transition using only noise and reverb.
- [ ] Experiment with Surge XT instead of Vital.
- [ ] Compare the frequency spectra of different
      oscillator waveforms in SPAN.

## Resampling Challenge

Resampling is particularly useful in bass music.

Try:

1. Create a heavily processed Reese bass sound.
2. Render a short section of your own bass to WAV.
3. Import that WAV onto a separate audio track.
4. Split it into smaller pieces.
5. Reverse selected pieces.
6. Change their pitches.
7. Rearrange the pieces into a new rhythm.
8. Add another layer of processing.

You are now treating your own synthesized sound
as raw material for further sound design.

---

# Core Concepts Learned

## Music Production

- Tempo and time signatures
- Bars, beats and subdivisions
- MIDI sequencing
- Step sequencing
- Piano roll editing
- Velocity
- Sampling
- Audio manipulation
- Musical scales
- Arrangement
- Buildups and drops
- Automation
- Mixing
- Exporting

## Sound Design

- Oscillators
- Waveforms
- Harmonics
- Frequency
- Amplitude
- Detuning
- Unison
- Phase interaction
- Envelopes
- LFO modulation
- Filtering
- Resonance
- Distortion
- Saturation
- Compression
- Sidechain compression
- Delay
- Reverb
- Frequency shifting
- Bitcrushing

## Audio Analysis

- Frequency spectra
- Fundamental frequencies
- Harmonic content
- Frequency masking
- Gain staging
- Dynamic range
- Headroom

---

# Reference Documentation

Waveform User Manual:
https://tracktion.github.io/waveform_manual/latest/

Vital:
https://vital.audio/

Kilohearts Effects:
https://kilohearts.com/docs/snapins

Valhalla Supermassive:
https://valhalladsp.com/shop/reverb/valhalla-supermassive/

Voxengo SPAN:
https://www.voxengo.com/product/span/

---

# The Golden Rule

Experiment. Listen. Modify. Repeat.

Don't blindly follow the numbers.

Use your ears, your creativity and your curiosity.

The goal is not merely to create a drum and bass
track by following instructions.

The goal is to understand why it sounds the way
it does, and to develop the ability to deliberately
shape that sound into something of your own.

Now let's make an absolute fucking stinker.
```