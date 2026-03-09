# Opcode Reference

Complete reference for every Shlisp opcode available on the Shnth. Organized by category.

For how the language works, see [shlisp-reference.md](shlisp-reference.md). For how the device processes these opcodes, see [shnth-internals.md](shnth-internals.md).

---

## How to Read This Reference

Each opcode entry follows this format:

> **`opcode`** `[instances]` — *short description*
>
> `(opcode param1 param2 ... mul add)`
>
> Explanation of what it does, followed by parameter details and examples.

**Parameter conventions:**
- **mul** and **add** are always optional and always come last. `mul` scales the output (signal * mul / 128). `add` offsets it after scaling. See [shlisp-reference.md](shlisp-reference.md) for details.
- Parameters shown without brackets are mandatory. Anything after `mul add` is always optional.
- Instance letters follow the opcode name: `horn` (a), `hornb` (b), `hornc` (c), etc.

---

## Inputs (Butts)

Hardware sensors that read the physical state of the Shnth. You can call these as many times as you want — they just return the current sensor value without changing anything.

---

### `bar`

4 instances (a-d) — *bar flex sensors*

```lisp
(bar mul add)
```

Reads one of the four wooden bars on the Shnth's face. Each bar is a flex sensor that responds to finger pressure. Returns a bipolar signal (positive/negative) in Dirac mode.

```lisp
(horn (bar) 64)           ; bar controls pitch
(horn 64 64 (bar))        ; bar controls amplitude (VCA)
(wave (saw 12 64) 10 (bar))  ; bar controls filter cutoff
```

---

### `corp`

2 instances (a-b) — *woven antennae*

```lisp
(corp mul add)
```

Reads the capacitive antennae on the back of the Shnth. `corp` (a) is the left/gray antenna, `corpb` (b) is the right/yellow-orange antenna. They sense the proximity of flesh — hovering your hand changes the value smoothly.

Press the orange (tar) button to **tare** (zero) the antennae if they drift.

```lisp
(horn (corp) 64)         ; antenna controls pitch
(horn 64 64 (corp))      ; antenna controls amplitude
```

---

### `minor`

4 instances (a-d) — *lower pushbuttons*

```lisp
(minor mul add)
```

Reads the lower row of four gray pushbuttons. Returns a pulse when pressed.

```lisp
(horn 64 64 (minor))       ; button a gates the horn
(string (minor) 1 64)      ; button plucks a string
```

---

### `major`

4 instances (a-d) — *upper pushbuttons*

```lisp
(major mul add)
```

Reads the upper row of four black pushbuttons. Same behavior as minor.

```lisp
(swoop (major) 12 64 (horn 64 64))   ; button triggers envelope on horn
```

---

### `wind`

1 instance — *microphone*

```lisp
(wind mul add)
```

Reads the built-in microphone (under the hood of the Shnth).

```lisp
(left (wind))              ; pass mic straight to output
(wave (wind) 4 (bar))      ; filter the mic input
```

---

### `tar`

1 instance — *orange button*

```lisp
(tar mul add)
```

Reads the orange center button. Conventionally used to trigger situation jumps, but can be used for anything.

```lisp
(jump (tar 1))             ; jump forward one situation on press
(horn 64 64 (tar))         ; orange button gates horn
```

---

## Outputs and Routing

---

### `left`

1 instance — *left audio output*

```lisp
(left signal1 signal2 ...)
```

Sends sound to the left channel. Takes any number of signals and sums them (superposition). Returns what it receives, so it can be nested.

```lisp
(left
  (horn 82 10)
  (hornb 83 10)
  (hornc 84 10))    ; three horns mixed to left
```

---

### `right`

1 instance — *right audio output*

```lisp
(right signal1 signal2 ...)
```

Same as `left`, but for the right channel.

---

### `pan`

1 instance — *stereo panning*

```lisp
(pan inn place)
```

Distributes a signal between left and right outputs.

- **inn**: input signal
- **place**: pan position

