# ElektroRX 2.3.1

**ElektroRX** receives the Russian geostationary weather satellite **Elektro-L No.3** at 1691 MHz with a small
dish and an SDR, and turns its LRIT and HRIT downlinks into pictures — on Windows, without any other program.

**Download:** `ElektroRX-2.3.1-win64.zip` below. Check it against `ElektroRX-2.3.1-win64.zip.sha256`, unzip
anywhere (over an older version to update: your settings, profiles and calibrations are kept) and run
`ElektroRX.exe`. Read the [User Guide](docs/USER_GUIDE.md) (also as PDF in the zip).

![Blue Marble view](docs/bluemarble_view.jpg)

## New in 2.3.1
- **Airspy: tune on the carrier.** The Airspy has no DC spike (low-IF tuner, real ADC, digital I/Q), so it may be
  tuned on 1691.000 MHz: tick **Tune on the carrier (no offset)** under Bias-T. The band Es/N0 is then measured
  on the edges of the window instead of reading −30 dB.
- **Why the signal is off-centre in the spectrum** — on purpose, and now said in the spectrum itself and in the
  guide (§ 4.4). RTL-SDR, SDRplay, HackRF, LimeSDR and PlutoSDR keep at least 250 kHz between their DC spike and
  the carrier, whatever the setting.
- **Image views follow the scan:** only the views the scan can give are listed — no black window after a late
  start or when an LRIT `.cadu` is opened with an HRIT-only view selected.
- **`elektrorx.ini` is never overwritten:** edit it while ElektroRX runs, it is reloaded within two seconds;
  receiver values typed by hand go to the receiver profile.
- **No empty recordings on the carrier** sent before and after the data; the last "frames" of a session that the
  carrier produced (wrong spacecraft ID) are discarded.
- *Receive* opens the receiver once; no trigger in the first 3 seconds after the receiver starts.

## What ElektroRX does
- **LRIT and live HRIT** on the same receiver, at the same time: LRIT sessions and HRIT bursts are found by
  themselves, decoded live and saved in their own session folders (frames, xRIT files, pictures).
- **Pictures:** the ten channels, natural colour, day / night, AP1 natural colour, infrared colour, any R,G,B
  combination, **Blue Marble** (blue seas, green vegetation, perspective views of the Earth from the point you
  choose) and the calibrated **cloud top temperature** and **water vapour** with their scale.
- **Dish pointing** help, signal panel with constellation, live spectrum, calibration of the receiving chain.
- Receivers: RTL-SDR, Airspy, SDRplay, HackRF, LimeSDR, PlutoSDR; replay of IQ recordings and SatDump basebands.

**Essential hardware:** a 0.6–1.2 m dish (the larger one for HRIT), an LNA mounted at the feed and a 1.7 GHz
band-pass filter.

Thanks to **Antonio Pereira** for the first real HRIT recording, the AP1 preset and the idea of nicer colours.

ElektroRX License 2.0 — free to use for amateur radio, not to be redistributed: link fellow operators to this
page. © 2026 9H2WB / F5OWB.
