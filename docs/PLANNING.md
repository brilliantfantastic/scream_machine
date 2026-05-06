# Scream Machine - Project Planning

*A cathartic measurement device for the apocalypse*

## Concept

An enclosed sound-proof booth (think phone booth meets rage room) where users can scream their lungs out. The machine measures, scores, and gamifies the primal scream experience — similar to how punching bag arcade machines score punches.

## Phase 1: Core Metrics System (Current Focus)

Build the measurement brain on a Raspberry Pi using Elixir Nerves before worrying about the physical enclosure.

### What We're Measuring

| Metric | Description | Implementation Notes |
|--------|-------------|---------------------|
| **Peak Decibels** | Maximum volume reached | dBFS from audio samples, calibrated to real dB SPL |
| **Sustained Power** | Average loudness over scream duration | RMS calculation over time window |
| **Duration** | How long the scream lasts | Onset detection → offset detection |
| **Attack** | How fast you hit peak volume | Time from onset to peak |
| **Decay** | How the scream trails off | Envelope analysis |
| **Frequency Profile** | Low growl vs high shriek | FFT analysis, dominant frequency bands |

### Distinguishing Screams from Non-Screams

Need to filter out:
- Talking/conversation
- Coughing/clearing throat
- Ambient noise
- Half-hearted attempts

Approach:
1. **Threshold gate** - Must exceed minimum dB to register
2. **Duration minimum** - True screams sustain >0.5s
3. **Frequency analysis** - Screams have characteristic harmonic content
4. **Onset velocity** - Screams have sharp attack, talking ramps up gradually

## Hardware Options

### Raspberry Pi Choice

| Model | Pros | Cons |
|-------|------|------|
| **Pi 4 (4GB)** | Well-supported by Nerves, plenty of power | Overkill? |
| **Pi Zero 2 W** | Cheap, small footprint, WiFi | Might struggle with real-time audio FFT |
| **Pi 5** | Fastest, newest | Nerves support still maturing |

**Recommendation:** Start with Pi 4 (2GB or 4GB) — rock solid Nerves support, plenty of headroom.

### Microphone Options

| Type | Model Examples | Pros | Cons |
|------|---------------|------|------|
| **USB Condenser** | Blue Yeti, AT2020 USB | Easy setup, good quality | Bulky, overkill |
| **USB Measurement Mic** | Dayton Audio UMM-6 | Flat response, calibrated | Made for this! |
| **I2S MEMS** | INMP441, SPH0645 | Tiny, direct digital, cheap | Requires I2S config |
| **USB Sound Card + XLR** | Behringer UMC22 + SM58 | Pro quality | Complex, expensive |

**Recommendation:** Start with **Dayton Audio UMM-6** ($20-30) — it's literally a calibrated measurement microphone. Or go **INMP441 I2S MEMS** if we want to keep it minimal and embedded.

## Software Architecture (Elixir Nerves)

```
┌─────────────────────────────────────────────────┐
│                 Scream Machine                   │
│                  (Nerves App)                    │
├─────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────┐ │
│  │ Audio Input │→ │  Analyzer   │→ │ Scorer  │ │
│  │  (PortAudio │  │  (FFT/RMS/  │  │         │ │
│  │   or ALSA)  │  │  Envelope)  │  │         │ │
│  └─────────────┘  └─────────────┘  └─────────┘ │
│         ↓                              ↓        │
│  ┌─────────────┐              ┌──────────────┐ │
│  │ Calibration │              │   Display    │ │
│  │   Module    │              │ (LCD/LEDs/   │ │
│  │             │              │  Phoenix?)   │ │
│  └─────────────┘              └──────────────┘ │
└─────────────────────────────────────────────────┘
```

### Key Libraries/Dependencies

- **Nerves** - Embedded Elixir framework
- **ex_alsa** or **PortAudio NIF** - Audio capture
- **Nx** - Numerical computing (FFT, matrix ops)
- **Membrane** - Media processing framework (alternative approach)
- **Phoenix LiveView** - Web dashboard for calibration/display (optional)

### Audio Processing Pipeline

1. **Capture** - 44.1kHz or 48kHz, mono, 16-bit
2. **Buffer** - Ring buffer, ~50ms chunks for real-time
3. **Analysis per chunk:**
   - RMS → dB conversion
   - FFT → frequency spectrum
   - Onset/offset detection
4. **Scream detection** - State machine (idle → attack → sustain → decay → idle)
5. **Scoring** - Aggregate metrics into final score

## Scoring Ideas

Could go multiple directions:

### Simple Score (0-100)
Weighted combination of peak dB, duration, sustain.

### Category Scores
- **The Banshee** - Highest pitch
- **The Earthquake** - Lowest, most guttural
- **The Marathon** - Longest sustained
- **The Spike** - Loudest peak
- **The Opera** - Best overall "quality"

### Leaderboard
Store high scores locally, maybe sync to a server later for global leaderboards.

## Development Phases

### Phase 1: Proof of Concept (NOW)
- [ ] Set up Nerves dev environment
- [ ] Get audio capture working on Pi
- [ ] Basic dB measurement display
- [ ] Serial output or simple LED feedback

### Phase 2: Analysis Engine
- [ ] FFT integration for frequency analysis
- [ ] Scream detection algorithm
- [ ] Duration and envelope tracking
- [ ] Basic scoring system

### Phase 3: Polish
- [ ] Calibration routine
- [ ] Display/feedback system (LCD? LED strip? Web UI?)
- [ ] Score persistence
- [ ] Sound effects/feedback

### Phase 4: Physical Build
- [ ] Enclosure design
- [ ] Sound proofing research
- [ ] Integration testing

## Decisions Made

| Question | Decision | Notes |
|----------|----------|-------|
| **Microphone** | USB measurement mic | Easy setup, size not a concern |
| **Display** | LCD screen | Score + leaderboard display |
| **Interaction** | Auto-detect | No button, just scream and it captures |
| **Feedback** | TBD | Real-time meter vs just final score |
| **Score persistence** | TBD | Local SQLite likely |
| **Multiple profiles** | TBD | Later feature |

## Resources

- [Nerves Project](https://nerves-project.org/)
- [Elixir Nx](https://github.com/elixir-nx/nx)
- [Membrane Framework](https://membrane.stream/)
- [Sound Pressure Level basics](https://en.wikipedia.org/wiki/Sound_pressure)
- [Audio onset detection](https://musicinformationretrieval.com/onset_detection.html)

## Shopping List (Phase 1)

- [ ] Raspberry Pi 4 (2GB or 4GB) - ~$45-55
- [ ] MicroSD card (32GB+) - ~$10
- [ ] Power supply (official Pi 4 PSU) - ~$8
- [ ] Dayton Audio UMM-6 USB mic - ~$25
- [ ] (Optional) Small LCD display - ~$15-25
- [ ] (Optional) LED strip for visual meter - ~$10

**Total Phase 1 estimate: ~$90-130**

---

*Let's build something to scream about.*