```lisp
(pan (horn 64 64) (bar))     ; bar controls panning
```

---

### `lights`

1 instance — *LED display*

```lisp
(lights inn)
```

Drives the 8 LEDs on the Shnth's face. The input value determines which lights are on.

```lisp
(lights (mount 64 64))      ; LEDs pulse with a slow LFO
(lights (bar))              ; LEDs respond to bar pressure
```

---

## Oscillators

---

### `horn`

8 instances (a-h) — *triangle wave*

```lisp
(horn nume deno mul add)
```

The fundamental oscillator. Generates a triangle waveform using integer ratios for pitch (Just Intonation).

- **nume** (numerator): Harmonic speed — how fast the waveform advances per sample
- **deno** (denominator): Waveform bounds — the amplitude peak before it reverses direction

Higher nume = higher frequency. Higher deno = louder but lower in pitch. The ratio nume/deno determines the actual pitch.

```lisp
(horn 64 64)                  ; basic triangle wave
(horn 64 32)                  ; octave up (2/1 ratio)
(horn 96 64)                  ; perfect fifth (3/2 ratio)
(horn (hornb 55 32) 10)       ; FM: hornb modulates horn's pitch
(horn 64 64 (bar))            ; bar controls amplitude
```

---

### `saw`

8 instances (a-h) — *sawtooth wave*

```lisp
(saw nume deno mul add)
```

Sawtooth oscillator. Richer in harmonics than horn (triangle). Same parameter scheme.

```lisp
(saw 64 64)                   ; basic sawtooth
(saw 12 64 (bar))             ; bar-controlled amplitude
(wave (saw 12 64) 10 (bar))   ; saw through a resonant filter
```

---

### `horse`

4 instances (a-d) — *variable duty sawtri (fourses)*

```lisp
(horse upnu dnnu upde dnde mul add)
```

A four-quadrant oscillator that emulates the analog "fourses" circuit from Ciat-Lonbarde. It has separate numerator and denominator controls for the rising and falling portions of the waveform, giving variable duty cycle and complex waveshapes.

- **upnu**: rising speed (numerator)
- **dnnu**: falling speed (numerator)
- **upde**: rising bounds (denominator)
- **dnde**: falling bounds (denominator)

Horses are designed to reference each other at their boundaries, creating interlinked oscillator networks:

```lisp
(left
  (horse (horseb) 32 64 (horsed))
  (horseb 64 (horsec) (horse) 64)
  (horsec (horsed) 64 (horseb) 32)
  (horsed 32 (horse) 64 (horsec)))
```

---

### `mount`

8 instances (a-h) — *slow LFO*

```lisp
(mount nume deno mul add)
```

Same as horn but runs much slower — a low-frequency triangle oscillator for modulation.

- **nume**: rise/fall speed
- **deno**: rise/fall distance (amplitude)

```lisp
(mount 64 64)                    ; slow triangle LFO
(horn 64 64 (mount 12 12))      ; LFO modulates horn amplitude
(wave (smoke) 4 (mount 11 -33)) ; LFO sweeps filter cutoff
```

---

### `toggle`

8 instances (a-h) — *flip-flop*

```lisp
(toggle trig mul add)
```

Triggered flip-flop — alternates between high and low on each trigger pulse. Useful for creating square waves from arbitrary trigger sources.

- **trig**: trigger signal (flips on each non-zero pulse)

```lisp
(toggle (minor) (horn 64 64))    ; button toggles horn on/off
(toggle (dust 10))               ; random square wave
```

---

## Envelopes and Triggers

---

### `swoop`

8 instances (a-h) — *triggered envelope*

```lisp
(swoop trig nume deno mul add)
```

A one-shot triangular envelope, triggered by an external signal. On trigger, it ramps up then down (in Dirac mode it makes a bipolar "zcurve"; in Arab mode it makes a clean unipolar grain envelope).

