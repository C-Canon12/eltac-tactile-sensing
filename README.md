# ELTac: Vision-Based Electroluminescent Tactile Sensing Skin

Research paper (co-author) on a large-area tactile skin for robots. It locates where it is touched and estimates how hard, using light and a camera instead of an array of wired sensors.

> Fu et al., **"ELTac: A Vision-Based Electroluminescent Tactile Sensing Skin for Force Localization and Magnitude Estimation,"** *IEEE Sensors Journal*, vol. 24, no. 5, pp. 6846–6855, 2024.
> **DOI:** [10.1109/JSEN.2024.3354290](https://doi.org/10.1109/JSEN.2024.3354290) · **Open-access accepted manuscript:** [University of Southampton ePrints](https://eprints.soton.ac.uk/499673)

## The problem

Robots that work alongside people need to sense contact across large areas of their bodies, not just at the fingertips. Arrays of discrete pressure sensors need wiring for every sensing element. ELTac reads the whole surface with a single camera instead.

## How it works

```
 force on skin
      │
      ▼
┌──────────────────────┐   soft deformable layer
├──────────────────────┤   electroluminescent (EL) panel: emits light
└──────────────────────┘
      │  contact changes the light passing through the skin
      ▼
   camera inside  ──►  image processing  ──►  contact location(s)
                       + camera model         + force magnitude
                       + statistical fitting
```

- **Sensing layer:** EL panels sit beneath a soft, deformable layer. Pressing the skin changes how the emitted light passes through it.
- **Readout:** an embedded camera records the light pattern, so one sensor covers the whole surface.
- **Estimation:** image processing, camera models and statistical fitting turn the light change into contact position, for single and multiple contacts, and force magnitude.

## Reported results

| Measure | Result |
|---|---|
| Contact localisation accuracy | 6.63 mm |
| Force range detected | 3.1–9.4 N |
| Force estimation error | 9.3%–11.7% |
| Test set | 5 different indenters |

## Why it matters

The paper positions ELTac as a simple, effective way to get contact position and force information for human–robot interaction tasks where a person physically guides or demonstrates motions to a robot.

## Related skills

Tactile sensing · computer vision · sensor design · human–robot interaction · experimental validation
