# Awesome Kicad with stars

[![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome) ⭐ 546,788 | 🐛 102 | 📅 2026-09-02

### Install from KiCad

Every project on this list that ships an installable add-on is published as a single KiCad repository. Add it under **Plugin and Content Manager → Manage → +**:

```
https://github.com/joanbono/awesome-kicad/releases/latest/download/repository.json
```

The repository is rebuilt automatically and only contains add-ons that install *inside* KiCad. Tools that run outside KiCad — CLI utilities, browser apps, FreeCAD workbenches, tutorials — are listed below but cannot be installed this way. See [`scripts/build_pcm_repository.py`](scripts/build_pcm_repository.py) for how it is generated.

### Contributing

Please take a quick gander at the [contribution guidelines](https://github.com/joanbono/awesome-kicad/blob/main/CONTRIBUTING.md) first. Thanks to all [contributors](https://github.com/joanbono/awesome-kicad/graphs/contributors); you rock!

### Contents

#### API

* [`kicad-python`](https://gitlab.com/kicad/code/kicad-python): Official Python bindings for the KiCad IPC API.
* [`kicad-rs`](https://gitlab.com/kicad/code/kicad-rs): Official Rust bindings for the KiCad IPC API.

#### Plugins

##### Panelization

* [KiKit](https://github.com/yaqwsx/KiKit) ⭐ 2,083 | 🐛 104 | 🌐 Python | 📅 2026-11-08: Library and CLI tool to panelize boards, export manufacturing data and build board presentation pages.
* [ReplicateLayout](https://github.com/MitjaNemec/ReplicateLayout) ⭐ 138 | 🐛 28 | 🌐 Python | 📅 2026-08-23: Extension to replicate the PCB layout of one hierarchical sheet to other sheets based on hierarchical sheets in Eeschema.
* [panelize-plugin](https://github.com/msvisser/panelize-plugin) ⭐ 60 | 🐛 3 | 🌐 Python | 📅 2021-12-16: Automatic KiCad panelization plugin

##### Manufacturing BOM and Gerbers

* [Kicad JLCPCB Tools](https://github.com/Bouni/kicad-jlcpcb-tools) ⭐ 2,176 | 🐛 49 | 🌐 Python | 📅 2026-11-27: Plugin to generate all files necessary for JLCPCB board fabrication and assembly
* [KiCost](https://github.com/xesscorp/KiCost) ⭐ 628 | 🐛 32 | 🌐 Python | 📅 2026-07-08: Build cost spreadsheet for a KiCad project.
* [KiBoM](https://github.com/SchrodingersGat/KiBoM) ⚠️ Archived: Configurable BoM generation tool for KiCad EDA
* [JLCKicadTools](https://github.com/matthewlai/JLCKicadTools) ⭐ 354 | 🐛 6 | 🌐 Python | 📅 2025-05-01: Tool for using JLCPCB assembly service with KiCad
* [KiCad JLCPCB BOM Plugin](https://github.com/wokwi/kicad-jlcpcb-bom-plugin) ⭐ 205 | 🐛 5 | 🌐 Python | 📅 2023-04-16: Export a JLCPCB Compatible BOM directly from your KiCad schematic
* [gerber\_to\_order](https://github.com/asukiaaa/gerber_to_order) ⭐ 63 | 🐛 7 | 🌐 Python | 📅 2026-09-29: A KiCad plugin to create zip compressed gerber files to order for Elecrow, FusionPCB, PCBWay or JLCPCB.
* [kicad-gerberzipper](https://github.com/g200kg/kicad-gerberzipper) ⭐ 62 | 🐛 7 | 🌐 Python | 📅 2026-07-13: KiCad Plot and Zip
* [KiZip](https://github.com/gregdavill/KiZip) ⭐ 35 | 🐛 1 | 🌐 Python | 📅 2022-06-19: KiCad Plugin to package gerbers ready for ordering
* [kicad-bom-seeedstudio](https://github.com/imrehg/kicad-bom-seeedstudio) ⭐ 28 | 🐛 2 | 🌐 Python | 📅 2021-11-09: KiCad BOM plugin to follow Seeed Studio's Fusion PCBA template
* [Copper Thief Plugin](https://github.com/mrussell42/copper_thief) ⭐ 13 | 🐛 1 | 🌐 Python | 📅 2024-10-03: [Copper Thieving](https://electronics.stackexchange.com/questions/85633/what-is-copper-thieving-and-why-use-it) Plugin.
* [KiABOM](https://github.com/Mage-Control-Systems-Ltd/KiABOM) ⭐ 7 | 🐛 6 | 🌐 Python | 📅 2026-11-26: Simple BOM generation with online supplier data.
* [KiCad Better BOM](https://github.com/AlexanderNickolsky/KiCad-Better-BOM) ⭐ 6 | 🐛 0 | 🌐 Python | 📅 2026-06-17: Yet another pretty BOM generator for KiCad.
* [PCB TraceMill](https://github.com/aazriel/pcbtracemill) ⭐ 2 | 🐛 0 | 🌐 TypeScript | 📅 2026-11-24: Mill KiCad boards at home on a hobby CNC router: reads the Gerber and drill files KiCad exports and writes G-code for Mach3, GRBL and LinuxCNC (isolation, drilling, cutout with tabs, 3D simulation, auto-levelling). Free and open source (MIT).
* [BOM2Md](https://github.com/AlexSartori/kicad-bom2md) ⭐ 1 | 🐛 0 | 🌐 Python | 📅 2023-02-28: Plugin for KiCAD to generate a Bill of Materials formatted as a Markdown table.
* [Wave Fixture AI](https://github.com/mo9652962-ai/wave-fixture-ai) ⭐ 1 | 🐛 1 | 🌐 Python | 📅 2026-11-27: Automated wave soldering pallet and selective solder fixture CAM engine with 3D clearance preview, 73 DRC manufacturing rules, and direct CNC G-code toolpaths.
* [PCBA Partner Fabrication Toolkit](https://github.com/pcbapartner/pcba-fabrication-toolkit) ⭐ 0 | 🐛 0 | 🌐 Python | 📅 2026-10-15: Exports a Gerber/drill ZIP, grouped BOM and placement CSV from the saved project, with a pre-flight report on missing fields, a missing board outline and BOM/placement differences. Runs locally, vendor-neutral.
* [Salitronic Gerber Analyzer](https://salitronic.com/gerber_analyzer): Free in-browser tool to view and check the Gerbers KiCad exports (also reads ODB++ and IPC-2581), with DRC, layer diff, pick-and-place, and thermal, EMI and impedance analysis.

##### PCB Design

* [FreeRouting](https://github.com/freerouting/freerouting) ⭐ 2,316 | 🐛 43 | 🌐 Java | 📅 2026-12-01: Advanced PCB auto-router
* [SKiDL](https://github.com/devbisme/skidl) ⭐ 1,743 | 🐛 50 | 🌐 Python | 📅 2026-11-09: A module that extends Python with the ability to design electronic circuits.
* [PcbDraw](https://github.com/yaqwsx/PcbDraw) ⭐ 1,463 | 🐛 10 | 🌐 Python | 📅 2026-10-09: Convert your KiCAD boards into nice looking 2D drawings suitable for pinout diagrams
* [Svg2Shenzhen](https://github.com/badgeek/svg2shenzhen) ⭐ 875 | 🐛 50 | 🌐 C++ | 📅 2025-03-15: (Discontinued) Inkscape extension for exporting drawings into a KiCad PCB.
* [KiCad RF Tools](https://github.com/easyw/RF-tools-KiCAD) ⭐ 842 | 🐛 38 | 🌐 Python | 📅 2024-11-11: Footprints, wizards and round tracks, mask expander, via fencing
* [KiCad Templates](https://github.com/sethhillbrand/kicad_templates) ⭐ 793 | 🐛 6 | 🌐 HTML | 📅 2019-10-24: Provides a number of additional Board and production house templates for KiCad EDA.
* [KiBot](https://github.com/INTI-CMNB/KiBot) ⭐ 768 | 🐛 24 | 🌐 Python | 📅 2026-12-01: KiCad automation utility.
* [uConfig](https://github.com/Robotips/uConfig) ⭐ 588 | 🐛 29 | 🌐 C++ | 📅 2026-02-24: Datasheet pinout extractor from PDF and library Stylizer for Kicad.
* [KiBuzzard](https://github.com/gregdavill/KiBuzzard) ⭐ 477 | 🐛 25 | 🌐 Python | 📅 2026-04-09: Create labels in various fonts, and with inverted backgrounds
* [Import-LIB-KiCad-Plugin](https://github.com/Steffen-W/Import-LIB-KiCad-Plugin) ⭐ 278 | 🐛 1 | 🌐 Python | 📅 2026-10-20: Import KiCad component libraries imported from Ultralibrarian and SnapEDA zipfiles.
* [svg2mod](https://github.com/mtl/svg2mod) ⭐ 260 | 🐛 25 | 🌐 Python | 📅 2023-02-01: Convert Inkscape SVG drawings to KiCad footprint modules
* [Gingerbread](https://github.com/wntrblm/Gingerbread) ⭐ 212 | 🐛 17 | 🌐 C++ | 📅 2026-08-16: A tool for converting vector artwork to KiCAD PCB files that lives in your browser.
* [Stretch](https://github.com/JarrettR/Stretch) ⭐ 152 | 🐛 15 | 🌐 Python | 📅 2025-06-06: Allow your PCBs to stretch!
* [Circuitron](https://github.com/Shaurya-Sethi/circuitron) ⭐ 132 | 🐛 8 | 🌐 Python | 📅 2026-06-06: Agentic PCB Design Accelerator — Generate, plan, and layout circuits from natural language prompts.
* [Kobee Studio](https://github.com/mrcpuddington/kobeestudio) ⭐ 75 | 🐛 3 | 🌐 Python | 📅 2026-11-11: Modern PCB graphics toolkit for KiCad with customizable labels, icons, component overlays, QR codes, barcodes, and custom SVG assets.
* [silk reel](https://github.com/hridaya423/silkreel) ⭐ 54 | 🐛 0 | 🌐 TypeScript | 📅 2026-11-21: Turns a `.kicad_pcb` into a short film of the board, built from its traces, parts and silkscreen. Runs in the browser or from the CLI.
* [Laser Stencil Plugin](https://github.com/ma-ha/kicad-laser-stencil-plugin) ⭐ 22 | 🐛 3 | 🌐 Python | 📅 2024-07-13: KiCAD Pcbnew plugin to generat laser cutter G-Code files for solder paste stencils
* [Img2Silk](https://github.com/NBalciunas/kicad-img2silk) ⭐ 15 | 🐛 0 | 🌐 Python | 📅 2026-11-10: Dither images into PCB graphics using Floyd–Steinberg, Atkinson, Bayer and other algorithms, in B\&W or multi-color using board layers as a palette.
* [Cherry Blossom](https://github.com/cherryblossomhq/pcb-editor) ⭐ 14 | 🐛 6 | 🌐 TypeScript | 📅 2026-12-01: Open-source (AGPL-3.0) schematic and PCB editor that runs in the browser. Imports KiCad projects, boards and schematics, and exports a KiCad project with its 3D models, plus Gerbers, Altium and STEP. Autorouter, copper pours, DRC and ERC; in the hosted app, Claude, ChatGPT or Cursor can design boards in it over MCP.
* [KiCad AI Router](https://github.com/kaushikray2/kicad-ai-router) ⭐ 11 | 🐛 37 | 🌐 Python | 📅 2026-12-02: KiCad 10 plugin that plans routing strategy with an LLM and routes/finishes boards with the TraceMaker engine — via patterns, escape routing, copper pours and cleanup. GPL-3.0.
* [NCCM](https://github.com/Mage-Control-Systems-Ltd/NCCM) ⭐ 7 | 🐛 0 | 🌐 Python | 📅 2026-05-26: Net Class Clearance Matrix (NCCM) to generate custom rules for clearances between net classes through a matrix GUI.
* [RFgen](https://github.com/NBalciunas/kicad-rfgen) ⭐ 6 | 🐛 0 | 🌐 Python | 📅 2026-09-14: KiCad plugin for quickly generating customizable RF footprints and antennas.
* [kicad-splitplane](https://github.com/atuzlak/kicad-splitplane) ⭐ 4 | 🐛 0 | 🌐 Python | 📅 2026-12-03: Splits an inner power layer into exactly one continuous zone per supply net (e.g. +5V, +3V3, +1V8), computed from the nets' vias and through-hole pads, and writes the zones into the board. Reports trapped vias with a suggested new position, islands and thin necks; optionally follows the board's clearance rules and keepout areas. KiCad 9/10 plugin (in the PCM), CLI, Python library and MCP server.
* [typeCAD](https://github.com/typecad/pcb) ⭐ 3 | 🐛 1 | 🌐 HTML | 📅 2026-11-21: Programmatically create hardware designs with TypeScript. Create/reuse/import version-controlled packages between projects.
* [CircuitAgent](https://github.com/mo9652962-ai/circuit-agent) ⭐ 2 | 🐛 0 | 🌐 Python | 📅 2026-11-22: AI-driven hardware synthesis DSL and deterministic netlist compiler. Constrains LLMs to validated circuit blocks, emitting native KiCad 8/9/10 schematics (.kicad\_sch), Specctra DSN, and live LCSC BOMs.
* [Stimulu KiCad Plugins](https://github.com/stimulu/stimulu-kicad-plugins) ⭐ 1 | 🐛 0 | 📅 2019-05-12: Collection of KiCad plugins to reproduce or use Stimulu board files.
* [Rectangulator](https://github.com/msolomentsev/rectangulator) ⭐ 1 | 🐛 1 | 🌐 Python | 📅 2026-04-30: A simple plug-in that automatically turns zones into perfect rectangles.
* [calligraphy-kicad-plugin](https://github.com/calligraphysystems/calligraphy-kicad-plugin) ⭐ 0 | 🐛 0 | 🌐 Python | 📅 2026-11-09: KiCad 8/9/10 Action Plugin and MCP server (`vibe-hardware-mcp`) for PCB trace impedance calculation, local DFM auditing, and multi-layer trace routing with curvilinear G1 arcs and teardrops.
* [Koppar](https://koppar.ai): Describe a circuit in plain English and get a KiCad schematic, a placed and routed board, a priced BOM and Gerbers; also routes your own .kicad\_pcb. Web studio, MCP server, CLI and REST API.

##### Presentations

* [InteractiveHtmlBom](https://github.com/openscopeproject/InteractiveHtmlBom) ⭐ 4,670 | 🐛 50 | 🌐 Python | 📅 2026-11-13: Generate convenient BOM listing with ability to visually correlate and easily search for components and their placements on the pcb

##### Reviewing

* [kicad-happy](https://github.com/aklofas/kicad-happy) ⭐ 1,842 | 🐛 4 | 🌐 Python | 📅 2026-11-24: AI-powered design review for KiCad — schematic analysis, PCB layout review, component sourcing, BOM management, and manufacturing prep via Claude Code skills.
* [kicanvas](https://github.com/theacodes/kicanvas) ⭐ 1,182 | 🐛 61 | 🌐 TypeScript | 📅 2026-04-28: KiCanvas is an interactive, browser-based viewer for KiCAD schematics and boards
* [kiri](https://github.com/leoheck/kiri) ⭐ 725 | 🐛 9 | 🌐 Shell | 📅 2026-06-22: A tool for reviewing Kicad's projects visually including schematics and layout using Kicad-Diff and Plotgitsch
* [KiCadStepUp](https://github.com/easyw/kicadStepUpMod/) ⭐ 709 | 🐛 44 | 🌐 Python | 📅 2026-09-04: KiCad StepUp is a FreeCAD Workbench to help in mechanical collaboration between KiCad EDA and FreeCAD.
* [KiCAD-Prism](https://github.com/krishna-swaroop/KiCAD-Prism) ⭐ 336 | 🐛 20 | 🌐 Python | 📅 2026-12-01: Self-hosted web platform for reviewing KiCad projects from Git. Browse schematics, PCBs, 3D boards and BOMs in the browser, compare commits, discuss changes, and govern component libraries.
* [KiCad-Diff](https://github.com/Gasman2014/KiCad-Diff) ⭐ 295 | 🐛 3 | 🌐 Python | 📅 2026-12-01: Plugin to perform image diffs between pcbnew layout revisions
* [gerber2ems](https://github.com/antmicro/gerber2ems) ⭐ 281 | 🐛 10 | 🌐 Python | 📅 2026-12-02: Takes PCB production files as input (Gerber, drill files, stackup information) and simulates trace SI performance using openEMS
* [plotkicadsch](https://github.com/jnavila/plotkicadsch) ⭐ 234 | 🐛 4 | 🌐 OCaml | 📅 2026-07-28: Export Kicad Sch files to structured picture files
* [RFsim](https://github.com/NBalciunas/kicad-rfsim) ⭐ 154 | 🐛 4 | 🌐 Python | 📅 2026-11-04: KiCad 10 plugin for simulating S-parameters, E/H fields and far field of an RF structure directly in the PCB editor with the openEMS FDTD solver.
* [ZiroEDA](https://github.com/ZiroEDA/ziro-designer) ⭐ 102 | 🐛 19 | 🌐 TypeScript | 📅 2026-12-02: KiCad 10 ported to the browser (TypeScript, GPL-3.0). Open, edit and share real schematic and PCB projects with nothing to install; any public GitHub KiCad repo opens at `designer.ziroeda.com/gh/<owner>/<repo>`.
* [gerber2blend](https://github.com/antmicro/gerber2blend) ⭐ 37 | 🐛 0 | 🌐 Python | 📅 2025-12-11: open-source utility to generate 3D models of Printed Circuit Boards (PCBs) in Blender (`.blend` format)
* [kisi](https://github.com/riehlies/kisi) ⭐ 22 | 🐛 0 | 🌐 Rust | 📅 2026-11-22: Quick signal and power integrity checks for KiCad boards in the browser or CLI: trace impedance, TDR, crosstalk, channels, IR drop, PDN impedance and temperature. Runs locally, no installation.
* [BoardRepo](https://github.com/flintt-dev/boardrepo-plugin) ⭐ 19 | 🐛 3 | 📅 2026-11-24: Hosted project library and read-only review tools for KiCad schematics, BOMs, source files, DRC/ERC results, and fabrication constraints through MCP.
* [akcli](https://github.com/tipoLi5890/akcli) ⭐ 12 | 🐛 1 | 🌐 Python | 📅 2026-11-23: AI-native schematic design CLI for KiCad — author and edit `.kicad_sch` from JSON op-lists behind a net-diff safety gate, run ERC / design-review / BOM checks, simulate on ngspice, and source JLCPCB parts. Zero dependencies (pure-stdlib Python).
* [kicad-irdrop](https://github.com/firedanceio/kicad-irdrop) ⭐ 0 | 🐛 0 | 🌐 Python | 📅 2026-11-25: DC voltage-drop (IR-drop) analysis of a power rail on the real copper: pours, tracks, pads and via barrels, measured from the regulator's sense point. Reports the worst and median drop at the load pins, vias over their IPC-2221 rating and current-density maps per layer. Runs with KiCad's Python.
* [Loft Gerber Viewer](https://lofttools.com/tools/open-tools/gerber-viewer/): Browser viewer for Gerber, drill, IPC-2581 and ODB++ outputs. Can diff two board revisions and show the board in 3D.
* [Loft Compare PDF](https://lofttools.com/tools/pdf-tools/compare-pdf/): Diff two schematic PDF exports. Moved labels show up as moves instead of a delete plus an add.

##### Converters

* [Altium2Kicad](https://github.com/thesourcerer8/altium2kicad) ⚠️ Archived: Altium to KiCad converter for PCB and schematics
* [Eagle to KiCad](https://github.com/lachlanA/eagle-to-kicad) ⭐ 429 | 🐛 8 | 🌐 NASL | 📅 2022-01-03: Eagle SCH/LIB to KiCad SCH/LIB ULP conversion script

##### GUI

* [KiCad Color Schemes](https://github.com/pointhi/kicad-color-schemes) ⭐ 723 | 🐛 16 | 🌐 Python | 📅 2024-04-16

##### Other

* [kicad-wakatime](https://github.com/hackclub/kicad-wakatime) ⭐ 45 | 🐛 12 | 🌐 Rust | 📅 2026-05-28: WakaTime plugin for KiCAD 8.99
* [autorouter-bench](https://github.com/Koppar-AI/autorouter-bench) ⭐ 6 | 🐛 1 | 🌐 Python | 📅 2026-10-22: Open benchmark of six autorouters, FreeRouting among them, on eight open-hardware KiCad boards, scored by kicad-cli ratsnest and DRC.
* [open-pcb-routing-benchmark](https://github.com/calligraphysystems/open-pcb-routing-benchmark) ⭐ 0 | 🐛 0 | 🌐 Python | 📅 2026-11-11: Open-source KiCad & Specctra DSN PCB routing benchmark suite scored by `kicad-cli pcb drc --severity-all` (`0` unconnected items, `0` copper DRC violations).

#### Symbols

* [Arduino Kicad Library](https://github.com/Alarm-Siren/arduino-kicad-library) ⭐ 455 | 🐛 12 | 📅 2026-11-28: KiCad Symbol & Footprint Library for Arduino Modules
* [Official KiCad Symbols](https://gitlab.com/kicad/libraries/kicad-symbols)

#### Footprints

* [Official KiCad Footprints](https://gitlab.com/kicad/libraries/kicad-footprints)
* [KiCad Footprint Generator](https://gitlab.com/kicad/libraries/kicad-footprint-generator): Generate custom KiCAD footprints using python

#### 3D Models

* [Official KiCad 3D Models](https://gitlab.com/kicad/libraries/kicad-packages3D)

#### Tutorials

* [Keyboard PCB guide](https://github.com/ruiqimao/keyboard-pcb-guide) ⭐ 4,997 | 🐛 22 | 📅 2024-07-02: Guide on how to design keyboard PCBs with KiCad
* [Hawk](https://github.com/MalphasWats/hawk) ⭐ 486 | 🐛 4 | 🌐 C | 📅 2020-11-06: Tutorial for making an ARM dev board in KiCAD
* [Gerber layer checks teaching pack](https://github.com/pcbapartner/gerber-layer-checks-teaching-pack) ⭐ 0 | 🐛 0 | 📅 2026-11-26: Three KiCad 10 Gerber exports of one small board (original, missing outline, bottom-copper file renamed against its X2 FileFunction) for practising Gerber review. Includes the KiCad source, expected results and reproduction scripts. MIT licensed.
* [KiCad export compatibility teaching pack](https://github.com/pcbapartner/kicad-export-compatibility-teaching-pack) ⭐ 0 | 🐛 0 | 📅 2026-11-03: Small KiCad 10.0.6 project with unedited BOM and placement exports (mm/inch, ASCII/CSV), independent expected values and recorded import results, for checking how assemblers read native KiCad exports. MIT licensed.
* [KiCad BOM and placement export exercises](https://pcbapartner.com/tools/kicad-export-compatibility/): Reproducible KiCad 10.0.6 BOM and position-file exercises with original teaching sources, native exports and recorded results.

#### 3rd-Party Component Integration

* [Kandle](https://github.com/HarveyBates/kicad-component-handler) ⭐ 48 | 🐛 3 | 🌐 C++ | 📅 2026-11-07: CLI to automatically import 3rd-party components (symbols, footprints and 3D-models) into KiCad.

#### Verilog / VHDL Tools

* [KiCadVerilog](https://github.com/galacticstudios/KiCadVerilog) ⭐ 71 | 🐛 3 | 🌐 Python | 📅 2024-11-02: Generate Verilog code from a KiCad netlist.

#### Project Collections

* [Awesome KiCad Projects](https://github.com/way2pramil/awesome-kicad-projects) ⭐ 267 | 🐛 0 | 🌐 Python | 📅 2026-11-13: Curated list of open source hardware projects whose PCBs are designed in KiCad.

***

> _Enhansomed by [enhansome](https://github.com/enhansome) on 2026-12-03._
