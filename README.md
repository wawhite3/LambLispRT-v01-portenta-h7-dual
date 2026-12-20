# LambLisp - Real time *Lisp* for embedded control applications
### from [FrobeniusNorm.com](https://frobeniusnorm.com)

This is the **LambLisp** documentation stub.  Use these links to find more information about *LambLisp*.

### Start here

**[QUICKSTART.md](QUICKSTART.md)** -- what is in this package, how to run the binary, and how to
build and flash it.  It is a short read and it is the fastest way from this download to a `LL=>`
prompt.

- [LambLisp HTML manual at github](https://wawhite3.github.io/LambLispRT-v01-linux_x86_64/html/index.html)
- [LambLisp PDF manual at github](https://wawhite3.github.io/LambLispRT-v01-linux_x86_64/LambLisp.pdf)
- [Full LambLisp repositories on github](https://github.com/wawhite3/?tab=repositories&q=LambLispRT&type=&language=&sort=)

### Try it without installing anything

Run the published container image.  It boots straight to the `LL=>` prompt, installs nothing on
your machine, and is multi-architecture -- `docker pull` selects amd64 or arm64 for you:

    docker run --rm -it ghcr.io/lamblisp/lamblisp:runtime

Or open `demo/index.html` from this package to run *LambLisp* in your browser, with no download
and no toolchain.

### The other ways to get LambLisp

| | |
|---|---|
| **Linux** | this package, and the other `LambLispRT-v01-linux_*` repositories.  Requires glibc 2.34 or later (Debian 12, Ubuntu 22.04 LTS, RHEL 9 or newer); all of them also need the OpenSSL 3 runtime (`libssl3`, installed by default on those distributions) |
| **Windows** | a native `LambLisp.exe`, at [LambLispRT-v01-windows_x86_64](https://github.com/wawhite3/LambLispRT-v01-windows_x86_64) |
| **Container** | `ghcr.io/lamblisp/lamblisp:runtime` -- no host glibc or CPU requirement at all |
| **ESP32 and other boards** | the per-board `LambLispRT-v01-esp32*` repositories |

Building and flashing ESP32 firmware needs the Linux package and a local PlatformIO install; the
container carries the runtime only.

Shipped with this package:

- `QUICKSTART.md` - run it, build it, flash it: start here
- `BUILD-INFO` - exactly which commit, toolchain and feature set produced these binaries
- `LambLisp_ProductBrief.pdf` - product brief: specifications, embedded benchmarks and GC-pause figures
- `LambLisp_Announcement.pdf` - product announcement
- `LambLisp.pdf` / `html/` - the full reference manual
- `demo/` - the in-browser demo; open `demo/index.html`

Or visit the [Frobenius Norm website.](https://frobeniusnorm.com)

**LambLisp** is designed for intelligent automated control of physical processes.

*LambLisp* is a real-time implementation of the *Lisp* programming language, designed for compatibility with the *Scheme R5RS* and *R7RS* specifications,
with a large set of features to support real-time control and reuse of existing C/C++ device drivers.

LambLisp includes **Arduino**-style I/O and supports direct digital/analog pin access, I2C, WiFi, Bluetooth, and more.
The embedded control version of LambLisp is currently running on several variants of Espressif ESP32.
The LambLisp application for the Freenove 4WD autonomous vehicle provides examples of device driver interaction and other real-time capabilities.

LambLisp also runs on 64-bit Linux, both x86_64 and aarch64.
Although Linux does not offer real-time guarantees, the Linux versions of LambLisp have bindings available for Nvidia CUDA.
LambLisp can be linked with CUDA kernels and perform a supervisory role marshalling data to the AI coprocessor,
launching CUDA kernels, and reasoning about the results.

The combination of embedded LambLisp and LambLisp+CUDA offers tremendous potential.

Thank you for your interest in **LambLisp**.

Bill White
white3@FrobeniusNorm.com

## Flashing the Portenta H7 (a Lisp on each processor)

LambLisp runs on both cores.  The M7's Lisp owns the filesystem, the USB port and the lower 4 MB of
SDRAM; the M4's Lisp has the upper 4 MB, and reads its files and reaches its console through the M7.
There are three images:

| image | what it is | address |
|---|---|---|
| `file_writer.bin` | writes `data/` to the board's QSPI filesystem (`/lfs`), then returns to the bootloader | 0x08040000 |
| `LambLisp.bin` | the M7's Lisp, which starts the M4 | 0x08040000 |
| `LambLisp-m4.bin` | the M4's Lisp | 0x08120000 |

1. Double-tap the board's reset button.  The green LED pulses: the Arduino bootloader is waiting
   (USB id 2341:035b).
2. Write the files.  The board leaves the USB bus, and comes back in the bootloader by itself when
   the files are written:

       dfu-util -d 2341:035b -a 0 -s 0x08040000:leave -D file_writer.bin

3. Flash the two Lisps, in this order:

       dfu-util -d 2341:035b -a 0 -s 0x08040000 -D LambLisp.bin
       dfu-util -d 2341:035b -a 0 -s 0x08120000:leave -D LambLisp-m4.bin

4. The board restarts with two USB serial ports (`/dev/ttyACM*` on Linux).  The first is the M7's
   `LL=>` prompt, the second the M4's; `/dev/serial/by-id/` names them `-if00` and `-if02`.  The M4
   takes about half a minute to start.

Step 2 is needed the first time and whenever `data/` changes.  The M4's Lisp reads `data/m4/NAME` in
place of `data/NAME` where there is one; its memory settings are in `data/m4/Settings-Lamb.scm`.

**The first start changes one board setting that stays changed:** the M4's boot address, an option
byte in the chip, becomes 0x08120000.  Other software for the M4 that expects the factory address,
0x08100000, will not start until that is set back.

To rebuild: `pio run` in this directory makes the M7's Lisp, in `m4/` the M4's, and in
`file_writer/` the file writer with the current `data/`.  Each leaves `firmware.bin` under its own
`.pio/build/`.  Single files can also be pushed to the M7 with
`tools/llip --serial <port> send <file>`.

On Linux, flashing needs a udev rule granting access to USB vendor 2341.