- **trig**: trigger input
- **nume**: rise/fall speed (how fast the envelope moves)
- **deno**: peak height (how far it ramps)

```lisp
(swoop (minor) 12 64 (horn 64 64))  ; button triggers envelope on horn
(arab (swoop (dust 4) 8 64))        ; dust-triggered grain envelope
```

---

### `pulse`

8 instances (a-h) — *trigger with decay*

```lisp
(pulse trig deno mul add)
```

Fires a pulse on trigger and decays toward zero. The opposite of swoop — instant attack, gradual decay.

- **trig**: trigger input
- **deno**: decay target / height

```lisp
(pulse (dust 10) 40)             ; random trigger, decaying pulse
(pulse (minor) 64)               ; button triggers decaying pulse
```

---

### `gear`

8 instances (a-h) — *trigger counter*

```lisp
(gear trig deno mul add)
```

Counts trigger pulses. Ramps up for `deno` triggers, then ramps back down, creating a triangle-shaped counter pattern. Useful for building rhythmic patterns and drum machine logic.

- **trig**: incoming pulses to count
- **deno**: count length (reverses direction after this many)

```lisp
(gear (dust 10) 10)              ; count random pulses
(gear (horn 64 64) (bar 12 44))  ; count oscillator zero-crossings
```

---

## Noise

---

### `smoke`

8 instances (a-h) — *white noise*

```lisp
(smoke mul add)
```

White noise generator. No input parameters beyond mul/add.

```lisp
(smoke)                          ; full-amplitude noise
(smoke 20)                       ; attenuated noise
(wave (smoke 20) 4 (bar))       ; filtered noise
(bar (smoke))                    ; bar modulates noise amplitude
```

---

### `dust`

8 instances (a-h) — *random pulses*

```lisp
(dust speed mul add)
```

Generates random impulse triggers at a controllable rate. Essential for triggering granular synthesis, strings, filters, etc.

- **speed**: rate of pulses (higher = more frequent)

```lisp
(dust 4)                          ; slow random triggers
(dust (bar 64) 20)               ; bar controls trigger rate
(fog (dust (bar)) 12 64 (smoke 4 35) 64)  ; dust triggers granular grains
```

---

## Granular Synthesis

The granular opcodes each contain a "string quartet" of four internal voices. A conductor (the trigger input) fires each voice in turn. Each voice memorizes its parameters and plays until triggered again. With fast enough triggers and short grains, you get the classic granular cloud effect.

---

### `fog`

4 instances (a-d) — *triangular grains*

```lisp
(fog trig swnu swde honu hode mul add)
```

Four triangular grains per instance (16 total across all instances). Each grain is a `swoop` envelope multiplied by a `horn` oscillator.

- **trig**: fires the next grain in the quartet
- **swnu**: envelope speed (numerator) — how fast the grain envelope rises/falls
- **swde**: envelope width (denominator) — the grain duration
- **honu**: grain pitch (horn numerator)
- **hode**: grain pitch (horn denominator)

```lisp
(fog (dust (bar)) 12 64 (smoke 4 35) 64)
; dust triggers grains at bar-controlled rate
; envelope: swnu=12, swde=64
; pitch: randomized by smoke, centered around 35, deno=64
```

Feed `smoke` (noise) to the pitch parameters and `dust` to the trigger for classic Brownian-walk granular synthesis.

---

### `haze`

4 instances (a-d) — *sawtooth grains*

```lisp
(haze trig swnu swde sanu sade mul add)
```

Same as fog, but uses sawtooth waves instead of triangles for the grain oscillator. Brighter, more harmonically rich grains.

- **trig**: fires next grain
- **swnu**: envelope speed
- **swde**: envelope width
- **sanu**: grain pitch (saw numerator)
- **sade**: grain pitch (saw denominator)

```lisp
(haze (dust 2) 8 64 (smoke 3 40) 64)
```

---

### `swamp`

4 instances (a-d) — *swooping grains*

```lisp
(swamp trig swnu swde honu hode mul add)
```

