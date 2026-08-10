========================================================================
                           SPECTRAL GARDEN — ETHERFORGE HARMONICS
========================================================================

Hybrid Spectral Analysis • Harmonic Excitation • Additive Resynthesis
Built with JUCE • VST3 

========================================================================

ETHERFORGE HARMONICS is a hybrid spectral‑processing audio plugin combining real‑time
partial analysis, non‑linear harmonic excitation, and additive resynthesis inside
a dark, industrial UI framework. It analyzes incoming audio at the harmonic level
and provides precise control over tonal balance, spectral coloration, and harmonic
structure.

This document outlines the DSP architecture, interface layout, preset system,
and build requirements.

========================================================================

1. DSP ARCHITECTURE
========================================================================

Spectral Garden processes audio through a structured six‑stage pipeline:

[1] Partial Analyzer
    • 512‑point FFT with Hann windowing
    • Parabolic interpolation for peak accuracy
    • Tracks fundamental frequency and 16 harmonic partials
    • Provides real‑time inharmonicity and partial amplitude metrics

[2] Harmonic Exciter
    • Polynomial waveshaping:
      y = x + αx² + βx³
    • Driven by Harmonics and Bias parameters
    • Adds controlled non‑linear harmonic content

[3] Partial Sculptor
    • Selective harmonic bin shaping
    • Parameters:
      - Body (low partial emphasis)
      - Air (high partial emphasis)
      - Tilt (spectral slope)
      - Drive (gain coloration)

[4] Resynthesis Engine
    • Dual‑channel additive synthesizer
    • Generates sine‑wave partials matched to tracked fundamentals
    • Blended with input via global Mix control

[5] Spectral Limiter
    • Partial‑level limiting
    • Global output limiting
    • Prevents digital overs and ensures stability

========================================================================

2. INTERFACE & VISUAL SYSTEM
========================================================================

The UI blends industrial hardware elements with modern spectral visualization:

• Nameplate:
  High‑contrast typography on a carbon‑fiber panel.

• Modular Sections:
  Brushed‑steel framing, grid overlays, and structured parameter groups.

• Bar Visualizer:
  Displays real‑time partial amplitudes and RMS levels.

• Curve Visualizer:
  Shows the active waveshaping transfer curve as parameters change.

========================================================================
3. PRESETS & USER STORAGE
========================================================================

• Factory Presets:
  25 curated presets stored via internal preset structures.

• User Presets:
  Full asynchronous file browsing for saving/loading .etherpreset XML files.

========================================================================

4. SYSTEM REQUIREMENTS
========================================================================

Framework:
    JUCE 8.0+

Plugin Formats:
    VST3, AU, Standalone

Supported Platforms:
    macOS (Xcode)
    Windows (Visual Studio)

========================================================================

5. BUILD INSTRUCTIONS
========================================================================

macOS (Xcode):
    • Open project via CMake or Projucer export
    • Build Release configuration

Windows (Visual Studio):
    • Requires MSVC toolchain
    • Build Release x64 configuration

========================================================================
