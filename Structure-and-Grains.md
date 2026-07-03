# Structure & Grains

Beyond the spectroscopy and diffraction tools, FermiViewer has two
workshops for **microstructure**: grain segmentation and cross-section
layer analysis. Both open from the **Analysis** / **Window** menus and act
on the active image.

## Grains

The grain workshop segments a micrograph into grains and reports the
statistics materials scientists actually quote.

![Grain segmentation with metric tiles and the merge/split editor](https://raw.githubusercontent.com/pquarterman17/fermiviewer/main/docs/images/grains-metrics.png)

### Methods

Pick a method from the dropdown — each explains *when* to reach for it,
right under the picker:

- **Gradient — visible boundaries** — a fast watershed on the image
  gradient. Best when the grain boundaries are actually visible.
- **k-means intensity** — clusters by grey level; best for phase contrast
  where grains differ in brightness. This is the method verified against
  the MATLAB reference.
- **SLIC + region merging** — superpixels merged by similarity; good for
  textured grains without crisp boundaries.
- **Orientation (structure tensor)** — segments by local lattice
  orientation, for lattice-resolved images.

Tune **coarseness** (and the optional **denoise** knob) and click
**Identify grains**. The metric tiles summarize the result at a glance —
**grain count**, **mean diameter**, and **triple-junction count**, plus an
**ASTM grain-size number** when the image carries a calibration. Export the
labelled map as an **Overlay PNG** or the per-grain table as **CSV**.

### Editing grains on the stage

A grain map opens a **Merge / Split** editor on the stage:

- **Merge** — click two adjacent grains to fuse them.
- **Split** — click one grain to re-segment it with a finer watershed.

The statistics recompute after each edit.

### Trained — paint examples

Some grains the automatic methods miss. The **Trained — paint examples**
method teaches a random-forest pixel classifier by example:

![Trained grains — painted class examples and a pixel-classification preview](https://raw.githubusercontent.com/pquarterman17/fermiviewer/main/docs/images/grains-trained.png)

1. Choose **Trained — paint examples** and pick a **class** (add as many
   as you need; the ∅ button marks a class as boundary/background, excluded
   from grains).
2. Paint a few strokes of each class on the image — the ✓ chips light up as
   each class gets examples, and a hint tells you when you're ready.
3. Click **Preview** to see the predicted pixel-class split *before*
   committing. Adjust your strokes and preview again until it looks right.
4. **Train & segment** turns the classified phases into a grain map you can
   edit like any other.

The **model** dropdown selects the classifier (random forest by default);
**min area** drops specks below the given pixel count.

## Cross-section Layers

The Cross-section Layers workshop measures a thin-film stack in
cross-section: it finds the layers, measures each layer's average thickness
across the field of view, and quantifies the interface roughness two ways.

![Cross-section Layers workshop — layer-stack band diagram with calibrated thickness table](https://raw.githubusercontent.com/pquarterman17/fermiviewer/main/docs/images/layers-workshop.png)

- **Layer stack** — a band diagram where each detected film is sized by its
  thickness, with dashed **σ_erf** rails showing how sharp each interface
  is. The thickness table reads out in **nm** when the image is calibrated,
  otherwise in pixels.
- **Growth axis** — auto-detected (or force **x** / **y**); the workshop
  reports the detected tilt and coherence.
- **Modality** — HAADF, EELS, or BF/DF. BF/DF use scale-space detection to
  reject thickness fringes.
- **Sensitivity** and an optional **# layers** hint control how many
  interfaces survive.
- **Roughness** — tick **waviness (σ_w)** to add the geometric,
  column-by-column interface trace alongside the transition-sharpness σ_erf.
- **de-curtain (FIB)** — a robust median collapse + FFT notch that
  suppresses FIB curtaining artifacts before analysis.
- **Level** rotates the image so the layers sit horizontal; **edit on
  stage** lets you drag, add, or remove interfaces, and the fit recomputes.

Export the per-layer table (thickness, σ_erf, σ_w) as **CSV**.

Next: **[AFM Support](AFM-Support)**.
