[![gds](../../actions/workflows/gds.yaml/badge.svg)](../../actions/workflows/gds.yaml) [![test](../../actions/workflows/test.yaml/badge.svg)](../../actions/workflows/test.yaml) [![docs](../../actions/workflows/docs.yaml/badge.svg)](../../actions/workflows/docs.yaml)

# ledctl pixel engine: my Tiny Tapeout chip

**Submitted to Tiny Tapeout GF 26g** (GlobalFoundries GF180, 1x1 tile, 49.6% used) on 10 December 2026,
at the NUS *Make Your Own Chip* workshop. All checks pass: cocotb tests, layout, precheck and gate-level tests.

![the chip in 3D](docs/images/gf26g_3d_angle.jpg)

**[Spin it in 3D](https://gds-viewer.tinytapeout.com/?pdk=gf180mcuD&model=https%3A%2F%2Fraw.githubusercontent.com%2Fsilverajat%2Fledctl%2Fmain%2Fchip%2Flayout%2Fgf%2Ftt_um_silverajat_ledctl_pixel.oas)** (Tiny Tapeout's viewer)

| the layout, every cell | in 3D, from above |
|---|---|
| ![layout render](docs/images/gf26g_layout_2d.jpg) | ![layout in 3D](docs/images/gf26g_3d.jpg) |

The light engine of my [ledctl](https://github.com/silverajat/ledctl) music-sync LED controller, as a 1x1
Tiny Tapeout tile: brightness curve, temporal dithering, WS2812B strip output and two star-light PWM channels,
fed byte by byte by the board's FPGA. It needs no frame memory, so it fits in one tile.

- How it works and the pinout: [docs/info.md](docs/info.md)
- The design: [src/project.v](src/project.v)
- Tests (cocotb): [test/](test/), run with `make` or `python run_tests.py` in `test/`

The ledctl board has the Tiny Tapeout chip sockets with the official demo board pinout, and its FPGA can drive
this chip directly (it also runs this exact Verilog itself, emulated, until the chip arrives). The design's home,
with the board, the FPGA side and builds for both GF180 and SkyWater 130, is
[ledctl/chip](https://github.com/silverajat/ledctl/tree/main/chip).
