# Shlisp Language Reference

Shlisp is the programming language for Shbobo instruments. It is a DSP bytecode language loosely based on Lisp, designed for programming synthesis patches on the Shnth's ARM Cortex M3 chip. You write Shlisp as text files on a host computer, then compile and upload them to the device over USB.

This document covers how the language works. For the complete list of opcodes and what they do, see [opcode-reference.md](opcode-reference.md). For how the Shnth processes everything under the hood, see [shnth-internals.md](shnth-internals.md).

---

## The Four Bracket Types

Everything in Shlisp is built from four kinds of bracketed expressions. Internally, the compiler and the Fish GUI each give these types a name:

| Name | Brackets | Purpose |
|------|----------|---------|
| **Fish** | `( )` | S-expressions — signal processing operations |
| **Soup** | `{ }` | Situations — patches/presets |
| **Tank** | `[ ]` | M-expressions — opcode instance references |
| **Boat** | `< >` | Meta-layer — compile-time Lisp code generation |

These names show up in the source code (`TFISH`, `TSOUP`, `TTANK`, `TBOAT` in `minilisp.c`) and as visual block shapes in the Fish GUI editor. They are also registered as primitive functions in the meta-layer, so you can construct any bracket type programmatically inside `< >` code — e.g. `<tank horn a>` builds `[horn a]` at compile time.

The rest of this section covers each type in detail.

---

## Expressions

Shlisp has two core expression types, borrowed from vintage Lisp terminology:

### S-Expressions (Signal Expressions)

Enclosed in parentheses `( )`. These are the main building blocks of Shlisp — each one represents a signal processing operation with its parameters:

```lisp
(horn 64 64)
```

An s-expression always starts with an opcode (here `horn`, a triangle wave), followed by its parameters. S-expressions can be nested — the output of one becomes a parameter of another:

```lisp
(horn (saw 55 32) 10)
```

Here `saw` generates a sawtooth wave, and its output modulates the pitch of `horn`. This is FM synthesis in one line.

### M-Expressions (Musical Expressions)

Enclosed in square brackets `[ ]`. These are explicit opcode references with instance letters. Each synthesis opcode has multiple independent instances (4 or 8 depending on the opcode), identified by letters a through h:

```lisp
([horn a] 64 64)
([horn b] 55 32)
```

These are two separate triangle oscillators running independently.

**Shorthand:** When you only use one instance, you can drop the brackets and instance letter entirely:

```lisp
(horn 64 64)       ; same as ([horn a] 64 64)
(saw 12 64)        ; same as ([saw a] 12 64)
```

When you use multiple instances of the same opcode, you append the instance letter directly to the name:

```lisp
(horn 64 64)       ; instance a (implicit)
(hornb 55 32)      ; instance b
(hornc 48 10)      ; instance c
```

This shorthand is what you'll see in most patches. The square bracket form `[horn a]` is the formal notation; the bare form `horn` / `hornb` / `hornc` is the practical one.

---

## Situations (Soup)

Situations are patches or presets — called **soup** internally. They are enclosed in curly braces `{ }` and represent a complete synthesis configuration. You can write up to 256 situations in a single Shlisp program:

```lisp
; situation 0: a simple horn
{(left (horn 64 64))}

; situation 1: filtered noise
{(left (wave (smoke) 4 (bar)))}
```

You navigate between situations at runtime using `jump` or `bend`:

```lisp
{(left (horn 64 64))
 (jump (tar 1))}       ; pressing tar jumps forward one situation

{(left (wave (smoke) 4 (bar)))
 (jump (tar 1))}       ; pressing tar jumps forward again (wraps around)
```

The `jump` opcode takes a trigger value — when non-zero, it jumps that many situations forward (or backward if negative). The `tar` button (the orange button on the Shnth) is the conventional trigger for jumping.

### Why Situations Matter

Situations let you pack multiple patches into one program and switch between them live. A situation is not just "a preset you recall" — it's a complete re-routing of the synthesis engine. The device stores up to 256 situation entry points in a vector table, and jumping between them is instantaneous.

---

## Numbers and Atoms

The fundamental data type in Shlisp is the **atom** — an 8-bit value. How it's interpreted depends on the current math mode:

| Mode | Range | Description |
|------|-------|-------------|
| **Dirac** (default) | -128 to 127 | Signed — signals swing positive and negative |
| **Arab** | 0 to 254 | Unsigned — signals are always positive |

### Reserved Values

Two values cannot be used directly as atoms because they are bytecode control characters:

- **0** is the bytecode for `)` — to get zero, use an empty s-expression: `()`
- **-1** (which equals 255 unsigned) is the bytecode for `(` — to get -1, use `(negwon)`

In practice, you rarely need either of these edge cases.

### 16-Bit Precision with `short`

By default, all values are 8-bit. When you need finer pitch control (especially for difference tones or beating effects), use `short` to construct a 16-bit value:

```lisp
(right
  (horn (short 110 20) 50)
  (hornb (short 111 20) 50))
```

The two horns are tuned extremely close together, creating a slow beating pattern that would be impossible with 8-bit precision alone.

---

## Math Modes: Dirac and Arab

Shlisp has two math modes that change how numbers are interpreted:

### Dirac (Default)

Signed arithmetic. Signals range from -128 to 127. This is the natural mode for audio — waveforms swing above and below zero.

```lisp
(horn 64 64)   ; standard signed triangle wave
```

### Arab

Unsigned arithmetic. Signals range from 0 to 254. Named as an homage to ancient Arabic algebra, which had no negative numbers.

```lisp
(arab
  (horn 200 129))  ; unsigned — note values above 127
```

Arab mode is particularly useful for granular synthesis, where grain envelopes need to be strictly positive. The `swoop` opcode (a one-shot triangle envelope) produces a double peak in Dirac mode (one positive, one negative) but a clean single envelope in Arab mode.

To switch back to signed math, use `dirac`:

```lisp
(arab
  (fog (dust 1) 8 84 (smoke 3 22) 5))
(dirac
  (horn 64 64))  ; back to signed
```

Both `arab` and `dirac` take a list of expressions to wrap — everything inside the parentheses runs in that mode.

---

## The Mul/Add Convention

Most opcodes end with two optional parameters: **mul** and **add**. This convention comes from SuperCollider.

### Mul (Multiply/Scale)

Mul scales the output of an opcode. It works as:

```
output = signal * mul / 128
```

- `127` = full amplitude (almost 1.0)
- `64` = half amplitude
- `1` = nearly silent
- `-128` = full inverted amplitude

Think of it like a volume control from 0 to 128.

```lisp
(horn 64 64 (bar))    ; bar sensor controls amplitude of horn
(horn 64 64 64)       ; horn at half volume
```

### Add

Add offsets the signal after multiplication:

```lisp
(horn 64 64 (bar) 29)  ; scale by bar, then add 29
```

### Three Equivalent Forms

These all mean the same thing — "multiply horn by bar":

```lisp
(horn 64 64 (bar))     ; mul parameter
(mul (horn 64 64) (bar))  ; explicit mul opcode
(bar (horn 64 64))     ; bar with horn as its mul parameter
```

The third form works because hardware input opcodes (bar, corp, etc.) also accept mul and add parameters. Their mul parameter multiplies their reading by whatever signal you pass.

---

## Pitch: Just Intonation with Nume and Deno

Shlisp specifies pitch using **ratios**, not frequencies or MIDI notes. Each oscillator takes two pitch parameters:

- **Nume** (numerator): Controls the harmonic speed — how fast the waveform cycles
- **Deno** (denominator): Controls the undertone depth — the waveform's amplitude bounds

Together they form a ratio that determines pitch. This is Just Intonation — pitches are related by integer ratios rather than equal-tempered logarithmic steps.

```lisp
(horn 64 64)    ; ratio 64/64 = 1/1 (fundamental)
(horn 64 32)    ; ratio 64/32 = 2/1 (octave up)
(horn 64 128)   ; ratio 64/128 = 1/2 (octave down)
(horn 96 64)    ; ratio 96/64 = 3/2 (perfect fifth)
```

### Tuning Movement Styles

Peter Blasser describes two ways to move through pitch space:

- **Kingal**: Moving nume and deno separately (adjusting ratio components independently)
- **Queenal**: Moving through a pre-sorted list of all possible ratios chromatically — at high prime limits this sounds almost like a continuous glissando

---

## Nesting and Signal Flow

The power of Shlisp comes from nesting s-expressions. Any parameter of an opcode can be replaced with another s-expression, whose output becomes that parameter's value:

```lisp
; static pitch
(horn 64 64)

; pitch modulated by another horn (FM synthesis)
(horn (hornb 55 32) 10)

; pitch modulated by bar sensor
(horn (bar) 64)

; amplitude modulated by bar
(horn 64 64 (bar))

; pitch FM'd by a horn whose amplitude is controlled by bar
(horn (hornb 55 32 (bar) 29) 10)
```

### Reading Order

Read from inside out. The innermost expressions compute first, and their results feed outward:

```lisp
(wave (dust (bar 64) 20) 1 (togo (minor) (minorb) 24 25 32 33))
```

1. `(bar 64)` — read bar sensor, scale to half
2. `(dust ... 20)` — generate random pulses at a rate controlled by bar
3. `(togo ...)` — step through pitch sequence on button presses
4. `(wave ...)` — filter the dust through a resonant lowpass at the togo-controlled frequency

---

## Superposition (Mixing Signals)

`left` and `right` are the audio output opcodes, and they accept any number of signals. All signals passed to them are summed together:

```lisp
(left
  (horn 82 10)
  (hornb 83 10)
  (hornc 84 10)
  (hornd 85 10))   ; four detuned horns mixed to left output
```

This additive mixing is called **superposition** in Shlisp terminology.

---

## Opcode Referencing

Each opcode instance maintains its own internal state (phase, filter memory, etc.). When you call an opcode with parameters, it advances its state and returns the new value.

But you can also **reference** an opcode — call it with no parameters — to read its current value without changing it:

```lisp
(horn 64 64)       ; compute horn a, advancing its phase
(left
  (hornb (horn) 10))  ; reference horn a's current value as FM input to horn b
```

The empty call `(horn)` reads the current value of horn instance a without modifying it. This lets you set up one oscillator and then use its output in multiple places.

---

## Dynamic Opcode Selection

You can use a signal to dynamically choose which opcode runs. This is done by using an s-expression where an opcode name would normally go:

```lisp
((corp 4 saw) 21 32)
```

Here `corp` (antenna) is scaled down to 4 values and offset by the opcode number for `saw`. As you move your hand over the antenna, the synthesis morphs between different opcodes (saws and horns). This is a powerful live performance technique.

---

## Comments

Lines starting with `;` are comments:

```lisp
; this is a comment
{(left
  (horn 64 64)    ; inline comment: a simple triangle wave
)}
```

---

## Program Structure

A complete Shlisp program looks like this:

```lisp
; my first patch
{                              ; begin situation 0
  (left
    (horn 64 64 (bar))         ; triangle wave, bar controls volume
    (hornb 96 64 (barb)))      ; second horn, a fifth up
  (right
    (saw 64 64 (barc))         ; sawtooth on right channel
    (sawb 48 10 (bard)))       ; second saw
  (jump (tar 1))               ; orange button jumps to next situation
}

{                              ; begin situation 1
  (left
    (wave (smoke 20) 4 (bar))) ; filtered noise
  (right
    (waveb (smoke 20) 4 (barb)))
  (jump (tar 1))
}
```

### Formatting Conventions

- Indent deeper as you nest more
- Match every `(` with a `)`
- Match every `{` with a `}`
- One situation per `{ }` block
- Comments with `;` to document what each part does

---

## The Meta-Layer (Boat)

Shlisp has an advanced meta-programming layer — called **boat** internally — that uses `< >` as delimiters. This is a minimal but real Lisp interpreter running on the host side — it generates Shlisp bytecode programmatically before uploading it to the device.

```lisp
<@ f1 <~ 128>>           ; define f1 as a random number 0-127
<@ ndo <# (n body)        ; define ndo as a loop function
  <? n body
    <ndo <- n 1> body>>>>

<ndo 4 (horn <f1> 15)>   ; generate 4 horn instances with random pitches
```

Key meta-layer constructs:
- `<@ name value>` — define a variable
- `<# (args) body>` — lambda (anonymous function)
- `<~ n>` — random number from 0 to n-1
- `<? cond then else>` — conditional
- `<+ a b>`, `<- a b>`, `<* a b>` — arithmetic
- `<$ value>` — print (for debugging)

The four bracket type names are also available as primitive functions inside the meta-layer, so you can construct any expression type dynamically:

```lisp
<tank horn a>              ; builds [horn a] — an m-expression
<fish (horn 64 64)>        ; builds ((horn 64 64)) — an s-expression
<soup (left (horn 64 64))> ; builds {(left (horn 64 64))} — a situation
```

This is how generative patches work — they use `<tank ...>` to build opcode references on the fly, allowing things like randomized opcode selection or recursive patch generation.

This is for advanced generative patching — algorithmically creating patches with randomization, recursion, and iteration. Most patches don't use it.

---

## Common Patterns

### Bar as Envelope (VCA)

```lisp
(horn 64 64 (bar))    ; squeezing bar controls volume
```

### Bar as Pitch Control

```lisp
(horn (bar) 64)       ; bending bar controls pitch
```

### FM Synthesis

```lisp
(horn (hornb 55 32) 10)   ; hornb frequency-modulates horn
```

### Granular with Random Pitch

```lisp
(arab (fog (dust (bar)) 12 64 (smoke 4 35) 64))
; dust triggers grains, smoke randomizes grain pitch
```

### Sequenced Melody

```lisp
(horn (togo (minor) (minorb) 24 25 32 33 36 40 48) 64)
; buttons step through pitch sequence
```

### Portamento / Glide

```lisp
(horn (slew (togo (minor) () 24 32 36 48) 100 1) 64)
; slew smooths the jumps between togo values
```

### Filtered Noise

```lisp
(wave (smoke 20) 4 (bar))
; white noise through resonant lowpass, bar controls cutoff
```

### Plucked String

```lisp
(string (minor) 1 64)
; button pluck, Karplus-Strong synthesis
```