Like fog, but the swoop envelope is added to the horn's denominator, making the grains **swoop in pitch** — like swamp creatures. The grain pitch bends as the envelope rises and falls.

Same parameters as fog — the difference is entirely in how the envelope interacts with the oscillator pitch.

```lisp
(swamp (dust (bar)) 12 64 (smoke 4 35) 64)
; same triggering pattern as fog, but grains pitch-bend
```

---

## Filters

---

### `wave`

8 instances (a-h) — *resonant lowpass filter*

```lisp
(wave inn q freq mul add)
```

A resonant low-pass filter based on the wave equation.

- **inn**: input signal to filter
- **q**: resonance / damping — lower values = more ringing. `1` = maximum resonance (practically self-oscillating)
- **freq**: cutoff frequency

```lisp
(wave (smoke 20) 4 (bar))              ; filtered noise, bar controls cutoff
(wave (saw 12 64) 10 (bar))            ; filtered saw wave
(wave (dust (bar 64) 20) 1 (togo (minor) () 24 25 32))  ; triggered filter pings
```

---

### `salt`

4 instances (a-d) — *resonant highpass filter*

```lisp
(salt inn q freq mul add)
```

High-pass version of wave. Same parameters, opposite frequency response.

```lisp
(salt (horn 64 64) 4 (bar))   ; highpass horn, bar controls cutoff
```

---

### `water`

4 instances (a-d) — *triggered filter pings*

```lisp
(water trig q freq mul add)
```

A cluster of four triggered wave filters — like fog but with filters instead of oscillators. Each trigger fires one filter in the cluster.

- **trig**: fires the next filter voice
- **q**: resonance
- **freq**: center frequency

```lisp
(water (dust (bar 64)) 4 (smoke 10 34))
; dust triggers filter pings, smoke randomizes frequency
```

---

### `slew`

8 instances (a-h) — *asymmetric slew limiter*

```lisp
(slew inn upp don mul add)
```

Smooths sharp transitions with separate rates for rising and falling. Acts as a portamento/glide effect or an asymmetric filter.

- **inn**: input signal
- **upp**: how fast the output can rise (higher = faster)
- **don**: how fast the output can fall

```lisp
(slew (minor) 100 1 (horn 66 60 32))
; button press rises fast (100), release falls slowly (1)
; used as an envelope to gate the horn

(horn (slew (togo (minor) () 24 32 36 48) 10 10) 64)
; slew smooths jumps between togo sequence values (portamento)
```

---

### `comb`

4 instances (a-d) — *comb filter / short delay*

```lisp
(comb inn nume deno fb mul add)
```

A comb filter (short delay with feedback). Shares delay buffer memory with string/zither/melody.

- **inn**: input signal
- **nume**: should be `1`
- **deno**: delay length / pitch
- **fb**: feedback amount (120 for gradual decay; omit for infinite sustain)

```lisp
(comb (saw 12 64 (bar)) 1 64 120)   ; saw through comb filter
(comb (smoke 20) 1 (bar) 120)       ; noise through pitch-controlled comb
```

---

## Strings

---

### `string`

4 instances (a-d) — *Karplus-Strong plucked string*

```lisp
(string trig nume deno fb mul add)
```

Physically-modeled plucked string using the Karplus-Strong algorithm. Shares delay buffer with comb/zither/melody.

- **trig**: pluck trigger (noise burst into delay line)
- **nume**: should be `1`
- **deno**: pitch (delay line length)
- **fb**: feedback / sustain (omit for infinite sustain, ~120 for natural decay)

```lisp
(string (minor) 1 64)              ; button plucks string
(string (minor) 1 64 120)          ; with natural decay
(string (dust 2) 1 (bar) 120)      ; random plucks, bar controls pitch
```

---

### `zither`

4 instances (a-d) — *quartet of strings*

```lisp
(zither trig deno mul add)
```

Four plucked strings per instance (16 total). Each trigger plucks the next string in the quartet, like fog's grain rotation but with strings.

