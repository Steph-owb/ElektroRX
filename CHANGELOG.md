# ElektroRX — release notes

## 2.3.1 — December 2026

- **Airspy: tune on the carrier.** The Airspy has no DC spike (low-IF tuner, real ADC, digital I/Q), so it may be
  tuned on 1691.000 MHz: tick **Tune on the carrier (no offset)** under Bias-T (shown only for an Airspy; kept in
  its receiver profile). The band Es/N0 is then measured against two noise bands at the edges of the window — it no
  longer reads −30 dB with a receiver tuned on the carrier.
- **The offset stays where it is needed.** RTL-SDR, SDRplay, HackRF, LimeSDR and PlutoSDR are never tuned closer
  than 250 kHz to the carrier, even with a smaller value typed in `elektrorx.ini` (the log says so). A grey note in
  the spectrum says why the signal is off-centre; the guide has a new section on it (§ 4.4).
- **Image views follow the scan.** Only the views the selected scan can give are listed; a colour output that cannot
  be made (missing channel, no calibration) gives way to the next possible view instead of a black window, and your
  choice comes back as soon as a scan allows it. Typical case: an LRIT `.cadu` opened with *Water vapour* selected,
  or a reception started a few minutes late (no channel 3, so no natural colour for that scan).
- **`elektrorx.ini` is no longer overwritten.** ElektroRX writes only the values it changes itself; a file edited in
  Notepad while ElektroRX runs is reloaded within two seconds; receiver values edited by hand go to the receiver
  profile, so they are not brought back at the next start.
- **No empty recordings on the carrier.** The unmodulated carrier sent before and after the data neither opens nor
  keeps a recording any more, and the two "frames" it produced at the end of a session (all-zero codeword, wrong
  spacecraft ID) are discarded — also when an older `.cadu` is opened.
- No recording triggered by the measurements of the first 3 seconds after the receiver starts.
- *Receive* opens the receiver once (2.3.0 logged "Receiver started" twice).

## 2.3.0 — December 2026

- **Cloud top temperature** (`cloudtop`): the 10.7 µm channel as brightness temperature in °C — cold, high tops
  in colour (−20 to −90 °C), warmer clouds, sea and land in grey — with a colour scale under the picture.
- **Water vapour** (`watervapour`): the 6.4 µm channel as brightness temperature in K (190–290 K, with °C), moist
  upper air white and blue, dry air orange and brown, with its scale.
- Both use the **calibration tables sent by the satellite** with each HRIT scan: measured temperatures, not a
  stretched picture.
- Both are georeferenced: the perspective-view window gets a *Product* choice (Blue Marble, cloud top, water
  vapour); the views carry the scale band.
- An `elektrorx.ini` still holding the default colour outputs of 2.0, 2.1 or 2.2 gains the two new products by
  itself; a list of your own is kept.
- Self-test: calibration check added.

## 2.2.0 — December 2026

- **Blue Marble.** A new colour output (`bluemarble`) and a new **Blue Marble** menu. The disk gets blue seas,
  green vegetation, ochre deserts and white clouds — reconstructed colours, since the Elektro-L imager has no blue
  band — with the sun glint kept blue and the infrared clouds on the night side.
- **Perspective views** of the Earth from the point you choose (your station by default): altitude, tilt, heading
  and field of view, live preview, presets of your own. **Cropping:** the ground the satellite sees at a grazing
  angle (stretched, blurred pixels near the edge of the disk) is faded out beyond a maximum viewing angle (75° by
  default), and the frame can be tightened on the usable area.
- Views are made automatically after each scan (setting), from the last scan in one click, or later from a session
  folder. Every picture is placed exactly with the satellite's own navigation, transmitted in the image headers.
- **Lost lines repaired:** the short coloured dashes left by a bad frame on one channel are repaired in the Blue
  Marble pictures.
- Self-test: Blue Marble check added.

## 2.1.0 — December 2026

- **Live HRIT.** The HRIT bursts of Elektro-L3 (1.15 Msym/s, all ten channels) are decoded live, on the same
  receiver and at the same time as LRIT — nothing to switch. Each burst gets its own session folder (`..._HRIT`)
  with its frames, xRIT files and pictures. HRIT needs about 3 dB more signal than LRIT (Es/N0 from about +2 dB).
  An RTL-SDR runs at 2.4 MS/s for it; *Settings › Decoding & recording › Decode HRIT too* turns it off.
