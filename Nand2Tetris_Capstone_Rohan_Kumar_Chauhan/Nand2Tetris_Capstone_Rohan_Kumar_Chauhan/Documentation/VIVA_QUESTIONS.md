# Nand2Tetris Capstone — Viva Preparation

## Personalisation facts to memorise

- `K = 29`
- `K mod 3 = 2`: duplicate-label warnings.
- `K mod 4 = 1`: two 16-bit words per row.
- Box: 32 pixels wide, 20 rows high, top row 29, aligned to the left edge.
- First screen word: `16384 + 32 × 29 = 17312`.

## Questions and concise answers

1. **What is the Hack computer?** A simple 16-bit computer with an A register, D register, ALU, program counter, instruction ROM, RAM, screen and keyboard-mapped I/O.
2. **What does the CPU do?** It decodes the current instruction, selects ALU inputs, updates destination registers or memory, and determines the next program counter.
3. **What does the assembler do?** It translates Hack assembly into 16-bit machine instructions.
4. **Why are two passes used?** The first pass records label ROM addresses; the second translates instructions and resolves symbols and variables.
5. **What is an A-instruction?** `@value` loads a 15-bit constant or address into the A register.
6. **What is a C-instruction?** `dest=comp;jump` performs an ALU computation, optionally stores the result, and may jump.
7. **Why do variables start at RAM[16]?** RAM addresses 0–15 are reserved for R0–R15.
8. **What is a label?** A symbolic name declared as `(LABEL)` for the ROM address of the next instruction.
9. **How is the screen mapped?** Screen memory starts at 16384; each row has 32 words, and each word represents 16 pixels.
10. **Why does writing -1 draw black?** In 16-bit two's-complement, -1 is all sixteen bits set, turning on all 16 pixels in that word.
11. **How is this box width calculated?** `(K mod 4) + 1 = 2` words; `2 × 16 = 32` pixels.
12. **Where does the box start?** `SCREEN + 32 × K = 16384 + 1568 = 17312`, corresponding to row 29 at the left edge.
13. **How does the box disappear?** When no key is pressed, the program writes zero to the same screen-memory words.
14. **Which assembler extra feature applies?** `K mod 3 = 2`, so duplicate-label warnings are enabled.
15. **What does Memory.hdl connect?** RAM16K, the memory-mapped Screen and the Keyboard, selected by the high address bits.
16. **What does Computer.hdl connect?** ROM32K, CPU and Memory into the complete Hack computer.
17. **Why is HDL used for Part A?** The official Hardware Simulator builds hardware chips from HDL descriptions; Python does not replace those hardware descriptions.
18. **What mistake did you fix?** The PC's 16-bit output was wider than the CPU's 15-bit `pc` output; slicing `PC.out[0..14]` resolved the mismatch. Explain the official test result only after running it.

## On-the-spot change

To move the box down one row, increase K by 1 and regenerate/reassemble the program. The first screen address increases by 32 because one screen row occupies 32 words. Ensure the box remains within the 256-row screen.
