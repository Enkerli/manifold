# Manifold

A structured, community-maintained knowledge base for expressive MIDI controllers.

Manifold documents what controllers *actually send* — not just their marketing copy. Every parameter is classified, every CC assigned a type, every expressive dimension mapped to its MIDI source. The data is human-readable YAML and machine-readable by design, intended to be consumed by synths, tools, and developers building for the expressive music ecosystem.

---

## Why

The expressive controller landscape is fragmented. Wind controllers, MPE surfaces, standalone instruments, AUv3 apps, and CC surfaces all speak different dialects of MIDI. Documentation is scattered across PDFs, forum posts, and companion app tooltips — when it exists at all.

Manifold is a single structured place to answer:

- What does this controller actually send?
- Which of those are performance parameters (continuous, real-time)?
- Which are setup parameters (configured once, before playing)?
- What can be reconfigured, and how?
- Does it support two-way communication?
- Where is it headed — MIDI 2.0, MIDI-CI?

---

## Structure

```
manifold/
├── controllers/
│   ├── wind/           # Breath/embouchure-driven
│   ├── mpe-surface/    # Per-note XYZ via touch
│   ├── expressive/     # Standalone instruments, non-standard paradigms
│   ├── software/       # AUv3, iOS apps, desktop software controllers
│   ├── standard-midi/  # Note + velocity, no per-note expression
│   └── cc-only/        # Pure control surfaces
├── SCHEMA.md           # Full field documentation
├── _template.yaml      # Blank profile to copy
└── tools/              # probe/ (measure a controller in the browser); validators, exporters to come
```

Each controller is a single `.yaml` file following the [schema](SCHEMA.md).

---

## The Core Distinction

Every parameter a controller sends is one of three types:

| Type | Description | Example |
|---|---|---|
| `config` | Set once before playing | MIDI channel, MPE zone, PB range |
| `discrete` | Per-event, not continuous | Velocity, note-on/off |
| `continuous` | Changes while playing | Breath, pressure, pitch bend, slide |

This distinction is first-class in the schema. It's what separates a documentation project from a useful data source — a synth or tool consuming Manifold profiles knows which parameters to track for modulation and which to surface in a setup panel.

---

## Controllers

### Wind / Breath
| Controller | Manufacturer | Status |
|---|---|---|
| [Sylphyo](controllers/wind/sylphyo.yaml) | Aodyo | draft |
| [Zefiro / Zefiro Pro](controllers/wind/zefiro.yaml) | Artinoise | draft (breath measured) |
| [WX11](controllers/wind/wx11.yaml) | Yamaha | stub |
| [EWI-USB](controllers/wind/ewi-usb.yaml) | Akai | stub |
| [re.corder](controllers/wind/re-corder.yaml) | Artinoise | stub |
| [Diosynth](controllers/wind/diosynth.yaml) | TODO | draft (measured) |
| [Airmotion Neo](controllers/wind/airmotion-neo.yaml) | Papritech | stub |

### MPE Surface
| Controller | Manufacturer | Status |
|---|---|---|
| [Exquis](controllers/mpe-surface/exquis.yaml) | Intuitive Instruments | stub |
| [Sensel Morph](controllers/mpe-surface/sensel-morph.yaml) | Sensel | stub |
| [Lightpad](controllers/mpe-surface/lightpad.yaml) | ROLI | stub |

### Expressive Instruments
| Controller | Manufacturer | Status |
|---|---|---|
| [Eigenharp Pico](controllers/expressive/eigenharp-pico.yaml) | Eigenlabs | draft |
| [Orba](controllers/expressive/orba.yaml) | Artiphon | stub |
| [Orba 2](controllers/expressive/orba-2.yaml) | Artiphon | stub |
| [Instrument 1](controllers/expressive/instrument-1.yaml) | Artiphon | stub |
| [Leap Motion](controllers/expressive/leap-motion.yaml) | Ultraleap | stub |
| [GeoShred](controllers/expressive/geoshred.yaml) | MoForte | stub |

