# Daikin FTXN18KVJU (Infrared)

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=DAB-LABS&repository=daikin-ac-ftxn18kvju-ir&category=integration)

Home Assistant control for a Daikin FTXN18KVJU fan coil unit, over any infrared blaster Home Assistant can already talk to. It sends the same codes the ARC452A20 handheld remote sends.

**Status: untested by others.** It has one recorded fitting, from the person who captured the codes, made on a real FTXN18KVJU. Nobody else has confirmed it on their own unit yet. If you install it and it drives your air conditioner, please say so in an issue, because that is the only thing that moves it out of this state.

This is not Home Assistant's own Daikin integration. That one talks to Daikin's Wi-Fi adapters. This one is for units without Wi-Fi, controlled the way the handheld remote controls them.

---

## The device

| | |
|---|---|
| Indoor unit | Daikin FTXN18KVJU |
| Remote | ARC452A20 |
| Protocol | DAIKIN216: two frames per code, 64 and 152 bits, 38 kHz |

Other Daikin units that ship with an ARC452A20 remote may speak the same protocol. If yours does and this works, an issue saying so is useful to everyone.

---

## What you get

**One climate entity**, with Off and four modes. The modes do not all have the same settings, and the entity shows, for the mode it is in, only the controls that mode has:

| Mode | Temperature | Fan speed | Swing |
|---|---|---|---|
| Cool | 18 to 30 °C | six speeds | Off, Vertical |
| Heat | 18 to 22 °C | six speeds | Off, Vertical |
| Dry | none | none (the unit picks) | Off, Vertical |
| Fan | none | six speeds | Off, Vertical |

The six fan speeds are Breeze, Low, Medium low, Medium, Medium high and High. Breeze is Daikin's own name for the quietest setting.

That is everything the codes this was built from cover. Anything else the remote can do was not captured, so it is not offered. This integration would rather expose less than send a code nobody recorded.

**Temperatures are in Celsius, one degree apart.** The handheld remote shows Fahrenheit. The codes were captured at whole degrees Celsius, so a few Fahrenheit settings the remote can show have no code here. On an imperial install, Home Assistant shows the Celsius values converted, so 18 to 30 °C reads as 64 to 86 °F.

### How it works, and what it cannot know

An air conditioner remote does not send buttons. Every press sends the whole state: mode, fan, swing and temperature together. So every change you make in Home Assistant sends one complete state, looked up in a table of 230 codes captured off the real remote, one per combination, plus Off. Nothing is generated or guessed; every code that goes out is one that was recorded.

Infrared is one way. Home Assistant cannot see whether the unit changed, and it does not hear the handheld remote, so the entity shows the last state Home Assistant sent. If someone uses the handheld, the entity is out of step until the next change from Home Assistant, which sends the whole state again and puts the two back together. That is also why the entity is marked as an assumed state.

Changing fan, swing or temperature while the unit is off sends nothing; the change is kept and goes out with the next Turn on. A fan speed or temperature chosen in one mode is remembered through a mode that does not have one, so Cool at 24 °C, then Dry, then Cool again comes back at 24 °C.

Heat was captured at 18 to 22 °C only. Asking for a warmer heat setting sends 22 °C, and the entity shows 22 °C, because that is what went out.

### Sends per change

Each change transmits once by default. That is a setting, under the integration's Configure.

The wig does not state a number for any code, which means one. Because each code carries the complete state, sending it again only sets the same state again, so raising it is harmless. If changes are sometimes missed, because the blaster is far away or at an angle, raise it to two or three.

---

## Installing

**Through HACS.** Use the badge above, or add `https://github.com/DAB-LABS/daikin-ac-ftxn18kvju-ir` as a custom repository of type Integration, then install and restart.

**By hand.** Copy `custom_components/daikin_ftxn18kvju_ir` into your `config/custom_components/` and restart.

Then add the integration from **Settings, Devices and services, Add integration**, and pick the infrared emitter that can see the indoor unit.

