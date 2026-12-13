# ElektroRX — User Guide

**Version 2.3.4 · December 2026**\
**Stephan 9H2WB / F5OWB**

> ElektroRX receives the **LRIT** and **HRIT** images of the Russian geostationary satellites **Elektro-L** (No.3
> at 14.5° W, No.5 at 76° E, No.4 at 165.8° E) at **1691 MHz** with a dish, a preamplifier at the antenna and an inexpensive SDR. It does three jobs in one
> program: help you **point the dish**, **calibrate** your receiving line, and **receive and save** the pictures,
> session after session.
>
> **New in 2.3.4:** **AP2**, the AP1 natural colours for LRIT, and an LRIT Blue Marble on the right colour scale
> (§ 6.4, § 6.8); the small coloured dashes left by a bad frame are repaired in all colour pictures (§ 6.4);
> **city lights** on the night side of Blue Marble (§ 6.8); **precipitation likelihood** from HRIT (§ 6.9); the
> Scan list keeps the last reception between two windows.
>
> **2.3.3:** **bladeRF** receivers (2.0 micro xA4 / xA9, x40 / x115); the session is named after the
> satellite **the data come from**, and the selection follows it (§ 6.3); *Satellite at start-up* in Settings and
> the ini take effect at once; first start in the language of Windows; Qt's own buttons translated; old sessions
> purged also while the program runs, with a low-disk warning; log times in UTC.
>
> **2.3.2:** choosing another satellite takes effect at once; **Elektro-L4** (165.8° E) is in the list; the
> pointing window shows which satellite your station sees (§ 4.1); the interface speaks **Portuguese**.
>
> **Since 2.3.1: the Airspy may be tuned on the carrier.** Why the signal is off-centre in the spectrum,
> which receivers need it and which do not (§ 4.4); the image view follows what the scan contains (§ 6.2);
> `elektrorx.ini` can be edited while ElektroRX runs (§ 7).
>
> **Since 2.3: cloud top temperature and water vapour.** Two calibrated infrared products with their
> temperature scale, made with the calibration the satellite sends with each HRIT scan (§ 6.9).
>
> **Since 2.2: Blue Marble.** A colour disk with blue seas and green vegetation, and perspective views of the
> Earth seen from any point you choose — your station, the Mediterranean, Europe… — made after each scan and
> from the new **Blue Marble** menu (§ 6.8).
>
> **Since 2.1: live HRIT.** The HRIT bursts (1.15 Msym/s, all ten channels) are decoded live, on the same
> receiver and at the same time as LRIT: nothing to switch, each burst gets its own session folder (§ 6.3).
> HRIT needs about 3 dB more signal than LRIT (§ 1).

*Version française abrégée : voir la fin du document (« Démarrage rapide »).*

---

## 1. What you need

| Item | Recommendation |
|---|---|
| **Antenna** | A dish of 0.6–1.2 m (offset TV dish or grid) with an L-band feed (helix or patch, RHCP — or LHCP with an offset/prime-focus reflector, see § 4.7). LRIT decodes from an Es/N0 of about −1 dB, **HRIT from about +2 dB**: for HRIT take the larger dish, or check the HRIT Es/N0 shown during a burst (§ 6.1) — a 3 dB margin above that is comfortable. |
| **Preamplifier at the antenna** | **Essential.** An L-band LNA (noise figure below 1 dB, gain 30–40 dB) mounted **at the feed**, before any cable: at 1.7 GHz a few metres of coaxial cable lose several dB, and every dB lost before the LNA is lost from the signal-to-noise ratio. Power it by Bias-T from the receiver or by a separate supply. |
| **Band-pass filter** | **Essential.** A 1.7 GHz band-pass filter (SAW or cavity, about 1670–1710 MHz) in the line, ideally inside the LNA (e.g. SAWbird+ GOES: LNA and SAW filter in one box). It keeps the strong mobile-phone (1800 MHz band) and Inmarsat / Iridium signals out of the receiver, which an RTL-SDR or an unfiltered LNA would otherwise saturate on. |
| **Receiver** | One of the receivers below. |
| **PC** | Windows 10 or 11, 64-bit, two cores or more (LRIT + HRIT decoding: see *Real time*, § 9). Internet only for the orbit data (TLE) — optional, the nominal position is built in. |

| Receiver | Status | Extra software |
|---|---|---|
| RTL-SDR (Blog V3 / V4, generic R820T/R860) | Supported, typical calibration built in | none (driver bundled; Zadig offered if Windows bound the wrong USB driver) |
| SDRplay RSP1, RSP1A, RSP1B, RSP2, RSPduo, RSPdx, RSPdx-R2 | Supported (L-band LNA states per model) | *SDRplay API 3.x* from sdrplay.com |
| HackRF One | Supported | none (driver bundled) + WinUSB driver (Zadig) |
| ADALM-Pluto | Supported | none (ElektroRX talks to the Pluto over its network interface) |
| LimeSDR Mini 1.x / 2.0 | Supported | SatDump installed (ElektroRX uses its `LimeSuite.dll`) + FTDI D3XX driver |
| bladeRF 2.0 micro xA4 / xA9, bladeRF x40 / x115 | Supported (new in 2.3.3) | Nuand bladeRF Windows package (`bladeRF.dll` + USB driver), or SatDump; the FPGA image of the board (`hostedxA4.rbf`…) if the board does not load it from its flash (§ 4.4) |
| Airspy R2 / Mini | **Experimental — in test, no warranty** | SatDump or SDR++ installed (uses its `airspy.dll`) + WinUSB driver (Zadig) |
| IQ file | Replay of recordings | `.wav`, `.cu8`, `.cs8`, `.cs16`, `.cf32` |

## 2. Installation

1. Download `ElektroRX-x.y.z-win64.zip` from the **Releases** page and check its SHA-256 (file `.sha256` beside it).
2. Unzip it anywhere (Desktop, `C:\Appls\ElektroRX`, a USB stick). Nothing is installed in Windows.
3. Double-click **`ElektroRX.exe`**.
4. If Windows SmartScreen says *"Windows protected your PC"*: *More info › Run anyway* (the program is not
   signed with a paid certificate).

**Antivirus warning — false positive.** ElektroRX is compiled to a native Windows program with Nuitka and is not
code-signed. Some antivirus engines and Windows SmartScreen flag unsigned compiled programs by heuristics, not
because they found anything harmful. Check the zip against its `.sha256` from the GitHub Release (PowerShell:
`Get-FileHash ElektroRX-x.y.z-win64.zip`). If your antivirus quarantines `ElektroRX.exe`, restore it and add an
exception for the ElektroRX folder. ElektroRX installs nothing, needs no administrator rights and connects only to
fetch the satellite orbit data (TLE). Please report the false positive to your antivirus vendor.

**Coming from ELEKTRO TARGET?** Menu **Installation › Import ELEKTRO TARGET settings…**, then pick your
`elektrotarget.ini`: your site, antenna, receiver options, pointing modes, schedule and your **calibration files**
(`calib\*.cal`) are taken over. Existing ElektroRX calibrations are never overwritten.

