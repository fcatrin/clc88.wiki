# Chroni Video Processor

You can read/write directly into the Chroni registers, they are memory mapped from address 0x9f00.
Following is the list of registers, adressess and their use

| Address           | Symbol       | Description |
|-------------------|--------------|-------------|
| `0x9f00 - 0x9f01` | `VDLIST`     | Pointer to Display List in VRAM |
| `0x9f02`          | `VCHARSET`   | Base address for charset (High 8 bits) |
| `0x9f04`          | `VPAL_INDEX` | Palette Index Register |
| `0x9f05`          | `VPAL_VALUE` | Palette Value Register |
| `0x9f06 - 0x9f08` | `VADDR`      | VRAM Read/Write address (17 bit) |
| `0x9f09`          | `VDATA`      | VRAM Read/Write data |
| `0x9f0a - 0x9f0c` | `VADDR_AUX`  | VRAM Aux Read/Write address (17 bit) |
| `0x9f0d`          | `VDATA_AUX`  | VRAM Aux Read/Write data |
| `0x9f0e`          | `VPAGE`      | VRAM page mapped for CPU access |
| `0x9f10`          | `VCOUNT`     | Scanline counter 1-240 max, 0 = top overscan |
| `0x9f11`          | `WSYNC`      | On write CPU is halted until the next horizontal sync |
| `0x9f12`          | `VSTATUS`    | Status register |
| `0x9f14 - 0x9f15` | `VSPRITES`   | Pointer to sprites tables in VRAM |
| `0x9f16 - 0x9f17` | `VTILESET`   | Pointer to tiles tables in VRAM |
| `0x9f1a`          | `VBORDER`    | Border color index |
| `0x9f22`          | `VLINEINT`   | An NMI interrrupt is generated after this scanline is drawn |
| `0x9f26 - 0x9f27` | `VADDRW`     | VRAM Read/Write address in words (16 bit) |
| `0x9f28 - 0x9f29` | `VADDRW_AUX` | VRAM Aux Read/Write address in words (16 bit) |
| `0x9f2a`          | `VAUTOINC`   | Auto increment / decrement mode for VRAM address registers |