- **LRIT pictures from the real satellite.** The JPEG variant sent by Elektro-L3 on LRIT is refused by the common
  JPEG libraries: ElektroRX 2.0.0 saved the frames and files of a real LRIT session but **no picture**. 2.1 has its
  own JPEG decoder — update if you receive LRIT.
- **Faster decoder core:** Viterbi about 1.5× faster; LRIT slightly more sensitive (62 % of the frames at
  −1.5 dB, was 47 %); no lock on the unmodulated carrier sent between transmissions.
- **Day / night** keeps the natural colour of the sunlit oceans (2.0 greyed them with infrared on daytime disks);
  the coldest LRIT cloud tops are no longer shown black.
- Signal panel: LRIT or HRIT values, QPSK constellation during HRIT bursts; pointing window shows *HRIT DECODED*.
- **HRIT inside the receiver's filter:** with HRIT on, the receiver is tuned 250 kHz below 1691 MHz; LimeSDR and
  PlutoSDR run at 2.4 MS/s (LimeSDR: larger buffer, no more lost samples), PlutoSDR and SDRplay open their
  filter to the whole HRIT band.
- **SatDump basebands** (`…_2000000SPS_1691000000Hz.cs16`) replay directly: rate and centre are read from the name.
- **Calibration:** the window shows which file *Save* writes (receiver alone or "+ preamp"), and a sweep made with
  the preamp in line but the "+ preamp" box not ticked no longer overwrites the receiver-alone calibration.
- Validated on real RTL-SDR captures of 1 December 2026: HRIT burst 12:12 UTC (38 006 frames, none in error) and
  LRIT session 12:43 UTC (10 951 frames, none in error).

## 2.0.0 — December 2026

First public release of the new ElektroRX, built on the MeteorRX 2.x interface and on ELEKTRO TARGET.

- **Reception of Elektro-L3 LRIT at 14.5° W** (since 26 October 2026): automatic, signal-triggered recording;
  images per channel, inverted infrared and colour composites; frames (`.cadu`) and xRIT files kept.
- **New decoding core**, compiled: BPSK demodulator with wide AFC (±60 kHz), Viterbi with automatic
  polarity / pairing search, Reed-Solomon, CCSDS randomiser. Error-free from an Es/N0 of about −1 dB.
- **EUMETSAT wavelet images** decoded bit-exactly, including damaged segments.
- **Installation menu:** antenna pointing (the ELEKTRO TARGET window, integrated), receiving-line calibration,
  settings in five tabs, import of ELEKTRO TARGET settings and calibration files.
- **Receiver profiles:** each receiver (serial number) keeps its own gain step, options and calibration. The gain
  is chosen among the real gain steps of the receiver.
- **Calibrated S-meter** in dBm and IARU S-units (S9 = −93 dBm), per gain step; typical table for the RTL-SDR.
- **AP1 natural colour** preset (contributed by Antonio Pereira, the same picture as his SatDump preset), in the
  default colour outputs.
- **⏺ HRIT IQ switch** (right of the menu bar): records the next two HRIT bursts as raw IQ, with a warning on
  the disk space first, then stops by itself and offers another series of two. Live HRIT reception is under
  development for a next version.
- **IQ capture** (Installation › IQ capture): records the raw receiver IQ centred on 1691 MHz, 2.4 to 10 MS/s,
  cs16 or cs8, now or automatically at the next HRIT burst or LRIT session — the way to keep HRIT bursts today
  and replay them later in ElektroRX or SatDump.
- **Schedule:** next LRIT sessions (every 3 h from 00:42 UTC) and HRIT bursts (pointing beacon), in UTC and
  local time.
- Receivers: RTL-SDR, SDRplay RSP (L-band LNA states per model), HackRF One (driver bundled), ADALM-Pluto,
  LimeSDR Mini, Airspy (experimental), IQ files.
- Command line: offline decoding of IQ recordings and `.cadu` files (ElektroRX, SatDump LRIT and HRIT), self-test,
  driver diagnostics.
- Validated on a real Elektro-L3 HRIT recording (25 November 2026): all frames corrected, ten channels, wavelet
  images decoded without a damaged line.
- Colour pictures: natural colour, day / night (infrared on the night side), coloured infrared, RGB triplets.
- Light on the CPU: a fraction of one core, also while waiting for a session; the self-test shows the margin.
- Interface in English, French, Italian, Spanish and German.
