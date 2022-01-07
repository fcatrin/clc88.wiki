# Chroni Video Processor

Chroni is a video coprocessor that can create a rich display with very little CPU use. Chroni runs a list of instructions to create each scanline of video and it has support for sprites, tiles, smooth scrolling and more.

To interact with Chroni there are registers and Video RAM. You use the registers to setup Chroni, change color palettes, program interrupts among other operations, and you use the VRAM to store the video data for text, sprites, tiles, attributes and bitmaps.

Chroni can access up to 128KB of VRAM, that requires 17 bit addresses. As the 6502 and Z80 allows only 16 bit addresses, there are some guidelines for addressing the VRAM:
* All internal Chroni registers and addresses are WORD aligned addresses. They use only 16 bits
* The external addresses can be WORD or BYTE aligned depending on the register that you want to use. BYTE aligned addresses require 17 bit, thus you need to write 3 bytes to use those addresses. WORD addresses only require 2 bytes.
* VRAM can be addressed through memory mapped VRAM like the Atari 800 or ZX Spectrum, or via VRAM address registers like the MSX computers

All this will be described in detail later, but this summary will help you understand the next section

## Registers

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