- **trig**: pluck trigger
- **deno**: pitch

```lisp
(zither (dust (bar 64)) (smoke 10 34))
; random plucks, randomized pitch centered around 34
```

---

## Sequencing

---

### `togo`

8 instances (a-h) — *step sequencer*

```lisp
(togo uptrig dntrig value1 value2 value3 ...)
```

Steps through a list of values. Advances on `uptrig`, retreats on `dntrig`. The list can be any length.

- **uptrig**: trigger to advance to next value
- **dntrig**: trigger to retreat to previous value (use `()` for none)
- **liszt**: sequence of values to step through

```lisp
(togo (minor) (minorb) 24 25 32 33 36 40 48)
; minor a advances, minor b retreats through pitch sequence

(horn (togo (minor) () 24 32 36 48) 64)
; horn pitch follows the sequence
```

Reference a togo to read its current value without advancing:

```lisp
(togo (minor) () 24 32 36 48)     ; set up the sequence
(horn (togo) 64)                   ; read current value for horn pitch
(saw (togo) 32)                    ; same value drives saw pitch too
```

---

### `salsa`

8 instances (a-h) — *sample and hold*

```lisp
(salsa trig inn mul add)
```

Captures and holds a value. On each trigger, it samples the input and holds that value until the next trigger.

- **trig**: when to sample
- **inn**: signal to sample

```lisp
(horn (salsa (dust 10) (smoke)) 64)
; on each dust trigger, capture a random noise value and hold it as horn pitch
; creates a random melody that changes at dust rate
```

---

### `sauce`

8 instances (a-h) — *sample rate reducer*

```lisp
(sauce per inn mul add)
```

Slows down the effective sample rate of a signal. Only updates the output every `per` samples, holding the previous value between updates. Creates lo-fi / bitcrushed effects.

- **per**: period (2 = half speed, 10 = 1/10th speed)
- **inn**: input signal

```lisp
(sauce 10 (smoke))               ; noise at 1/10th sample rate
(sauce 80 (wave (smoke) 8 64))   ; heavily reduced filtered noise
```

---

## Waveshapers and Math

---

### `mul`

1 instance — *multiply/scale*

```lisp
(mul inn mul add)
```

Explicit multiplication with scaling. Equivalent to using an opcode's built-in mul parameter.

```lisp
(mul (horn 64 64) (bar))         ; same as (horn 64 64 (bar))
(mul (horn 64 64) 64)            ; horn at half volume
```

---

### `add`

1 instance — *addition/superposition*

```lisp
(add signal1 signal2 ...)
```

Sums multiple signals. Same behavior as what `left` and `right` do internally.

```lisp
(left (add (horn 64 64) (saw 64 64)))  ; mix horn and saw
```

---

### `reflect`

1 instance — *waveshaper (bounce)*

```lisp
(reflect inn oth mul add)
```

Waveshaper that reflects the signal when it hits a threshold — like a ball bouncing off a wall. Creates harmonic distortion.

- **inn**: input signal
- **oth**: threshold / reflection point

```lisp
(reflect (horn 64 64) (corp))    ; antenna controls reflection point
```

---

### `return`

1 instance — *waveshaper (fold)*

```lisp
(return inn oth mul add)
```

Waveshaper that folds the signal back to zero at the threshold. Different harmonic character than reflect.

- **inn**: input signal
- **oth**: fold threshold

```lisp
(return (horn 64 64) (corp))
```

---

### `and`

1 instance — *bitwise AND*

```lisp
(and inn oth mul add)
```

Bitwise AND of two signals. Useful for waveshaping and logic operations.

```lisp
(and (horn 64 64) (corp))
```

---

### `xor`

1 instance — *bitwise XOR*

```lisp
(xor inn oth mul add)
```

Bitwise XOR of two signals. Creates harsh, digital-sounding distortion.

```lisp
(xor (horn 64 64) (corp))
```

---

