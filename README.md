# Period-Doubling Alarm Beams Slaved to Aircraft Arrival Time for Runway Bird Clearance

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Space & Aerospace](https://unpatentable.org/innovation/?domain=space-aerospace)
**Subdomain:** [Aviation Safety](https://unpatentable.org/innovation/?domain=space-aerospace&subdomain=aviation-safety)

---

### Why We Invented This Technology
Wild birds (gulls, geese, raptors, doves, swallows, starlings and many migrants) are killed when aircraft hit them: trade-press summaries of the FAA's 1990-2024 wildlife strike report give 22,372 reported US strikes in 2024 (about 61 a day, up 14% on 2023), with birds making up roughly 300,000 of 313,716 strikes logged since 1990. Reporting is voluntary, so the true toll is higher, and worldwide it is plausibly several times the US figure. Nearly every strike kills the bird, and airports add to the toll by shooting or trapping birds under permit when hazing fails (my search found no count of these). Today's tools (pyrotechnics, distress calls, lasers, falconry, habitat changes) are labour-intensive and work from the ground, and it is widely reported, though not confirmed by my search, that birds stop responding to repeated scares. The FAA also cites quieter turbofan engines as one reason strikes are rising. If nothing changes, the count keeps climbing with air traffic and recovering bird populations; the human cost is also real, at more than 643 lives and 360 aircraft lost worldwide over 1990-2024.

### The Innovation
## Abstract
Runway-edge nodes co-located with existing edge lights emit ultrasonic parametric beams that self-demodulate into 0.8–4.4 kHz sound over the pavement only. The audio comes from a parametrically pumped nonlinear oscillator whose pump depth is slaved to the predicted time-to-arrival of the aircraft at each node: a clean pump tone at 20 s, a period-doubled subharmonic by 14 s, deterministic chaos by 8 s. Every station hears one graded, never-repeating urgency signal that is always followed by an aircraft. This inverts deterrent practice: instead of randomising stimuli to delay habituation, it enforces strict cue–consequence consistency so birds can learn the signal, while the sound band travels with the collision zone.

## Background & Prior Work
Airports use pyrotechnics, gas cannons, recorded distress calls, lasers, falconry and lethal control. Fixed acoustic deterrents habituate because they are uncorrelated with danger. DeVault et al. (2015) showed birds start escape at a roughly fixed distance regardless of vehicle speed, which fails above about 120 km/h.

The closest prior art is acoustic:
- **Sonic Net (US 9,693,548):** continuous masking noise, including runway-side units.
- **US 10,986,831:** warning sound from directional sources, with parametric arrays as one embodiment.
- **Groves (2016):** a length-limited parametric array for benign bird exclusion.
- **US 8,953,413:** ground loudspeakers played while an aircraft taxis.
- **US 8,598,998 and WO2013059938:** bird-detection-triggered units and stimulus variation against habituation.
- **Blumstein et al. (2017):** synthesized chaos played to wild birds as basic research.

In what I retrieved (search excerpts, not full patent texts), none slaves an oscillator bifurcation parameter to aircraft time-to-arrival or enforces fixed cue–aircraft pairing per runway station.

## Competitive Landscape & Strategic Edge
Avian radar vendors (Robin Radar, DeTect, Accipiter) detect birds but do not move them. Laser and bioacoustic vendors (Bird Control Group, Scarecrow) and long-range loudspeakers flood an area with stimuli that are mostly unreinforced, which teaches birds to ignore them. The blind spot is treating habituation as something to outrun with variety. This design treats bird learning as the asset: a cue that occurs only where and when an aircraft will pass within 20 s is an honest signal. Parametric delivery keeps the sound inside the runway strip, which sidesteps noise complaints and worker exposure. Nodes reuse edge-light positions and power, so no trenching or aircraft modification is needed.

## Core Concept
**Hardware.** Each node shares the base and frangible coupling of an elevated runway edge light (spacing ≤60 m, both sides) and stays within the fixture height envelope (about 0.36 m). It carries three ultrasonic panels aimed across the runway at 0° and ±40°, each about 0.30 × 0.15 m (S ≈ 0.045 m²). Emitters are film-type or staggered-resonance piezo arrays centred near 40 kHz with ≥10% fractional bandwidth. The node also holds a MEMS microphone, a microcontroller with DAC, and a supercapacitor trickle-charged at 2–3 W from an isolation transformer on the airfield-lighting series circuit. A runway controller with an ADS-B receiver (updates about 2 Hz) tracks the aircraft and broadcasts its state to the nodes over power-line carrier or a low-power radio link. The feed is receive-only, so no ATC procedure changes.

**Time-to-arrival field.** For node n at along-runway position x_n, with aircraft position x_ac, ground speed v and estimated acceleration a:
- Take-off roll: τ_n = [−v + √(v² + 2a(x_n − x_ac))]/a
- Approach and landing roll: τ_n = (x_n − x_ac)/v, which is conservative because deceleration only lengthens arrival.

A node emits only while τ_off ≤ τ_n ≤ τ_on, with τ_on = 20 s and τ_off = 4 s as defaults. At 75 m/s the active band lies 300–1,500 m ahead of the aircraft and moves with it. Stations where the predicted passing speed is below about 33 m/s may stay silent, because birds' own distance rule still works there.

**Parametric urgency oscillator (the novel core).** Each node integrates in real time (fourth-order Runge–Kutta, ≥96 kHz):

θ″ + 2ζω₀θ′ + ω₀²[1 + h(τ_n)·cos Ωt]·sin θ = 0, with Ω = 2ω₀(1 + δ)

- **Parameters:** Ω/2π is fixed per node between 3.2 and 4.4 kHz, so the subharmonic Ω/2 falls at 1.6–2.2 kHz and Ω/4 at 0.8–1.1 kHz. Damping ζ = 0.05–0.10 and |δ| ≤ 0.02.
- **Output:** s(t) = a_p·cos Ωt + a_s·sin θ, where the first term is deliberate pump leakage.
- **First threshold:** the rest state loses stability to a subharmonic at Ω/2 when h exceeds h₁ ≈ 4√(ζ² + δ²) (small-amplitude Mathieu result; h₁ ≈ 0.2 for ζ = 0.05, δ = 0).
- **Chaos threshold:** the onset of sustained chaos, h_c, is found per parameter set by a numerical bifurcation sweep at commissioning, using a positive largest Lyapunov exponent and broadband spectrum as criteria.
- **Mapping to arrival time:** h = 0.8h₁ at 20 s, h₁ at 14 s, h_c at 8 s and 1.2h_c at 4 s, linearly interpolated.

The sound at any station therefore passes through three stages:
1. A pure tone at Ω.
2. An octave-lower subharmonic with roughness.
3. Broadband chaos concentrated between 0.8 and 4.4 kHz.

This is the same bifurcation route by which an over-driven syrinx or larynx signals arousal (Fee et al. 1998; Fitch et al. 2002). The cascade also shifts energy downward, toward the best hearing of large, high-damage species such as gulls, waterfowl and raptors. Sound is gated in bursts of 250 ms with an interval T_b = 0.25 + 0.05τ_n seconds. θ is re-seeded from microphone ADC noise at each burst. Above threshold the subharmonic regrows from noise in milliseconds (growth rate ≈ ω₀(h − h₁)/4), so no waveform ever repeats while the category stays constant.

**Parametric-array delivery.** The carrier envelope is E(t) = √(1 + m·g(t)) with m ≤ 0.9. Here g is s(t) passed through two cascaded first-order low-pass sections (corner about 800 Hz) to pre-compensate Berktay's law:

p_d(R,t) ≈ [βP₀²S/(16πρ₀c₀⁴αR)]·∂²E²/∂t²

The level estimate uses Westervelt's far-field expression with these inputs:
- Primaries of 130 dB re 20 µPa at the aperture.
- Carrier absorption α ≈ 0.15 Np/m (about 1.3 dB/m at 40 kHz, humidity-dependent).
- Difference frequency 3 kHz.

The result is roughly 99 dB referred to 1 m, which is about 72 dB at a 22.5 m centreline and about 66 dB at 45 m, less a few dB of saturation loss. The half-power half-angle is about 8.5°. Ultrasound falls by more than 100 dB within 100 m, and audible spill decays as 1/R. Components near 1 kHz are about 19 dB weaker than those at 3 kHz because of the ω² efficiency law. Electrical demand is about 5 W per panel during bursts, assuming 10% transducer efficiency.

**Honesty invariants and calibration.**
1. No emission without a tracked aircraft and a valid τ_n.
2. Immediate silence downstream on a rejected take-off or go-around. Each unreinforced exposure is logged, with a design target below 5% of events.
3. Mapping constants are never randomised.
4. Opposite nodes measure each other's demodulated level and carrier attenuation, and servo carrier drive to hold the target centreline level across humidity and temperature. The same measurement serves as built-in test.
5. Emission is inhibited unless the runway is occupied by a moving aircraft, which also guarantees no personnel are in the beams.

**Optional embodiments.**
- **Analog oscillator:** a varactor-tuned RLC resonator pumped at Ω (the classic driven-diode period-doubling circuit) gives true physical chaos. Its thresholds drift with temperature, so the digital form is primary.
- **Single-sided emission:** emitting from one side only biases escape toward a designated refuge side, at the cost of about 6 dB at the far edge.
- **Approach coverage:** upward-tilted panels at approach-light stations extend coverage toward short final.

## Physics & Logical Feasibility
Self-demodulation of amplitude-modulated ultrasound in air follows Westervelt (1963) and Berktay (1965) and is used in commercial parametric loudspeakers. The level figures above are calculations, not measurements. Shock formation at 130 dB and 40 kHz occurs at about 2.4 m, which is comparable to the 3.3 m absorption length, so moderate saturation is expected and budgeted. Parametric subharmonic instability and period-doubling routes to chaos in driven pendula and diode resonators are textbook results.

Avian hearing is best at roughly 1–5 kHz, with critical ratios of about 25–30 dB (Dooling et al. 2000). Against a 60 dBA idle-airfield background (about 20 dB/Hz if spectrally flat), the masked threshold is 45–50 dB, so the cue has about 20 dB of margin (estimate). The cue plays before the aircraft's own noise dominates.

Critical assumptions: ADS-B equipage, and that birds learn the cue–aircraft contingency. Coverage is limited to about 7 m height at the far edge.

## Implementation Readiness & Key Constraints
- **Year 1:** build 12 nodes; measure demodulated level, beam pattern and humidity servo on a closed taxiway; run the bifurcation sweeps and confirm threshold mapping acoustically.
- **Year 2:** install 40–100 nodes on one runway at a partner airport; run before/after and on/off block trials scored with the airport's existing bird patrol counts, strike reports and any avian radar.
- **Year 3:** second-site replication, frangibility and environmental qualification, and open publication of firmware and mapping constants.

Estimated development cost is $4–6 M.

Constraints: a regulator determination is needed that the node is acceptable on edge-light bases inside the runway safety area. Broadband 40 kHz emitters must be weather-sealed for rain, ice and de-icing chemicals. Series-circuit power headroom and time synchronisation of about 0.1 s must be confirmed. A fallback trigger is needed for aircraft without ADS-B, such as node-microphone time-difference tracking.

## Utility & Purpose
The system targets strikes during take-off roll, rotation, flare and landing roll, where birds on or just above the pavement meet aircraft moving too fast for their distance-based escape rule. It gives every bird in the strip a 16-second graded warning that works by night and in fog, and requires no pilot or controller action. Beneficiaries are airlines and passengers (engine ingestion risk), airports (fewer runway closures and carcass sweeps, less need for shooting and trapping) and wildlife. Immediate uses are airports with resident gulls, lapwings, starlings, pigeons, waterfowl and corvids loafing on warm pavement.

## Potential Applications & Impact
The same time-to-arrival-slaved oscillator can drive conventional horn loudspeakers at heliports, vertiports and military airfields. It could also serve along high-speed rail and at wind-farm access corridors, wherever a fast vehicle follows a known path. Drone corridors and runway-crossing roads are further candidates.

For research, the node network is a controlled instrument for testing honest-signal learning in wild birds. It allows the cue–consequence interval, grade and reliability to be varied independently, which playback studies cannot do at scale. If learned avoidance is demonstrated, it shifts wildlife-hazard management from repeated harassment toward a stable, legible warning convention. An open-published bifurcation mapping would let different airports "speak" the same signal to migratory populations.

## Market/Adoption Feasibility (If Applicable)
Estimated node cost in volume is $3,000–5,000, giving roughly $0.3–0.5 M of hardware for a 3 km runway with 100 nodes, plus installation during routine lighting maintenance. That is comparable to an avian radar and far below one engine-ingestion event. Enabling factors are widespread ADS-B Out equipage, LED edge-light retrofits that free series-circuit capacity, commodity ultrasonic arrays and existing wildlife-management obligations on certificated airports. Barriers are certification of a new fixed object in the runway safety area, proof of efficacy across seasons, and conservative airport procurement. Open publication removes licensing cost and allows multiple lighting vendors to integrate nodes.

## Risk & Counterarguments
- **Learning may not occur:** birds may ignore a 65–72 dB cue, or learn only that aircraft are harmless.
- **Chaos may add nothing:** Blumstein et al. (2017) report birds responding alike to noise and chaos, so the graded route may add little over a simpler ramp.
- **Flushing hazard:** flushed flocks may rise into the flight path or resettle. The 4 s cut-off and 20 s lead are untested choices.
- **Ultrasound exposure:** effects of 130 dB airborne ultrasound on bird ears are poorly characterised, and human limits (about 110–115 dB) require the runway-occupied interlock.
- **Coverage and delivery limits:** weak output below 1.5 kHz, birds above about 7 m, rain attenuation, non-ADS-B traffic and emitter fouling.
- **Regulation:** environmental-noise and protected-species review may apply.

## Open Questions & Future Research Directions
- Which mapping constants (τ_on, stage boundaries, burst rate) maximise early, orderly departure per species?
- Does learned avoidance transfer between airports and persist across seasons?
- Do naive migrants respond innately to the subharmonic transition?
- Is the far-side level sufficient, or should carrier frequency drop to 30 kHz for longer array length?
- Can single-sided emission reliably steer escape direction?
- What ultrasound dose is demonstrably safe for avian hearing?

Future variants could add UV-A looming light for species that hear poorly, extend nodes along approach lighting, fuse avian-radar occupancy so nodes emit only when birds are present, and adapt the oscillator band to local species audiograms.

## Novelty Threshold Justification
**Medium Novelty.** Delivery by parametric array near runways is published (US 9,693,548; US 10,986,831; Groves 2016), and synthesized chaos has been played to birds (Blumstein et al. 2017). The concept was therefore narrowed, and neither of those is claimed. What is new relative to these and to US 8,953,413, US 8,598,998 and WO2013059938 is the combination of:
1. A parametrically pumped oscillator whose pump depth is a deterministic function of per-station aircraft time-to-arrival, so bifurcation stage encodes urgency.
2. Enforced, non-randomised cue–aircraft pairing as the anti-habituation mechanism.
3. A travelling emission band bounded by τ_on and τ_off.

The search did not surface this combination, but only excerpts were reviewed.

## References & Prior Art Checks
From recall (no URL checked):
- Westervelt (1963), "Parametric acoustic array", JASA 35.
- Berktay (1965), J. Sound Vib. 2.
- DeVault et al. (2015), "Speed kills", Proc. R. Soc. B 282.
- Legagneux & Ducatez (2013), Biology Letters 9.
- Fee et al. (1998), Nature 395.
- Fitch, Neubauer & Herzel (2002), Animal Behaviour 63.
- Dooling, Lohr & Dent (2000), in *Comparative Hearing: Birds and Reptiles*, Springer.
- Swaddle et al. (2016), Ecological Applications 26.

**Prior art searched:**
1. "parametric array loudspeaker ultrasonic directional sound bird deterrent airport runway"
   - [US 9,693,548](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9693548)
   - [US 10,986,831 B2](https://patents.google.com/patent/US10986831B2/en)
   - [Groves 2016 thesis](https://www.wm.edu/as/physics/documents/seniorstheses/class2016theses/groves,-matthew.pdf)
   - [Demonstration of a length limited parametric array](https://www.sciencedirect.com/science/article/pii/S0003682X18305681)
2. "synthesized nonlinear acoustic phenomena subharmonics deterministic chaos alarm call birds habituation deterrent Blumstein"
   - [Blumstein et al. 2017](https://onlinelibrary.wiley.com/doi/abs/10.1111/eth.12702)
   - [Blesdoe & Blumstein 2014](https://sites.lifesci.ucla.edu/eeb-rmbl-marmots/wp-content/uploads/sites/190/2020/03/BlesdoeBlumstein_2014_CurrZool.pdf)
   - [Blumstein 2025 review](https://royalsocietypublishing.org/doi/full/10.1098/rstb.2024.0008)
3. "patent bird strike deterrent runway sequentially activated ahead of aircraft time to arrival ADS-B acoustic ground units"
   - [US 8,953,413 B2](https://patents.google.com/patent/US8953413)
   - [US 8,598,998 B2](https://patents.google.com/patent/US8598998B2/en)
   - [WO2013059938A1](https://patents.google.com/patent/WO2013059938A1/en)
   - [US 10,045,525 B2](https://patents.google.com/patent/US10045525B2/en)

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/period-doubling-alarm-beams-slaved-to-aircraft-arrival-time-for-runway-bird-clearance)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-period-doubling-alarm-beams-slaved-to-aircraft-arrival-time-for-runway-bird-clearance)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-period-doubling-alarm-beams-slaved-to-aircraft-arrival-time-for-runway-bird-clearance)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Period-Doubling-Alarm-Beams-Slaved-to-Aircraft-Arrival-Time-for-Runway-Bird-Clearance.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Period-Doubling-Alarm-Beams-Slaved-to-Aircraft-Arrival-Time-for-Runway.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Period-Doubling-Alarm-Beams-Slaved-to-Aircraft-Arrival-Time-for-Runw.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/kA_4AENURkAgDoNiVAjzIAbORNpHoBOPlaztw5veCVg)
- [View Implementation Guide on Arweave](https://arweave.net/VxY-qUoZfNJtjJHVS3ge9YAeI6ixaK9txTMFg8IZ6h4)

**Suggested Citation:**
> Unpatentable.org (2026). *Period-Doubling Alarm Beams Slaved to Aircraft Arrival Time for Runway Bird Clearance.* Defensive Publication Series.
> https://unpatentable.org/innovation/period-doubling-alarm-beams-slaved-to-aircraft-arrival-time-for-runway-bird-clearance

---

```json
{
  "domain": "Space & Aerospace",
  "subdomain": "Aviation Safety",
  "published": "2026-12-03",
  "arweave_main_tx": "kA_4AENURkAgDoNiVAjzIAbORNpHoBOPlaztw5veCVg",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "VxY-qUoZfNJtjJHVS3ge9YAeI6ixaK9txTMFg8IZ6h4",
  "value_unlocked": "$19B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
