# ElektroRX

**Elektro-L LRIT and HRIT receiver for Windows — version 2.3.4**

ElektroRX receives the **LRIT** and **HRIT** weather images of the geostationary satellites **Elektro-L** (No.3 at
14.5° W, No.5 at 76° E, No.4 at 165.8° E) at **1691 MHz** with a dish and an SDR, and saves them automatically, session after session. It also helps you
**point the dish** and **calibrate your receiving line** — everything in one self-contained program: one folder,
double-click, no install.

*By Stephan **9H2WB / F5OWB**. Developed for fellow radio amateurs.*

![ElektroRX](docs/real_composites.jpg)

*A real Elektro-L3 full disk decoded live by ElektroRX from an RTL-SDR (HRIT burst of 1 December 2026, scan
11:45 UTC): natural colour, AP1 natural colour, day / night and 10.7 µm infrared in colour.*

**New in 2.3.4:** AP2 natural colours for LRIT; LRIT Blue Marble on the right colour scale; coloured dashes from bad frames repaired; city lights on the night side of Blue Marble; precipitation likelihood (HRIT). **2.3.3:** bladeRF receivers; sessions named after the satellite the data come from; *Satellite at start-up* takes effect at once; first start in the language of Windows. **2.3.2:** satellite switching takes effect at once, Elektro-L4 in the list, the pointing window shows which satellite your station sees, Portuguese interface. **2.3.1:** an Airspy may be tuned on the carrier, the image views follow what the scan contains, `elektrorx.ini` can be edited while the program runs. **Since 2.3: cloud top temperature and water vapour** with their temperature scale, calibrated with the tables
the satellite sends. **Since 2.2: Blue Marble** — blue seas, green vegetation and perspective views of the Earth
from the point you choose. **Since 2.1: live HRIT**, decoded together with LRIT on the same receiver. See the
[release notes](CHANGELOG.md).

![Blue Marble view](docs/bluemarble_view.jpg)

*Blue Marble view "Mediterranean" of the same scan: reconstructed colours (the imager has no blue band),
georeferenced with the satellite's own navigation, the stretched edge of the disk faded out.*

![Cloud top temperature](docs/cloudtop.jpg)

*Cloud top temperature of the same scan, with its scale in °C.*

---

## Download

Get the latest **`ElektroRX-x.y.z-win64.zip`** from the [**Releases**](../../releases) page (its SHA-256 is
published beside it), unzip it anywhere, and run **`ElektroRX.exe`**. See the
[**User Guide**](docs/USER_GUIDE.md) — five minutes to the first picture.

**Antivirus warning at installation — false positive:**
ElektroRX is compiled to a native Windows program with Nuitka and is not code-signed (a signing certificate is costly 
for a free amateur-radio tool). Some antivirus engines and Windows SmartScreen flag unsigned compiled programs by 
heuristics, not because they found anything harmful. To be sure your copy is genuine, check the zip against its
.sha256 file from the GitHub Release (PowerShell: Get-FileHash ElektroRX-x.y.z-win64.zip). If SmartScreen shows
"Windows protected your PC", click More info → Run anyway. If your antivirus quarantines ElektroRX.exe, restore
it and add an exception for the ElektroRX folder. ElektroRX installs nothing, needs no administrator rights 
and connects only to fetch the satellite orbit data (TLE). Please report a false positive to your antivirus 
vendor; it helps every user.

## What it does

- **Reception:** LRIT (BPSK 294 ksym/s, from an Es/N0 of about −1 dB) and HRIT (OQPSK 1.15 Msym/s, from about
  +2 dB) on the same receiver, Viterbi and Reed-Solomon decoding, CCSDS / xRIT reassembly, Elektro JPEG and
  EUMETSAT-wavelet image segments.
- **Recordings:** `.cadu` files of ElektroRX or SatDump (Elektro LRIT and HRIT) are turned into images too.
- **Automatic:** a recording opens by itself when the signal appears; per-channel images, inverted infrared and
  colour composites are saved at the end of each LRIT session and HRIT burst, with the frames (`.cadu`) and the
  xRIT files.
- **Blue Marble:** a colour disk with blue seas, green vegetation and white clouds (reconstructed colours,
  infrared clouds at night), and perspective views from any projection point — your station, the Mediterranean,
  Europe… — with altitude, tilt, heading, cropping of the stretched edge of the disk, presets and live preview.
- **Calibrated temperatures:** cloud top temperature (10.7 µm, °C) and water vapour (6.4 µm, K) with their colour
  scale, from the calibration tables sent with each HRIT scan; also as perspective views.
- **Signal validation:** eye diagram, constellation (BPSK / QPSK), Es/N0, x² / x⁴ carrier lines, Viterbi BER, S-meter in dBm and
  IARU S-units, spectrum, and the schedule of the next LRIT sessions and HRIT bursts.
- **Installation menu:**
  - **Antenna pointing** — azimuth, elevation, magnetic azimuth, polarisation skew and the clinometer angle for
    your antenna type; analog S-meter, Es/N0 bargraph, spectrum, waterfall and pointing beeper; LRIT, carrier,
    band-survey and Sun-radiometer modes; the time when the Sun crosses the satellite azimuth.
  - **Receiving-line calibration** with a signal generator — every gain step, linearity, noise figure, preamp
    gain; a typical table for the RTL-SDR when no generator is available.
  - **IQ capture** — raw receiver IQ centred on 1691 MHz, 2.4 to 10 MS/s, cs16 or cs8, now or at the next HRIT
    burst / LRIT session, for replay in ElektroRX or SatDump.
  - **Settings** — all essential settings in five tabs, no file to edit.
  - **Import of ELEKTRO TARGET settings and calibrations.**
