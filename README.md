# StoneSage Watch Face (Garmin Instinct 2)

A hardware-accurate **Connect IQ** watch face built for the **Garmin Instinct 2** (`176×176`, `SCREEN_SHAPE_SEMI_OCTAGON`, strict 1-bit monochrome MIP, non-touchscreen 5-button hardware) that pairs with **[Lodestone](https://github.com/lottage/lodestone)**, **[StoneSage](https://github.com/lottage/stonesage)**, **[Hearth](https://github.com/lottage/hearth)**, **[Grove](https://github.com/lottage/grove)**, and **[TerminalHome](https://github.com/lottage/TerminalHome)** over Tailscale.

<p align="center">
  <img src="docs/instinct2_watchface_preview.png" alt="StoneSage Garmin Instinct 2 Watch Face" width="320" />
</p>

## Highlights
- **True Instinct 2 Geometry:** Respects the semi-octagonal chamfered bezel and physical upper-right circular subscreen window (`WatchUi.getSubscreen()`).
- **Custom `Micro 5` Nano Font + Material Icon Atlases:** Purpose-built legibility at tiny pixel sizes (`resources/fonts/micro5.fnt`, `icons.fnt`, `icon_big.fnt`).
- **Dynamic 1-Bit 3D-World Agent Roster:**
  - Inline active-count divider (`3/5 ACT` / `IDLE`).
  - Distinct 1-bit geometric avatars matching StoneSage's Citadel 3D & Commons 3D archetypes (`CRD` engineer, `WRK` robot, `CMP` Hearth house, `ATL` Atlas wizard, `GRV` Grove sprout).
  - Pure 1-bit state contrast: **filled white circle** = running, **thick double ring** = waiting for approval, **thin 1px ring** = idle.
  - Auto-rotates the focused agent line once per minute (`rotateAgents`) for non-touchscreen use, with an inverted 1-bit `N ASK` badge when approvals are pending.

## Building with Connect IQ SDK
1. Install the Garmin Connect IQ SDK (`minApiLevel="3.2.0"`, device `instinct2`).
2. Configure your bridge URL and token in Garmin Connect settings (never commit tokens into `resources/settings/properties.xml`).
3. Build for `instinct2`:
   ```bash
   monkeyc -f monkey.jungle -d instinct2 -o bin/SageFace.prg -y /path/to/developer_key.der
   ```

See [`PROTOCOL.md`](PROTOCOL.md) for the full wire protocol (`st`, `use`, `cfg`, `ask`, `done`, `err`, `clr`).
