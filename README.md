# NanoSonic

> [!IMPORTANT]
> **This project is archived. I recommend using [my Auxio fork](https://github.com/ndellagrotte/Auxio) instead** ([downloads](https://github.com/ndellagrotte/Auxio/releases)).
>
> NanoSonic was basically a tech demo for its integrated EQ and EQ wizard. I never really wanted to build an entire music player from scratch as a complete noob at Android dev, but I don't regret it at all. It was fun, and a great learning experience.
>
> The fork has an even more polished EQ experience than NanoSonic, and it supports 32-bit audio too. It's the best of both worlds: my EQ tech and UI, inside Alexander's much more polished music player, [Auxio](https://github.com/OxygenCobalt/Auxio).
>
> If you'd rather stream than play local files, check out [Metrolist](https://github.com/MetrolistGroup/Metrolist), a really good YouTube Music frontend. I also did its EQ implementation, which was largely ported from NanoSonic's own code.

**A minimalist, offline-first Android music player with accessible and powerful parametric EQ**

NanoSonic is a lightweight, privacy-focused local music player for Android. It is primary designed as a FOSS alternative for users who want professional-grade EQ without the cost of proprietary solutions such as [Poweramp (20$)](https://play.google.com/store/apps/details?id=com.maxmpz.audioplayer.unlock), [Neutron ($13)](https://play.google.com/store/apps/details?id=com.neutroncode.mp), and [UAPP (USB Audio Player PRO) (8$)](https://play.google.com/store/apps/details?id=com.extreamsd.usbaudioplayerpro).

NanoSonic offers professional-grade parametric EQ and provides device-specific profiles sourced from the [AutoEQ](https://github.com/jaakkopasanen/AutoEq) project. These profiles are locally stored and can be imported through our user-friendly setup wizard at any time, regardless of internet connection or the user's level of technical proficiency.

Unlike external EQ apps such as [Wavelet](https://play.google.com/store/apps/details?id=com.pittvandewitt.wavelet&hl=en_US) that require additional configuration, NanoSonic provides integrated, powerful equalization that works seamlessly with your music library out of the box.

[![Android](https://img.shields.io/badge/Platform-Android-green.svg)](https://www.android.com/)
[![Material You](https://img.shields.io/badge/Design-Material%20You-blue.svg)](https://m3.material.io/)
[![Offline](https://img.shields.io/badge/Mode-Fully%20Offline-orange.svg)]()

---


## Screenshots

<p align="center">
    <img src="screenshots/shot2.png" width=490>
    <img src="screenshots/shot1.png" width=490>
</p>

---

## ✨ Key Features

### 🎚️ Studio-grade Parametric Equalization
- Full parametric EQ support with per-band frequency, gain, and Q (bandwidth) support
- Support for peaking, low-shelf, high-shelf, lowpass, and highpass filters
- Real-time audio processing with minimal latency


### 🎧 Integrated AutoEQ Profiles
- **Integrated AutoEQ database** for offline access of profiles supporting thousands of headphones and IEMs
- **User-friendly import wizard** for quick EQ profile setup
- **Custom profile import** supporting industry-standard parametric EQ profile format

### 🎵 Gapless Playback
- Seamless transitions between tracks
- Configurable gapless modes:
    - **Enabled for Albums** (default)
    - **Enabled** - Gapless playback everywhere
    - **Disabled** - Traditional playback with gaps

---

### Requirements
- Android 13 (API 33) or higher
- Storage permission for accessing music files
- Music stored in the default Android music folder: `/storage/emulated/0/Music` or `/storage/emulated/0/Downloads`

### Current Limitations
These limitations exist in the current version:

- **Fixed music directories** - The app only scans the default Android 'music' and 'downloads' directories. Custom directory selection is not currently supported.

### Design Philosophy: Features I Probably Won't Add

NanoSonic is intentionally minimal and offline-focused. The following features are **not planned** and will likely never be implemented:

❌ **Android Auto**

❌ **Playlist Creation/Management** 

❌ **Internet-Dependent Features**

---

## 🛠️ Technical Details

### Audio Processing
- **Sample Rate**: Adaptive (matches device/file sample rate)
- **Bit Depth**: High-resolution end to end. 16-bit, 24-bit, 32-bit and float sources are equalized in 64-bit
  precision and sent to Android as 32-bit float, so 24-bit files keep their full resolution and EQ boosts don't clip
  in the app (whether the DAC receives 24-bit depends on the device's output path)
- **Latency**: Optimized for real-time playback with minimal delay

### EQ Implementation
- **Filter Type**: Biquad IIR filters (peaking, low/high shelf, low/high pass)
- **Coefficient Calculation**: Based on Audio EQ Cookbook formulas, recomputed whenever the sample rate changes
- **Processing**: Serial cascade of filters in double precision, applied to decoded audio just before ExoPlayer's
  audio sink (whose own processor chain would first convert high-resolution audio to 16-bit)
- **Latency**: Switching profiles takes effect within the audio output buffer (typically a few hundred milliseconds)

### Playback
- Built on Media3: a `MediaSessionService` hosts the player and the app, notification, lock screen and Bluetooth
  controls all talk to the same session.
- Library playback loops the whole library; album playback stops after the last track.
- With gapless playback off, the player pauses for a moment at the end of each track before starting the next one.

### Project Structure
```
core/       Plain Kotlin models (tracks, EQ profiles, settings enums)
data/       Settings, saved EQ profiles, the bundled AutoEQ database, the MediaStore library
playback/   Media session service, controller connection, EQ DSP
ui/         Jetpack Compose screens, navigation and shared components
```
Run the unit tests with `./gradlew testDebugUnitTest`.

---

## 🙏 Acknowledgments

### AutoEQ Project
NanoSonic's parametric EQ profiles are sourced from the [AutoEQ project](https://github.com/jaakkopasanen/AutoEq) by Jaakko Pasanen. AutoEQ provides scientifically measured frequency response corrections for thousands of headphones, bringing them closer to a more widely-preferred Harman sound.

**AutoEQ License**: MIT License  
**Database**: Includes measurements from:
- oratory1990 (Reddit)
- Crinacle
- RTINGS.com
- Super Review
- And many other contributors

### Audio DSP
Built with components from:
- **Audio EQ Cookbook** - Robert Bristow-Johnson's biquad filter formulas
- **ExoPlayer** - Google's media player library for Android

---

## License

[![GNU GPLv3 Image](https://www.gnu.org/graphics/gplv3-127x51.png)](http://www.gnu.org/licenses/gpl-3.0.en.html)

NanoSonic is Free Software: You can use, study share and improve it at your
will. Specifically you can redistribute and/or modify it under the terms of the
[GNU General Public License](https://www.gnu.org/licenses/gpl.html) as
published by the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.