### `modo`

1 instance — *unscaled multiply (wrap)*

```lisp
(modo inn mod mul add)
```

Multiplies two signals without dividing back down — the result wraps on overflow. Creates extreme, circuit-bending-style distortion. Very loud — attenuate with mul.

```lisp
(modo (horn 64 64) (corp))       ; antenna-controlled wrapping distortion
```

---

### `square`

1 instance — *comparator*

```lisp
(square inn oth mul add)
```

Compares the input against a threshold. Outputs high when input exceeds the threshold, low otherwise. Converts any signal into a square wave.

- **inn**: input signal
- **oth**: comparison threshold

Attenuate the output with mul to avoid clipping:

```lisp
(square (horn 64 64) 0 10)       ; horn to square wave, attenuated to 10
(square (mount 64 64) 1 1 32)    ; slow square from LFO, with offset
```

---

### `short`

1 instance — *16-bit constant*

```lisp
(short bigg smal)
```

Constructs a 16-bit value from two 8-bit parts. Gives much finer pitch resolution than a single 8-bit atom — essential for difference tones and slow beating.

- **bigg**: upper 8 bits
- **smal**: lower 8 bits

```lisp
(right
  (horn (short 110 20) 50)
  (hornb (short 111 20) 50))     ; two horns tuned very close: slow beating
```

You can modulate either byte:

```lisp
(horn (short 64 (corp)) 64)     ; antenna fine-tunes pitch
```

---

### `negwon`

1 instance — *negative one*

```lisp
(negwon)
```

Returns -1. Needed because -1 (byte value 255) is reserved as the bytecode for `(`. Rarely needed in practice.

```lisp
(horn (negwon) 61)              ; equivalent to (horn -1 61)
```

---

## Utility

---

### `wheel`

8 instances (a-h) — *variable reference*

```lisp
(wheel upp don mul add)
```

A value that changes over time — goes up when `upp` is positive, down when `don` is positive. Like a manual voltage that you push around with signals.

- **upp**: signal to push the value up
- **don**: signal to push the value down

```lisp
(wheel (barc) (bard))            ; two bars push the value up/down
(horn (wheel (minor) (minorb)) 64)  ; buttons nudge pitch up/down
```

---

### `leak`

4 instances (a-d) — *DC offset removal*

```lisp
(leak inn nume mul add)
```

Very low frequency highpass filter — removes DC offset from a signal. Useful after operations that can introduce offset (waveshaping, modo, etc.).

- **inn**: input signal
- **nume**: leak rate

```lisp
(leak (corp) 10)                 ; remove DC from antenna signal
```

---

### `press`

4 instances (a-d) — *compressor*

```lisp
(press inn att dec thresh mul add)
```

Dynamic range compressor.

- **inn**: input signal
- **att**: attack time
- **dec**: decay/release time
- **thresh**: compression threshold

```lisp
(press (horn 64 64) 10 20 64)   ; compress horn output
```

---

### `worm`

4 instances (a-d) — *rectifier with envelope*

```lisp
(worm inn mul add)
```

Rectifies the signal (absolute value) and applies a decay envelope — like an analog diode + capacitor circuit. Useful for envelope following.

```lisp
(worm (wind))                    ; envelope follower on microphone
```

---

## Mode Switches

---

### `arab`

1 instance — *unsigned math mode*

```lisp
(arab expression1 expression2 ...)
```

Switches to unsigned math (0-254) for everything inside. Particularly useful for granular synthesis where grain envelopes should be strictly positive.

```lisp
(arab (fog (dust 1) 8 84 (smoke 3 22) 5))
```

---

### `dirac`

1 instance — *signed math mode (default)*

```lisp
(dirac expression1 expression2 ...)
```

Switches back to signed math (-128 to 127). This is the default mode.

```lisp
(arab (fog (dust 1) 8 84 (smoke 3 22) 5))
(dirac (horn 64 64))             ; back to signed
```

---

## Control Flow

---

