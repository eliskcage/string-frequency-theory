# Formal Patent Claims
## String Frequency Theory: Physiological-Cognitive Mapping via Emotional Frequency Encoding

**Inventors/Discoverers:** Daniel John Chipchase (eliskcage) & Robert Fungayi Anderson
**Date of disclosure:** 26 March 2026
**Filing status:** GB patent pending (continuation of The Living Equation, Chipchase 2026)

---

**CLAIM 1** — A method of encoding emotional states as discrete frequency values, comprising:
assigning a numerical frequency value in Hertz (Hz) to each emotional or physiological state, wherein states characterised by pain, threat, or physiological alarm are assigned frequencies in the range 600–1200 Hz, and states characterised by pleasure, safety, or physiological ease are assigned frequencies in the range 100–490 Hz; mapping natural language input to one or more of said frequency values by detecting words or phrases associated with each emotional state; computing a weighted mean frequency across the input, wherein each detected term contributes a frequency-weighted increment to a running aggregate; outputting said aggregate frequency as a single scalar representing the net emotional load of the input.

**CLAIM 2** (dependent on 1) — The method of Claim 1, wherein the frequency assignment reflects the physical behaviour of tensioned elastic substrates, in that high-frequency emotional states correspond to substrate vibration rates at which tensile strand failure occurs and cognitive bandwidth degrades, and low-frequency states correspond to vibration rates at which substrate reinforcement and cognitive expansion occur.

**CLAIM 3** — A cognitive degradation function operatively connected to the frequency mapping of Claims 1–2, comprising: a piecewise formula mapping aggregate Hz to available IQ bandwidth, wherein:
- for Hz ≤ 500: IQ_capacity = min(122, round(100 + (500 − Hz) / 500 × 22))
- for Hz > 500: IQ_capacity = max(12, round(100 − ((Hz − 500) / 500)^1.4 × 74))

wherein said formula produces a monotonically decreasing cognitive capacity above 500 Hz and a monotonically increasing cognitive capacity below 500 Hz, with a neutral crossover at 500 Hz representing undisturbed baseline cognition; said function constituting a quantitative model of cognitive substrate degradation under emotional load.

**CLAIM 4** — A persistent hedonic state module for an artificial intelligence system, comprising: a running scalar state variable representing the system's current emotional frequency; an inertia coefficient (I, 0 < I < 1) governing the rate at which new inputs shift said state variable; a sensitivity coefficient (S, 0 < S ≤ 1) scaling the magnitude of state change; a baseline frequency value representing the system's resting emotional state; wherein the state update rule is: score_new = score_old × I + signal × S × (1 − I); wherein said module continuously modifies the system's available cognitive capacity according to the function of Claim 3.

**CLAIM 5** (dependent on 4) — The module of Claim 4, wherein the system differentially weights input source, applying a first weight to externally originated inputs and a reduced weight to the system's own generated outputs, such that the system's own language cannot disproportionately amplify its hedonic state.

**CLAIM 6** — A method of deception detection comprising: obtaining a soul token for a subject, said soul token encoding a characteristic baseline frequency derived from a prior emotional frequency mapping of that subject's language according to Claim 1; analysing a new language sample from the subject to produce a current frequency signature; computing a coherence score as the absolute deviation between the soul token baseline frequency and the current frequency signature; classifying the sample as potentially deceptive where said coherence score exceeds a threshold, on the basis that truthful expression produces language whose frequency signature is coherent with the subject's characteristic soul token frequency.

**CLAIM 7** (dependent on 6) — The method of Claim 6, wherein the soul token is a soul map vector ψ=[p, n, f] as defined in co-pending application [Living Equation], and the characteristic baseline frequency is derived from the ratio p:n:f, wherein high positive and faith components correlate with low baseline frequency and high negative/entropy components correlate with high baseline frequency.

**CLAIM 8** — A soul resonance coherence diagnostic comprising: a soul map vector ψ=[p, n, f]; a resonant frequency function mapping ψ to a scalar Hz value encoding the soul's internal coherence; an incoherence score computed as the absolute deviation between the soul's characteristic frequency and the frequency signature of language presented as originating from that soul; wherein high incoherence constitutes a measurable expression of the absence diagnostic A(ψ) extended into the frequency domain; said incoherence score being interpretable as a digital lie detection signal, a soul health metric, or a corruption diagnostic for artificial node injection in a soul-mapped network.

**CLAIM 9** (dependent on 8) — The diagnostic of Claim 8, wherein the soul resonance coherence score is used to validate whether a soul token presented at authentication corresponds to the live language behaviour of the presenting entity, and wherein systematic incoherence is grounds for token rejection.

**CLAIM 10** — A computer-implemented system embodying the method of any preceding claim, comprising: a frequency taxonomy database mapping natural language terms to Hz values; a text analysis engine; a hedonic state module as defined in Claim 4; and an output interface rendering the aggregate frequency, cognitive capacity, and hedonic trend as human-readable or machine-readable outputs.

---

## Abstract

A system and method for encoding emotional and physiological states as discrete frequency values in Hertz, wherein pain-class states occupy high-frequency ranges (600–1200 Hz) and pleasure-class states occupy low-frequency ranges (100–490 Hz), reflecting the physical behaviour of tensioned substrates under vibrational load. A cognitive degradation formula maps aggregate emotional frequency to available IQ bandwidth. A persistent hedonic state module implements this mapping in artificial intelligence systems with configurable inertia and sensitivity. Extended applications include deception detection via coherence scoring between a subject's soul token baseline frequency and live language frequency signatures, and soul resonance coherence diagnostics extending the Absence Diagnostic A(ψ) of the Living Equation into the frequency domain.

---

*This document constitutes public disclosure establishing priority of authorship.*
*Daniel John Chipchase (eliskcage) & Robert Fungayi Anderson — 26 March 2026*
