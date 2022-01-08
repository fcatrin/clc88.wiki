Chroni is a video processor that can create a rich display with very little CPU use. Chroni runs a list of instructions to create each scanline of video and it has support for sprites, tiles, smooth scrolling and more.

To interact with Chroni there are registers and Video RAM. You use the registers to setup Chroni, change color palettes, program interrupts among other operations, and you use the VRAM to store the video data for text, sprites, tiles, color attributes and bitmaps.

Chroni can access up to 128KB of VRAM and that requires 17 bit addresses (3 bytes). For simplicity reasons all internal registers in Chroni use 16 bit addresses (2 bytes), they are WORD aligned. At the same time, the 6502 and the Z80 can only use 16 bit addresses so this is the preferred and simplest mode of addressing. 

Chroni provides addressing registers where you put the VRAM base address and then you just read or write to a DATA register, the address will autoincrement or autodecrement if needed. In normal operation you will just set a 16 bit address into the address register and start from there. If for some reason you need to start in a BYTE aligned address, there are 17 bit address registers as well.

You can also map the VRAM into the CPU addressable memory to write directly into it, what mode you use will depend on your specific requirements when reading or writing to the VRAM.

All this will be described in detail later, but this summary will help you understand the next section

# Registers

You can read/write directly into the Chroni registers, they are memory mapped starting from address 0x9f00.
Following is the list of registers, their adresses and their use:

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
| `0x9f26 - 0x9f27` | `VADDRW`     | VRAM Read/Write address, WORD aligned (16 bit) |
| `0x9f28 - 0x9f29` | `VADDRW_AUX` | VRAM Aux Read/Write address, WORD aligned (16 bit) |
| `0x9f2a`          | `VAUTOINC`   | Auto increment / decrement mode for VRAM address registers |

# Display Lists

Chroni doesn't have predefined video modes, they are programmable (like in the Atari 800). You define a list of instructions or Display List that Chroni will process to create a display, each instruction tells Chroni which display mode to use for the next scanline(s).

You start writing a Display List in VRAM, then you put the address in the VDLIST register.  Let's say we want a text mode that start with 8 empty scanlines (border), then 4 lines of text. The text data will start at 0x4020 and the color attributes for this text will start at 0x8032. We will need to write a display list in VRAM like this:
 
0x70, 0x66, 0x20, 0x40, 0x30, 0x80, 0x02, 0x02, 0x02, 0x65

Then you write the VRAM address of this address list into the VDLIST register. Let's say you put this Display List in (word) address 0x8092. The code required for the 6502 to set the VDLIST register is:

lda #$92
sta VDLIST
lda #$80
sta VDLIST+1

In the example, this Display List will instruct Chroni to do the following:
* 0x70 : 8 empty scanlines (border color)
* 0x42 : Following are the addresses for text and attributes for text mode 2 (0x4020 for text, 0x8030 for attributes)
* 0x02 : Continue with text mode 2
* 0x41 : End of display list

## Display List Instructions

Each display list instruction has a structure like this:

```
  bit 8 7 6 5 4 3 2 1
        | | | | | |
        | | | +-+-+----- Video Mode
        +-+-+----------- when Video Mode = 0, empty scanlines + 1
        +--------------- when Video Mode != 0, Load instruction => following is the text/attribute address
```

For example 0x70 means Video Mode 0, scanlines = 7 + 1 = 8
Another example is 0x42, Video Mode 2 (0x02) and Load Instruction (0x40)
Then 0x02 is just Video Mode 2 without a Load Instruction
Finally 0x41 is a special instruction for End of Display List

The current emulator supports several display modes, but they are being checked against the FPGA implementation. Right now these are the only fully supported video modes:

* 0x02 : 80 columns video mode, 160 bytes per line (80 text + 80 attributes)
* 0x03 : 40 columns video mode, 80 bytes per line (40 text + 40 attributes)

### Text attributes

Text video modes have 16 color for each character. When you use the Load instruction (0x40) you need to specify the VRAM address for the text and the VRAM address for the color attibutes for each character. Each attribute byte uses 4 bits for the background color index and 4 bits for the foreground color index. Currently they are taken from the first 16 colors in the 256 color palette.

Lets say you need the A letter with color 2 as the background and color 9 as the foreground. You need to write 0x41 on the text memory (ASCII for A), and the 0x92 value in the attribute memory for that character.

A more complex example would be to write some multicolor text, let's say you want to write "Hello Chroni" text with the first word using color 4 as foreground, and the second word with the color 6 as foreground. Both using color 0x0a as background:

```
H  e  l  l  o     C  h  r  o  n  i
48 65 6c 6c 6f 00 43 68 72 6f 6e 69 -> In Text Memory
a4 a4 a4 a4 a4 a0 a6 a6 a6 a6 a6 a6 -> In Attribute Memory
```

# Charsets

A charset defines how text is rendered on the screen. For each character there is an 8x8 bit matrix that define each pixel value, where 1 means to use the foreground color and 0 means to use the background color, both from the attribute memory.

As each line is 8 bit wide, the 8x8 matrix is an 8 byte sequence in memory. This is the charset data for an A letter:

```
00, 18, 3c, 66, 66, 7e, 77, 00

 bits / pixels     Hex value
0 0 0 0 0 0 0 0      00
0 0 0 1 1 0 0 0      18
0 0 1 1 1 1 0 0      3c
0 1 1 0 0 1 1 0      66
0 1 1 0 0 1 1 0      66
0 1 1 1 1 1 1 0      7e
0 1 1 0 0 1 1 0      66
0 0 0 0 0 0 0 0      00
```

Every time Chroni finds a value in the text memory, it will look into the charset data for the 8 values that define which color to use for each pixel.

