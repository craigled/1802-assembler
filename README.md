# RCA 1802 Assembler/Disassembler

A web-based assembler and disassembler for the RCA COSMAC CDP1802 microprocessor.

## Features

### Assembler
- Full RCA 1802 instruction set support
- Two-pass assembly with label resolution
- Directives: `ORG`, `DB`, `DW`, `EQU`, `END`
- `HIGH()` and `LOW()` functions for address byte extraction
- Intel HEX output format
- Export assembly listings

### Disassembler
- Converts machine code back to assembly mnemonics
- Supports address annotations
- Export to assembly source format

### Program Analysis
- Memory usage statistics
- Register usage tracking
- I/O port detection
- Loop detection (backward branches)
- Branch statistics

## Usage

Open `index.html` in a web browser. No build step or server required.

### Assembler Mode
Enter assembly source code in the left panel. Output appears in real-time on the right.

```asm
        ORG  0000

START:  LDI  00       ; Load 0 into D
        PLO  R1       ; Store in R1.0

LOOP:   GLO  R1       ; Get counter
        ADI  01       ; Add 1
        PLO  R1       ; Store back
        BNZ  LOOP     ; Loop if not zero

        IDL           ; Halt

        END
```

### Disassembler Mode
Enter hex bytes with optional addresses:
```
0000: F8 00 A1
0003: 81 FC 01 A1
0007: 3A 03
0009: 00
```

## About the RCA 1802

The CDP1802 (COSMAC) was an 8-bit microprocessor introduced by RCA in 1976. Notable for its radiation-hardened versions used in space applications including the Voyager, Galileo, and other spacecraft. It was also popular in early hobbyist computers like the COSMAC ELF.

## License

MIT
