# ibet2627-sonogramapp
Sonogram app for 2026-2027 TJHSST IBET research project.

This is a browser-based **Real-Time Audio Sonogram (Spectrogram)** Progressive Web App built for a **2026–2027 IBET (Integrated Biology, English, and Technology)** project at **Thomas Jefferson High School for Science and Technology (TJHSST)**.

Collaborators: Valerie Chu, Aarsh Tripathi, Aaryan Bhardwaj, Michael Heredia-Rodriguez

## Overview

This application captures live microphone audio and renders a continuous, 60fps time-frequency waterfall visualization directly in mobile and desktop browsers. Packaged as a Progressive Web App (`manifest.json`), it runs full-screen on iOS and Android devices via GitHub Pages without requiring native App Store installation.

* **Horizontal Axis (X):** Time (scrolling right-to-left at 1 pixel per animation frame).
* **Vertical Axis (Y):** Frequency in Hertz (Hz), mapped linearly from 0 Hz at the bottom to the Nyquist limit (\(f_s / 2\)) at the top.
* **Color / Luminance (Z):** Signal amplitude in decibels (dB), mapped across a dynamic HSL gradient from black/blue (noise floor) to red (peak intensity).

## Technical Specifications

**Audio API**
Web Audio API (`AudioContext`), Live microphone stream via `navigator.mediaDevices.getUserMedia`
**FFT Size**
`2048` samples, Windowed Fast Fourier Transform via `AnalyserNode`
**Frequency Bins**
`1024` bins (`fftSize / 2`) ≈ 23.44 Hz resolution per bin at a 48 kHz sample rate
**Frequency Range**
0 Hz – 24,000 Hz, Bounded by Nyquist frequency (\(f_s / 2\))
**Dynamic Range**
-100 dB to -30 dB, Quantized to 8-bit unsigned integers (`0`–`255`)
**Time Smoothing**
`0.0` (`smoothingTimeConstant`), Raw frame-by-frame spectral output without temporal averaging
**Rendering Engine**
HTML5 Canvas 2D, Hardware-accelerated frame loop via `requestAnimationFrame`
**Color Mapping**
Dynamic `HSL`, Hue = 240° --> 0°, Saturation = 100%, Lightness = 0% --> 60%
**Dependencies**
None, 100% vanilla HTML5, CSS3, and ES6+ JavaScript
**Deployment**
GitHub Pages + PWA Manifest, HTTPS-enabled standalone mobile web app (`display: standalone`) |
