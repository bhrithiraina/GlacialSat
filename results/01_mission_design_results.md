\# GlacialSat — Mission Design Results



\## 1. Mission Overview



\*\*Mission:\*\* GlacialSat — Environmental Monitoring and Glacial Lake Change Detection Using a 3U CubeSat.



\*\*Target:\*\* CWC Glacial Lake ID 27, Jammu and Kashmir.



\*\*Primary measurement:\*\* Glacial lake surface-area changes using repeated optical images.



\## 2. Orbital Analysis Results



| Parameter | Calculated Result |

|---|---:|

| Orbital altitude | 500 km |

| Orbital radius | 6,871 km |

| Orbital velocity | 7.617 km/s |

| Orbital period | 94.47 minutes |

| Orbits per day | 15.24 |

| Longest estimated eclipse | 35.69 minutes |

| Sunlight duration per orbit | 58.78 minutes |



\## 3. Camera Resolution Results



| Parameter | Value |

|---|---:|

| Orbital altitude | 500 km |

| Assumed pixel pitch | 3.45 μm |

| Assumed focal length | 172.5 mm |

| Ground Sampling Distance | 10 m/pixel |

| Approximate target lake area | 110,000 m² |

| Approximate pixels across equivalent square lake | 33 |

| Approximate pixels covering lake | 1,100 |



The camera parameters are preliminary design assumptions. The estimated resolution supports the conceptual objective of lake-boundary monitoring, subject to image-quality and payload validation.



\## 4. Power Budget Results



| Parameter | Result |

|---|---:|

| Average solar power during sunlight | 14 W |

| Estimated daily solar energy | 209.16 Wh |

| Continuous daily energy | 50.40 Wh |

| Camera energy | 0.200 Wh |

| S-band transmission energy | 0.356 Wh |

| UHF transmission energy | 0.133 Wh |

| Total daily energy | 51.089 Wh |

| Daily energy with 20% margin | 61.307 Wh |

| Estimated daily energy surplus | 147.853 Wh |



\### Eclipse Battery Verification



| Parameter | Result |

|---|---:|

| Battery capacity | 40 Wh |

| Maximum permitted discharge | 8 Wh |

| Estimated continuous-load eclipse consumption | 1.249 Wh |

| Eclipse consumption with 20% margin | 1.499 Wh |



The preliminary eclipse battery check passes under the assumed low-power eclipse operating mode.



\## 5. Data and Communication Results



| Parameter | Result |

|---|---:|

| Ground-station passes per day | 4 |

| Usable contact time per day | 24 minutes |

| S-band data rate | 2 Mbit/s |

| Theoretical daily data capacity | 360 MB |

| Compressed image size | 10 MB |

| Planned images per day | 4 |

| Planned daily data generation | 40 MB |

| Required S-band transmission time | 160 seconds (2.67 minutes) |



The planned data volume is below the theoretical daily S-band transmission capacity, before communication overhead.



\## 6. Overall Mission Assessment



The preliminary calculations indicate:



1\. The proposed 500 km orbit provides an orbital period of approximately 94.47 minutes.

2\. The assumed optical camera provides a GSD of approximately 10 m/pixel.

3\. The estimated daily solar energy generation exceeds the planned daily energy requirement, including a 20% margin.

4\. The estimated eclipse battery consumption remains below the permitted 8 Wh discharge.

5\. The planned 40 MB daily image volume is within the theoretical communication capacity.



\*\*Overall conclusion:\*\* GlacialSat demonstrates preliminary conceptual feasibility for monitoring glacial lake surface-area changes using a 3U CubeSat, subject to the stated assumptions and further subsystem validation.



\## 7. Important Design Limitations



\- Camera focal length and pixel pitch are assumed, not selected from a validated flight-qualified camera.

\- Solar energy calculations use the simplified sunlight and eclipse model from the project brief.

\- Battery charging efficiency, conversion losses and detailed load scheduling have not been modelled.

\- Four daily images are an operational planning assumption, not a guaranteed acquisition rate.

\- Ground-station passes do not guarantee that the target lake is visible during every pass.

\- Optical imaging is affected by clouds, illumination and terrain conditions.