### `jump`

1 instance — *situation change*

```lisp
(jump trig)
```

Jumps to a different situation when triggered. The trigger value determines how many situations to jump (positive = forward, negative = backward). Only jumps once per cycle.

```lisp
(jump (tar 1))                   ; orange button jumps forward 1
(jump (tar 1 (major 1)))         ; tar or major button jumps
```

---

### `bend`

1 instance — *situation change (raw)*

```lisp
(bend inn)
```

Like jump but less refined — triggers a situation change when the input is non-zero. Used when you want continuous situation-bending rather than discrete jumps.

```lisp
(bend (bar))                     ; bending bar changes situation
```

---

### `srate`

1 instance — *sample rate control*

```lisp
(srate inn)
```

Changes the global sample rate. Higher values = lower rate = less CPU load. Useful for complex patches that would otherwise overwhelm the processor.

```lisp
(srate 18)                       ; reduce sample rate
```

---

## Extended Opcodes

These opcodes were originally documented for the Shtar but work on the Shnth as well.

---

### `melody`

4 instances (a-d) — *signal recorder/player*

```lisp
(melody gate inn nume skip mul add)
```

An 8-bit signal recorder that captures and plays back patterns. Shares delay buffer memory with string/comb/zither.

- **gate**: when > 0, records the input. When 0, plays back.
- **inn**: signal to record
- **nume**: playback speed (positive = forward, negative = retrograde/reverse)
- **skip**: trigger to skip ahead in the recording

Melody requires two calls — one for recording (insertion) and one for playback (erasure):

```lisp
; record bar into melody when tar is held, play back otherwise
(melody (tar) (bar) 1 ())        ; recording pass
(horn (melody) 64)               ; read playback as pitch
```

---

### `scale`

4 instances (a-d) — *signal scaler / exponential curve*

```lisp
(scale inn mul add)
```

Converts a linear input into a scaled output. Originally designed to convert Shtar fret positions to 17-tone equal temperament, but works as a general exponential/dB curve on any signal.

```lisp
(horn (scale (bar)) 22)          ; bar through exponential curve drives horn
```

---

### `ladder`

4 instances (a-d) — *lookup table*

```lisp
(ladder inn value1 value2 value3 ... value32)
```

Maps an input value to one of 32 entries in a lookup table. The input selects which table entry to output.

- **inn**: index input
- **liszt**: up to 32 values

```lisp
(horn (ladder (bar) 24 24 36 36 40 40 36 36 32 32 30 30 27 27 24 24) 64)
; bar position selects from a table of pitch values
```

---

## Shtar Aliases

The Shtar has its own set of hardware input opcodes for its physical sensors (frets, knobs, bridge, etc.). These are compiled by the same Shlisp compiler and share bytecode addresses with Shnth input opcodes. On a Shnth, calling a Shtar opcode is equivalent to calling the Shnth opcode at the same address — they're aliases.

| Shtar Opcode | Bytecode | Shnth Equivalent | Shtar Hardware |
|---|---|---|---|
| `finger` | 0x01 | `wind` | Active fret position (32 values) |
| `plank` a-b | 0x02 | `corp` a-b | All fret bits (32-bit value) |
| `top` | 0x04 | `bar` a | Top knob |
| `bot` | 0x05 | `bar` b | Bottom knob |
| `heart` | 0x06 | `bar` c | Heart-shaped chamber sensor |
| `bridge` | 0x07 | `bar` d | String bridge sensor |
| `brass` a-d | 0x08 | `minor` a-d | Brass-marked frets |
| `steel` a-d | 0x0C | `major` a-d | Steel-marked frets |

If you encounter these names in example patches or tutorials, mentally substitute the Shnth equivalent. For instance, a Shtar patch using `(horn (finger) 22)` would be reading `wind` (the mic) on a Shnth — not particularly useful. But `(horn 64 64 (brass))` on a Shnth is just `(horn 64 64 (minor))` — reading the lower buttons.
