# VIM3 Compute Box

A compact case for a **Khadas VIM3** single-board computer together with a **Matek UBEC Duo** power supply
and an RTC battery. It is the computing unit of my LiDAR platforms.

| Project | How the box is used |
|---|---|
| [mid360-handheld-scanner](https://github.com/Moritz1093/mid360-handheld-scanner) | between the [mid360-sensor-head](https://github.com/Moritz1093/mid360-sensor-head) and the grip |
| Crawler (work in progress) | below the [mid360-sensor-head](https://github.com/Moritz1093/mid360-sensor-head) |

![VIM3 compute box](images/vim3-compute-box.png)

The box has no lid of its own: it is closed by the **mounting plate of the
[mid360-sensor-head](https://github.com/Moritz1093/mid360-sensor-head)** (carbon fibre plate).
To use the box without the sensor head, cut a plate with the same outline and hole pattern.

## Contents

| Path | What |
|---|---|
| `cad/vim3-compute-box.step` | Assembly: case body, VIM3 board with passive heatsink, UBEC (STEP, opens in common CAD programs) |
| `images/` | Rendering, wiring diagram |

## Parts

| Part | Qty | Notes |
|---|---|---|
| Case body | 1 | 3D printed |
| Khadas VIM3 (Pro) | 1 | |
| Khadas passive heatsink | 1 | |
| Matek UBEC Duo | 1 | |
| RTC battery with connector | 1 | not modelled; shrink-wrapped and fixed with tape inside the case |
| Toggle switch (on/off) | 1 | in the case wall; switches the 12 V for the LiDAR (plus side) |
| Lid | 1 | = mounting plate of the [mid360-sensor-head](https://github.com/Moritz1093/mid360-sensor-head) |

## Wiring

![Wiring and pinout](images/wiring-and-pinout.svg)

- The UBEC's 5 V output goes to the VIM3's power input connector (not the USB-C port); the 12 V output goes through
  the on/off switch (plus side) to the [mid360-sensor-head](https://github.com/Moritz1093/mid360-sensor-head).
- Power-on order: switch ON, then connect the battery. Switching the LiDAR on while the VIM3 is already running
  reboots the VIM3 (inrush current); the switch is only for working on the VIM3 without the LiDAR.
- The RTC battery is plugged into the VIM3's RTC connector and keeps the clock running without power.

## Third-party models and credits

| Item | Source | License / note |
|---|---|---|
| Case body | modified from [Khadas VIM4 + M2X Slim Case](https://www.thingiverse.com/thing:6258342) by **Electr0lyte** (Thingiverse), heavily adapted to the VIM3, BEC and sensor head | GNU GPL (inherited from the original) |
| Khadas VIM3 board and passive heatsink 3D models | [Khadas](https://dl.khadas.com/products/vim3/blueprints/cad/) | © Khadas, included for fit only |
| Matek UBEC Duo 3D model | [UBEC Duo](https://grabcad.com/library/ubec-duo-1) by **elpidio valdez** (GrabCAD) | included for fit only |

## License

- **Case body:** derived from a GPL-licensed design, therefore licensed under the
  [GNU General Public License v3.0 or later](LICENSE-GPL-3.0). The STEP file is the editable source.
- **Documentation and everything else of my own:** [CC BY 4.0](LICENSE). Please credit **Moritz1093** and link to this repository.
- Third-party models (Khadas, Matek UBEC) remain the property of their respective authors.