The charset data can be anywhere in VRAM, you need to set the base address at register VCHARSET. Since you can specify only the higher 8 bits of the address, you need to align your charset data with a 512 byte page. The VRAM addres of your charset will be at position VHARSET * 512 in VRAM.

# Palette

Chroni uses a 256 color palette, each entry is a 16 bit RGB565 color. The palette is stored in an internal area of Chroni and you use the VPAL_INDEX and VPAL_DATA registers to write or read the palette.

When you find a color reference in this manual, that color is one of these 256 colors.  Older computers used a 16 or 128 color palette with fixed colors, but Chroni has 256 non-fixed color entries, you can use any of the 65536 RGB565 colors for each palette entry.

To read or write the palette you first set the VPAL_INDEX register with the color entry (0-255) that you want to read / write. Then you read or write two bytes into VPAL_DATA with the 16 bit RGB656 color for that entry. For example you want to set the color 0x32 as the RGB565 color 0xac7f

```
        lda #$32
        sta VPAL_INDEX

        lda #$7f
        sta VPAL_DATA
        lda #$ac
        sta VPAL_DATA
```

The VPAL_INDEX is autoincremented each time you read or write a color entry, using this method you can easily setup a palette writing to VPAL_INDEX only once, and then sending all the color data.

This example will set 20 colors starting from the color index 0x80, the color data is at "palette"

```
        lda #$80
        sta VPAL_INDEX

        ldx #0
setpal: lda palette, x
        sta VPAL_DATA
        inx
        cpx #40          ; 2 bytes per color 
        bne setpal
```

# VRAM access using registers

You can access the whole 128K of VRAM just reading / writing specific registers in Chroni. The simplest and recommended method is to use the WORD address registers. These registers use word aligned addresses which is the same type of addresses that Chroni uses internally, for example text and attribute addresses use word aligned addresses.

First write the desired address into VADDRW. Let say we want to write to 0x4200 in VRAM:

```
          lda #$00
          sta VADDRW
          lda #$42
          sta VADDRW+1
```
Using a modern assembler like DASM you can just write:

```
          mva #$4200 VADDRW
```

Then you just write the data into VDATA. As in palettes, by default the address will be autoincremented after writing each byte.

For example the following code will write text ending with 0 into the address 0x4200

```
          mva #$4200 VADDRW

          ldx #0
print:    lda text, x
          beq ends          ; 0 marks the end of the string
          sta VDATA
          inx
          bne print

ends:     rts
text:     .byte 'Hello Chroni!', 0
```

## The Aux address registers

For text modes it will be common that you will need to write text into the text memory and attributes into the attribute memory, requiring to different VRAM addresses. To avoid updating VADDRW for each memory address you can use the VADDRW_AUX register and write to both locations in one pass. The VDATA register will write on the VADDRW address and the VDATA_AUX register will write on the VADDRW_AUX address.

The next example will use 0x4200 for text and 0x8200 for attributes

```
          mva #$4200 VADDRW       ; text memory address
          mva #$8200 VADDRW_AUX   ; attr memory address

          ldx #0
print:    lda text, x
          beq ends          ; 0 marks the end of the string
          sta VDATA

          lda attr, x       ; now go for the attribute
          sta VDATA_AUX
 
          inx
          bne print
ends:     rts

text:     .byte 'Hello Chroni!', 0
attr:     .byte $a4, $a4, $a4, $a4, $a4, $a0, $a6, $a6, $a6, $a6, $a6, $a6, $a6
```

## Using BYTE aligned addresses

If for some reason you need to access byte aligned base addresses, you will need a 17 bit address that require 3 bytes to be written into the address registers. For these addresses you can use the VADDR and VADDR_AUX registers.  For example if your base address is 0x1FF31 you can use.

```
lda #$31
sta VADDR
lda #$ff
sta VADDR+1
lda #$01
sta VADDR+2
```
or using MADS

```
mwa #$ff31 VADDR
mva #$01   VADDR+2
```

## Converting between BYTE and WORD aligned addresses

You can use a simple trick to convert between BYTE and WORD addresses, just write into any of the address register with your source address and then read the resulting address in the opposite register. 

Let's say for some reason we need to convert the 0x1ff31 BYTE aligned address into a WORD aligned address, then save it to the TEXT_ADDR memory variable:

```
mwa #$ff31 VADDR     ; write the 17 bit address
mva #$01   VADDR+2

mwa VADDRW TEXT_ADDR ; read the 16 bit adress and store it to TEXT_ADDR
```

## Auto increment / decrement register based addresses

The VAUTOINC register is used to change the default autoincrement mode when writing or reading to VDATA and VDATA_AUX registers.

```
bit 8 7 6 5 4 3 2 1
            | | | |
            | | +-+------ VADDR / VADDRW auto increment/decrement mode
            +-+---------- VADDR_AUX / VADDRW_AUX auto increment/decrement mode
```

Where each possible value is:
* 0 : Keep address
* 1 : Auto increment
* 3 : Auto decrement

In your code, you can use these definitions

```
AUTOINC_VADDR_KEEP     = $00
AUTOINC_VADDR_INC      = $01
AUTOINC_VADDR_DEC      = $03
AUTOINC_VADDR_AUX_KEEP = $00
AUTOINC_VADDR_AUX_INC  = $04
AUTOINC_VADDR_AUX_DEC  = $0C
AUTOINC_KEEP  = AUTOINC_VADDR_KEEP | AUTOINC_VADDR_AUX_KEEP
AUTOINC_INC   = AUTOINC_VADDR_INC  | AUTOINC_VADDR_AUX_INC
AUTOINC_DEC   = AUTOINC_VADDR_DEC  | AUTOINC_VADDR_AUX_DEC
```












