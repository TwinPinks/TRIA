# TRIA

**TWIN PINKS TRIA** is a triple stereo low-pass gate and mixer for VCV Rack.
Each channel controls the level and brightness of a sound. The left and right
sides of a stereo pair share the same vactrol response.

## Channel controls and inputs

All three channels work alike.

| Control or input | Function |
|---|---|
| **CHANNEL 1**, **CHANNEL 2**, **CHANNEL 3** | Sets the gate opening or attenuates the signal at CTRL. Range 0–10. |
| **CTRL** | Control voltage input. Nominal range 0–8 V. |
| **STRIKE** | Accepts 0–10 V pulses or gates. Strike opens the gate, and Duck closes it. |
| **L/M** | Left or mono audio input. With R unpatched, L/M feeds both sides. |
| **R** | Right audio input. |
| **Green LED** | Shows how far the gate is open. |

### CHANNEL knob and CTRL input

The **CHANNEL** knob works the same way in Strike and Duck modes.

- With **CTRL** unpatched, the knob sets how far the gate opens, from fully
  closed at 0 to fully open at 10.
- Patching **CTRL** replaces the internal 8 V signal with the incoming CV.
  The knob attenuates this voltage. At 0 it blocks the CV, and at 10 it
  passes the full voltage. An 8 V signal then opens the gate fully.

Negative voltages at **CTRL** are treated as 0 V.

### STRIKE

In **Strike** mode, the gate responds to the rising edge of a pulse. Input
voltages are limited to 0–10 V before processing. A higher
pulse opens the gate further. For short pulses, increasing the width also
increases the response. Holding a gate high produces a single strike.
Use **CTRL** to sustain a note for the length of a gate.

The model accounts for the gradual recovery of the vactrol’s photocell.
Closely spaced strikes can therefore sound different from isolated strikes
at the same voltage.

**CTRL** and **STRIKE** add together. The channel knob affects only the CTRL
signal, so STRIKE still works with the knob at zero. A fully open gate leaves
no room for a further accent.

### Duck

Right-click the panel. Under **STRIKE inputs**, open **Channel 1**, **Channel 2**
or **Channel 3** and select **Duck**. Each channel defaults to **Strike**.

In Duck mode, a positive pulse or gate at **STRIKE** reduces the level and
brightness set by **CHANNEL** and **CTRL**. Its voltage sets the depth of
ducking. A sustained 10 V gate can close the channel fully. Negative
voltages are treated as 0 V.

The channel stays ducked while **STRIKE** is held high. When it falls,
the channel gradually returns to the opening set by **CHANNEL** and
**CTRL**. Very short pulses may produce less ducking. In Strike mode,
a held gate produces a single strike that decays while the gate is still
high.

To adjust ducking depth, attenuate the signal going to **STRIKE**. With
**CHANNEL** at 0, the channel stays closed in Duck mode.

## Stereo mixer

| Port | Function |
|---|---|
| **AUX L** | Left or mono auxiliary input. With AUX R unpatched, AUX L feeds both sides. |
| **AUX R** | Right auxiliary input. |
| **MIX L**, **MIX R** | Stereo sum of the three channels and the auxiliary inputs. |

The auxiliary inputs bypass the gates and feed the mix at unity gain.
To mix six stereo channels, connect **MIX L** and **MIX R** on the first TRIA
to **AUX L** and **AUX R** on the second. Take the combined mix from the
second TRIA.

Each jack carries one signal. If you connect a polyphonic cable, TRIA reads
only its first channel.

---

Audio examples and details: [twinpinksmusic.com/tria-vcv](https://twinpinksmusic.com/tria-vcv)

© TWIN PINKS.
