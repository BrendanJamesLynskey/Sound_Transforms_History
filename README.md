# Sound Transforms — A History and a Practical Guide

An interactive meta-guide to the family of time–frequency transforms used in audio:
STFT, CWT / DWT, Constant-Q, MDCT, MFCC. Traces how they came to be, how preferences
shifted as tasks and compute budgets changed, what each is good at, and practically
which you should reach for today.

**[→ View the Live Guide](https://brendanjameslynskey.github.io/Sound_Transforms_History/)**

---

## What's Inside

Ten chapters threading together the shared history, the distinct technical
lineages, and the modern practical landscape of the five most important
time–frequency transforms used in sound.

### 1 · Prehistory — Before There Was a Problem
Fourier (1822), Helmholtz (1857), Schuster's periodogram (1898),
Nyquist–Kotelnikov–Shannon, Stevens-Volkmann-Newman's mel scale (1937), and
Gabor's 1946 logons — the conceptual seed from which all later transforms grow.

### 2 · The STFT Era — Gabor Meets the Computer
Cooley &amp; Tukey (1965), Flanagan &amp; Golden's phase vocoder (1966), Portnoff,
Allen &amp; Rabiner, Harris's window catalogue, Moorer, Griffin &amp; Lim,
Laroche &amp; Dolson. What the STFT got right, what it got wrong.

### 3 · The Wavelet Revolution — Marseille, 1984
Morlet at Elf-Aquitaine, Grossmann's formalism, Kronland-Martinet's 1985 first
real-time wavelet audio on SYTER, Daubechies's orthonormal wavelets, Mallat's
multiresolution DWT, Donoho &amp; Johnstone's denoising.

### 4 · Constant-Q — Log Frequency, Finally
Youngberg &amp; Boll (1978), Judith Brown (1991), Brown &amp; Puckette (1992),
Fujishima's chromagram (1999), Schörkhuber &amp; Klapuri's efficient and
invertible CQTs. The CWT / CQT cousin relationship.

### 5 · The Codec Era — MDCT Eats the World
Princen &amp; Bradley (1986), TDAC, Princen-Johnson-Bradley (1987), MP3 (1993),
AAC (1997), Ogg Vorbis (2002), Opus (2012). Why MDCT rather than STFT inside
every codec on earth.

### 6 · MFCC and the Speech Recognition Era
Bogert–Healy–Tukey's cepstrum (1963), Davis &amp; Mermelstein (1980), the
Rabiner HMM era, the 2012 DNN-ASR transition, the rise of log-mel.

### 7 · The Modern Landscape — Neural Frontends and Learned Features
Log-mel as universal frontend, CQT for MIR neural networks, wavelet scattering,
and SincNet / LEAF learned frontends.

### 8 · Same Signal, Every Lens
The **flagship interactive demo**: a single mixed-music signal (bass + chord +
percussive ticks) analysed simultaneously by STFT, CWT, and CQT, with audio
playback. A comparison table and five transform cards summarise the family
at a glance.

### 9 · Which One Should I Use?
A practical decision tree — nine branches, one per typical audio task,
mapping task to transform. "Teaching a DSP course? → STFT first, always."

### 10 · Today — Preferences, Stacks, and the Road Ahead
Where each transform lives in industry vs research, the trends of the last
decade, and five open questions for the next. Full cross-links to the five
companion guides.

---

## Technical Details

* **Zero dependencies.** Canvas + Web Audio + KaTeX via CDN for math.
* **All maths computed live.** STFT, CWT (Morlet), and CQT are all computed
  in the browser from the same signal for the flagship demo.
* **Audio playback.** Web Audio API — signals synthesised on demand.
* **DPR-correct.** Sharp rendering on Retina/HiDPI displays.
* **Single file.** Everything lives in `index.html`.

---

## Companion Guides

This meta-guide indexes and cross-links the five transform-specific guides:

* [STFT for Sound](https://github.com/BrendanJamesLynskey/STFT_for_Sound) — Gabor, Allen &amp; Rabiner, phase vocoder, Griffin–Lim.
* [Wavelets for Sound](https://github.com/BrendanJamesLynskey/Wavelets_for_Sound) — Kronland-Martinet, Grossmann &amp; Morlet.
* [Constant-Q Transform for Sound](https://github.com/BrendanJamesLynskey/Constant_Q_Transform_for_Sound) — Brown, Brown &amp; Puckette, Schörkhuber &amp; Klapuri.
* [MDCT for Sound](https://github.com/BrendanJamesLynskey/MDCT_for_Sound) — Princen &amp; Bradley, TDAC, codec cores.
* [MFCC for Sound](https://github.com/BrendanJamesLynskey/MFCC_for_Sound) — cepstrum, Davis &amp; Mermelstein, the ASR era.

---

## License

MIT — use it however you like. Attribution appreciated but not required.
