# Shnth Internals

How the Shnth works underneath — from the chip to the sound.

---

## Hardware Overview

The Shnth is a handheld digital synthesizer built around an **STM32F103RCT6** chip — an ARM Cortex M3 running at 72 MHz with 32-bit integer math only (no floating point unit). It connects to a host computer via USB for programming and battery charging, and outputs 16-bit stereo audio through a 3.5mm jack.

### Physical Interface

| Component | Count | Shlisp Name | Description |
|-----------|-------|-------------|-------------|
| Bars | 4 | `bar` a-d | Wooden flex sensors on top face |
| Major buttons | 4 | `major` a-d | Upper row of black pushbuttons |
| Minor buttons | 4 | `minor` a-d | Lower row of gray pushbuttons |
| Antennae | 2 | `corp` a-b | Woven capacitive sensors on back |
| Microphone | 1 | `wind` | Under the hood |
| Tar button | 1 | `tar` | Orange center button |
| LEDs | 8 | `lights` | 2 per bar, upper row |
| Audio out | 1 | `left`, `right` | 1/8" stereo jack (top) |
| Audio in | 1 | — | 1/8" jack (bottom) |
| USB B | 1 | — | Programming and charging |
| Power switch | 1 | — | On toward USB, off toward edge |

The antennae (`corp`) detect proximity of flesh — they're capacitive, not resistive. They can be **tared** (zeroed) by pressing the orange button.

### Power

Internal NiMH batteries trickle-charge whenever USB is connected. The power switch must be off during storage to preserve battery. The device runs standalone on battery for several hours.

---

## Architecture: Three Layers

The Shnth's software stack has three distinct layers:

### Layer 1: The Bulletproof Base

This code lives in protected flash and is never overwritten by normal operation:

- **USB HID stack** — handles host communication via SetReport/GetReport
- **ADC loop** — reads all sensors (bars, buttons, antennae, mic) continuously
- **DAC output** — drives the audio output
- **SysTick timer** — manages sample timing
- **Theremin timers** — specialized timers for capacitive antenna sensing

This is the "BIOS" of the Shnth. It always works, even if you upload broken synthesis code.

### Layer 2: The Synthesis Matrix (Cuisine)

This is the DSP engine — a matrix of opcode implementations written in ARM assembly. Each opcode (horn, saw, fog, wave, etc.) is a function pointer in this matrix. When the bytecode interpreter encounters an opcode number, it jumps to the corresponding matrix entry and executes it.

The matrix can be reprogrammed by uploading new "cuisine" — a `.bin` file containing replacement assembly code for the opcodes. This is essentially reflashing the synthesizer's audio firmware:

```
shlisp -b../shnth.bin patch.txt
```

This is rarely needed. The standard cuisine (`shnth.bin`) contains all the opcodes documented in the opcode reference. You'd only change cuisine if you wanted to write entirely new DSP primitives in ARM assembly.

### Layer 3: The Bytecode (Your Patch)

This is what you program with Shlisp. It occupies up to **64KB of flash memory** and consists of:

- A **situation vector table** — up to 256 entries, each pointing to the start of a situation's bytecode
- The **bytecode stream** — compiled s-expressions and m-expressions

When you run `shlisp patch.txt`, the host-side compiler:
1. Parses your text into s-expressions and m-expressions
2. Converts opcode names to their bytecode numbers (from the token table)
3. Encodes parameters as byte values
4. Builds the situation vector table
5. Transmits everything over USB in 8-byte chunks via HID SetReport

---

## Bytecode Encoding

Shlisp bytecode is remarkably simple. The compiled output is a stream of bytes where:

- **255 (0xFF)** = open parenthesis `(`
- **0 (0x00)** = close parenthesis `)`
- **1-254** = either an atom value or an opcode number

Every opcode has a base number defined in the token table (`tokes.c`). For opcodes with multiple instances, the instance letter offsets from the base:

| Opcode | Base | Instances | Range |
|--------|------|-----------|-------|
| `horn` | 0x10 | 8 (a-h) | 0x10-0x17 |
| `saw` | 0x18 | 8 (a-h) | 0x18-0x1F |
| `fog` | 0x50 | 4 (a-d) | 0x50-0x53 |
| `wave` | 0x70 | 8 (a-h) | 0x70-0x77 |
| `string` | 0x60 | 4 (a-d) | 0x60-0x63 |

So when the bytecode interpreter reads `0x11`, it knows that's `horn b` (base 0x10 + offset 1).

### The Parentheses Are Real

Unlike most compilers that strip delimiters, Shlisp sends the parentheses directly as bytes 255 and 0. The embedded interpreter uses them for flow control — 255 means "start evaluating a new expression" and 0 means "this expression is done, return the result." This is why you cannot use 0 or -1 (255) as literal atom values in your patches.

---

## The Synthesis Loop

On every audio sample, the ARM chip does the following:

1. **Read the situation vector** to find the current situation's bytecode offset
2. **Walk the bytecode stream**, interpreting opcodes as they appear:
   - When it hits 255 (open paren): push context, prepare for a new opcode
   - When it hits an opcode number: look up the function in the synthesis matrix
   - When it hits an atom (number): pass it as a parameter to the current opcode
   - When it hits 0 (close paren): execute the opcode with its collected parameters, return the result
