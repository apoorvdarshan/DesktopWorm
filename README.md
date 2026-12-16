<p align="center">
  <img src="assets/desktop-worm.gif" alt="DesktopWorm crawling across a macOS desktop" width="100%">
</p>

<h1 align="center">DesktopWorm 🪱</h1>

<p align="center">
  <strong>A native macOS desktop <em>C. elegans</em> driven by the OpenWorm c302 connectome.</strong>
</p>

<p align="center">
  <a href="https://github.com/apoorvdarshan/DesktopWorm/releases/latest"><strong>Download for macOS</strong></a>
  ·
  <a href="https://youtu.be/IuXMyePoKhs"><strong>Watch the 41-second demo</strong></a>
  ·
  <a href="https://github.com/openworm/c302">OpenWorm c302</a>
  ·
  <a href="CREDITS.md">Scientific credits</a>
</p>

Move your pointer slowly near the worm and it may turn toward the spot you
passed. Sweep past quickly and it can back away. The **Living Connectome**
shows modeled activity across all 302 neurons of the *Caenorhabditis elegans*
hermaphrodite as the worm responds. The transparent overlay lets clicks pass
through to your apps.

## Install

The downloadable app supports Apple Silicon and Intel Macs running macOS 13
or later.

1. Download `DesktopWorm-v0.9.4-macOS-universal.zip` from the
   [latest release](https://github.com/apoorvdarshan/DesktopWorm/releases/latest).
2. Unzip it and drag `DesktopWorm.app` into Applications.
3. On the first launch, Control-click the app, choose **Open**, then confirm
   **Open**.

The current release is Developer ID signed but not yet notarized. macOS may
therefore require the Control-click opening step above.

## Try two stimuli

The worm and the Living Connectome open on the display under your pointer.
Use the worm icon in the menu bar to try these signals while watching the map:

| Menu command | Watch the worm | Sensory neurons stimulated |
| --- | --- | --- |
| **Touch Stimulus** | The worm backs away for about a second. | ALML, ALMR, AVM, PLML, PLMR, PVM, ASHL, ASHR, FLPL, FLPR |
| **Food / Chemical Signal** | The worm pauses briefly to sample the signal. | AWAL, AWAR, AWCL, AWCR, ASEL, ASER |

Choose **Crawl Speed → Slow** (0.6×) for a closer look, or **Pause** to
freeze the scene. If you close the map, choose **Show Living Connectome**
to bring it back. The menu also lets you move the worm to the cursor, toggle
internal anatomy, reset neural state, quit, or visit the GitHub repository
and [@apoorvdarshan on X](https://x.com/apoorvdarshan).

The app does not request Accessibility, keyboard, camera, microphone or network
permissions.

## Living Connectome

<p align="center">
  <img src="assets/living-connectome.png" alt="DesktopWorm Living Connectome window showing all 302 neurons and modeled activity" width="820">
</p>

<p align="center">
  <sub>All 302 neuron identities and c302-derived connections are shown in a region- and class-derived nervous-system schematic; activity and packet timing are modeled.</sub>
</p>

The Living Connectome opens as a compact 520 × 340 floating HUD in the
bottom-right of the active display. It shows all 302 neurons inside a
whole-worm nervous-system schematic: sensory head-ganglia rosettes around a
layered nerve-ring neuropil, longitudinal cords, and the numbered ventral-cord
motor classes ordered along the body, plus body sensory cells and a posterior
ganglia cluster. Activity-weighted connections,
the most active cells, command-interneuron drive, dorsal and ventral muscle
activity, and the current autonomous behavior remain live. Resize it larger to
reveal the rolling history, transmitters and expanded scientific boundary.

Active chemical connections carry directional packets; electrical gap
junctions carry paired packets in both directions. The edges, weights and
connection types are c302-derived, while packet timing is explicitly modeled.
The modeled sensorimotor loop also feeds head bend back through SMD neurons and
whole-body curvature through DVA, reflecting their experimentally supported
proprioceptive roles without claiming measured voltages or calcium traces.

c302 does not provide measured per-neuron spatial coordinates in the compact
source used here. The display therefore labels this as a region- and
class-derived anatomy schematic; it does not claim that dot positions are
microscopy coordinates. Colors still identify sensory, interneuron and motor
roles, while edges and neuron identities remain c302-derived.

## What comes from OpenWorm?

The [OpenWorm c302](https://github.com/openworm/c302) data supplies the
302 neuron identities, cell roles, neurotransmitter annotations, 5,806
neuron-to-neuron edges, all 95 body-wall muscles and 926 neuron-to-muscle
edges. It also supplies anatomical weights and identifies gap junctions.

The simulation models graded neural activity, uncertain synaptic signs,
cursor sensing, locomotor rhythm and body mechanics. DesktopWorm is an
interactive visualization of a wiring diagram. It does not reproduce a
living animal or establish consciousness.

<details>
<summary>How the worm moves and responds to the pointer</summary>

The desktop body is a translucent ivory/amber rendering with a tapered head
and tail, subtle pharynx and intestine, and fine cuticle rings. Its articulated
40-point centerline holds a fixed body length. An inertial body chain follows a
head-to-tail curvature wave with pulsed traction, lateral head excursion and
smooth gait transitions, so translation remains visibly coupled to bending.
Every body segment also participates in screen-boundary constraints: trailing
segments reflect inward and form a fold along an edge rather than being clipped
outside the desktop overlay.

The behavior controller favors sustained forward roaming, as observed during
off-food exploration, while retaining touch-driven
reversal, sensory pauses, exploratory head sweeps, shallow turns, deep turns,
slow approaches, dwelling, omega turns, collision recovery and pause.

Cursor
chemotaxis is staged: the worm samples a target, visibly reorients its body,
then approaches the sampled position instead of being continuously dragged by
the pointer. A stationary pointer is not repeatedly interpreted as food, and
even dwelling retains slow body-wave-driven travel rather than becoming an
extended freeze.

</details>

## Build from source

Use macOS 13 or later and Xcode Command Line Tools with Swift 5.9 or later.

```sh
git clone https://github.com/apoorvdarshan/DesktopWorm.git
cd DesktopWorm
./script/build_and_run.sh
```

The build script stops any running copy of DesktopWorm, builds a release
bundle at `dist/DesktopWorm.app`, signs it locally and launches it.

### Verify

```sh
./script/test.sh                       # Run the self-test and render three PNG previews
./script/build_and_run.sh --build-only # Build the bundle without launching it
./script/build_and_run.sh --verify     # Launch and check for the process after two seconds
```

## Credits

Created by [Apoorv Darshan](https://github.com/apoorvdarshan). The transparent
macOS connectome-organism concept was inspired by Denis Shiryaev's
[DesktopFly](https://github.com/DenisSergeevitch/desktop-fly). DesktopWorm is a
separate *C. elegans* implementation and does not bundle DesktopFly code,
assets, or FlyWire data.

Connectome data and metadata come from the
[OpenWorm c302](https://github.com/openworm/c302) project and the Cook et al.
whole-animal connectome reconstruction. Thanks to the OpenWorm contributors
and the researchers whose work made this visualization possible.

See [CREDITS.md](CREDITS.md) for full acknowledgements and scientific
citations, and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for data
provenance and licensing.

DesktopWorm is released under the [MIT License](LICENSE). The bundled
[OpenWorm license](Sources/DesktopWorm/Resources/OPENWORM_LICENSE.txt)
covers the source data.
