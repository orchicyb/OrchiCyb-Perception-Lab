# OrchiCyb Perception Lab

**Through the eyes of a robot.**

[Project page](https://www.orchicyb.com/projects/through-the-eyes-of-a-robot) · [OrchiCyb](https://www.orchicyb.com/) · [Collaboration](https://www.orchicyb.com/collaboration)

**Status:** Public research prototype

<img width="1348" height="926" alt="orchicyb-perception-lab" src="https://github.com/user-attachments/assets/813f59c7-923c-4e0f-91e8-5c528c13b92c" />

*Top-down synthetic room with camera visibility, LiDAR returns and acquisition parameters. Public interface capture, 1 January 2027.*

## Overview

Perception Lab explores how different sensing modalities represent the same environment. A robot does not obtain a complete view of reality simply by adding more sensors. What it can observe is constrained by field of view, range and geometry.

## Research question

How do sensing modality, sensor orientation and measurement range influence the observations available to an autonomous system?

## Experimental design

<img width="1402" height="783" alt="Zrzut ekranu 2027-01-1 o 16 27 13" src="https://github.com/user-attachments/assets/b6961258-d0ed-4d4f-a212-07aeb7b5621d" />

The demonstrator uses a static 10 × 8 m room containing four obstacles. RGB and depth views are simplified perspective proxies; the planar LiDAR proxy casts 180 equally spaced rays over 360°. Each measurement corresponds to the first intersection with the reference geometry, subject to range.

<img width="835" height="679" alt="Zrzut ekranu 2027-01-1 o 16 28 44" src="https://github.com/user-attachments/assets/778a21b5-4261-41bb-a8e5-629830aac695" />

| Variable | Available control |
|---|---|
| Sensor heading | Orientation in the reference scene |
| Camera field of view | Angular extent of the perspective proxy |
| LiDAR range | Maximum distance of a valid return |
| Observation mode | RGB, depth or LiDAR |

The scene and sensor views are synchronised. The interface reports valid returns, missing returns and the nearest detected surface. Observations can be exported as JSON.

## Example observation

With a 90° camera field of view and 6 m LiDAR range, the displayed scan contains 168 valid returns out of 180 rays and 12 missing returns. The nearest return is 1.40 m. This describes one idealised configuration, not the performance of a real sensor.

## Try the experiment

1. Open the project page and select **Top** and **LiDAR**.
2. Keep the scene fixed and vary the maximum LiDAR range.
3. Compare the number of returns and the visible geometry. Record the settings alongside each observation.
4. Switch between RGB and depth to compare the types of evidence.

## Limitations

There is no physical sensor, calibrated optical model, sensor noise, reflectivity, vertical LiDAR geometry, moving target, or sensor fusion. The scene geometry is known beforehand; it is not reconstructed from measurements. Missing returns do not prove free space. The Unitree G1 reference mesh was unavailable in the capture environment; the two-dimensional sensor views remained functional.

## Repository scope

This repository presents the project through public research documentation. It does not distribute the full OrchiCyb platform, commercial product designs, private firmware or production systems. Third-party assets and datasets retain their respective terms. See [model credits and licences](https://www.orchicyb.com/model-credits) where applicable.

---

OrchiCyb · Independent robotics studio