### Software / AUv3
| Controller | Developer | Status |
|---|---|---|
| [DrawnQurve](controllers/software/drawnqurve.yaml) | MTILT | stub |
| [TouchOSC](controllers/software/touchosc.yaml) | Hexler | stub |
| [KB-1](controllers/software/kb1.yaml) | Kai Aras | stub |
| [Velocity Keyboard](controllers/software/velocity-keyboard.yaml) | Blue Mangoo | stub |
| [4Pockets Surface Builder](controllers/software/fourpockets.yaml) | 4Pockets | stub |

### Standard MIDI
| Controller | Manufacturer | Status |
|---|---|---|
| [Keystep](controllers/standard-midi/keystep.yaml) | Arturia | stub |
| [Launchpad Pro](controllers/standard-midi/launchpad-pro.yaml) | Novation | stub |
| [Launchpad X](controllers/standard-midi/launchpad-x.yaml) | Novation | stub |

### CC / Control Surface
| Controller | Manufacturer | Status |
|---|---|---|
| [nanoKONTROL2](controllers/cc-only/nanokontrol.yaml) | Korg | draft |
| [Control Block](controllers/cc-only/control-block.yaml) | ROLI | stub |
| [Oddball](controllers/cc-only/oddball.yaml) | Oddball | stub |
| [FCB1010](controllers/cc-only/fcb1010.yaml) | Behringer | stub |
| [MIDI Expression](controllers/cc-only/audiofront-midi-expression.yaml) | Audiofront | stub |

---

## Measuring a Controller

[`tools/probe/index.html`](tools/probe/index.html) is a single offline page
(Web MIDI: Chrome or Edge). Pick the controller's input, record, sweep each
control slowly, then play. It reports, per stream, the distinct values, the
smallest step, the **effective bits** (so a 14-bit message carrying 7-bit
content is caught), the **update rate** while moving, 14-bit CC pairs, NRPNs
and the number of note channels, and writes it all as YAML to paste into a
profile.

---

## Using Manifold Data

Manifold profiles are plain YAML — parse them with any standard library.

The `mappings:` section (optional, namespaced by target) lets synths and tools
embed their own parameter routing on top of the shared factual data:

```yaml
mappings:
  your_synth:
    modulation_sources:
      - id: breath
        source: cc2
        suggested_target: dynamics
    patch_tab:
      - param: mpe_mode
        value: true
```

This keeps the shared factual data clean while allowing any project to layer
its own configuration on top. See [SCHEMA.md](SCHEMA.md) for the full spec.

---

## Roadmap

**Now — Knowledge Base**
Structured profiles, consistent schema, community-verifiable data.

**Next — Tooling**
Schema validator, completeness report, JSON/plist export for consumption by synths and tools.
Vane's MIDI-learn loop feeds measured CC numbers and `update_rate` values back
into null-filled stubs — Zefiro Pro accelerometer axes and Exquis encoders are
the first targets.

**Later — Two-Way Communication**
Config file format for controllers that support it. Exquis developer mode (dynamic note layout). Programmatic setup where hardware allows.

**Later — Content Gaps**
- Keyboard synths as controllers: MicroFreak (aftertouch + mod strip, `bidirectional: true`
  candidate), Alesis V-mini, and the broader Keystep family.
- Pedal controllers: FCB-1010 (stub added) / FCB-01 (dual expression pedals, CC11/CC4 — natural
  `cc-only` entries and proof-of-concept for the named-source registry).
- Sensel Morph overlays: flesh out the `overlays:` schema with real Buchla Thunder
  and Piano overlay data.

**Horizon — MIDI 2.0 / MIDI-CI**
Profile Configuration, Property Exchange, Protocol Negotiation. DrawnQurve as a reference implementation. Document early adopters (WIMSS, others) as case studies.

---

## Contributing

Contributions welcome — especially verified profiles from people with the hardware.
See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

Profile status levels:
| Status | Meaning |
|---|---|
| `stub` | Skeleton only; needs research |
| `draft` | Major fields filled; details pending |
| `complete` | Fully documented |
| `verified` | Tested against hardware/software |

The most valuable contributions are `complete → verified` upgrades with real measurements
(update rates, actual CC ranges, confirmed quirks).

---

## License

Profile data: [CC0 1.0 Universal](LICENSE-data) — no rights reserved.
Tools and code: [MIT](LICENSE-tools)

Data in Manifold should be freely usable, without attribution requirements,
by anyone building for the expressive music ecosystem.