3. **Execute each opcode function** in the matrix — these are hand-written ARM assembly routines that perform the actual DSP (advancing oscillator phase, computing filter state, etc.)
4. **Sum results** into left and right output buffers
5. **Write to DAC** for audio output

This happens at the device's sample rate (adjustable with the `srate` opcode). The entire synthesis engine is a bytecode interpreter running on every single sample.

### Fixed-Point Integer Math

The ARM Cortex M3 has no floating-point unit. All DSP is done with 32-bit integers, but the signal patching layer uses 16-bit values, and the bytecode parameters are 8-bit.

The `mul` parameter demonstrates the fixed-point convention:

```
output = (signal * mul) >> 7    ; divide by 128
```

This keeps signals within range without floating-point normalization. A mul of 127 passes the signal at nearly full amplitude; 64 is half; 1 is nearly silent.

The oscillators use the **nume/deno** ratio system for pitch. The triangle wave, for example, has an internal accumulator that increments by `nume` each sample and reverses direction when it reaches `deno` (or `-deno`). This naturally produces Just Intonation relationships — a 3/2 ratio gives a perfect fifth, 2/1 gives an octave.

### Opcode State

Each opcode instance maintains persistent state between samples:
- Oscillators store their phase accumulator
- Filters store their delay line / resonance state
- Strings and combs store their delay buffer
- Envelopes store their current position

When you call an opcode with parameters, it advances its state and returns the current output value. When you call it with no parameters (a reference), it just returns the current value without advancing. This is how you can set up an oscillator once and read it multiple times.

---

## Memory Layout

| Region | Size | Contents |
|--------|------|----------|
| Protected flash | — | USB stack, ADC/DAC, timers (Layer 1) |
| Matrix flash | — | Opcode implementations / cuisine (Layer 2) |
| Bytecode flash | 64KB | Compiled Shlisp program (Layer 3) |
| Situation vector | 512B | Up to 256 x 16-bit offsets into bytecode |
| Opcode state RAM | — | Per-instance state for all opcodes |
| Delay line RAM | — | Shared buffer for string, comb, zither, melody |

The string/comb/zither/melody opcodes share the same delay buffer memory. This is why these opcodes have only 4 instances each — the available RAM limits how many delay lines can exist simultaneously.

---

## USB Communication

The Shnth appears as a USB HID device (not an audio device or serial port). Communication uses HID reports:

- **SetReport** (host to device): Used to upload bytecode, 8 bytes at a time. The stream is terminated by sending a report smaller than 8 bytes.
- **GetReport** (device to host): Used to read sensor data from the device. This is how host applications like Fish and Justints receive bar, button, antenna, and microphone data.

The USB vendor/product IDs are both `0x6666` for Shnth (and `0x7777` for Shtar product ID). On Linux, you need udev rules to access the device without root:

```
SUBSYSTEM=="usb", ATTR{idVendor}=="6666", ATTR{idProduct}=="6666", MODE="0666"
```

---

## The Upload Process

When you run `shlisp patch.txt`:

1. **Tokenize**: The host-side C program reads your `.txt` file and tokenizes it
2. **Compile**: Converts opcode names to byte values using the token table, builds situation vectors
3. **Connect**: Opens the USB HID connection to the Shnth
4. **Transmit bytecode**: Sends the situation vector table first (situation count + offsets), then the bytecode stream, all in 8-byte chunks
5. **Terminate**: Sends a final chunk smaller than 8 bytes to signal "done"
6. **Device starts running**: The Shnth immediately begins interpreting the new bytecode

If you include a `-b` flag with a `.bin` file, the firmware/cuisine is also uploaded after the bytecode, reprogramming the synthesis matrix itself.

---

## Orange Light Recovery Mode

If you upload a buggy patch and the Shnth freezes (the audio code is spinning out — the device itself is fine), recover it with Orange Light Mode:

1. Disconnect USB cable
2. Turn battery switch off (away from USB port)
3. Hold down the orange (tar) button
4. While holding, reconnect USB cable
5. Upload a known-good patch from the examples

In this mode, the synthesizer is completely off (preventing the broken code from running), but the USB stack still works so you can reprogram it. The device will also fast-charge batteries in this mode and automatically exit after about 2 minutes.

---

## Sample Rate

The default sample rate can be changed with the `srate` opcode:

```lisp
(srate 18)    ; lower value = higher rate (more CPU-hungry)
```

Lower values mean more samples per second, which gives better audio quality but more CPU load. If your patch has many opcodes, increasing the srate value (lowering the rate) prevents the chip from running out of processing time. Some example patches change srate per situation to balance complexity against quality.

---

## Host-Side Tools

| Tool | Description |
|------|-------------|
| `shlisp` | Command-line compiler/uploader (C program) |
| `Fish` | GUI patch editor (JUCE, now legacy) |
| `Jish` | GUI patch editor (Java, calls shlisp internally) |
| `Justints` | Integer-only synthesis visualizer, reads sensor data |

### Shlisp Command Line

```bash
shlisp patch.txt                    # compile and upload a patch
shlisp -h                           # list all opcodes with parameters
shlisp -g                           # read sensor data from device
shlisp -b../shnth.bin patch.txt     # upload with new cuisine/firmware
```

On macOS, the binary is `shlisp.app`. On Linux, `./shlisp`. On Windows, `shlisp.exe`.
