# X-Band Half-Mode SIW Bandpass Filter with a Rotated CSRR

A compact half-mode substrate integrated waveguide (HMSIW) bandpass filter, loaded with a 45°-rotated complementary split-ring resonator (CSRR), designed and simulated in Ansys HFSS for X-band (8–12 GHz) radar front ends. It was created as part of a Micro project for my Antenna and Microwave Engineering course.



![HFSS 3D model](Plots/1_Geometry/model_3d.png)

<p align="center">
  <em>The final design, consisting of a row of half mode vias, with one slotted CSRR ring..</em>
</p>


---

## 1. Specifications

| Parameter | Value |
|---|---|
| Band | 8–12 GHz |
| Board | 40 × 30 mm, 0.508 mm (20 mil) |
| Substrate (simulation) | RO4003, εr = 3.55, tan δ = 0.0027 |
| Substrate (fabrication) | RO4350B, εr ≈ 3.5 |
| Feed | 50 Ω tapered microstrip, SMA |
| Insertion loss target | < 2 dB |
| Simulator | Ansys HFSS 2025 R2 (Student), driven modal |

The fabricator stocks RO4350B rather than RO4003C.
---

## 2. Design Flow

`Full-mode SIW cavity → Eigenmode Sizing → Real via fence and feeds → Dielectric-cut check → Half-mode cut → Rotated CSRR → Sweeps → Gerber`

A step-by-step version is in [Design_Flow.txt](Design_Flow.txt).

![Initial sketch](Plots/1_Geometry/hand_sketch.png)

<p align="center">
  <em>The starting sketch, based off initial research. Dimensions changed considerably afterwards.</em>
</p>


---

## 3. Phase 1: Full-Mode SIW Cavity

Via rules follow Xu and Wu: pitch/diameter < 2 and diameter/width < 1/5.

| Step | Cavity (L × W) | TE101 / dip frequency |
|---|---|---|
| Eigenmode, solid PEC walls | 11.93 × 10.68 mm | 9.999 GHz |
| Real via fence and feeds | 12.35 × 11.10 mm | 9.849 GHz |
| Rescaled | 12.16 × 10.93 mm | ≈ 10.0 GHz |

Real vias are not a continuous wall, so the idealised dimensions needed rather heavy correcting.

### Optimization Attempt: Subtracting the substrate outside the via fence

| | Baseline | Dielectric removed outside vias |
|---|---|---|
| S11 dip | −35.18 dB at 10.0 GHz | −39.85 dB at 10.0 GHz |
| S21 at resonance | −0.252 dB | −0.25 dB |

It mattered very little! The via row confined the field well.

![Taper angle sweep](Plots/2_Full_Mode/taper_angle_sweep.png)

<p align="center">
  <em>Taper angle sweep on the full model baseline.</em>
</p>

---

## 4. Phase 2: Half-Mode SIW

The TE101 symmetry plane behaves as a magnetic wall, so half the cavity can be removed. The half width was then tuned on its own.

| Step | Result |
|---|---|
| Tuned half width | 5.577 mm |
| Resonance | 9.929 GHz (0.71 % from 10 GHz) |

The tuned value is about 51 % of the 10.93 mm full width, as half-mode theory predicts.

---

## 5. Phase 3: Rotated CSRR

A double-ring CSRR, rotated 45°, is etched into the top copper. In the final design the half width was widened to 6.2 mm and the taper retuned.

![Top view](Plots/1_Geometry/top_view.png)

| Parameter | Value |
|---|---|
| Cavity length × half width | 12.16 × 6.2 mm |
| Vias | 9 × 0.8 mm, 1.42 mm pitch, single row |
| 50 Ω feed width | 1.12 mm |
| Taper end width / angle / length | 3.6 mm / 8° / 8.82 mm |
| CSRR outer radius parameter (`csrr_r`) | 1.2 mm |
| CSRR slot / split gap / ring spacing | 0.3 / 0.3 / 0.2 mm |
| CSRR rotation | 45° |

### Parametric sweeps

![Wt sweep](Plots/3_Half_Mode_CSRR/s11_wt_sweep.png)

![Wt and taper angle sweep](Plots/3_Half_Mode_CSRR/s11_wt_taper_sweep.jpg)

<p align="center">
  <em>S11 sweeps over taper width and angle, taken at `csrr_r` = 1.25 mm. The final value is 1.2 mm.</em>
</p>

---

## 6. Results (Simulated)

| Metric | Value |
|---|---|
| S21 over 8–12 GHz | −0.3 to −0.8 dB |
| S11 at 8 / 12 GHz | −10.9 / −12.55 dB |
| Matching dips | 8.621 and 11.207 GHz |
| −10 dB S11 band | about 7.9–12.1 GHz (≈ 42 %) |
| Transmission notch | 12.7 GHz |

Both targets hold across the band: Insertion Loss (IL) under 2 dB, and S11 below −10 dB from 8 to 12 GHz.

The notch is very sensitive to CSRR size: going from `csrr_r` = 1.25 to 1.2 mm moves it by roughly 0.8–1 GHz, so etching tolerance matters.

---

## 7. Fields and Leakage

![Surface current](Plots/4_Fields/surface_current.png)

<p align="center">
  <em>Surface current: power passes from port to port, with the CSRR visibly excited.</em>
</p>

The open edge of a half-mode cavity leaks slightly. The plots below show that leakage, not an antenna gain figure. The port source settings and linear/dB scale have not been verified, so no gain number is claimed.

<p><img src="Plots/4_Fields/leakage_gain_3d.png" width="49%"> <img src="Plots/4_Fields/leakage_gain_polar.png" width="49%"></p>

---

## 8. Fabrication and Measurement

![Gerber view](Plots/5_Fabrication/gerber_view.png)

Single-layer board with a full ground plane. 
Planned measurement: two-port SOLT calibration on a VNA, 6–14 GHz.

---

## 9. Pitfalls Found and Corrected

- **Wave ports too small.** Ports only as tall as the substrate cannot hold a microstrip's field and gave wrong results. They were enlarged and placed on the outer face of the air box.
- **Idealised cavity size is not the real one.** Replacing PEC walls with vias shifted the resonance from 9.999 to 9.849 GHz.
- **Dielectric cut through the vias.** The first cut box started at the via centres; it was moved to the outer edge of the via row.
- **Half-mode boundary.** A first eigenmode run gave 15.96 GHz instead of about 10 GHz, because the magnetic-wall face was not behaving as one.
- **Export alignment.** The first DXF to Gerber conversion had misaligned layers.

---

## 10. Limitations and Next Steps

- No measured data yet.
- Re-simulate with RO4350B (εr 3.48–3.66, tan δ 0.0037).
- Improve the match at the band edges (about −11 to −13 dB).
- Measure S11 and S21 and compare with HFSS, especially the notch frequency.

---

## Repository Layout

| Folder | Contents |
|---|---|
| `HFSS/` | Ansys project file |
| `Plots/` | Figures, grouped by design stage |
| `Report/` | Full project report with literature survey |
| `References/` | Reading list |

## Acknowledgment

Thanks to Dr. Richards Joe Stanislaus, SENSE, VIT, for guidance.
