# Design

This SpeakJet emulation (the second implementation) was first written from
scratch from the SpeakJet User's Manual (revision 1.1, 2004) and recordings
of two AtariVoxes (an AtariVox+, "unit A", and an original AtariVox, "unit
B") playing the VoxRecord and VoxProbe test ROMs (1 to 13 so far) and Man
Goes Down. Since 2026-11-03 any source may be used, but every claim is
checked against the recordings of both units before it goes in.
The aim is the smallest model that matches the recordings: a rule wherever a
rule could be found, and a few bytes of parameters per sound where it could
not.

The library is `speakjet.c` (about 2650 lines), which includes a generated
table, `speakjet_tables.c` (7356 bytes of tables, 0.5.7): 72 allophones of 34 bytes,
a second frame for the five voiced stops that have their own (BO EB OB ED
OD), a join term for the few that carry one, and the effects as a 4267-byte stream of parts, each its length, a
byte saying which fields follow, its flags and level, then only the tones and
fields it uses (most parts have no noise, gate, pulse offset or ramp), with
each effect's offset into it and nine bytes of its own (attack, release, a start
burst's level, corner and length, a noise high pass, the bed's scale, a wobble's rate and depth). Frequencies
are in 16 Hz steps and lengths in 5 ms. Compiled with `-O2` the object is
about 60 KB. The measured constants are the fields of `struct tune` in
`speakjet.c`, named below in `code`.

## The chip

**Sample rate.** A tone made at rate Fs and held between samples has images
at k·Fs ± f. From the images of the DTMF tones: unit A 8039 Hz, unit B 8013
Hz. The library uses their mean, `RATE` 8026. The manual's 8192 is nominal.

**The hardware.** The SpeakJet is a Microchip PIC18F1320 with its own
firmware. With no crystal it runs on the PIC's internal 8 MHz oscillator,
calibrated to ±2 %: 2 million instructions a second, so a nominal 8000 Hz
rate is 250 instruction cycles a sample. The two units' rates are 0.5 and
0.2 % fast, each its own oscillator's error, and every length, pitch and tone
scales with it together. The steady 15.7 kHz line in every recording is the
Atari 2600's scanline rate (3,579,545 Hz / 228), identical on both units, not
the chip.

**The chip counts in 8000ths.** Tones programmed as 697 and 1209 Hz come out
at exactly Fs/8000 times that on both units, so the oscillators' phase
increments are computed for a nominal 8000 Hz tick (`NOMINAL`), while the
real tick is 1/8026 s.

**Output stage.** The samples are held between ticks, then pass two poles at
1609 Hz, Q 0.462 (`lpf_fc`, `lpf_q`). Fitted to tones whose level the chip
sets directly: the 12 DTMF pairs' level ratios and VoxProbe 7's single
oscillator at 125, 1000 and 3000 Hz (Serial Control Protocol, volume 31), all
14 within 0.45 dB on both units. The stage runs as the analogue circuit it
is: two real poles (near 1.1 and 2.4 kHz) driven by the held samples, solved
exactly over each stretch between a tick and an output sample, and sampled
at 48 kHz. A bilinear digital filter on the held samples averaged over each
output sample (this library's earlier stage) put every sound's images 1–8 dB low
between 5 and 14 kHz, the cost of its warping and the average's droop;
running the analogue stage improved every sound. It then left the
images 1 dB low at 6 kHz and 3.7 dB low at 13.6 kHz, which one real zero near
12 kHz fits band by band; scored at 9, 12, 14 and 16 kHz, 14 is best
(`LPF_ZERO`). It costs no state: the output is the second pole's value plus its
input's lead over it, scaled by the second pole over the zero. The same direct tones show that the
oscillator volumes and the master volume (register 7) are exactly linear
(both units, to 0.1–0.4 dB), and that oscillators 4 and 5 sit 6 dB under 1
to 3. There is no output quantiser (`quant` 0): both chips put out their
quiet consonants and the stops' tails whole, far below a 48th of full scale.

## The voice

**Voicing period.** From VoxProbe 2 (AW at every Pitch 0–254, both units):
the period is an integer number of ticks, so f0 plateaus (Pitch 157–160 all
give 157.6 Hz). The voice counts a 16-bit phase up by floor(Pitch · 65536 /
8000) a tick and starts a pulse when it wraps: N = floor(65536 / step) + 1,
which matches every Pitch where floor(Fs / Pitch) + 1 missed 27 of them, and
gives the twelve one-tick-long rates (the default Pitch 88's 92 ticks among them)
without a list.

**The voicing pulse.** VoxProbe 3 holds 18 vowels, nasals and liquids at
Pitch 40, where each pulse stands alone. Averaged pulses are identical on
both units to the sample. Fitting a forward model (formant sines restarting
at the period, under a shared envelope, through the hold and the output
stage) to them: the envelope steps to full at once and falls linearly over
about 7 ms (`env_rise` 0.5, `env_fall` 58 ticks). With the formants, levels
and phases held from the body of the pulse, the envelope's value at each of
the first eight ticks was fitted free; on both units it is zero for a few
ticks and then 0.8–1.0 at once. Every formant restarts each period (the phase
step from pulse to pulse is zero at every pitch), all three at one phase, the
same for every sound. Swept across every steady vowel and nasal on both units
(the harmonics' mean error against the chip), zero is best: 2.01 dB, rising
to 2.16–2.19 at ±0.025 cycle and 4.5 at 0.1; half a cycle only flips the
sign. The pulse starts downward on both units (every vowel at Pitch 20).

**No offset.** The library's frame still has room for an envelope-shaped
term beside the sines at 0 Hz, but every sound's value is zero: in the raw
spectra the chip has no fundamental energy from it (UH's first harmonic is
−10 dB on the chip).

**The voice is exactly periodic.** At Pitch 88 every vowel and nasal's period
holds to one 48 kHz sample on both units, and the gaps between harmonics sit
30–60 dB under them. There is no noise floor under the voice and no jitter in
the formants (`floor` and `jitter` 0; at 0.05 and 0.03 they filled those gaps
to 15–30 dB). Vowels only: a nasal's pulses differ from one another above 700 Hz (0.73–0.83 alike, vowels
0.95–1.00), so every nasal carries a noise band (0.5.3), and so does a voiced stop's bar (BE BO in place of
its weak F2 F3, `LBAR_*`; DE DO ED OD beside them, `BAR_*`).

**Allophones.** Each is a kind (vowel, nasal, glide, voiced fricative,
fricative, stop, voiced stop, affricate), three formants (frequency and level
0–31), a noise band (centre, half width, level), its length, its Repeat copy
length and a level byte. A glide carries the two allophones it runs between:
the first frame holds for a fifth of the sound, the move takes the next seven
tenths, the second frame holds the last tenth. The formants never jump (0.5.5): a sound starts from where the
last voiced sound left them, held through a hiss and through a pause under 70 ms (`fhold`); SE and TT set
them to the alveolar locus, F1 400 Hz and F2 1600; a pause of 70 ms or more clears them, and after one the
sound starts at its own formants with no level, not sweeping up from 0 Hz. A vowel moves at a rate, 5 ms
per ERB of F1/F2 distance (never under `transition`, 25 ms), stretched by Speed and Slow; the other kinds
move over `transition`, a nasal after a sound in 5 ms. An idle chip (nothing playing, the buffer empty) has
stopped its voice: the next sound starts from silence, the formants held for the first 70 ms of idleness as
through a short pause and the sound before forgotten after that (`idle`, `forget_context`; 0.5.10 - before it a
phrase after a silence joined on to the last phrase's final sound, and the AtariVox test ROM's second
"testing" read as "resting").

**Noise.** The chip's hiss is Gaussian-distributed to the sample on both
units (kurtosis 2.8–3.2, 4–5 % of samples beyond two sigma), not a tone whose
frequency is thrown about (that has a constant envelope: kurtosis 1.9,
nothing beyond two sigma). So the noise is white noise through a two-pole
resonance at the tick rate, centre and bandwidth per sound, with its gain
holding the output power constant whatever the band. Read off the chip's
spectra: FF is flat to the stage's rolloff; SE, TS and ZZ resonate at the top
of the band (about 3.8–4 kHz), SO at 3.6 kHz; SH at 2.9 kHz, CH 3.1, JH 2.8,
TH 2.3, ZH 2.2, DH 2.0, HE 1.7, VV 1.6 kHz; WH at 800 Hz; PE and PO are
low-passed. CH is unvoiced (no periodicity at the pitch period on either
unit). The allophones' noise is high-passed twice at 400 Hz (6–21 dB too much
under 400 Hz without it, every unvoiced fricative on both units), with a corner
of its own where measured (`hp`: PE, PO); WH carries a white floor 30 dB under
its band (`wf`); SE, SO and SH start on a 16 ms burst of low noise (`th`, `tc`;
`th` is /64 of the band since 2026-11-07 — at /256 the byte could not reach the
chip's burst, twice what SE had); TS's release decays to `nd`/256 of its band
over its length, evenly in dB and on the band alone, the white floor holding (0.5.6; both units: 1.5-8 kHz falls
17-18 dB across the sound, 300-1500 Hz 6-8; until 0.5.6 it scaled the whole frame, linearly).
These came from the band × time audit: library minus chip, 24 log bands × 2.5 ms,
against the chip's own take-to-take spread (technical manual 1.8, 1.10).

An apparent match of the noise waveform between takes was the recordings' mains hum; above 500 Hz the takes
are independent (technical manual 5).

**Stops.** A closure (`closure` 30 ms, scaled with Speed, or the stop's own `cl`:
lined up on the release, BE BO DE DO's bar is 50–55 ms, the final stops' 5–16)
in which the sound before fades away (both units fall 30 dB over 50–60 ms at
Speed 114 and twice that at Speed 60, with no cut to silence); a voiced stop
hums through it on its first formant with the upper ones weak (×0.12): both
units open BE, BO, DE, DO, GE and GO on a voice bar 2–9 dB under the release (from silence BO first sounds 9 ms
of its bar with a weak F1, then 2 ms of silence: `BO_PRE`, 0.5.7),
part noise above 700 Hz except on the velars (0.5.3). From silence the bar is there at once. A stop may have its own bar fade-in and
level (`ba`, `bl`) and release level (`rl`); stops and fricatives may open on a
louder onset (`ob`, `og`). Then the burst and release, which is the measured
length. After a sound the closure lasts at least `JOIN_CLOSURE` (45 ms); after a nasal it goes nearly silent
(`NASAL_CLOSURE`, `NASAL_FADE`, `NASAL_BAR`, `NASAL_RAMP`: technical manual 6.4, fitted on Man Goes Down). Rules
marked ASSUMPTION in the code (GO's release before OW, a voiced stop into a vowel trimmed by F2 distance and its
closure capped at 30 ms when no Slow is involved) are listed in the technical manual, section 6.8.

## Time

**Length.** A sound's length does not depend on whether it is streamed, sent
alone, or followed by pauses (VoxProbe 5 sections 2–4 agree to 5 ms). Above Pitch 88 a vowel or glide runs longer
(ASSUMPTION, 0.5.0: linear in Pitch, 16 % at 150, from VoxProbe 7's three vowels at Pitch 150 on both units). It is not the manual's length: vowels play about twice it, diphthongs
1.3×, the K stops 0.75×. So each allophone carries its measured length at
Speed 114. Speech follows the effects' law below Speed 114, (147 − Speed) / 33 (`fx_speed_a`, `fx_speed_b`;
VoxProbe 12: AY and IYUW ×1.21 at Speed 108), and (162 − Speed) / 48 from 114 up (`speed_a`, `speed_b`); the effects
use (147 − Speed) / 33 throughout, fitted on every effect recording at another Speed (technical manual, section 7).
Fast is ×2/3 and Slow ×4/3 of the played length (`fast`, `slow`; VoxProbe 12, both units), except that Slow on a
plain vowel is ×1.29 (0.5.0, VoxProbe 8's slowed AW and IY on both units); the unvoiced stops and
affricates are unchanged, the voiced stops take Slow but not Fast.

**Joins (rebuilt from VoxProbe 16, 0.5.5).** A sound followed at once by another keeps the voice running: no
release on it and no attack on the next; it is cut short by 15 ms, 30 when both are voiced (`overlap`,
`overlap_v`). A stop on either side takes the 15, and nothing is cut after an unvoiced stop. A vowel, glide, WW
or RR into one of those is cut by `JOIN_A` − `JOIN_K`·d ms plus the two sounds' join terms (`jc`), d the F1+F2 ERB
distance, running on when that is negative (VoxProbe 4, 13 and 16's pairs: 12 ms rms over 20 recorded pairs);
`cross_join` bends the first sound's tail and `cross_segments` finishes the move in the second on one line of
`XJ_A` + `XJ_K`·d ms ending `XJ_END` ms into it. A nasal into a vowel overlaps by 13 ms, MM by 22 (VoxProbe 16, both
units: the handover sits that far before the nasal's own end, whatever the vowel); a vowel into a nasal by 15; LE
and LO take those fixed cuts, not the vowel rule (VoxProbe 16). Every cut scales with Speed and, when the first
sound is slowed, with Slow. Below Speed 114 a vowel or glide's length follows (149.3 − Speed)/35.3 and every
other speech length the speech law (162 − Speed)/48; above 115 the step law, a nasal above 118 and a voiced fricative included. A vowel
or glide after a voiced stop other than GE GO opens at its own level and amplitudes while its formants glide
from the release; a voiced fricative after a pause opens with 40 ms of noise alone, added to its length (not when a Reset came between), and takes the step above
115; an unvoiced stop after a
pause closes 15 ms longer; the longer closure after a sound is DO's (+25 ms) and GO's (+15) only. A voiced sound
into 187 SE bends toward 167 ZZ's formants over its last 40 ms. The rules that had been fitted to Man Goes
Down's phrases (IY, LE, MM, nasal and TT length offsets, the pause-side attack and release rules, the slowed
glide's run-on) were removed in 0.5.5: each was compensating for another, and VoxProbe 16 records every kind of
join alone (technical manual 6.5). Pauses, effects and silence keep
the ramps. The look-ahead steps over Fast, Slow, Stress, Relax and the
two-byte settings, so a pitch byte between words doesn't break a join.

**Repeat.** Each copy lasts the sound's own copy length (a byte per
allophone), measured onset to onset where VoxProbe 4 and 7 repeat it, and
the manual's length elsewhere. A stop's copy is the stop again: a closure
(`copy_closure` 20 ms) then the release. Measured on both units (VoxProbe 4
and 7, the 12 voiced stops at 2 to 5 copies): BE 75, BO 70, DE 60, DO 55, GE
and GO 65, EG and OG 55, OB 60, EB, ED and OD 45 ms. GE, GO and the final
stops close silently between copies (27–35 dB dips, 33–50 dB under 600 Hz);
BE, BO, DE and DO keep their voice bar through it (about 22 dB dips). A
glide's copy glides back from the last copy's end to its first frame and on
(IYRR ×5 rises 1383 → 2083 Hz over its first 60 ms each time on both units);
the glides' copies run 185–290 ms. JH's copy is 80 ms, ZH's 70.

**Level over time.** A sound after silence ramps in over 35 ms and out over
30 (`attack`, `release`); an unvoiced fricative switches in 3 ms, a nasal rises in
25, and a sound may have its own (`aa`, `rr`). A vowel or glide from silence without its own attack ramps from
−12 dB, not from nothing (`PON_FLOOR` 0.25; 0.5.6 had −26 from a per-pulse measurement, 0.5.7 −12 from the first
pulse's 2 ms level on eight sounds, four takes each - technical manual 6.5 records both; a rise by pulse count fitted
Pitch 88 and failed 150). One with an attack of its own still ramps from nothing (a floor there was worse on seven). Since 0.5.0 vowels and glides may have their own attack, 20–60 ms
(technical manual 6.11), shortened in proportion to the pitch period above Pitch 88 and never lengthened below; the
plain vowels' first voicing period from silence is 12 ticks longer (not IH OH; it lands on the silent opening, so
nothing audible changes), and every vowel's pulse falls over 58 ticks (0.5.1's 72 on EY UX UH AW was undone in 0.5.4,
when the score was corrected; the attacks were re-fitted then too); AW fades in over 20 ms (not 45) before an unvoiced sound or LE
and fades over 35 ms after a sound; a true nasal after a sound moves in 5 ms;
198 PE and 199 PO's low pulse swells in over 10 ms. An effect's tone starts within
1–3 ms on both units (`fx_attack` 1 ms, `fx_release` 25), many on a 5 ms click,
and an effect may have its own attack, release and click (the `fxs` table), and
since 2026-11-07 its own noise high pass and a burst length: 253 M1 opens on a
50 ms block of low noise under a hiss that is high-passed at 608 Hz (both units,
every take; an effect's noise was otherwise white to DC).

## Levels

**Each sound's level.** Each sound carries its level as a half-decibel byte
(an effect, a byte per part), set so that its level against the mean of the
twelve steady vowels is the chip's: both VoxRecord units, 150 Hz high-pass on
both sides, the recording's background power taken off. The two units agree
within half a decibel on nearly every sound. The scorers take each recording
at its own level, so fitting can move a sound's loudness freely; it is set
back to the chip's before every refit is judged.

**Volume.** The Volume command: 16 is −15.5 dB, 32 −1.3, 64 −1.1, 96 0, 127
+2.2 (speech at Pitch 20, both units). That isn't linear, though the master
volume register is; whether Volume is that register, with a level-dependent
stage after it, is open.

## Effects

**Parts.** Each effect is one to 29 parts (A5 has the most). A part plays up to three tones,
each sweeping from a start to an end frequency (linearly; `X` geometrically;
`E` settling toward the end), and a noise band, for its length. Flags:

- `V`: the first two tones pulse with the voice and the third runs plain
  beside them; `o`: only the first pulses; `A`: every tone and the noise
  pulse (C0 and M2 are silent between pulses at Pitch 20, both units); `P`:
  the plain tones pulse with the voice's envelope but run on through it
- `i`, `t`, `q`: the pulse's envelope is a sine, triangle or square instead
  of the voice's saw
- `D`: the level decays 35 dB over the part (`decay_db`); `B`: a half-sine
  bump; `F`: a fade, below
- a gate period for the gated ones: its off half dips 8 dB, not to silence
  (`gate_depth` 0.4; C8, C9, both units); `S`: the noise band sweeps with the
  gate, linearly in Hz (238 C8: about 800 Hz to 2.95 kHz and back every 20 ms, both units)
- `W`: the tone wanders in pitch, about 1.5 % rms over tens of ms (M0, both
  units)
- `m`: a tone switching on from silence or off to silence ramps over 3 ms,
  and voicing after unvoiced sound comes in over 3 ms, instead of stepping (a
  step is a broadband click the chip doesn't make: R2, A8); per part, since
  C3's tones do switch sharply on the chip
- `u`: the noise is replaced by a click every voice period through a comb
  that dims (not blacks out) a notch every pulse-rate hertz, 12 dB under a
  noise band of the same byte (B2)

A part may also carry a level ramp across it (`lr`, half-decibels, even in
dB: R2, A0, A7, A9, B1, C8) and an end level per tone (`ve`: R2, A4–A8, B2,
C0, C3, C5, C6), each used only where the chip's part measurably changes
level. An effect may also carry up to three peaking filters (`fxeq`); no
effect uses them in this version.

**An effect's own pulse rate.** Measured pulse by pulse on VoxProbe 4 (Pitch
60, 88 and 150, both units) and VoxProbe 7 (Pitch 40 to 200): an effect's
pulses run at Pitch plus an offset of its own, the same number of hertz at
every Pitch and untouched by Bend, gliding within a part. Each part carries
the offset at its start and end (Hz), read at every pulse; the period is
computed from integers and one division so every compiler gets the same
tick. Each tone under the pulse restarts with it, so the lines are that
rate's harmonics.

**The envelope oscillator.** The manual's synthesizer has a sixth oscillator
that only envelopes the other five, in one of four waveforms (register 8):
saw, sine, triangle, square. VoxProbe 7 drove it directly on both units: the
register-set envelopes run at exactly their frequency and don't restart the
tones, the triangle is a rising ramp and then an instant drop, and the saw's
period is the voice's (above), and an effect's own pulse ceil(8000 / f)
(VoxProbe 9: one tick shorter wherever 8000 / f is whole). The reset default is
the manual's Pitch 88, which runs 92 ticks (VoxProbe 12: identical on every take).
An effect's own envelope does restart
its tones; R5's lines are its envelope's harmonics. The robots (R0 to R9) are
a carrier at about 800 + 300·n Hz beside a low tone and its octave: a tone
at f under a sine or square envelope at f, the carrier running on beside it.

**Steady tones.** A plain tone holds its level: 0.01–0.09 dB rms in its
middle on the DTMF tones, B0, B3, R7 and R9 (`AM_STEADY`); only a wandering
part (M0) also wobbles in level.

**Tones end in a fade.** Every tone effect holds its level and then falls
straight to nothing over about 55 ms, linear in amplitude (−6 dB at half
way, −20 dB at nine tenths), on both units: a part flag (`F`) does that, and
the tables carry the measured hold followed by a 55 ms fading part. B0 is
2600 Hz for 120 ms then the fade; B7 is 2906 Hz for 40 ms, a 10 ms fade and a
5 ms gap, then 3908 Hz.

**DTMF.** D0 to D11 are a rule: the standard DTMF pairs (697, 770, 852, 941
Hz by 1209, 1336, 1477 Hz, in keypad order with 0, * and # on the bottom row)
at equal amplitude, held about 155 ms with the fade. Measured on both units
within 3 Hz of the standard once each unit's rate is divided out, so the rule
carries the standard values and the rate scaling does what the chip's does.

**The effects' bed.** An effect's tones sit over a noise bed. The library makes
it from the signal's change per tick smoothed by one pole at 1.5 kHz
(`BED_POLE`), times noise (`SLEW`): it grows with the tone's frequency up to
there and only with its level above. The DTMF digits set the level, 220 B0,
221 B1 and 228 B8 the corner: unsmoothed, their beds came out 6–9 dB over the
chip's. A plain cut in level or a low-pass without the level put back lost
the digits; the change over two ticks (no corner to choose) has no bed at
4 kHz and lost 227 B7. A steady tone set directly through the Serial Control
Protocol has a bed about −75 dB per bin under it at 125, 1000 and 3000 Hz
alike on both units, far under the effects', and a bed proportional to the
signal alone, set to the steady tones, scores far worse on the effects: the
bed belongs to the effects' playback, not the output stage. Why the chip
makes it is not known. Each effect may scale it (fxs `bs`, percent, 0 = 100; `bscale`): A5 A8 B0 B2 do, from a floor survey against both
units (technical manual 7.5).
Beside it, since 0.5.0, a bed proportional to the signal itself, peak-held over 20 ms (`bedhold`, 0.024): low tones
(A5 A0 A8 R0) need it. In 0.5.4 it doubles under a voiced part that pulses only some of its tones (`vbed`: not `A`,
not smoothed): the robots' chip valleys between harmonics sit 10-15 dB over ours (technical manual 7.5).

**The voice in 0.5.4.** After silence, a pause or an unvoiced sound a plain vowel's second voicing period is 12 ticks long
(`vcount`; 0.5.0-0.5.3 delayed the first pulse instead), but not straight after a voiced stop or nasal (`vafter`). Voiced
speech carries the signal-held noise floor (0.024, as the effects'). A vowel, glide or liquid fading into silence slows its
last periods, up to 14 ticks each over its last 25 ms; AW only when alone. All three fill the valleys between harmonics that
0.5.3 left too deep (technical manual 4.1).

**Joins in 0.5.4.** Measured against a real unit (each unit's phrases against the other's): the alveolar locus (F2 to 1600
Hz into TT, from 1600 Hz out of SE or TT), formants kept across a pause under 70 ms (`prepause`), a nasal handing over to
a vowel 5 ms sooner, a low-F2 vowel ending 15 ms sooner into a nasal, AW's 10 ms fade before a short pause, a slowed
nasal's attack almost at once, TT's release 10 ms longer before a vowel (technical manual 6.2).

**Lengths by neighbour (0.5.4).** Two sounds' lengths depend on a neighbour, from the phrase items: IY straight after
a sound runs 5 ms shorter than from silence, and LE before a sound 5 ms longer than alone; their solo takes keep the
table lengths (technical manual 6.1).

## Commands

**Bend** moves every oscillator by the same 44 Hz per step from 5 (D1's 697
and 1209 both step by 44, as do AW's three formants; `bend_hz`); below 5
there is a further 22 Hz. **Stress**, **Relax** and code 18 change nothing
measurable in length, pitch or level. The pauses are 20, 90, 188, 648, 15, 30 and 59 ms for P0 to P6 (measured,
VoxProbe 1 section 5 on both units, and Man Goes Down's gaps; P2 from VoxProbe 13 section 9; technical manual,
section 8).

**Reading ahead.** At a sound's release (an effect's closing fade, else its last
`READ_AHEAD_MS`, 30 ms) the library takes the command after it early, if it is a
Speed or a Volume (`read_ahead`): Volume applies at once, and Speed rescales the
rest of the sound's segments. The command is then retired with the sound. Pitch
and the modifiers are left to run in their turn, and a pause doesn't read ahead.

## The Serial Control Protocol

The manual's control mode is modelled for what the AtariVox can reach. Every
byte passes the SCP module before the buffer: `\` and a digit enters control
mode (only node `0`, the AtariVox's), `\` and anything else or `X` leaves it,
and inside it every byte is single and acts at once, never through the
buffer. Digits build a decimal value (`A`–`F` are counted, not added); `H`
sets the memory type and `J` the address; `N` writes memory type 0, the
synthesizer's registers: 0–5 in hertz (up to 3999), 6 the distortion and 8
the envelope control (0–255), 7 the master volume (the MSA's Volume, up to
127), 11–15 the oscillator volumes (0–31). `R` empties the buffer while the
sound playing plays on, `S` stops the MSA taking from the buffer until `T`,
and `W` is a power-on reset.

Between the MSA's sounds the registers play: five sines at registers 1–5 and
11–15, 4 and 5 at half the amplitude of 1–3 (6 dB under, as measured), oscillators 1–3 under the envelope oscillator when register 8's bit 6
is set (restarting with each of its pulses, as the voice's formants) and 4
and 5 half under it with bit 7; the envelope runs at register 0's rate with
the effects' period rule. Register 6 spreads 4 and 5 into noise round their
frequencies. There is no bed under a register tone (57 dB down, VoxProbe 10).
The level is `SCP_DB` 5.9 dB over the effects' tones (VoxProbe 9, both
units: the 1000 Hz tone at volume 31 against 235 C5). Unmeasured and guessed:
the distortion's law (here a random frequency error of up to its value / 255
a tick) and the envelope at 0 Hz (here silent).

## Fitting

The allophone and effect numbers were first read off the recordings (formant
peaks, band edges, lengths, levels) and refined against the recordings with
three scores: the spectrum (the whole sound's spectrum error, rms dB, or the
harmonics' for a voice), E (the spectrum, the time-frequency cells and the
level over time together, rms dB, on the VoxRecord solo takes) and P (the
perceptual score, the mean over every recording of the sound, the better
judge). All three add the recording's own background to the library's render
before comparing. For 0.5.0 one measure replaced them: the render's spectrogram at six resolutions (1.3–43 ms)
against the chip's four takes of the sound (both units), each take's background subtracted, scored at the best of
shifts of −12..+12 ms round the onset and divided by the takes' own leave-one-out spread, so 1.0 is "as far from the
chip as another take of it"; a rule ships only when no sound scores worse under it (technical manual 6.11, 12.5).
Since 2026-11-20 the judge is X2, a weighted mean of five views each calibrated the same way (coarse level by third
octave and 20 ms block, the whole spectrum's shape, spectrograms at 2048 and 64 points, level over time); since
0.5.6 both sides carry the recording's background (technical manual 12.8). For 0.5.6 every sound was refitted with
its placement locked to the chip's and its start and end charged band by band, each result kept only if X improved
with its structure findings, timing flags, dropouts and level over time no worse, and its picture checked against
both units; where the final best failed, the newest earlier best that passed was taken. Since 0.5.7 each sound's
picture (graphs/gallery) carries the excess - ours against all four takes, coloured only where it is outside their
spread - and its score XE, read beside X (technical manual 12.9). Since 0.5.8 X judges against unit A alone: VoxProbe 17's
three rounds of each sound, one session, with vrnA, the same unit in an earlier session, so the spread includes what
changes from one power-up to the next (technical manual 12.10). Fits since 0.5.8 that touch an allophone score the
glides and phrase items built from it too, and a step is kept only if none of them gets worse.

Each sound's numbers are annealed inside its measured structure (kind,
lengths, parts, tones and flags fixed; formants within ±10 % and kept in
order, levels within a factor of 2, the level byte within ±6 dB), on its own
recordings, its probe recordings and the connected recordings containing it.
A result is judged with its level set back to the chip's, and ships only if
it gains without losing beyond a small margin elsewhere, the same rules for
allophones and effects, scored at four frame delays with the best kept: the
spectrum no more than 0.2 worse, and E 0.1 better with P no more than 0.02
worse, or P 0.1 better with E no more than 0.05 worse, or P 0.01 better with
E no worse, or P 0.05 and the spectrum 0.2 better with E no more than 0.1
worse. An allophone's P in connected speech must also be no more than 0.02
worse, and the level must stay the chip's. Drawn sounds (structure redrawn
from the spectrograms) have their own gate: the drawn lines must match
better, the envelope no more than 0.1 worse and the spectrum no more than 1.0
worse. Every
ship rebuilds the C library and the Go port and checks that they render the
same samples.

## What is not modelled

The Serial Control Protocol's EEPROM (memory type 32), its `V` command (the
chip says "Ready"; the phrase is unmeasured), baud rate and detune; Wait, the
port commands and the EEPROM phrases;
the demo mode; the Stress and Relax commands; the mixer's limit of 63 on the
three oscillators' volumes (`clip` 0); the output's second harmonic under the speech sounds (`dist2`, `dist3` 0;
the effects carry a second-order term of 0.07 since 0.5.0); why Man Goes Down's pitch sounds late (VoxProbe
15: a Pitch command takes effect at the next sound on both units, as here; technical manual 9.1). Known to be off:
the effects' bed (above), and the nasals' pulse: at Pitch 40 NGE's first
formant dies away more slowly than the library's and its skirt ripples every
300 Hz, NGO's falls sooner and then beats, while LO matches the chip to a
decibel.
