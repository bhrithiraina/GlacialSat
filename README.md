\# GlacialSat

\### Environmental Monitoring and Glacial Lake Change Detection Using a 3U CubeSat



!\[Mission](https://img.shields.io/badge/Mission-3U%20CubeSat-blue)

!\[Orbit](https://img.shields.io/badge/Orbit-500%20km%20SSO-green)

!\[Status](https://img.shields.io/badge/Status-Preliminary%20Mission%20Design-orange)



\## 1. Project Overview



GlacialSat is a preliminary 3U CubeSat mission design developed to monitor changes in the surface area of a selected glacial lake in Jammu and Kashmir, India.



The mission proposes using an optical imaging payload to periodically observe the lake, identify its boundary and estimate changes in its surface area over time.



The project focuses on spacecraft mission design, orbital mechanics, camera-resolution estimation, power budgeting, communication budgeting and subsystem architecture.



\## 2. Mission Objective



\*\*Primary objective:\*\* Design a CubeSat mission capable of acquiring and transmitting optical images of a selected glacial lake to support periodic surface-area monitoring.



\*\*Target:\*\* CWC Glacial Lake ID 27, Jammu and Kashmir.



\*\*Intended user:\*\* Regional disaster-management authorities in Jammu and Kashmir.



\## 3. Preliminary Spacecraft Configuration



| Parameter | Design |

|---|---|

| Spacecraft type | 3U CubeSat |

| Dimensions | 10 × 10 × 34 cm |

| Maximum mass | 6 kg |

| Orbit | Circular Sun-synchronous orbit |

| Orbital altitude | 500 km |

| Orbital inclination | Approximately 97.4° |

| Payload | Optical imaging camera |

| Battery capacity | 40 Wh |

| Solar panel output | 20 W |



\## 4. Engineering Analysis



The mission includes the following preliminary engineering calculations:



\- \*\*Orbital mechanics:\*\* Orbital velocity, orbital period, orbits per day and longest eclipse duration.

\- \*\*Camera resolution:\*\* Ground Sampling Distance (GSD) estimation and approximate target coverage.

\- \*\*Power budget:\*\* Solar energy generation, subsystem energy consumption, design margin and eclipse battery verification.

\- \*\*Data budget:\*\* Ground-station contact time, daily data capacity, image data generation and transmission duration.

\- \*\*Subsystem architecture:\*\* Power distribution, onboard data handling, attitude control and communication links.



\## 5. Preliminary Design Results



| Parameter | Result |

|---|---:|

| Orbital velocity | 7.617 km/s |

| Orbital period | 94.47 minutes |

| Orbits per day | 15.24 |

| Longest estimated eclipse | 35.69 minutes |

| Camera GSD | 10 m/pixel |

| Estimated solar energy/day | 209.16 Wh |

| Daily energy requirement with margin | 61.307 Wh |

| Eclipse battery consumption with margin | 1.499 Wh |

| Planned image data/day | 40 MB |

| Theoretical S-band capacity/day | 360 MB |



These are preliminary results based on the project brief and explicitly stated design assumptions. They are not flight-validated performance figures.



\## 6. Repository Structure



```text

GlacialSat/

│

├── README.md

├── .gitignore

│

├── calculations/

│   ├── 01\_orbital\_mechanics.md

│   ├── 02\_power\_budget.md

│   ├── 03\_data\_budget.md

│   └── 04\_camera\_resolution.md

│

├── diagrams/

│   ├── 01\_system\_block\_diagram.md

│   └── 01\_system\_block\_diagram.png

│

├── docs/

│   ├── 01\_mission\_definition.md

│   ├── 02\_subsystem\_architecture.md

│   ├── 03\_mission\_limitations.md

│   └── 04\_final\_mission\_report.md

│

├── references/

│   └── README.md

│

├── results/

│   └── 01\_mission\_design\_results.md

```



\## 7. Mission Limitations



\- Optical observations are affected by cloud cover, illumination and atmospheric conditions.

\- Camera specifications are preliminary assumptions and require payload validation.

\- Ground-station availability and target visibility may limit image acquisition and delivery.

\- Battery charging efficiency, electrical conversion losses and detailed subsystem scheduling require further analysis.

\- The mission estimates lake surface-area changes; it does not directly measure lake depth, water volume or dam stability, or independently predict GLOFs.



\## 8. Future Development



Potential future improvements include:



\- Detailed optical payload selection and validation.

\- 3D CubeSat mechanical modelling.

\- MATLAB/Python-based mission analysis and visualization.

\- Image-processing methods for lake-boundary detection.

\- Integration of SAR observations for complementary monitoring.

\- More detailed attitude, thermal, mass and subsystem analysis.



\## 9. References



1\. Central Water Commission — \*Annual Monitoring Report on Glacial Lakes and Water Bodies in the Himalayan Region of Indian River Basins, 2024\*.

2\. Central Water Commission — \*National Register of Glacial Lakes, 2025\*.

3\. India Space Lab — \*CanSat \& CubeSat Project Brief\*.



See the `references/` directory for project reference information.



\---



\*\*Project:\*\* GlacialSat  

\*\*Domain:\*\* Aerospace Engineering | Small Satellite Mission Design  

\*\*Development:\*\* Individual academic mission-design project  

\*\*Status:\*\* Preliminary mission design and engineering analysis