- Receivers: **RTL-SDR**, **SDRplay RSP** (all models), **HackRF One**, **ADALM-Pluto**, **LimeSDR Mini**, **bladeRF**,
  **Airspy** (experimental), and IQ-file replay. Each receiver keeps its own profile and calibration.
- Interface in **English, French, Italian, Spanish, German and Portuguese**.

## Supported receivers

| Receiver | Notes |
|---|---|
| RTL-SDR (Blog V3/V4, generic R820T/R860) | Driver bundled; Zadig offered if Windows bound the wrong USB driver |
| SDRplay RSP1 / 1A / 1B / 2 / duo / dx / dx-R2 | Install *SDRplay API 3.x* from sdrplay.com |
| HackRF One | Driver bundled; WinUSB driver via Zadig |
| ADALM-Pluto | Over the network — nothing to install |
| LimeSDR Mini 1.x / 2.0 | Uses `LimeSuite.dll` from an installed SatDump |
| bladeRF 2.0 micro xA4 / xA9, x40 / x115 | Uses `bladeRF.dll` of the Nuand package (with its USB driver) or SatDump; FPGA image loaded by ElektroRX when the board has none |
| Airspy R2 / Mini | **Experimental — in test, no warranty.** Uses `airspy.dll` from an installed SatDump / SDR++. Can be tuned on the carrier (*Tune on the carrier* option): it has no DC spike |

**Essential:** a 0.6–1.2 m dish with an L-band feed (the larger one for HRIT), a **low-noise preamplifier mounted at the feed** (before any
cable: at 1.7 GHz the cable loses several dB) and a **1.7 GHz band-pass filter** (SAW or cavity, often inside the
LNA, e.g. SAWbird+ GOES) against the mobile-phone and Inmarsat signals that would saturate the receiver. See the
User Guide.

## Frequently asked questions

**Why is the signal not in the centre of the spectrum?** On purpose — do not "correct" it. The receiver is tuned
250 kHz (with HRIT) or 400 kHz below 1691 MHz. Most SDRs (RTL-SDR, SDRplay, HackRF, LimeSDR, bladeRF, PlutoSDR) have a
spurious line — the *DC spike* — in the exact centre of their band; on the carrier it would disturb the decoding.
The empty band on the other side of the centre is the noise reference for the band Es/N0 used to point the dish.
The signal must sit on the dashed **LRIT · HRIT** marker, not in the middle of the window. These receivers are never
tuned closer than 250 kHz. **The Airspy is the exception:** its tuner works at a low IF and its I/Q is made
digitally, so it has no DC spike and may be tuned on the carrier (*Tune on the carrier*). Details: User Guide § 4.4.

**What should I watch during a pass?** The **Viterbi** and **Frames** LEDs, *Frames OK/bad*, the *Viterbi BER*
(0.000 = clean) and the spacecraft ID (0x42). If *Frames* is green, the pass is being received: let it run.

**Viterbi BER 1.000 and a single cloud in the constellation?** That is the unmodulated carrier Elektro-L3 sends
before and after its data. Not a fault; ElektroRX does not lock on it.

**Why no natural colour for this scan?** A colour output needs all its channels. A reception started late misses
the channels sent first; water vapour and cloud top temperature need an HRIT scan. ElektroRX lists only the views
the scan can give.

## Support

Questions and bug reports: the [**Issues**](../../issues) page. Please attach `data\elektrorx.log` and, for a
reception problem, the `_info.json` of the session.

## Licence

ElektroRX is **free-to-use amateur-radio software** under the **ElektroRX License 2.0** (see
[`LICENSE`](LICENSE)). Use it and test it freely, at home or at your club. It is **not** open-source: please do
not redistribute it or re-upload it elsewhere — point fellow operators to this page so they always get the
current version. Bundled third-party components keep their own licences (see
[`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)).

## Acknowledgements

Many thanks to **Antonio Pereira** for the Elektro-L3 HRIT recording (`.cadu`, scan of 25 November 2026,
21:00 UTC) that served as the first real-data reference to validate the HRIT decoding, the wavelet decoder and the
colour outputs, and for the **AP1** natural-colour preset. Another big thank you to **Patrick Nolle DC8PAT** For his
support and contribution in IQ files for troubleshooting decoding issues. Many thanks too to **Toufik F0DEI**
for the Elektro-L3 HRIT and LRIT recordings of 12 December 2026 that set the **AP2** colours and the LRIT colour
scale. **Antonio Grasso 1WM486** for his contribution to many corrections of versions and deeply estimed imputs.

And of course to my friends **Mans 9H1GB and Joe 9H1VW** 
for their encouragement in converting the **MeteorRx** to another sort of beast...

Signal parameters cross-checked with the open-source SatDump project. Wavelet decoding derived from EUMETSAT
PublicDecompWT (Apache-2.0). Magnetic declination: World Magnetic Model 2025 (NOAA / BGS).
