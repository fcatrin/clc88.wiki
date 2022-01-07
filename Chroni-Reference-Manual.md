# Chroni Video Processor

You can read/write directly into the Chroni registers, they are memory mapped from address 0x9f00.
Following is the list of registers, adresses and their use

| Address | Symbol | Description |
|---|---|---|
| 0x9f00 - 0x9f01 | VDLIST   | Pointer to Display List in VRAM |
| 0x9f02          | VCHARSET | Base address for charset (High 8 bits)
| 0x9f04          | VPAL_INDEX | Palette Index Register
| 0x9f05          | VPAL_VALUE | Palette Value Register
