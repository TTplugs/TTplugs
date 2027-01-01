# TTplugs

Plugins and tools for samplers and drum machines.

| Hardware | Public downloads |
| --- | --- |
| [Isla Instruments S2400](#isla-instruments-s2400) | 26 LV2 plugins · Full bundle and 15 project downloads |
| [Akai MPC](#akai-mpc) | No public downloads yet |
| [Roland SP-404MKII](#roland-sp-404mkii) | No public downloads yet |

## Isla Instruments S2400

**[Download all 26 plugins in one ZIP · CPU1 · ARM64 · 748 KiB](https://github.com/TTplugs/TTplugs/releases/download/s2400-pack-cpu1/S2400-LV2-26-CPU1-ARM64.zip)**

All 26 plugins include the CPU1 optimizations. VinylTT keeps the R2 Dust engine. You can also download the 15 projects separately below.

[Instruments](#instruments) · [DrumSynth](#drumsynth) · [Tape and vinyl](#tape-and-vinyl) · [TT-20](#tt-20) · [Dynamics and bass](#dynamics-and-bass) · [Installation](#installation)

Click a plugin name for its panel layout and listening guide. The **ZIP** links download S2400 builds.

### Instruments

| Plugin | What it does | Download |
| --- | --- | --- |
| [HydraTT](https://github.com/TTplugs/HydraTT/blob/main/docs/HydraTT.md) | Polyphonic wavetable synth with legato and smooth transitions between tables. The four new controls follow the original 29. | [ZIP](https://github.com/TTplugs/HydraTT/releases/download/s2400-cpu1/HydraTT-S2400-CPU1-ARM64.zip) |
| [TT6](https://github.com/TTplugs/TT6/blob/main/docs/TT6.md) | Six-operator synth with FM, ring modulation and wavefolding. FBavg selects either the previous sample or the average of the last two samples for operator 6 feedback. | [ZIP](https://github.com/TTplugs/TT6/releases/download/s2400-cpu1/TT6-S2400-CPU1-ARM64.zip) |
| [vibraphone](https://github.com/TTplugs/vibraphone/blob/main/docs/vibraphone.md) | Each strike excites four resonant modes tuned to the register. Partials near Nyquist fade out to reduce aliasing. Tremolo is adjustable. | [ZIP](https://github.com/TTplugs/vibraphone/releases/download/s2400-cpu1/vibraphone-S2400-CPU1-ARM64.zip) |
| [T-oh-T](https://github.com/TTplugs/T-oh-T/blob/main/docs/T-oh-T.md) | Drum machine with 808 and 909 sounds. The closed hi-hat chokes the open one. Six oscillators drive the 808 cymbals, and MIDI hits start at the requested sample. | [ZIP](https://github.com/TTplugs/T-oh-T/releases/download/s2400-cpu1/T-oh-T-S2400-CPU1-ARM64.zip) |
| [drumTTing](https://github.com/TTplugs/drumTTing/blob/main/docs/drumTTing.md) | Percussion synth with oscillator, click and noise sources. XFade smooths retriggers and OS2x enables oversampling. The first 30 controls keep their positions. | [ZIP](https://github.com/TTplugs/drumTTing/releases/download/s2400-cpu1/drumTTing-S2400-CPU1-ARM64.zip) |

### DrumSynth

One ZIP contains all six instruments. Install each voice separately.

| Plugin | What it does | Download |
| --- | --- | --- |
| [drumsynth-kick](https://github.com/TTplugs/drumsynth/blob/main/docs/drumsynth-kick.md) | Tone sets the initial pitch sweep up to 36 semitones. Its decay is independent of the volume envelope. | [ZIP × 6](https://github.com/TTplugs/drumsynth/releases/download/s2400-cpu1/drumsynth-S2400-CPU1-ARM64.zip) |
| [drumsynth-snare](https://github.com/TTplugs/drumsynth/blob/main/docs/drumsynth-snare.md) | Two resonances with different decay times form the drum body. Noise supplies the sound of the snare wires. | [ZIP × 6](https://github.com/TTplugs/drumsynth/releases/download/s2400-cpu1/drumsynth-S2400-CPU1-ARM64.zip) |
| [drumsynth-hihat](https://github.com/TTplugs/drumsynth/blob/main/docs/drumsynth-hihat.md) | Two independently excited resonant noise bands shape the brightness and body of the hi-hat. | [ZIP × 6](https://github.com/TTplugs/drumsynth/releases/download/s2400-cpu1/drumsynth-S2400-CPU1-ARM64.zip) |
| [drumsynth-tom](https://github.com/TTplugs/drumsynth/blob/main/docs/drumsynth-tom.md) | The two overtones at 1.59 and 2.14 times the fundamental decay independently. | [ZIP × 6](https://github.com/TTplugs/drumsynth/releases/download/s2400-cpu1/drumsynth-S2400-CPU1-ARM64.zip) |
| [drumsynth-clap](https://github.com/TTplugs/drumsynth/blob/main/docs/drumsynth-clap.md) | Tone sets the spacing between noise bursts. The tail has its own envelope. | [ZIP × 6](https://github.com/TTplugs/drumsynth/releases/download/s2400-cpu1/drumsynth-S2400-CPU1-ARM64.zip) |
| [drumsynth-sub808](https://github.com/TTplugs/drumsynth/blob/main/docs/drumsynth-sub808.md) | An 808-style bass voice with glide and last-note priority. It tracks held notes separately on each MIDI channel. | [ZIP × 6](https://github.com/TTplugs/drumsynth/releases/download/s2400-cpu1/drumsynth-S2400-CPU1-ARM64.zip) |

### Tape and vinyl

| Plugin | What it does | Download |
| --- | --- | --- |
| [TTape202](https://github.com/TTplugs/TTape202/blob/main/docs/TTape202.md) | Four-head tape echo with tempo divisions, variable speed and control over echo tails when switching modes. | [ZIP](https://github.com/TTplugs/TTape202/releases/download/s2400-cpu1/TTape202-S2400-CPU1-ARM64.zip) |
| [LosTT](https://github.com/TTplugs/LosTT/blob/main/docs/LosTT.md) | Blend twelve tape colour profiles and adjust the stereo spread of speed fluctuations and dropouts. | [ZIP](https://github.com/TTplugs/LosTT/releases/download/s2400-cpu1/LosTT-S2400-CPU1-ARM64.zip) |
| [MelloTTape](https://github.com/TTplugs/MelloTTape/blob/main/docs/MelloTTape.md) | Mellotron-style degradation with a stereo history buffer for long tape stops. Pressing Stop captures the current tempo. | [ZIP](https://github.com/TTplugs/MelloTTape/releases/download/s2400-cpu1/MelloTTape-S2400-CPU1-ARM64.zip) |
| [VinylTT](https://github.com/TTplugs/VinylTT/blob/main/docs/VinylTT.md) | R2 adds granular surface noise to Dust. The effect also models periodic scratches, speed fluctuations and turntable braking. | [ZIP](https://github.com/TTplugs/VinylTT/releases/download/s2400-cpu1/VinylTT-S2400-CPU1-ARM64.zip) |
| [Origen](https://github.com/TTplugs/Origen/blob/main/docs/Origen.md) | Lo-fi sample rate reduction with a fractional clock and interpolation at each capture point, plus saturation, modulation and chorus. | [ZIP](https://github.com/TTplugs/Origen/releases/download/s2400-cpu1/Origen-S2400-CPU1-ARM64.zip) |

### TT-20

One ZIP contains all seven effects. Put them in any order in your signal chain.

| Plugin | What it does | Download |
| --- | --- | --- |
| [TT-20-Noise](https://github.com/TTplugs/TT-20/blob/main/docs/TT-20-Noise.md) | At zero Level the input passes through unchanged. Follow raises the noise with the input level, while Duck lowers it on loud hits. | [ZIP × 7](https://github.com/TTplugs/TT-20/releases/download/s2400-cpu1/TT-20-S2400-CPU1-ARM64.zip) |
| [TT-20-Wobble](https://github.com/TTplugs/TT-20/blob/main/docs/TT-20-Wobble.md) | The delay stays centred as modulation depth changes. Set Depth or Mix to zero for the dry signal. | [ZIP × 7](https://github.com/TTplugs/TT-20/releases/download/s2400-cpu1/TT-20-S2400-CPU1-ARM64.zip) |
| [TT-20-Distort](https://github.com/TTplugs/TT-20/blob/main/docs/TT-20-Distort.md) | Apply one of six distortion curves to a selected frequency band. R1 reduces aliasing and passes the input unchanged at zero Amount. | [ZIP × 7](https://github.com/TTplugs/TT-20/releases/download/s2400-cpu1/TT-20-S2400-CPU1-ARM64.zip) |
| [TT-20-Digital](https://github.com/TTplugs/TT-20/blob/main/docs/TT-20-Digital.md) | The sampling clock preserves phase when the rate changes. The quantiser produces two levels at one bit, four at two bits and eight at three bits. | [ZIP × 7](https://github.com/TTplugs/TT-20/releases/download/s2400-cpu1/TT-20-S2400-CPU1-ARM64.zip) |
| [TT-20-Space](https://github.com/TTplugs/TT-20/blob/main/docs/TT-20-Space.md) | Twelve tuned resonators per channel create a stereo reverb. Focus filters their sum outside the feedback loops. | [ZIP × 7](https://github.com/TTplugs/TT-20/releases/download/s2400-cpu1/TT-20-S2400-CPU1-ARM64.zip) |
| [TT-20-Magnetic](https://github.com/TTplugs/TT-20/blob/main/docs/TT-20-Magnetic.md) | Amount blends the dropouts as well as the tape wear. Smoothing on Amount and Drops reduces sudden level changes. | [ZIP × 7](https://github.com/TTplugs/TT-20/releases/download/s2400-cpu1/TT-20-S2400-CPU1-ARM64.zip) |
| [TT-200-Flux](https://github.com/TTplugs/TT-20/blob/main/docs/TT-200-Flux.md) | Master sets the final blend. Width moves from mono through normal stereo at 1 to the difference between channels. | [ZIP × 7](https://github.com/TTplugs/TT-20/releases/download/s2400-cpu1/TT-20-S2400-CPU1-ARM64.zip) |

### Dynamics and bass

| Plugin | What it does | Download |
| --- | --- | --- |
| [TT609](https://github.com/TTplugs/TT609/blob/main/docs/TT609.md) | Stereo compressor and limiter inspired by the 33609, with dual-stage automatic recovery, a direct dry path and smooth switching. | [ZIP](https://github.com/TTplugs/TT609/releases/download/s2400-cpu1/TT609-S2400-CPU1-ARM64.zip) |
| [TT-Rider](https://github.com/TTplugs/TT-Rider/blob/main/docs/TT-Rider.md) | Tracks bass notes between 30 and 300 Hz to even out their levels. Live applies the correction earlier and port 14 reports latency to the host. | [ZIP](https://github.com/TTplugs/TT-Rider/releases/download/s2400-cpu1/TT-Rider-S2400-CPU1-ARM64.zip) |
| [TT-Renaissance](https://github.com/TTplugs/TT-Renaissance/blob/main/docs/TT-Renaissance.md) | Generates second and third harmonics independently in two bass bands. Orig fades the original bass back in. | [ZIP](https://github.com/TTplugs/TT-Renaissance/releases/download/s2400-cpu1/TT-Renaissance-S2400-CPU1-ARM64.zip) |

### Installation

1. Extract the ZIP. Back up any previous versions outside the plugin folder.
2. Copy the `.lv2` folders you want to the card’s plugin directory. Keep each `.so` file and both `.ttl` files together.
3. Rescan plugins on the S2400. Start at low volume and check saved settings on a copy of your project.

The builds were tested on Linux ARM64 under QEMU at 44.1 and 48 kHz. Testing on a physical S2400 is still pending.

### S2400 tools

**[Download TT6 Converter R1 (HTML)](https://github.com/TTplugs/TT6_Converter/releases/download/tt6-r1/TT6-Converter-R1.html)** · [Source and documentation](https://github.com/TTplugs/TT6_Converter)

Open the HTML file in your browser to convert DX7 SysEx voices to TT6 R1 presets in FXP or JSON format. You can export an entire bank as a ZIP. The converter works offline.

[Browse S2400 repositories](https://github.com/search?q=user%3ATTplugs+topic%3As2400&type=repositories) · [Back to top](#ttplugs)

## Akai MPC

Projects for standalone MPC hardware will appear here when available.

[Browse MPC repositories](https://github.com/search?q=user%3ATTplugs+topic%3Ampc&type=repositories) · [Back to top](#ttplugs)

## Roland SP-404MKII

Future SP-404MKII downloads will include the supported firmware version and instructions for each project.

[Browse SP-404MKII repositories](https://github.com/search?q=user%3ATTplugs+topic%3Asp404mk2&type=repositories) · [Back to top](#ttplugs)
