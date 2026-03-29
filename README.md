# gr-cessb

GNU Radio out-of-tree module implementing **Controlled Envelope SSB (CESSB)** processing for software-defined SSB transmitters.

Based on the article by David L. Hershberger, W9GR:
http://www.arrl.org/files/file/QEX_Next_Issue/2014/Nov-Dec_2014/Hershberger_QEX_11_14.pdf

**Author:** Ron Economos (w6rz@comcast.net)
**License:** GNU General Public License v3 or later

---

## Description

After installation, two GNU Radio blocks are available in the **[CESSB]** category:

- **Magnitude Clipper** (`cessb_clipper_cc`) — clips the magnitude of IQ samples to a specified clipping level. First stage of the CESSB algorithm.
- **Peak Stretcher** (`cessb_stretcher_cc`) — performs additional peak stretching. Second stage of the CESSB algorithm.

### Magnitude Clipper parameter

| Parameter | Description | Default |
|---|---|---|
| Clipping Level | Magnitude threshold for IQ sample clipping | 1.0 |

---

## Requirements

- GNU Radio 3.10 (or 3.9)
- VOLK
- PyBind11
- CMake ≥ 3.8
- C++14 compiler (GCC or Clang)

---

## Build instructions — x86/x86_64 (Linux)

### Install dependencies (Debian/Ubuntu)

```bash
sudo apt install gnuradio-dev libvolk-dev cmake g++ python3-pybind11
```

### Build and install

```bash
git clone https://github.com/hb9tob/gr-cessb.git
cd gr-cessb
mkdir build && cd build
cmake ..
make -j$(nproc)
sudo make install
sudo ldconfig
```

### Verify installation

```bash
python3 -c "from gnuradio import cessb; print(cessb.clipper_cc(1.0))"
```

---

## Build instructions — Raspberry Pi 4 (ARM64 / aarch64)

Tested with **Raspberry Pi OS (64-bit)** and **GNU Radio 3.10**.
The module is fully compatible with ARM64: all VOLK kernels used have NEON implementations.

### Install dependencies

```bash
sudo apt update
sudo apt install gnuradio-dev libvolk-dev cmake g++ python3-pybind11
```

### Build and install

```bash
git clone https://github.com/hb9tob/gr-cessb.git
cd gr-cessb
mkdir build && cd build
cmake .. -DCMAKE_CXX_FLAGS="-O3 -march=armv8-a -mtune=cortex-a72"
make -j4
sudo make install
sudo ldconfig
```

### Optimize VOLK for your hardware (recommended)

Run VOLK profiling once after installation to select the best NEON implementations for your specific Raspberry Pi 4 (Cortex-A72):

```bash
volk_profile
```

### Verify installation

```bash
python3 -c "from gnuradio import cessb; print(cessb.clipper_cc(1.0))"
```

---

## Example flowgraph

A GNU Radio Companion flowgraph (`apps/ssb.grc`) is provided. It transmits a test audio file (`ssbaudioprocessed.wav`) using a UHD sink configured for an Ettus B2X0 SDR.

> Adapt the sink block to match your SDR hardware.

The test file contains a male announcer reading a portion of the Gettysburg Address, preprocessed with:

```bash
sox ssbaudio.wav -b 16 ssbaudioprocessed.wav compand 0.0,0.01 0.25:-20,-20,0,-20 -0.1 -40 .0005 gain -n -3.0102999566
```

The `sox` utility is available at http://sox.sourceforge.net/

---

## Changes vs upstream (GNU Radio 3.10 compatibility)

This fork fixes the following issues from the [original repository](https://github.com/drmpeg/gr-cessb) to ensure compatibility with GNU Radio 3.10:

- Python module installed under `gnuradio/cessb/` (was `cessb/`) so that `from gnuradio import cessb` works correctly with GRC
- GRC block YAML files updated to use `from gnuradio import cessb` (GR 3.10 standard)
- Added `set_alignment()` in `stretcher_cc` constructor to enable VOLK NEON optimisations on ARM

---

Contributions are welcome!
