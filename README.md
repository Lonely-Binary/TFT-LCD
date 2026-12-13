# Lonely Binary TFT-LCD Displays

## Which kit do you have?

| TFT Kit | Narrow TFT Kit |
| :---: | :---: |
| <img src="docs/images/tft-kit.jpg" width="400" alt="TFT Kit: six displays, 0.96, 1.8, 2.0, 2.4, 2.8 and 3.5 inch, with ribbon cables and pin headers"> | <img src="docs/images/narrow-tft-kit.jpg" width="400" alt="Narrow TFT Kit: five long, narrow displays, 1.14, 1.68, 1.9, 2.25 and 2.79 inch, with ribbon cables"> |
| 0.96 · 1.8 · 2.0 · 2.4 · 2.8 · 3.5 inch | 1.14 · 1.68 · 1.9 · 2.25 · 2.79 inch |
| **[Open the TFT Kit manual](https://learn.lonelybinary.com/manuals/lcd)** | **[Open the Narrow TFT Kit manual](https://learn.lonelybinary.com/manuals/narrow-lcd)** |
| Pinout, 3D model, drawing and a page to print: [choose your size](https://learn.lonelybinary.com/p/tftkit) | Pinout, 3D model, drawing and a page to print: [1.14](https://learn.lonelybinary.com/p/lcd114) · [1.68](https://learn.lonelybinary.com/p/lcd168) · [1.9](https://learn.lonelybinary.com/p/lcd190) · [2.25](https://learn.lonelybinary.com/p/lcd225) · [2.79](https://learn.lonelybinary.com/p/lcd279) inch |
| 1. [SelfTest](https://github.com/Lonely-Binary/LonelyBinaryDisplay/blob/main/examples/01_Start_Here/SelfTest/SelfTest.ino): check the screen works<br>2. [11 lessons](https://github.com/Lonely-Binary/LonelyBinaryDisplay/blob/main/examples/02_Lessons_Both_TFT_Kits/README.md) ([MicroPython](https://github.com/Lonely-Binary/LonelyBinaryDisplay/blob/main/micropython/lessons/README.md)) | 1. [SelfTest](https://github.com/Lonely-Binary/LonelyBinaryDisplay/blob/main/examples/01_Start_Here/SelfTest/SelfTest.ino): check the screen works<br>2. [11 lessons](https://github.com/Lonely-Binary/LonelyBinaryDisplay/blob/main/examples/02_Lessons_Both_TFT_Kits/README.md) ([MicroPython](https://github.com/Lonely-Binary/LonelyBinaryDisplay/blob/main/micropython/lessons/README.md)) |

The lessons are the same for both kits. You change one line to match your display.

**Help for the TFT Kit** (the wiring table is the same for both kits):

| I want to... | Go here |
| --- | --- |
| Wire the screen to my board | [Wiring for your board](https://learn.lonelybinary.com/manuals/lcd/wiring-for-your-board) |
| See the first picture | [First light](https://learn.lonelybinary.com/manuals/lcd/first-light) |
| Fix a blank screen | [When nothing appears](https://learn.lonelybinary.com/manuals/lcd/when-nothing-appears) |
| Fix wrong colours | [When the colours are wrong](https://learn.lonelybinary.com/manuals/lcd/when-the-colours-are-wrong) |
| Look up my size | [0.96](https://learn.lonelybinary.com/manuals/lcd/the-0-96-inch-board) · [1.8](https://learn.lonelybinary.com/manuals/lcd/the-1-8-inch-board) · [2.0](https://learn.lonelybinary.com/manuals/lcd/the-2-0-inch-board) · [2.4](https://learn.lonelybinary.com/manuals/lcd/the-2-4-inch-board) · [2.8](https://learn.lonelybinary.com/manuals/lcd/the-2-8-inch-board) · [3.5 inch](https://learn.lonelybinary.com/manuals/lcd/the-3-5-inch-board) |

> [!NOTE]
> **The lessons and examples here still work**, with the same hardware and wiring. This
> repository no longer gets fixes or new panels. For a new project, use our newer
> libraries, both in the Arduino Library Manager:
>
> - **[LonelyBinaryDisplay](https://github.com/Lonely-Binary/LonelyBinaryDisplay)**: one line per screen,
>   `LB_Display display(LB_TFT_24);`. Arduino and MicroPython.
> - **[LonelyBinaryLVGL](https://github.com/Lonely-Binary/LonelyBinaryLVGL)**: LVGL on any Lonely Binary display, with no
>   `lv_conf.h` to copy.

Your display's name in the new library:

| Your display | Arduino (C++) | MicroPython |
| ------------ | ------------- | ----------- |
| 0.96 inch | `LB_TFT_096` | `TFT_096` |
| 1.8 inch | `LB_TFT_18` | `TFT_18` |
| 2.0 inch | `LB_TFT_20` | `TFT_20` |
| 2.4 inch | `LB_TFT_24` | `TFT_24` |
| 2.8 inch | `LB_TFT_28` | `TFT_28` |
| 3.5 inch | `LB_TFT_35` | `TFT_35` |
| 1.14 inch | `LB_NARROW_114` | `NARROW_114` |
| 1.68 inch | `LB_NARROW_168` | `NARROW_168` |
| 1.9 inch | `LB_NARROW_19` | `NARROW_19` |
| 2.25 inch | `LB_NARROW_225` | `NARROW_225` |
| 2.79 inch | `LB_NARROW_279` | `NARROW_279` |

Beginner-friendly example code for Lonely Binary SPI TFT-LCD displays — eleven sizes in two
series — for **ESP32-S3** and **classic ESP32**, in **Arduino** and **MicroPython**.

## One connector, every display

**Every Lonely Binary display uses the same 15-pin FPC connector** — all eleven TFT-LCD sizes
here, and our e-paper and touch displays too. They all plug into the same breakout board, so
you wire the breakout to your ESP32 **once** and then swap screens freely: no rewiring, no
new pin table, just open the example for the size you plugged in.

## Pick your series

| Series | Sizes | Shape | Start here |
| ------ | ----- | ----- | ---------- |
| **TFT-LCD** | 0.96 · 1.8 · 2.0 · 2.4 · 2.8 · 3.5 inch | Classic rectangular panels | [tft-lcd/README.md](tft-lcd/README.md) |
| **Narrow LCD** | 1.14 · 1.68 · 1.9 · 2.25 · 2.79 inch | Long, narrow strips (status bars, gauges) | [narrow-lcd/README.md](narrow-lcd/README.md) |

Each series README has everything for that series: the size table, wiring for both boards,
required software versions, Arduino IDE setup step by step, and troubleshooting. Inside, each
size has its own folder with a specs/wiring page, a ready-to-upload test sketch, a MicroPython
test, and a guide for adapting the lessons to that size.

## Learn to code for it

**New: the lessons now run on every size without changes.** Start there:
[Arduino](https://github.com/Lonely-Binary/LonelyBinaryDisplay/blob/main/examples/02_Lessons_Both_TFT_Kits/README.md) · [MicroPython](https://github.com/Lonely-Binary/LonelyBinaryDisplay/blob/main/micropython/lessons/README.md). The originals are still here:

- **[tutorials/3.5inch/](tutorials/3.5inch/README.md)** — 11 step-by-step Arduino lessons,
  from Hello World to a clock face. Written for the 3.5 inch; every other size folder has an
  `ADAPTATION_GUIDE.md` that shows what to change.
- **[tutorials/micropython/](tutorials/micropython/README.md)** — the same 11 lessons in
  MicroPython.

## MicroPython

- **[micropython/README.md](micropython/README.md)** — flashing MicroPython, copying files to
  the board, driver reference, troubleshooting.
- **[micropython/lib/](micropython/lib/)** — the display drivers (`st77xx.py` for all sizes,
  plus `nv3007.py` for the 1.68 / 2.79 inch). They live **here, once**, not inside the size
  folders — every `code/micropython/README.md` next to a `main.py` tells you which files to
  copy and where they are.

## Repository layout

```
TFT-LCD/
├── README.md               # This index
├── tft-lcd/                # TFT-LCD series: 0.96, 1.8, 2.0, 2.4, 2.8, 3.5 inch
│   ├── README.md           #   full guide for the series
│   └── {size}inch/         #   one folder per size (README, test sketch, MicroPython test, adaptation guide)
├── narrow-lcd/             # Narrow LCD series: 1.14, 1.68, 1.9, 2.25, 2.79 inch
│   ├── README.md           #   full guide for the series
│   └── {size}inch/
├── micropython/            # MicroPython setup guide + the shared drivers (lib/)
└── tutorials/              # 11 lessons, Arduino (3.5inch/) and MicroPython (micropython/)
```

## License

MIT License
