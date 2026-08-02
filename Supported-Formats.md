# Supported Formats

FermiViewer auto-detects the format from the file (extension plus a content
sniff for ambiguous cases), so you just open the file.

| Format | Extensions | Notes |
|---|---|---|
| **Gatan DigitalMicrograph** | `.dm3`, `.dm4` | Images and spectrum-images (EELS SI) |
| **Gatan DigitalMicrograph 5** | `.dm5` | GMS 3.5+ HDF5 successor to DM3/DM4 |
| **EMD** | `.emd` | Thermo Fisher Velox + NCEM/py4DSTEM flavours (HDF5) |
| **HyperSpy** | `.hspy` | HyperSpy native signals (HDF5) — 4D (scan × detector) cubes open in the [4D-STEM Viewer](4D-STEM) instead of the normal image view |
| **NeXus / generic HDF5** | `.nxs`, `.nx5`, `.h5`, `.hdf5` | NeXus NXdata; other HDF5 via a plottable-dataset heuristic; a 4D signal is content-sniffed the same as `.hspy` |
| **Bruker** | `.bcf` | EDS hypermaps + survey image |
| **TIA / FEI** | `.ser` | Images, spectra, spectrum-images, line profiles |
| **EMSA/MAS spectra** | `.msa` | Single EDS/EELS/WDS spectra |
| **JEOL Analysis Station** | `.img`, `.map`, `.pts` | Images, elemental maps, and EDS spectrum-images from the raw acquisition files (point `.ASW` projects at the individual `.img`/`.map`/`.pts` members, not the project file itself) |
| **EDAX EDS spectrum** | `.spc` | Genesis/TEAM single spectrum — distinct from the unrelated GRAMS/Thermo Galactic `.spc` format, which shares the extension but is not supported |
| **Lispix** | `.rpl` (+ sibling `.raw`) | Raw Parameter List text header describing a binary array; opens as an image, spectrum, or spectrum-image depending on the declared geometry |
| **Quantum Detectors Merlin (4D-STEM)** | `.mib` | Pixelated-detector 4D-STEM acquisition — opens in the [4D-STEM Viewer](4D-STEM), not the normal image view; see that page for the scan-shape caveat |
| **MRC** | `.mrc` | Tomography / cryo stacks |
| **TIFF** | `.tif`, `.tiff` | Standard + scientific TIFF |
| **Common images** | `.png`, `.jpg`, `.jpeg`, `.bmp`, `.gif` | |
| **Bruker Nanoscope AFM** | `.spm`, `.000`–`.nnn` | Calibrated height maps — see [AFM Support](AFM-Support) |
| **Headerless RAW** | `.raw`, `.bin` | Via *File → Open by Path…* with explicit width/height/bit-depth |

## Notes

- **DM3/DM4/DM5** carry rich metadata (pixel size, energy axis, stage tilt);
  it's read and shown in the *Image* / *Metadata* cards.
- **`.spm`** is shared with Park/JPK AFM (which are TIFF-based) — the
  content sniffer routes Nanoscope files to the AFM parser and lets the
  TIFF-based ones fall through to the TIFF reader.
- **4D-STEM files never become a regular image.** `.mib` and 4D `.hspy`/
  `.h5`/`.hdf5` cubes are routed to a separate lazy data model and open in
  the [4D-STEM Viewer](4D-STEM) — a ≤3D file with the same extension opens
  normally as before.
- Outputs are verified against frozen MATLAB reference values and
  cross-validated against rosettasciio (EM formats) and pySPM (AFM).

Need another format? Open an
[issue](https://github.com/pquarterman17/fermiviewer/issues).
