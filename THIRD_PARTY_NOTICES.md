# Third-party notices

ElektroRX is licensed under the **ElektroRX License 2.0** (see `LICENSE`) — free-to-use amateur-radio
software, not open-source.

Copyright (C) 2026 Stephan, 9H2WB / F5OWB.

ElektroRX bundles or derives from the third-party components listed below. Each remains under its own
licence; the ElektroRX License applies only to the Author's own work, not to these components. The full
licence texts are in the `third_party_licenses` folder.

## Code derived from third-party work

| Component | Licence | Use in ElektroRX |
|---|---|---|
| **EUMETSAT PublicDecompWT** — Copyright 2011-2019 EUMETSAT, https://gitlab.eumetsat.int/open-source/PublicDecompWT | Apache-2.0 | The wavelet (WT) image decoder of ElektroRX is a C port of its decoder (arithmetic decoding, coefficient decoding, inverse S / S+P transforms, block and restart handling). Modified: translated to C, bounded against damaged input. |
| **World Magnetic Model 2025** — NOAA NCEI / British Geological Survey | Public domain | Magnetic declination coefficients. |

## Specifications and references

The demodulator (BPSK, AFC, timing and carrier recovery), the forward-error-correction codecs (convolutional
code k = 7 r = 1/2 with Viterbi decoding, Reed-Solomon (255,223) with interleaving 4 and dual basis, CCSDS
randomiser) and the CCSDS / xRIT handling are an independent implementation by the Author of the published
**CCSDS** recommendations (131.0-B, 132.0-B, 133.0-B) and of the **EUMETSAT LRIT/HRIT Global Specification**
(CGMS 03). The signal parameters of Elektro-L LRIT were taken from the open-source decoder **SatDump**
(https://github.com/SatDump/SatDump, `elektro_lrit` pipeline), which was also used to cross-check decoded output;
no SatDump code is included.

## Bundled in the Windows package

| Component | Licence | Source |
|---|---|---|
| `drivers\rtlsdr\rtlsdr.dll` — RTL-SDR Blog driver library v1.3.6 (x64, libusb built in) | GPL-2.0-or-later (libusb LGPL-2.1) | https://github.com/rtlsdrblog/rtl-sdr-blog (tag v1.3.6) |
| `drivers\hackrf\hackrf.dll` — libhackrf v2026.01.3 (x64, libusb 1.0.27 built in) | BSD-3-Clause (libusb LGPL-2.1) | https://github.com/greatscottgadgets/hackrf (tag v2026.01.3), https://github.com/libusb/libusb |
| `drivers\zadig\zadig.exe` — Zadig 2.9 (libwdi v1.5.1), signed by Akeo Consulting | GPL-3.0 | https://github.com/pbatard/libwdi (tag v1.5.1) |
| Python 3.12 runtime | PSF License | https://www.python.org |
| NumPy | BSD-3-Clause | https://numpy.org |
| PySide6 / Qt 6 | LGPL-3.0 | https://www.qt.io/qt-for-python |
| sgp4 | MIT | https://pypi.org/project/sgp4/ |
| certifi | MPL-2.0 | https://pypi.org/project/certifi/ |

**GPL / LGPL components.** `rtlsdr.dll` (GPL-2.0-or-later, with libusb LGPL-2.1), `zadig.exe` (GPL-3.0) and the
libusb inside `hackrf.dll` (LGPL-2.1) are redistributed unmodified under their own terms. Their complete
corresponding source is available at the URLs above and is identified, with SHA-256 checksums, in the
`SOURCE.txt` file shipped beside each binary; the source archives are also published with each ElektroRX
release. `zadig.exe` runs as a separate program; the driver libraries are loaded at run time and can be
replaced by the user (an installed copy is preferred when present). libhackrf itself is under the
BSD-3-Clause licence; its notice is in `third_party_licenses/libhackrf-BSD-3-Clause.txt`.

**Runtime components.** The compiled program contains the CPython 3.12 runtime and the NumPy, PySide6 / Qt 6,
shiboken6, sgp4 and certifi packages, with the libraries they bundle themselves (OpenSSL, libffi, zlib, bzip2,
xz, expat, sqlite for CPython; OpenBLAS and the gfortran runtime for NumPy; Qt's own third-party code) and the
Microsoft Visual C++ runtime (redistributable). The licence files of CPython, NumPy, sgp4 and certifi, exactly
as installed in the build environment, are in `third_party_licenses/runtime`; Qt / PySide6 is under
`third_party_licenses/LGPL-3.0.txt`, and the licences of the third-party code inside Qt 6.7 are listed by the
Qt Company at https://doc.qt.io/qt-6/licenses-used-in-qt.html.

**LGPL component.** Qt / PySide6 is used as a dynamically-linked library under the LGPL-3.0; a user may
replace it with a compatible version. Its source is available at the URL above.

## Used from other installed programs (not distributed)

- SDRplay API 3.x (`sdrplay_api.dll`, proprietary, installed separately from sdrplay.com).
- `LimeSuite.dll` (Apache-2.0) and `airspy.dll` (libairspy, see github.com/airspy/airspyone_host for its
  licence) of an SDR program the user has installed (SatDump, SDR++, PothosSDR). ElektroRX loads them if
  present but does not distribute them.

## City lights map

`assets/night_lights.png`: *Earth at Night (Black Marble) 2016*, grayscale, NASA Earth Observatory, from Suomi
NPP VIIRS Day/Night Band data (https://earthobservatory.nasa.gov/features/NightLights). NASA imagery is not
subject to copyright in the United States; credited as requested by NASA. Resampled for ElektroRX.

## Orbit data

TLEs are downloaded from CelesTrak (https://celestrak.org) or SatNOGS DB (https://db.satnogs.org) when
available.