**Updating:** unzip the new version over the old one. Your settings (`elektrorx.ini`, written by the program at
its first start), receiver profiles and calibrations (`data\`) are kept: the package only carries a reference
copy, `elektrorx.default.ini`. Your pictures are in `Documents\ElektroRX` and are never touched.

## 3. First start — five minutes

1. **Installation › Settings… › Station:** type your **locator** (e.g. `JM75FU`) and callsign. Save.
2. Plug in the receiver and press **Detect** (left panel, *Receiver*). Each receiver, identified by its serial
   number, gets its own **profile**: gain, options and calibration follow the receiver you plug in.
3. **Installation › Antenna pointing…** — point the dish (§ 4). Close the window when done.
4. Back in the main window, tick **Start the reception at launch** and leave the program running: a recording opens by
   itself when the signal appears, and the pictures are saved at the end of each LRIT session and of each HRIT
   burst.

## 4. Antenna pointing (Installation › Antenna pointing…)

The pointing window takes over the receiver while it is open; reception in the main window stops and resumes by
itself when you close it.

![Pointing window](pointing.png)

### 4.1 Site and geometry

- **Locator → lat/lon**, or type latitude / longitude / altitude, then **Compute pointing / Save the site**.
- **Magnetic declination:** **WMM** fills in the World Magnetic Model 2025 value; the compass azimuth (*Nm*) is
  then shown beside the true azimuth.
- The top-right panel shows **azimuth (true)**, **elevation**, magnetic azimuth, range, polarisation skew, the
  UTC time, the Sun position, **the time when the Sun crosses the satellite azimuth** (the best azimuth
  reference, § 4.6) and the countdowns to the next **LRIT** session and the next **HRIT burst**.

From JM75FU (Malta): Az 223.4° true, El 38.4°, 37 902 km. From Haute-Savoie: Az 207.8°, El 32.9°.

**Which satellite?** Choose the one your dish can see — the commonest first-time mistake is pointing at a
satellite below the horizon. The satellite list of the pointing window shows the **elevation of each satellite
from your station** (*below the horizon*, *low* under 10°), and the line under it names the best one.

| Satellite | Position | Coverage |
|---|---|---|
| Elektro-L3 | 14.5° W | Europe, Africa, the Atlantic, South America (the default) |
| Elektro-L5 | 76° E | Asia, the Middle East, the Indian Ocean |
| Elektro-L4 | 165.8° E | the Pacific, East Asia, Australia |

From Malta: L3 at 38°, L5 at 14° (usable with a clear eastern horizon), L4 below the horizon. Below about 10° of
elevation, buildings, trees and the longer path through the air make reception difficult. Changing the satellite
here or in the main window moves the pointing data at once and names the next recording after it. All three use the
same 1691 MHz LRIT / HRIT downlink; the *Next transmissions* table follows Elektro-L3's schedule.

### 4.2 Elevation with a clinometer

The side view shows the angle to set:

- **prime focus / grid / Yagi / helix:** on the boom or feed axis = elevation;
- **offset dish:** on the reflector rim, from vertical = **El − offset** (tilt the top backwards if positive).
  Enter the offset angle of your dish (datasheet, typically 22–28°).

### 4.3 Receiver

The pointing window uses the receiver of the main window (its profile). **Gain** lists the real gain steps of
the receiver; choose a high step **without clipping** (ADC bar never red). Tick **Preamp in line** if a preamp is
connected (it selects the "+ preamp" calibration, § 5). **Cable dB** shows the level at the feed.

### 4.4 Why the signal is not in the centre of the spectrum

**Short answer: it is on purpose. Do not "correct" it.** The spectrum is an indicator, not a tuning knob: the
decoder finds the carrier wherever it is in the window and tracks it by itself. What matters is that the
signal sits on the dashed **LRIT · HRIT** marker (1691.0 MHz) — not in the middle of the window. A grey note at
the top left of the spectrum recalls it (*tuned 250 kHz below: signal off-centre on purpose*).

In LRIT mode (and in the main window) the receiver is tuned **below 1691.0 MHz**: 400 kHz for LRIT alone,
**250 kHz with HRIT on** (the default), setting *Tuning offset below LRIT* (`lo_offset_khz`). The signal therefore
appears on the right of the spectrum. Two reasons, as in ELEKTRO TARGET:

- **Away from the DC spike.** Most SDRs deliver I/Q from a zero-IF (or near-zero-IF) mixer: a spurious line
  (DC offset, LO leakage, I/Q imbalance) sits at the exact centre of their band. On the carrier it disturbs the
  frequency search, the carrier recovery and the decoding.
- **A noise reference.** The mirror band on the other side of the centre (grey marker at the top of the
  spectrum) contains only noise. Comparing the LRIT band (cyan marker) with it gives the C/N and the band
  Es/N0 *before any demodulation* — the bargraph used for pointing and one trigger of the recordings.

**Which receivers need the offset.**

| Receiver | DC spike in the centre | Offset |
|---|---|---|
| RTL-SDR, SDRplay (RSP), HackRF, LimeSDR, bladeRF, PlutoSDR | yes | **always**: never less than 250 kHz. A smaller `lo_offset_khz` (even typed by hand in `elektrorx.ini`) is raised to 250 kHz and the log says so |
| **Airspy R2 / Mini** | **no** | **optional** — tick **Tune on the carrier (no offset)** under Bias-T (shown only when the Airspy is the selected device) |

**Why the Airspy is different.** The Airspy does not mix to zero frequency: its R820T2 tuner works at a low
intermediate frequency, a 12-bit ADC samples that **real** signal, and the I/Q is made **digitally** (down-
conversion and decimation in the receiver's processor). There is no analogue DC offset nor I/Q imbalance, so no
spike in the centre: tuned on the carrier, the signal is decoded just as well. Measured on a real Airspy station
(December 2026): a full HRIT scan, ten channels, 28 913 frames with 1 bad, tuned on 1691.000 MHz.

With the option ticked (setting `airspy_centred`, kept in the Airspy's receiver profile), the centre is
1691.000 MHz, the grey note reads *tuned on the carrier*, and the band Es/N0 — which has no mirror band any more
— is measured against **two noise bands at the edges of the window** (±33 % of the sample rate, inside the flat
part of the receiver's filter). It stays a good pointing indicator; it is slightly less exact than with the
mirror band (the filter is not perfectly flat), and during an HRIT burst at 2.4 MS/s the HRIT signal reaches the
edge bands. Leave the option off if you are not sure: the offset costs nothing with an Airspy either.

Only one signal is on the air at a time: LRIT and HRIT share 1691.0 MHz in time; the 1693 MHz telemetry is
outside the window. The wide modes (Survey, Sun) are centred on their target. Settings accepts −780 to
+780 kHz (a negative value tunes above the carrier); receivers with a DC spike keep at least 250 kHz either way.

**HRIT with the same receiver.** HRIT is ±860 kHz wide. With HRIT decoding on (the default), the receiver is
tuned **250 kHz** below 1691 MHz (instead of 400 kHz) and runs at **2.4 MS/s** (RTL-SDR, LimeSDR, PlutoSDR — its
filter then opens to the whole band), **3 MS/s** (SDRplay: 6 MS/s with the 5 MHz filter, decimated by 2) or
**4 MS/s** (HackRF); an Airspy keeps its own rate. The HRIT band then spans −610 kHz to +1110 kHz around the
centre, inside the receiver's filter. The LRIT band (+250 ± 220 kHz) and its noise reference (−250 ± 220 kHz)
still do not overlap. During an HRIT burst the band Es/N0 of the LRIT window has no meaning (HRIT fills both
bands): the HRIT decoder gives its own Es/N0.

**What to watch during a pass** — not the position of the signal, but: the **Viterbi** and **Frames** LEDs
(green = data decoded), **Frames OK/bad**, the **Viterbi BER** (0.000 = clean) and the **spacecraft ID** (0x42 for
Elektro-L3). If *Frames* is green, the pass is being received: let it run to the end.

**Between transmissions** Elektro-L3 sends its carrier alone. The decoder recognises it (Viterbi BER **1.000**,
one single cloud in the constellation, a narrow line in the spectrum) and refuses to lock on it; since 2.3.1 it
neither opens a recording nor keeps one open.

### 4.5 Modes

| Mode | When | What you see |
|---|---|---|
| **LRIT 1691.0 MHz** | During an LRIT session or an HRIT burst (countdowns in the info panel) | Es/N0 bargraph, C/N in 441 kHz, both decoders. **LRIT DECODED - ON TARGET** (or **HRIT DECODED - ON TARGET** during a burst) with frames counted and the spacecraft ID is the final proof. During a burst the panel shows the HRIT side: x⁴ line, Es/N0, BER, frames, QPSK constellation. |
| **Carrier (MHz)** | Any stable line (e.g. 1693.0 MHz) | Narrow-band peak (≈ 31 Hz bins): most sensitive aid; its offset also gives your receiver ppm error. |
| **Survey 1690–1698 MHz** | No LRIT on the air | The whole band, swept in steps on narrow receivers. The **HRIT burst** (xx:12, ±860 kHz, about 4.5 min) is a good beacon 30 min before each LRIT session. Between transmissions the satellite sends an unmodulated carrier on 1691.0 MHz, also a useful beacon. |
| **Sun (radiometer)** | Nothing else visible | Noise rise on the Sun to align the mechanics and the focus: press **Cold-sky reference** on empty sky first. Expect 0.5–3 dB with a 0.6–1.2 m dish. |

Peak in this order, with the **pointing beeper** on (pitch and pulse rate rise with the signal): azimuth,
elevation, then feed distance and rotation.

### 4.6 The Sun as azimuth reference

At the time shown as *"Sun at the satellite azimuth"*, the Sun is exactly in the direction of the satellite:
peak it in Sun mode, lock the azimuth, then set the satellite elevation with the clinometer. At the Sun peak you
can also check the real offset of an offset dish: **real offset = Sun El − clinometer reading**.

### 4.7 Polarisation

The downlink is right-hand circular (RHCP). A reflector inverts the sense: a helix feed for an offset or
prime-focus dish must be **LHCP**. The panel under the side view reminds you which sense to use for your antenna
type.

## 5. Receiving-line calibration (Installation › Receiving-line calibration…)

Calibration converts the level read by the receiver (dBFS) into **dBm at the receiver input** for each gain
step. The S-meter then reads in dBm and IARU S-units (S9 = −93 dBm). **Pointing and reception do not need a
calibration** — they work on signal-to-noise ratios. Calibration only gives absolute levels.

![Calibration window](calibration.png)

With a CW generator (e.g. Viavi 3920), through a DC block, Bias-T **off**:

1. Enter the generator frequency (1691.000 MHz) and the **level at the receiver input** (generator level minus
   cable/attenuator losses).
2. **1. Enter calibration mode**, then **2. Automatic sweep of all gain steps**: every step is measured (dBFS,
   SNR, K, noise figure estimate). Points marked CLIP or LOW SNR are discarded. Repeat with a stronger level
   for the low gains and a weaker one for the high gains: **Store valid points** keeps the best point of each step.
   A point that contradicts the others (more gain must give a lower K) is marked SUSPECT and not stored.
3. **Linearity at your operating gain:** three levels (e.g. −60 / −80 / −100 dBm) → slope (ideal 1.000) and the
   largest residual.
4. **Noise floor:** generator RF OFF (50 Ω) → N0 in dBm/Hz and the noise figure at that gain.
5. **Preamp:** same level and same gain, WITHOUT then WITH the preamp → measured preamp gain.
6. **Save calibration** — applied immediately.

**Two profiles per receiver.** Tick *Preamp IN LINE for these measurements* to calibrate the whole chain
(preamp + receiver): it is saved separately (`<receiver>_LNA.cal`) and its K refers to the preamp input. The line
under the box always shows which file **Save** will write. The *Preamp: measure WITHOUT / WITH* buttons only
measure the preamp gain (step 5): they do not choose the profile. If you store a sweep made with the preamp in line
while the box is not ticked, ElektroRX notices that the gains are much lower than the saved receiver-alone
calibration and offers to store them in the "+ preamp" profile instead — the receiver-alone file is no longer
overwritten by mistake. The saved file is also written in the log.

**Without a generator:** an RTL-SDR uses a built-in **typical table** at 1691 MHz (S-meter marked *TYPICAL*,
±3 dB). **Import a .cal of ELEKTRO TARGET** takes a calibration made with ELEKTRO TARGET for the same receiver.

Files: `data\calib\<model>_<serial>.cal` (same format as ELEKTRO TARGET).

## 6. Reception (main window)

![Main window](main.png)

*Main window: a real HRIT burst (Elektro-L3, 1 December 2026, 12:14 UTC, RTL-SDR at 2 MS/s) being decoded live
from its IQ recording — HRIT values, QPSK constellation, frames — and, on the right, the 11:45 UTC full disk of that
burst in "Natural colour". The "⏺ HRIT IQ" switch is at the right of the blue menu bar (§ 6.6).*

### 6.1 Left panel

- **Receiver:** profile (● connected, ○ not connected), **Detect**, device, **gain step**, device options
  (SDRplay IF gain reduction and antenna port, HackRF VGA, LimeSDR input, Pluto address, Bias-T (RTL-SDR, SDRplay,
  HackRF, Airspy, bladeRF 2.0), Airspy *Tune on
  the carrier* (§ 4.4), IQ file). The line
  under the profile shows the serial number and the calibration in use.
- **Satellite:** Elektro-L3 (14.5° W) by default (Elektro-L4 at 165.8° E and Elektro-L5 at 76° E are listed for the stations that see them; switching satellite
  moves the pointing data and names the next recording after it at once); **Receive / Stop**; **Start the reception at launch**.
- **Signal validation:**
  - LEDs: *Signal* (band Es/N0, carrier line or HRIT line above the trigger), *Carrier* (LRIT x² line or HRIT x⁴
    line), *Viterbi* (lock), *Frames* (RS-correct LRIT or HRIT frames in the last seconds), *Files* (complete xRIT
    files), *Image* (image segments), *Rec.*
  - **S-meter:** LRIT channel power in dBm and S-units when calibrated (dBFS otherwise), noise density and C/N0.
  - **Beeper** (muted at start) and volume.
  - **Eye diagram** and **constellation** of the BPSK demodulator — two clean levels / two clouds when the signal
    is good. During an HRIT burst the constellation is the QPSK one (four clouds; at the usual 4 dB Es/N0 they
    touch — the Reed-Solomon counts are the real judge) and the eye diagram is empty.
  - Satellite azimuth / elevation (TLE or nominal position).
  - Values: the signal being shown (*LRIT 294 ksym/s* or *HRIT 1.15 Msym/s*), band and demodulator Es/N0, x² line
    (LRIT) or x⁴ line (HRIT), frequency error, Viterbi BER, spacecraft ID, frames / packets / files / segments,
    recording time, SDR stream health and ADC peak.
  - Spectrum with the LRIT · HRIT carrier and the 1693 MHz telemetry marked, and a grey note saying how the
    receiver is tuned (off-centre on purpose, or on the carrier — § 4.4).

**How the two decoders share the receiver.** LRIT and HRIT are never on the air together. While one of them is
frame-locked the other one rests (CPU); between transmissions both search, in two threads. Neither locks on the
unmodulated carrier sent between transmissions. The *Decode HRIT too* setting (§ 7) turns HRIT off — the 2.0
behaviour, for a slow PC or a dish too small for HRIT.

### 6.2 Right panel

- **Received images:** choose the **scan** (time of the image) and the **view** (a colour output — Natural colour, Day / night,
  IR 10.7 colour, RGB 321… — or a single channel). Mouse wheel to zoom, drag to move, **Fit** to fit the window. The picture is
  updated while the segments arrive.
- **Only the views the scan can give are listed** (since 2.3.1). A colour output needs all its channels: an LRIT scan
  carries channels 1, 2, 3, 4 and 9, one after the other, so a reception started a few minutes late misses the channels
  sent first — channel 3, for instance — no *Natural colour* for that scan, but channels 1, 2 and the end of 9. Water vapour
  and cloud top temperature need an HRIT scan (channel 5, and the calibration of the HRIT prologue). If the view you
  chose cannot be made, the first possible one is shown instead of a black window, and your choice comes back as soon
  as a scan allows it.
- **Next transmissions:** the LRIT sessions and HRIT bursts to come, in UTC and local time.
- **Log** of the reception.

Infrared channels (4 and above) are shown and saved inverted (white clouds) when *Also save inverted versions
of the infrared channels* is ticked.

![Infrared channel 9](real_image.png)

*The same real scan (HRIT, 1 December 2026, 11:45 UTC), channel 9 (10.7 µm) shown inverted (white clouds).*

### 6.3 What is saved

A session folder per LRIT session and per HRIT burst, opened on the first decoded data, in
`Documents\ElektroRX`. HRIT folders end in `_HRIT`. The folder is named after the satellite **the data come from**
(the xRIT file names carry it, e.g. `GOMS5` = Elektro-L5), not only after the one selected: if the dish is on
Elektro-L5 while the program was started on Elektro-L3, the session is still `..._ELEKTRO-L5_...`, the log says
*Receiving ELEKTRO-L5 while ELEKTRO-L3 was selected* and the selection (pointing data) switches to Elektro-L5:

| File | Content |
|---|---|
| `NNNN_<date>_<time>_ELEKTRO-Ln.cadu` (`..._ELEKTRO-Ln_HRIT.cadu`; n = 3, 4 or 5) | All frames (1024-byte CADUs, readable by SatDump) |
| `LRIT\` or `HRIT\` | The xRIT files as transmitted |
| `..._<scan>_chN.png` | Each channel received — LRIT: ch1, ch2, ch3 (0.6, 0.7, 0.9 µm), ch4 (3.8 µm), ch9 (10.7 µm); HRIT: ch1 to ch10; full disk 2784 × 2784 px |
| `..._chN_inv.png` | Infrared channels (ch4 and above) inverted: white clouds |
| `..._natural.png`, `..._daynight.png`, `..._ap1.png` (HRIT) or `..._ap2.png` (LRIT), `..._ircolor.png`, `..._rgb321.png` | Colour outputs (§ 6.4, setting *Colour outputs*) |
| `..._bluemarble.png`, `..._bluemarble_nav.json` | Blue Marble disk and its navigation (§ 6.8) |
| `..._bluemarble_view_<name>.png` | Blue Marble perspective views made automatically after the scan (§ 6.8) |
| `..._cloudtop.png`, `..._watervapour.png` (+ `_nav.json`) | Cloud top temperature and water vapour with their scale (§ 6.9) |
| `..._info.json` | Session summary (LRIT or HRIT, frames, files, scans, errors) |

Images are written once, as soon as all channels of a scan are complete, and at the end of the session for
what is still missing. A file whose scan is incomplete (lost segments) carries `_partial` in its name; an
existing file is never overwritten — a second file gets `_2`, `_3`…

### 6.4 Colour outputs

Like most satellite receivers, ElektroRX can turn the channels into colour pictures with "recipes". They work
on the received counts, stretched per channel (AP1: on the raw counts, as in SatDump; AP2: on the LRIT counts brought back to the HRIT scale). The broadcast carries no
radiometric calibration: they are pictures for the eye, not physical measurements. Set them in *Settings › Decoding & recording › Colour outputs*
(comma-separated, any order):

| Name | Picture | Channels |
|---|---|---|
| `natural` | Natural colour: red band, green from the green-red band lifted by the near infrared (vegetation green), blue from the green-red band without it (sea and sky blue), soft gamma | 1, 2, 3 |
| `daynight` | Natural colour where the Sun lights the Earth, inverted 10.7 µm infrared (white clouds) on the night side, blended across the terminator — the most useful picture at most hours | 1, 2, 3, 9 |
| `ap1` | **AP1 natural colour** (HRIT only: tuned on the 10-bit HRIT counts; on LRIT use `ap2`), contributed by Antonio Pereira from his SatDump preset: on the raw counts (0–1), R = (ch3 − 0.025) × 2.22, G = (ch2 − 0.025) × 2.35, B = (ch1 − 0.025) × 3.2, then a hue correction (red hues +60°, yellow hues −7°, 40 % overlap) — the same picture as in SatDump | 1, 2, 3 |
| `ap2` | **AP2 natural colour** (LRIT only, since 2.3.4; picture below): the AP1 colours from an LRIT session. LRIT's visible channels are a linear stretch of the raw counts, clipped at 255; AP2 brings them back to the HRIT scale (measured on an HRIT / LRIT pair of 12 December 2026: channel 1 = 66.5 + 1.080 × LRIT, channel 2 = 58.8 + 1.476 × LRIT, channel 3 = 59.0 + 1.649 × LRIT, within about 3 counts of 1023), then applies the AP1 recipe unchanged; the clipped clouds go to white | 1, 2, 3 |
| `bluemarble` | **Blue Marble**: blue seas, green vegetation, ochre deserts, white clouds, infrared clouds on the night side; georeferenced, with perspective views (§ 6.8) | 1, 2, 3, 9 |
| `cloudtop` | **Cloud top temperature**: 10.7 µm brightness temperature in °C, cold tops in colour, warm surfaces in grey, with its scale (§ 6.9) | 9 |
| `watervapour` | **Water vapour**: 6.4 µm brightness temperature in K, moist upper air white / blue, dry air orange / brown, with its scale (§ 6.9) | 5 |
| `precip` | **Precipitation likelihood** (HRIT, since 2.3.4): an *estimate* from the cloud tops, in colour over the grey infrared, score 0–100 with its scale; 100 = active storm (§ 6.9) | 9 (+ 4 by day) |
| `ircolor` | 10.7 µm infrared inverted, the coldest cloud tops (highest storms) coloured blue → green → yellow → red | 9 |
| `321`, `221`… | Plain R, G, B from three channel numbers (`221` is the usual SatDump natural colour) | as written |

Default: `natural, daynight, ap1, ap2, bluemarble, cloudtop, watervapour, precip, ircolor, 321` (`ap1` is made for HRIT, `ap2` for LRIT) (an `elektrorx.ini` still holding
the default of 2.0, 2.1 or 2.2 gains the new outputs by itself; a list you wrote yourself is kept as it is). A recipe whose channels are missing (e.g. a lost channel) is simply
not produced. On HRIT the other channels can be used in `RGB` triplets as well. *Day / night* decides where the Sun
lights the Earth from the raw counts of the visible channels (2.1: the sunlit oceans are no longer greyed by the
infrared). LRIT pictures are transmitted with 8 bits per pixel and HRIT with 10: the same recipe can look slightly
different on the two.

![AP1 on HRIT and AP2 on LRIT](ap2.jpg)

*Left: AP1 of the Elektro-L3 HRIT scan of 12 December 2026, 11:45 UTC. Right: AP2 of the LRIT scan of the same day,
12:30 UTC — the same colours from 8-bit data.*

**Line repair (since 2.3.4).** A frame received with errors can leave a short damaged piece of one line in one
channel: a ramp of a few to a few tens of pixels. In a colour picture it shows as a thin red, green or blue dash.
Before the colour pictures are made (natural colour, day / night, AP1, AP2, infrared colour, R,G,B triplets), such
pieces are replaced by the mean of the lines above and below — only where those two lines agree with each other,
the damaged line departs from both, and the other visible channels do not depart there too: a bad frame damages
one channel, while a real thin feature (a cloud edge) shows in all of them and is left alone. A segment lost or cut
short in one channel stays black in AP1 / AP2 instead of becoming a coloured band. The channel pictures (`_chN.png`), the
`.cadu` and the xRIT files keep the data exactly as received.

![Colour outputs of a real scan](real_composites.jpg)

*Colour outputs of a real scan decoded live (Elektro-L3 HRIT burst of 1 December 2026, 12:14 UTC, scan 11:45 UTC,
RTL-SDR): natural colour, AP1, day / night (here the whole disk is in daylight) and the 10.7 µm infrared in colour.
At night "Natural colour" and "AP1" go dark and "Day / night" shows the infrared clouds instead.*

### 6.5 Menus

| Menu | Content |
|---|---|
| **Installation** | Antenna pointing · Receiving-line calibration · IQ capture · Settings · Import ELEKTRO TARGET settings · Open elektrorx.ini |
| **⏺ HRIT IQ** (right of the menu bar) | Records the next two HRIT bursts as raw IQ, then stops (§ 6.6) — for analysis; HRIT itself is decoded live |
| **TLE** | Update now · Import TLE file (offline) |
| **Drivers** | RTL-SDR driver diagnostics · Install the USB driver (Zadig) · Open the log file |
| **Blue Marble** | Perspective view… · Make a view of the last scan › (presets) · Make a view from an image folder… · Manage presets… · Make views automatically after each scan (§ 6.8) |
| **Open .cadu…** | Re-process a `.cadu` file into images — an ElektroRX session, or an LRIT or HRIT `.cadu` recorded with SatDump (`elektro_lrit` / `elektro_hrit`) |
| **Open folder** | The folder of the last session |
| **Help** | This guide · About |

F11 toggles full screen.

### 6.6 Recording HRIT as IQ (⏺ HRIT IQ switch)

HRIT is decoded live (§ 6.1). The **⏺ HRIT IQ** switch at the right of the blue menu bar keeps, in addition, the
**raw IQ** of the bursts — to analyse a reception problem, to send a recording to someone, or to replay it later.
While a burst is recorded raw, the receiver records instead of decoding: replay the file (*IQ file*) to get its
pictures. Switch it on:

1. A warning gives the size the recording will add to the disk — for example 1.73 GB per burst at 2.4 MS/s in
   cs8, 3.46 GB for the series — with the folder, its free space and the time of the first capture. Recording
   starts only after you confirm; it is refused when the disk is too full.
2. ElektroRX records the **next two HRIT bursts** (each from 1 minute before to 1 minute after the burst, about
   6 minutes), centred on 1691 MHz, with the rate, format and folder of *IQ capture* (below). The LRIT watch is
   paused during each burst and resumes after it; the switch shows the progress (*1/2*, *2/2*).
3. After two bursts the recording **stops by itself** — a courtesy to your disk, which would otherwise fill up
   with several GB every three hours. A message lists the two files and their sizes and asks: *Do you want to
   continue for another series of 2 passes?* Answer *Yes* to record two more, *No* to stop.

Switching it off, or **Stop** in the main window, ends the series at once (the file being written is kept). Delete
the captures you no longer need: the folder grows with every series.

### 6.7 IQ capture (Installation › IQ capture…)

![IQ capture](capture.png)

Records the **raw receiver IQ** to disk, for later replay in ElektroRX (*IQ file*), in SatDump or in any SDR
program — to send a recording of your signal to someone for analysis, or to keep a transmission for later. LRIT and
HRIT are both decoded from such a file.

| Setting | Use |
|---|---|
| Centre frequency | 1691.000 MHz: the Elektro carrier, which carries both the LRIT sessions and the HRIT bursts. Unlike reception (§ 4.4) the capture is **centred** on this frequency |
| Sample rate | 2.4 to 10 MS/s (offered up to what the receiver can do). HRIT (1.15 Msym/s, ±860 kHz) needs **2.4 MS/s or more**; 6 MS/s leaves a wide margin. An RTL-SDR loses samples above 2.56 MS/s on most PCs: keep 2.4 MS/s |
| Format | **cs16** (16-bit I/Q, 4 bytes per sample) or **cs8** (8-bit I/Q, 2 bytes per sample). RTL-SDR and HackRF are 8-bit receivers: cs8 keeps everything at half the size |
| Start | **Next HRIT burst** or **next LRIT session** of the schedule (§ 7), from 1 minute before to 1 minute after the window — or **Now** with the duration you set |
| Folder | Default `Documents\ElektroRX\IQ` |

The dialog shows the file size against the free space of the disk (Start is refused when it does not fit) and,
during the capture, the elapsed time, megabytes written, ADC level (lower the gain above 95 %), USB stream ratio
and **lost samples**. A capture never stops the receiver to write: if the disk cannot follow, the missing
samples are counted, reported in the log and in the sidecar file — a good capture shows *no sample lost*.

The capture runs in the receiver, not in the dialog: you can close the dialog, the scheduled capture still
happens, and the main window shows the countdown and the progress. An LRIT watch in progress is paused (a
recording in progress is closed and saved first) and resumes at the end of the capture. **Stop / cancel** in the
dialog, or **Stop** in the main window, ends the capture or cancels the scheduled one; the file written so far is
kept. The pointing and calibration windows have the receiver to themselves: a capture cannot start while one is
open.

Files, in the chosen folder:

| File | Content |
|---|---|
| `<date>_<time>_ELEKTRO-Ln_1691.000MHz_baseband_6000000Hz.cs16` | Interleaved I/Q, little-endian int16 (cs16) or int8 (cs8); the sample rate is in the name |
| `<date>_<time>_ELEKTRO-Ln_1691.000MHz_info.json` | Sample rate, centre frequency, format, device, gain, start / end UTC, samples written and lost |

Size guide: 6 MS/s cs16 = 24 MB/s (8.6 GB for 6 minutes); 2.4 MS/s cs8 = 4.8 MB/s (1.7 GB for 6 minutes).

To replay a capture in ElektroRX, choose *IQ file* as device and open the `.cs16` / `.cs8` file: rate and centre
are read from the name and the `_info.json`. **SatDump basebands** (`2026-12-01_12-41-00_2000000SPS_1691000000Hz.cs16`)
are read the same way, with no setting: the rate (`…SPS`) and the centre (`…Hz`) come from the name. A centred capture (carrier at the centre) decodes as well as the
offset tuning of the reception — measured on real LRIT and HRIT captures of 1 December 2026, without one frame in
error. In SatDump, use *baseband* input with the format (cs16 / cs8), the
sample rate from the file name and the pipeline `elektro_lrit` or `elektro_hrit`.

### 6.8 Blue Marble (menu Blue Marble)

![Blue Marble perspective view](bluemarble_view.jpg)

*Blue Marble view "Mediterranean" of the HRIT scan of 1 December 2026, 11:45 UTC (RTL-SDR, decoded live).*

**Colours.** The MSU-GS imager has no blue band, and the sea is almost black in its visible bands: a plain
natural-colour picture shows black seas and khaki land. Blue Marble **reconstructs** the colours from channels 1
(0.5–0.65 µm), 2 (0.65–0.8 µm), 3 (0.8–0.9 µm) and 9 (10.7 µm):

- water — dark in the near infrared — in blues, from deep sea to shallow and turbid water;
- vegetation — bright in the near infrared — in greens; soils and deserts keep their ochres;
- clouds — bright and grey, or cold in the infrared — in white;
- the sun glint on the sea (found from the sun–satellite geometry) stays blue instead of turning olive;
- on the night side, the infrared clouds on a dark blue Earth, and the **city lights** where the sky is clear
  (see below); a light blue haze near the edge of the disk;
- single lost lines of one channel (a bad frame: the small coloured dashes of other programs) are repaired first.

These are **reconstructed colours, not true colour**: every view carries the caption *Blue Marble (reconstructed
colours)*. Two palettes: *vivid* (default) and *soft*.

**City lights (since 2.3.4).** MSU-GS has no low-light band: Elektro does **not** see the lights of the cities.
ElektroRX draws them from NASA's *Black Marble 2016* map (Suomi NPP VIIRS, the best cloud-free nights of 2016) on
the night side, in warm street-light colours, and hides them with the clouds the satellite does see in the
infrared: a cold, high cloud hides them, a lower one veils them; they come up after dusk and fade towards the edge
of the disk. The caption then adds *city lights NASA Black Marble 2016*. `[bluemarble] city_lights = no` turns
them off, `city_lights_level` (0.5–2) sets their brightness.

![City lights on the night side](citylights.jpg)

*Blue Marble view of the Elektro-L3 HRIT scan of 7 December 2026, 00:00 UTC: infrared clouds of that night, city
lights from NASA's map.*

**LRIT (since 2.3.4).** LRIT's visible channels are a stretched copy of the raw counts, clipped for the brightest
clouds. Blue Marble brings them back to the HRIT scale with the scale measured on an HRIT / LRIT pair of
12 December 2026 (as AP2, § 6.4), so an LRIT Blue Marble now looks like an HRIT one; 2.2 – 2.3.3 used a rough
estimate that made LRIT pictures far too bright.

**Navigation.** Every image segment carries the satellite's navigation (projection `GEOS(-14.5)` for Elektro-L3, `GEOS(76.0)` for L5, scaling factors
and offsets of the geostationary projection). ElektroRX ties every pixel to its latitude and longitude with it —
no fitting on the edge of the disk — and saves it beside the disk (`..._bluemarble_nav.json`), so views can be
made later from the session folder.

**Perspective view…** opens the window below: the Earth seen by a virtual camera, with a live preview.

![Blue Marble window](bluemarble_window.png)

| Setting | Meaning |
|---|---|
| Preset | *My station* (your locator), *Mediterranean*, *Europe*, *Africa*, *Atlantic*, *Full disk*, or a preset of your own |
| Latitude, longitude | **Projection point**: the point of the Earth at the centre of the picture |
| Altitude | Distance of the camera from that point (km): 2000–6000 km for a region, 12 000 km for a continent |
| Tilt | 0° = looking straight down; 30–45° = the horizon appears at the top, as seen from a spacecraft |
| Heading | Direction the camera looks to (0° north, 90° east) |
| Field of view | Horizontal angle of the picture |
| Max satellite viewing angle | **Cropping**: the satellite sees the edge of the disk at a grazing angle, where pixels are stretched and blurred; ground seen under a zenith angle above this value is faded out. 75° (default) keeps the Mediterranean and removes the far east of Europe; 65° is stricter, 85° keeps almost everything |
| Ground outside coverage | *Dark* (the sphere stays visible) or *Black* |
| Frame on the usable area | The camera frame is tightened on the usable ground, at full resolution (no enlargement of the picture) |
| Product | *Blue Marble*, *Cloud top temperature* or *Water vapour* (§ 6.9) of the same scan |
| Palette, size, atmosphere glow | Picture settings: 1920 × 1080 to 3840 × 2160 (the palette is that of Blue Marble) |
| Create automatically after each scan | The views listed in `[bluemarble] auto_views` are written after each complete scan |

**Create the image** writes `..._bluemarble_view_<preset>.png` beside the disk (in the session folder); **Save as
preset…** keeps the current camera under a name of your own (`data\bluemarble_presets.json`), which then appears in
the menus. The settings you change in the window are saved in `elektrorx.ini` (section `[bluemarble]`). The
automatic views use the presets listed in `auto_views`: `station` (default) keeps its own camera, `custom` takes the
camera you set in the window.

**Make a view of the last scan ›** makes one view with a preset in one click; **Make a view from an image folder…**
opens the window on the Blue Marble disk of a session folder (also of a `.cadu` re-processed with *Open .cadu…*).
A full HRIT disk takes about 5 s to colour, a 1920 × 1080 view about 1 s, both in the background.

In `elektrorx.ini`, section `[bluemarble]`: `palette`, `auto`, `auto_views` (comma-separated: `station`,
`mediterranean`, `europe`, `africa`, `atlantic`, `disk`, `custom` or your preset names), the camera (`view_lat`,
`view_lon`, `alt_km`, `tilt`, `heading`, `fov`), `max_view_angle`, `outside`, `autocrop`, `size`, `halo`,
`repair_lines`, `city_lights`, `city_lights_level`.

### 6.9 Cloud top temperature, water vapour and precipitation likelihood

![Cloud top temperature](cloudtop.jpg)

*Cloud top temperature of the HRIT scan of 1 December 2026, 11:45 UTC.*

Each HRIT scan starts with a *prologue* file that carries the **calibration tables** of the ten channels: for every
count, the brightness temperature in kelvin (infrared channels) or the reflectance in % (visible channels).
ElektroRX reads them, so these two products show **measured temperatures**, not a stretched picture:

- **Cloud top temperature** (`cloudtop`, channel 9, 10.7 µm): the colder a cloud top, the higher it is — the deep
  convective cells and the top of the frontal systems appear in yellow, red and purple (−50 to −90 °C); low clouds,
  the sea and the land, warmer than −20 °C, stay in shades of grey. Scale in °C, from −90 to +40.
- **Water vapour** (`watervapour`, channel 5, 6.4 µm): the radiation comes from the mid and upper troposphere;
  cold (white, blue) means a moist upper atmosphere, warm (orange, brown) means dry, sinking air — jet streams, dry
  intrusions and the large weather systems stand out even where there are no clouds. Scale in K (190 to 290 K)
  with the °C equivalent. The colours stand for brightness temperature, not for relative humidity.

![Water vapour](watervapour.jpg)

Both pictures carry their scale band (title, colour bar, values, satellite and time) under the disk; they are
georeferenced like Blue Marble, so the **Blue Marble › Perspective view…** window offers them too (setting
*Product*): the view gets the same scale band. The calibration comes with HRIT; an LRIT session gives these two
products only if its files carry the calibration too — otherwise they are simply not made.

![Precipitation likelihood](precip.jpg)

*Precipitation likelihood of the Elektro-L5 HRIT scan of 9 December 2026, 12:00 UTC: two tropical cyclones over the
Indian Ocean, their eyewalls in red.*

**Precipitation likelihood (since 2.3.4)** (`precip`, HRIT). Elektro has no radar or microwave sensor: it does
**not measure rain**. This product **estimates** where precipitation is likely from what it does measure, and its
title says so. Over the grey infrared picture, a colour score from 0 to 100:

- the colder the cloud top at 10.7 µm, the deeper the cloud and the likelier the rain: nothing above −20 °C, blue
  for middle clouds, green to red for deep clouds down to −68 °C (as in the GOES Precipitation Index, which uses
  −38 °C as its rain threshold);
- **by day**, the 3.8 µm channel tells the size of the ice particles at the top: small crystals (cirrus, anvils)
  lower the score, large ones (raining cores) raise it;
- **magenta (100): active storm** — an overshooting top, a cloud top colder than −58 °C and at least 6.5 K colder
  than the anvil around it, where the updraught punches into the stratosphere (heavy rain, hail, lightning likely);
- near the edge of the disk (satellite seen lower than 20°) nothing is claimed: the long, oblique view makes every
  top look cold.

It is a picture of where to look, like the cloud top temperature it starts from: warm rain from low clouds (drizzle,
coastal showers) has no cold top and is not shown; a thick but harmless cirrus shield can show as likely at night.
Use radar and observations for anything that matters.

## 7. Settings (Installation › Settings…)

All essential settings of `elektrorx.ini` are in five tabs; the comments and all other lines of the file are kept.

| Tab | Settings |
|---|---|
| Station | Locator (overrides lat/lon), latitude, longitude, altitude, callsign, magnetic declination (empty = WMM) |
| Receiver | Tuning offset below LRIT (400 kHz, ±780 kHz, at least 250 kHz on receivers with a DC spike; Airspy: *Tune on the carrier* in the main window, § 4.4), ppm correction of the receiver reference (positive when signals appear too low), sample rates per device, IQ-file rate / centre / real-time replay, driver folder |
| Satellite & schedule | Satellite at start-up, first LRIT of the day (00:42 UTC), period (3 h), duration, HRIT bursts in the schedule and their times, TLE refresh, proxy |
| Decoding & recording | **Decode HRIT too** (on by default; off = LRIT only at the configured rate), triggers (band Es/N0, x² line, HRIT x⁴ line), AFC range, Viterbi threshold, output folder, end of session without signal, what to save, colour outputs, inverted IR, purge |
| Interface | Language (English, Français, Italiano, Español, Deutsch, Português — applied at the next start), window at start-up, auto-start, beeper volume |

Values are checked before saving (a wrong locator or time is refused with a message).

**Editing `elektrorx.ini` by hand** (Installation › Open elektrorx.ini) is safe while ElektroRX runs (since 2.3.1):
save the file in Notepad and ElektroRX takes the new values over within two seconds (the log says *elektrorx.ini
changed on disk: reloaded* and lists them). ElektroRX writes only the values it changes itself, and never writes an
older value over one you typed. Receiver values (gain, Bias-T, ppm, sample rate, `airspy_centred`…) belong to the
**receiver profile** of the active receiver (`data\receivers.json`, one per serial number): a value edited in the
file is copied into that profile, so it is not brought back by the profile at the next start. A receiver setting
edited during a recording, an IQ capture, a calibration or the pointing window never cuts it: it is used the next
time the receiver opens. The language is applied at the next start. A file that no longer reads (a typing slip) is
not taken over: the log says so and ElektroRX keeps its values until the file is corrected.

## 8. Command line (`ElektroRX-cli.exe`)

```
rem decode an IQ recording (LRIT and HRIT)
ElektroRX-cli recording.cs16 --rate 2400000 --center 1690.6 --out folder
rem frames -> images
ElektroRX-cli session.cadu --out folder        (also LRIT / HRIT .cadu from SatDump)
rem check the installation / RTL-SDR driver diagnostics
ElektroRX-cli --selftest
ElektroRX-cli --drivers
```

An IQ recording made by ElektroRX, or a SatDump baseband (`…_2000000SPS_1691000000Hz.cs16`), carries its own sample
rate and tuning frequency, so no option is needed to replay it. For another recording, give the rate and the centre frequency (the LRIT channel must lie within the
recorded band; for HRIT, ±575 kHz around 1691 MHz at least).

## 9. Troubleshooting

| Symptom | Cause and cure |
|---|---|
| Antivirus or SmartScreen blocks `ElektroRX.exe` | False positive of an unsigned compiled program: check the SHA-256, restore the file, add an exception (§ 2). |
| Choosing L3 / L5 / L4 does nothing until a restart | 2.3.1 and older (main window, pointing window) and 2.3.2 (Settings, ini): fixed in 2.3.3. Meanwhile choose the satellite, then close and reopen ElektroRX. |
| A session is named after another satellite than the one received | 2.3.2 and older named it after the selected satellite; since 2.3.3 the received data name it (§ 6.3). |
| bladeRF: *its FPGA is not loaded* | Put the FPGA image of the board (`hostedxA4.rbf`, `hostedxA9.rbf`, `hostedx40.rbf`, `hostedx115.rbf`, from nuand.com/fpga_images) into `ElektroRX\drivers\bladerf`, or flash it once for autoload: `bladeRF-cli -L hostedxA4.rbf`. |
| bladeRF: *no usable libbladeRF* / *No bladeRF found* | Install the Nuand bladeRF Windows package (library and USB driver) or SatDump; the board must not be open in another program. |
| No receiver found | RTL-SDR / HackRF: install the WinUSB driver (menu Drivers › Install the USB driver). SDRplay: install the SDRplay API. |
| ADC bar red / *clipped* | Lower the gain step, or the preamp gain. |
| Carrier LED on, no Viterbi lock | Signal too weak (LRIT Es/N0 below about −1 dB, HRIT below about +2 dB): refine the pointing, the focus and the feed rotation; check the LNA power. |
| LRIT decoded, HRIT never | HRIT needs about 3 dB more: compare the HRIT Es/N0 during a burst with +2 dB. Check that *Decode HRIT too* is on and that the log does not say *HRIT off* (sample rate too low). |
| Nothing at the LRIT time | Check the countdown — LRIT is not continuous (every 3 h from 00:42 UTC). Use the HRIT burst (xx:12) or Survey mode to check the pointing. |
| Wrong azimuth on the compass | Steel and cars nearby disturb a compass: use the Sun crossing time (§ 4.6). |
| Signal not in the centre of the spectrum | Normal — § 4.4. Check only that it sits on the dashed LRIT · HRIT marker. |
| Band Es/N0 reads −30 dB | No signal in the LRIT band (between transmissions): normal. With 2.3.0, a receiver tuned on the carrier (hand-edited `lo_offset_khz = 0`) stayed at −30 dB even during a pass; 2.3.1 measures it on the window edges (§ 4.4). |
| Viterbi BER 1.000, one cloud in the constellation | The unmodulated carrier between transmissions — not a fault. |
| Image window black after *Open .cadu…* | 2.3.0: the selected view needs channels the file does not have (e.g. *Water vapour* with an LRIT file). 2.3.1 lists only the possible views. |
| A value typed in `elektrorx.ini` comes back | 2.3.0 rewrote the file from memory. 2.3.1 keeps your edits (§ 7). |
| Frequency error near the AFC limit | Correct the receiver ppm (Settings › Receiver): a line measured 1 kHz too low at 1691 MHz is about +0.6 ppm. Carrier mode gives the offset of a known line. |

**Real time.** LRIT alone uses a fraction of one CPU core. With HRIT on (2.4 MS/s on an RTL-SDR) both decoders
search between transmissions, on two cores, and during a burst HRIT runs alone (the LRIT decoder rests). Measured
by `--selftest` on the author's Windows PC: 2.9× real time for LRIT alone, 1.8× with LRIT + HRIT searching; on a
recent desktop about 6× and 3.5×. The *SDR stream* value (left panel)
shows whether samples are lost (below 100 % or ⚠); `ElektroRX-cli --selftest` prints the real-time margin of the
PC (*Real time … x*; it should be above 1.5). If samples are lost, close other programs and avoid USB hubs; on an
old PC turn *Decode HRIT too* off (Settings › Decoding & recording).

The log is in `data\elektrorx.log` (menu Drivers › Open the log file). For a bug report, please attach it.

## 10. Signal facts

| Item | Value |
|---|---|
| Satellites | Elektro-L3 at 14.5° W (since 26 October 2026), Elektro-L5 at 76° E, Elektro-L4 at 165.8° E. Elektro-L5 HRIT received from Malta at the same xx:12 slot as L3 (the 12:12 burst carries its 12:00 scan); the LRIT times of L5 / L4 are not confirmed yet |
| Frequency | 1691.0 MHz (LRIT and HRIT time-shared); telemetry 1693.0 MHz |
| Receiver tuning | 1690.6 MHz (LRIT − 400 kHz, § 4.4), LRIT seen at +400 kHz, noise reference at −400 kHz; with HRIT on: 1690.75 MHz (−250 kHz) at 2.4 MS/s (RTL, Lime, Pluto); Airspy optionally on 1691.0 MHz |
| LRIT | BPSK 294 ksym/s, RRC α = 0.5 (441 kHz) |
| Coding | Convolutional k = 7 r = 1/2, Reed-Solomon (255,223) I = 4 dual basis, CCSDS randomiser, ASM 0x1ACFFC1D, CADU 1024 bytes |
| Images | xRIT files; full disk 2784 × 2784 px in 464-line segments. LRIT: channels 1, 2, 3, 4, 9, 8 bits, JPEG (an extended-sequential variant that common JPEG libraries refuse; ElektroRX has its own decoder). HRIT: channels 1–10, 10 bits, EUMETSAT wavelet; channel 10 observed constant (no data) |
| Schedule | LRIT every 3 h from 00:42 UTC, about 10 min (day sessions start 1–2 min late); HRIT burst at xx:12, about 4.5 min; an unmodulated carrier in between |
| HRIT | OQPSK 1.15 Msym/s (measured 1 150 003 sym/s), RRC α = 0.5 (±860 kHz), same coding as LRIT, CADU 8192 bits; spacecraft ID 0x42; on the same 1691 MHz carrier, in bursts |


## Acknowledgements

Many thanks to **Antonio Pereira** for the Elektro-L3 HRIT recording (`.cadu`, scan of 25 November 2026,
21:00 UTC) that was the first real-data reference for the HRIT decoding, the wavelet decoder and the colour
outputs, and for the AP1 natural-colour preset. Many thanks to **Toufik F0DEI** for the Elektro-L3 HRIT and LRIT
recordings of 12 December 2026 that set the AP2 colours and the LRIT colour scale of Blue Marble. The live HRIT demodulator was validated on the author's RTL-SDR
captures of 1 December 2026 (HRIT burst 12:12 UTC, LRIT session 12:43 UTC), from which the pictures of this guide
come. Signal parameters cross-checked with the open-source SatDump project;
wavelet decoding derived from EUMETSAT PublicDecompWT (Apache-2.0); magnetic declination from the World Magnetic
Model 2025 (NOAA / BGS).

---

## Démarrage rapide (français)

0. Matériel : parabole de 0,6 à 1,2 m, **préamplificateur LNA au plus près de la source** (avant tout câble) et
   **filtre de bande 1,7 GHz** (SAW ou cavité, souvent intégré au LNA, ex. SAWbird+ GOES) — indispensables : à
   1,7 GHz le câble perd plusieurs dB, et sans filtre les signaux GSM 1800 / Inmarsat saturent le récepteur.
1. Décompressez `ElektroRX-x.y.z-win64.zip` où vous voulez et lancez **`ElektroRX.exe`**. Si SmartScreen
   intervient : *Informations complémentaires › Exécuter quand même*.
2. Vous utilisiez **ELEKTRO TARGET** ? **Installation › Importer les réglages d'ELEKTRO TARGET…** reprend
   votre site, vos options et vos fichiers de calibration.
3. **Installation › Paramètres… › Station** : votre locator et votre indicatif. Enregistrer.
4. Branchez le récepteur, bouton **Détecter** : chaque récepteur (numéro de série) a son profil, son gain et sa
   calibration.
5. **Installation › Pointage de l'antenne…** : azimut, élévation, angle au clinomètre (parabole offset : sur le
   bord du réflecteur, depuis la verticale = El − offset), puis affinez avec le bip en mode **LRIT** pendant une
   session (compte à rebours affiché), **Survey** ou **Porteuse** hors session, ou **Soleil** (radiomètre) pour
   régler la mécanique. Preuve finale : **LRIT DÉCODÉ** avec l'identifiant du satellite.
6. **Installation › Calibration de la ligne de réception…** (facultatif, générateur CW) : le S-mètre passe en
   dBm et unités S (S9 = −93 dBm). Sans générateur, un RTL-SDR utilise une table typique (±3 dB).
7. Fenêtre principale : cochez **Lancer la réception au démarrage** et laissez tourner. Les images sont dans
   `Documents\ElektroRX`, un dossier par session LRIT (toutes les 3 h à partir de 00:42 UTC) et un dossier
   `..._HRIT` par salve HRIT (xx:12).
8. **Nouveau en 2.1 : le HRIT en direct.** Les salves HRIT (1,15 Msym/s, dix canaux) sont décodées en même temps
   que le LRIT, sur le même récepteur (un RTL-SDR passe alors à 2,4 MS/s). Il faut environ 3 dB de plus que pour
   le LRIT : Es/N0 HRIT d'au moins +2 dB, affiché pendant une salve. Réglage *Décoder aussi le HRIT* (Paramètres ›
   Décodage et enregistrement) pour revenir au LRIT seul sur un PC lent.
9. Le bouton **⏺ HRIT IQ** à droite de la barre de menu bleue enregistre en plus l'IQ brut des **deux prochaines
   salves HRIT** (analyse, rejeu), après un avertissement sur la taille ajoutée au disque (≈ 1,7 Go par salve en
   cs8 à 2,4 MS/s), puis s'arrête de lui-même et propose : « Voulez-vous continuer pour une autre série de 2
   passes ? ».
10. **Installation › Capture IQ…** enregistre l'IQ brut, centré sur 1691 MHz, de 2,4 à 10 MS/s, en cs16 ou cs8,
   maintenant ou à la prochaine salve HRIT / session LRIT (1 min avant → 1 min après). Le fichier se rejoue dans
   ElektroRX (fichier IQ) ou SatDump (`elektro_hrit`). La fenêtre peut être fermée : la capture programmée a lieu
   quand même ; la veille LRIT reprend ensuite. RTL-SDR : 2,4 MS/s en cs8 (1,7 Go pour 6 minutes).

11. **Nouveau en 2.2 : Blue Marble.** Après chaque scan, un disque aux mers bleues et à la végétation verte
   (couleurs reconstituées : MSU-GS n'a pas de canal bleu) et une vue en perspective centrée sur votre station.
   Menu **Blue Marble › Vue en perspective…** : point de projection (latitude, longitude), altitude, inclinaison,
   cap, champ de vision, aperçu en direct ; **recadrage** par l'angle de visée maximum du satellite (75° par
   défaut, voir § 6.8) pour éliminer les zones trop déformées au bord du disque ; préréglages (Ma station,
   Méditerranée, Europe, Afrique, Atlantique, Disque complet, et les vôtres).
12. **Nouveau en 2.3 : températures.** Chaque scan HRIT donne aussi la **température des sommets de nuages**
   (10,7 µm, échelle en °C) et la **vapeur d'eau** (6,4 µm, échelle en K et °C), calculées avec la calibration
   envoyée par le satellite (§ 6.9). Elles existent aussi en vue en perspective (réglage *Produit*).

13. **Nouveau en 2.3.1.** L'**Airspy** peut être accordé sur la porteuse (case *Accorder sur la porteuse*, sous
   Bias-T, visible seulement avec un Airspy) ; la liste des vues d'image ne propose que ce que le scan contient ;
   `elektrorx.ini` peut être modifié pendant que le programme tourne (rechargé en 2 secondes, jamais écrasé).

**Le signal n'est pas au centre du spectre, et c'est voulu — ne le « corrigez » pas.** Le spectre est un
indicateur : le décodeur trouve la porteuse où qu'elle soit. Le récepteur est accordé 250 kHz (avec HRIT) ou
400 kHz en dessous de 1691 MHz, pour éviter la **raie parasite (pic DC)** au centre des RTL-SDR, SDRplay, HackRF,
LimeSDR et PlutoSDR, et garder de l'autre côté une bande de bruit de référence (repère gris) qui donne l'Es/N0
de bande utilisé pour le pointage. Ces récepteurs ne descendent jamais sous 250 kHz. L'**Airspy** n'a pas ce pic
(tuner à FI basse, CAN réel, conversion I/Q numérique) : il peut être accordé sur la porteuse ; l'Es/N0 de bande
est alors mesuré sur les bords de la fenêtre (§ 4.4). Pendant une passe, ne regardez que les voyants **Viterbi**
et **Frames**, et les trames bonnes / mauvaises.

L'interface est disponible en français, anglais, italien, espagnol, allemand et portugais (au premier démarrage, la
langue de Windows ; ensuite Installation › Paramètres › Interface, appliqué au prochain démarrage). Choisissez le
satellite que voit votre station (L3 à 14,5° O pour l'Europe et l'Afrique, L5 à 76° E, L4 à 165,8° E) : la fenêtre
de pointage donne l'élévation de chacun ; si les données reçues viennent d'un autre satellite, ElektroRX le
sélectionne et nomme la session d'après lui. Récepteurs : RTL-SDR, SDRplay, HackRF, LimeSDR, bladeRF, PlutoSDR,
Airspy (expérimental).

---

*ElektroRX — © 2026 9H2WB / F5OWB. Free-to-use amateur-radio software under the ElektroRX License 2.0.*
