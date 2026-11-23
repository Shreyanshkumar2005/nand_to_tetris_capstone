# Capstone Project: Make the Computer Draw a Box

**Course:** Nand to Tetris – I (ETCCNT301)
**University:** School of Engineering & Technology, K.R. Mangalam University

| | |
|---|---|
| **Name** | Shreyansh |
| **Roll No.** | 2501010019 |
| **K (last two digits of roll no.)** | 19 |
| **K mod 3** | 1 → extra assembler feature: clear error messages with line numbers (see Part B) |
| **K mod 4** | 3 → box width = 4 words (64 pixels) |

---

## 1. Overview

This project makes the Hack computer display a black box on screen **while any key is pressed**, and clear it when the key is released. It is built in three parts:

- **Part A:** Build the computer (`CPU`, `Memory`, `Computer`) in HDL.
- **Part B:** Write a two-pass Hack assembler in Python.
- **Part C:** Write `Box.asm`, assemble it with my own assembler, and run it in the CPU Emulator.

---

## 2. My Box Specification

Calculated for K = 19:

| Property | Formula | My value |
|---|---|---|
| Starting row | `K` | 19 |
| Height | 20 rows | 20 |
| Width (pixels) | `16 × ((K mod 4) + 1)` | 64 |
| Width (words) | `(K mod 4) + 1` | 4 |
| Start address | `SCREEN + 32 × K` = `16384 + 32 × K` | 16992 |

**My box (K = 19):** starts at row 19 and covers rows 19–38 (20 rows tall). It is `16 × ((19 mod 4) + 1) = 16 × 4 = 64` pixels wide (4 words). The first word is at address `16384 + 32×19 = 16992`, and each row's 4 words are at `16992 + 32×i` to `16995 + 32×i` for `i = 0…19`. The last word is at `16995 + 32×19 = 17603`.

---

## 3. Repository Structure

```
capstone/
├── README.md
├── assembler.py
├── Box.asm
├── Box.hack
├── hdl/
│   ├── CPU.hdl
│   ├── Memory.hdl
│   └── Computer.hdl
├── screenshots/
│   ├── CPU_test.png
│   ├── Memory_test.png
│   ├── ComputerAdd_test.png
│   ├── ComputerMax_test.png
│   ├── ComputerRect_test.png
│   └── box_running.png
└── report.pdf
```

> Adjust folder names to match your actual layout.

---

## 4. Part A – The Computer (HDL)

**Files:** `CPU.hdl`, `Memory.hdl`, `Computer.hdl`

Built from my earlier lab chips (gates, ALU, registers, RAM, PC).

### Test results

| Chip | Test file | Result |
|---|---|---|
| CPU | `CPU.tst` | ☐ Pass |
| Memory | `Memory.tst` | ☐ Pass |
| Computer | `ComputerAdd.tst` | ☐ Pass |
| Computer | `ComputerMax.tst` | ☐ Pass |
| Computer | `ComputerRect.tst` | ☐ Pass |

Screenshots are in `screenshots/`.

### Built-in chips used (if any)

`<List any chip where you used the built-in version because your own did not work, or write "None".>`

---

## 5. Part B – Hack Assembler (Python)

**File:** `assembler.py`

Translates Hack assembly (`.asm`) into 16-bit binary (`.hack`).

### How it works

1. **First pass:** Remove comments and blank lines, record each label `(LABEL)` with the ROM address of the next instruction.
2. **Second pass:** Translate every line to 16 bits. A-instructions use `0` + 15-bit value; C-instructions use `111` + `comp` + `dest` + `jump`. New variables are assigned RAM addresses starting at **16**.

### Usage

```bash
python assembler.py <input.asm>
# Produces <input>.hack in the same folder
```

Example:

```bash
python assembler.py Box.asm
```

### Testing

The output was compared against the official assembler for:

| Program | Matches official output |
|---|---|
| `Add.asm` | ☐ Yes |
| `Max.asm` | ☐ Yes |
| `Rect.asm` | ☐ Yes |
| `Pong.asm` | ☐ Yes |

### Extra feature (based on K mod 3)

Since K mod 3 = 1, my assembler **prints a clear error message with the line number** for a wrong line instead of crashing.

**My feature:** On an invalid line, `assembler.py` reports for example `Line 7: invalid instruction` and carries on or exits cleanly. Tested with deliberately broken `.asm` files (bad `comp`, `dest`, `jump` and malformed A-instructions).


---

## 6. Part C – Box Program

**Files:** `Box.asm`, `Box.hack`

### Behaviour

- While **any key** is pressed (`KBD != 0`), a black box is drawn.
- When the key is **released**, the box is erased.

### Approach

- One screen row = 32 words; one word = 16 pixels.
- Row `r` starts at address `SCREEN + 32 × r`.
- The program loops over 20 rows, writing 4 words per row (`-1` to blacken, `0` to clear).
- Built in small steps: single dash → wider dash → box with a loop → key check.

### How to run

1. Assemble with my own assembler:
   ```bash
   python assembler.py Box.asm
   ```
2. Open the **CPU Emulator**, load `Box.hack`.
3. Set animation to *No animation* and run.
4. Click the keyboard in the emulator and hold a key — the box appears; release it — the box disappears.

Screenshot: `screenshots/box_running.png`

---

## 7. A Mistake I Fixed

`<Write one short paragraph: what went wrong, how you found it, and how you fixed it.>`

---

## 8. Marks Breakdown (for reference)

| Part | Marks |
|---|---|
| A. Computer passes official tests | 2.5 |
| B. Assembler output (2.5) + extra feature (0.5) | 3 |
| C. Correct box, made with own assembler | 2.5 |
| Viva | 2 |
| **Total** | **10** |

---

## 9. Submission Checklist

- ☐ K written on the first page of the report
- ☐ `capstone/` folder pushed to my lab GitHub repository
- ☐ HDL files: `CPU.hdl`, `Memory.hdl`, `Computer.hdl`
- ☐ `assembler.py` with the extra feature for my K
- ☐ `Box.asm` and `Box.hack` (assembled with **my** assembler)
- ☐ Test screenshots (CPU, Memory, ComputerAdd, ComputerMax, ComputerRect)
- ☐ Screenshot of the box running
- ☐ 3–4 page report with name, roll no., K, box size, screenshots, and mistake paragraph
- ☐ Ready to explain every file and make a small live change in the viva (e.g. moving the box down)

---

## Author

**Shreyansh** — Roll No. 2501010019
K.R. Mangalam University
