# JPEG decoder

A baseline JPEG decoder written from scratch in C99. It reads a `.jpg` file and writes the decoded image as PPM (colour) or PGM (greyscale), using only the C standard library and `libm`.

## How it works

```mermaid
flowchart LR
    A[JPEG file] --> B[Parse headers]
    B --> C[Huffman decoding]
    C --> D[Dequantisation]
    D --> E[Inverse zigzag]
    E --> F[Inverse DCT]
    F --> G[Upsampling and<br/>YCbCr to RGB]
    G --> H[PPM / PGM file]
```

1. **Headers.** Reads the APP0, COM, DQT, SOF0, DHT and SOS segments: image size, sampling factors, quantisation tables and Huffman tables.
2. **Entropy decoding.** Walks the compressed bitstream bit by bit and rebuilds the DC and AC coefficients of each 8x8 block.
3. **Reconstruction.** Dequantises each block, undoes the zigzag ordering and applies the inverse DCT. The decoder uses a fast factorised inverse DCT; the direct version from the definition is also in the source.
4. **Output.** Upsamples the chroma components when they are subsampled, converts to RGB and writes the image.

## Build and run

Requires `gcc` and `make`.

```bash
mkdir -p obj
make
./jpeg2ppm images/thumbs.jpg    # writes images/thumbs.ppm
```

The output is written next to the input. Pass the input as a path relative to the current directory.

| Option | Effect |
|--------|--------|
| `-h` | Print the parsed headers and the Huffman codes |
| `-m` | Print the decoded blocks in hexadecimal |

Sample images covering greyscale, colour and different chroma subsampling modes are in [`images/`](images).

## Supported files

- Baseline sequential JPEG (SOF0), 8 bits per sample
- JFIF 1.1
- One component (greyscale) or three (YCbCr)
- Horizontal and vertical chroma subsampling

Progressive JPEGs are not supported.

## Source layout

| File | Role |
|------|------|
| `jpeg_decoder.c` | Entry point and command-line options |
| `scan_head.c` | Header parsing |
| `huffman.c` | Bit reader and Huffman decoding |
| `traitement_MCUs.c` | Block decoding, zigzag, colour conversion |
| `idct_dqtz.c` | Dequantisation and inverse DCT |
| `ppm.c` | PPM / PGM writer |
| `memory.c` | Allocation checks and cleanup |

<details>
<summary>Design notes: main data structures and call graph</summary>

**Header**

![HEADER structure](readme-images/HeaderStruct.png)

**Decoded blocks and RGB output**

![group_MCU and group_RGB structures](readme-images/groupMCU_RGB.png)

**Call graph**

![Hand-drawn call graph](readme-images/Architecture.jpg)

</details>

## Authors

Abdelhadi Nasmane, Abdelmjid Ait Oukrim and Anas Chakir. First-year final project at Grenoble INP - Ensimag.