You need Home Assistant 2026.6 or later, and an infrared emitter already set up in Home Assistant on the `infrared` platform. ESPHome, Broadlink and Tuya devices all work. Every code ends on a short, fixed silence, which Broadlink RM4 Pro firmware needs and which fits the 16-bit limit of Tuya and ZoSung blasters.

---

## Where the codes came from

The codes were captured off the physical ARC452A20 remote and fitted on a real FTXN18KVJU with [HAIR](https://github.com/DAB-LABS/HAIR), then published to the Wig Shop. This integration carries them unchanged.

| | |
|---|---|
| Source wig | [`daikin-ac-ftxn18kvju-perfect-fit.wig.json`](https://github.com/DAB-LABS/WigShop/blob/main/wigs/daikin/daikin-ac-ftxn18kvju-perfect-fit.wig.json) |
| Wig Shop commit | `1251360` |
| Wig id | `c7494696-e3d0-442b-b000-342c5a9ac067` |
| Supersedes | `338312fa-716f-486f-9cad-c2437f16dd5c` and 15 earlier versions of the same wig |
| Content hash | `sha256:a91a0a71924db39db287eddd01111509a93587ff4e701210b97145ab156d84a0` |
| Generated by | [WigFactory](https://github.com/DAB-LABS/WigFactory) |
| Verified against | HAIR 1.6.0 |
| Combed | Live with HAIR 1.6.0: no suspects. The DAIKIN216 field map read all 231 codes and every field agreed with its label. |

### Fittings

A fitting is a signed set of claims: somebody sent the codes to the real device and vouched for the ones that worked. On an air conditioner nobody presses 230 cells, so a fitting covers a fixed checklist that exercises every mode, every fan speed, every swing setting, both ends of the temperature range, and off and on.

| Fitter | GitHub | Date | Rows claimed | Signed |
|---|---|---|---:|---|
| Rommie Salix | good-drone | 2026-11-11 | 13 of 13 | key `10db58ff66811fc3` |

**13 of 13 checklist rows proven, by 1 distinct GitHub account of 3.** Those are different numbers and both are true. The checklist is complete and the signature verifies. A signature proves the record has not been altered since it was made. It does not prove identity, and it is not meant to.

The 13 checklist rows were each sent to the unit. The other codes were not individually pressed; they are covered by the same capture and by the checks below.

### How it was checked

Nothing here was eyeballed. Before publication, by machine:

- **The table is the wig's.** The codes shipped in `lattice.json` are the wig's climate block, field for field.
- **Every mode offers exactly what it has.** What the entity shows in each mode was compared with the codes the wig carries for that mode, and agreed for all four.
- **Every state lands on the right code.** The lookup that picks a code is a copy of HAIR's own. It was run against HAIR's for 1,596 requests, every state the entity offers plus off-grid and out-of-range temperatures, and agreed on all of them. Every state you can select lands on exactly its own code, and all 230 codes can be reached.
- **Every code goes out as HAIR would send it.** All 231 codes convert to exactly the timings HAIR transmits, terminator included.
- **It loads cleanly.** The integration was set up and driven in Home Assistant 2026.6, 2026.11 and the 2026.12 beta, each with the infrared library that release ships, and logged no warnings on any of them.

What has not happened yet is a test on the air: no blaster has sent these codes to a receiver for this build. The fitting above is the evidence that the unit obeys them.

---

## When something does not work

**Nothing responds at all.** Check the blaster can see the indoor unit. Infrared will not go round a corner, and the receiver window on a fan coil unit is small.

**Changes are sometimes ignored.** Raise **Sends per change** under Configure.

**The unit does something different from what Home Assistant shows.** Someone probably used the handheld remote. Make any change in Home Assistant and the whole state is sent again.

**It works on a Daikin that is not an FTXN18KVJU.** Worth an issue, and useful: include the model of the indoor unit and of the remote.

**It does not work on your FTXN18KVJU.** Also worth an issue. Say which blaster you use, and which settings fail.

---

## License

MIT, see [LICENSE](LICENSE). The IR codes themselves come from the [Wig Shop](https://github.com/DAB-LABS/WigShop) under CC0.

The code lookup in `lattice.py` is copied from HAIR's `wig_climate.py`, which is MIT licensed by the same author.
