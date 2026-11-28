<<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

TinyMAC multiplies two 2-bit numbers, A and B (0 to 3), and shows the product
A x B (0 to 9) as a decimal digit on the 7-segment display.

It is built only from logic gates, in two parts:

- **Multiplier (6 AND + 2 XOR gates):** each bit of A is ANDed with each bit of B
  to make the partial products, which are then added with two half adders.
  This gives the 4-bit product P3..P0. It is the same "AND then add" idea used
  in the multiply-accumulate units of a TPU.
- **7-segment decoder (15 gates):** converts P3..P0 into the segments a to g.
  It was minimised using don't-cares: a 2-bit x 2-bit product can only be
  0, 1, 2, 3, 4, 6 or 9, so the other input combinations never occur.

The design is purely combinational: the clock and reset are not used.

Made by team Latch Me If You Can (Tasnim Jalel, Issra Issaoui) at the
PolyChips hackathon, EPFL.

## How to test

Set the input switches:

| Input     | Meaning     |
|-----------|-------------|
| ui_in[0]  | A bit 0     |
| ui_in[1]  | A bit 1     |
| ui_in[2]  | B bit 0     |
| ui_in[3]  | B bit 1     |

The display (uo_out[6:0] = segments a to g) shows A x B. Examples:

| A | B | ui_in[3:0] | Display |
|---|---|------------|---------|
| 0 | 3 | 1100       | 0       |
| 1 | 1 | 0101       | 1       |
| 2 | 1 | 0110       | 2       |
| 3 | 1 |
