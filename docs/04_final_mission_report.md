\# GlacialSat

\## Environmental Monitoring and Glacial Lake Change Detection Using a 3U CubeSat



\### 1. Problem Statement and Intended User



Glacial lakes in the Himalayan region can change in area over time, creating potential risks for downstream communities. GlacialSat is proposed to monitor changes in the surface area of a selected glacial lake in Jammu and Kashmir: CWC Glacial Lake ID 27, classified as Very High Risk in the Central Water Commission's 2024 assessment.



\*\*Intended user:\*\* Regional disaster-management authorities in Jammu and Kashmir.



\*\*Mission objective:\*\* Acquire periodic optical images of the selected lake, identify its boundary and estimate changes in its surface area.



\### 2. Mission Logic



| Stage | Mission description |

|---|---|

| Question | Is the selected glacial lake changing in surface area over time? |

| Measurement | Repeated optical images of the lake and its surroundings. |

| Physics | Reflected sunlight forms an image of the Earth's surface. Changes in the lake boundary can be identified through image analysis. |

| Instrument | Optical imaging camera with a preliminary ground sampling distance of 10 m/pixel. |

| Spacecraft | A 3U CubeSat in a 500 km Sun-synchronous orbit, with onboard data handling, attitude control, solar power and communication subsystems. |



\### 3. Spacecraft and Orbit Design



The proposed spacecraft follows the project brief's 3U CubeSat configuration.



| Parameter | Design value |

|---|---:|

| Dimensions | 10 × 10 × 34 cm |

| Maximum mass | 6 kg |

| Orbit | Circular Sun-synchronous |

| Orbital altitude | 500 km |

| Orbital inclination | Approximately 97.4° |

| Orbital radius | 6,871 km |

| Orbital velocity | 7.617 km/s |

| Orbital period | 94.47 minutes |

| Orbits per day | 15.24 |

| Longest estimated eclipse | 35.69 minutes |



The orbital calculations use the gravitational parameter and Earth radius provided in the project brief.



\### 4. Camera Measurement Feasibility



The preliminary camera design assumes a pixel pitch of 3.45 μm and a focal length of 172.5 mm at an orbital altitude of 500 km.



Using:



GSD = (h × p) / f



The estimated ground sampling distance is \*\*10 m/pixel\*\*.



The selected lake's reported area is approximately 11 hectares (110,000 m²). Under a simplified square-area approximation, this corresponds to approximately 33 pixels across and 1,100 pixels covering the lake.



This preliminary resolution supports the conceptual objective of detecting the lake boundary and estimating surface-area changes. Actual accuracy depends on image quality, georeferencing, illumination, terrain and cloud conditions.



\### 5. Power Budget



The spacecraft's continuous loads total 2.1 W.



The assumed solar-panel output is 20 W, with a 70% average sunlight output factor, giving an average generation of 14 W during sunlight.



| Parameter | Energy |

|---|---:|

| Estimated daily solar energy | 209.16 Wh |

| Continuous daily energy | 50.40 Wh |

| Camera energy | 0.20 Wh |

| S-band transmission energy | 0.356 Wh |

| UHF transmission energy | 0.133 Wh |

| Total daily energy | 51.089 Wh |

| Total with 20% margin | 61.307 Wh |



The estimated daily energy generation exceeds the total daily requirement, including the design margin.



The battery capacity is 40 Wh, with a maximum permitted eclipse discharge of 8 Wh. Estimated continuous-load energy consumption during the longest eclipse is 1.249 Wh, or 1.499 Wh including the 20% margin.



Therefore, the preliminary eclipse battery check passes, assuming imaging and radio transmission are scheduled during sunlight.



\### 6. Data and Communication Budget



The spacecraft has four ground-station passes per day, each lasting eight minutes. With 75% usable contact time, total usable contact time is 24 minutes per day.



At an S-band data rate of 2 Mbit/s, the theoretical daily data capacity is approximately 360 MB, before communication overhead.



The proposed operational plan generates four compressed images per day:



\- Image size: 10 MB

\- Daily data generated: 40 MB

\- Estimated S-band transmission time: 160 seconds (2.67 minutes)



The planned data volume is within the theoretical daily transmission capacity.



UHF at 9.6 kbit/s is reserved for commands and spacecraft health information, while S-band is used for payload image data.



\### 7. Mission Limitations and Future Improvements



\*\*Limitation 1 — Optical imaging conditions:\*\* Clouds, atmospheric conditions and illumination can affect image quality and prevent reliable lake-boundary identification.



\*\*Future improvement:\*\* Combine optical imagery with Synthetic Aperture Radar (SAR) observations, which can provide complementary observations under cloudy conditions.



\*\*Limitation 2 — Ground-station availability:\*\* The design assumes one ground station and four passes per day, limiting communication opportunities.



\*\*Future improvement:\*\* Use additional ground stations or a ground-station network to improve communication availability and data delivery.



\### 8. Conclusion



GlacialSat presents a preliminary 3U CubeSat mission concept for monitoring glacial lake surface-area changes in Jammu and Kashmir. The orbital, camera-resolution, power and communication calculations indicate conceptual feasibility under the assumptions stated.



The mission provides a potential source of repeated observations for regional environmental monitoring and disaster-risk assessment. It does not directly measure lake depth, water volume or dam stability, and it cannot independently predict a glacial lake outburst flood (GLOF).



\### References



1\. Central Water Commission, \*National Register of Glacial Lakes, 2024\*.

2\. Central Water Commission, \*National Register of Glacial Lakes, 2025\*.

3\. India Space Lab, \*CanSat \& CubeSat Project Brief\*.

