\# GlacialSat — Data and Communication Budget



\## 1. Given Parameters



\- Ground-station passes = 4 per day

\- Duration per pass = 8 minutes

\- Usable contact fraction = 75%

\- S-band data rate = 2 Mbit/s

\- UHF data rate = 9.6 kbit/s

\- Compressed image size = 10 MB

\- S-band transmission power = 8 W

\- UHF transmission power = 2 W

\- Camera imaging power = 3 W



\## 2. Available Contact Time



Usable time per pass:



8 × 0.75 = 6 minutes



Total daily usable contact time:



4 × 6 = \*\*24 minutes/day\*\*



\## 3. Maximum Daily Data Capacity



S-band data rate = 2 Mbit/s



Total usable contact time = 24 minutes = 1,440 seconds



D = R × t



D = 2 × 10⁶ × 1,440



D = 2.88 × 10⁹ bits/day



Converting into bytes:



D = (2.88 × 10⁹) / 8



\*\*Maximum theoretical capacity = 360 MB/day\*\* (using decimal MB).



This calculation assumes continuous transmission at the full data rate without communication overhead.



\## 4. Maximum Image Capacity



Each compressed image = 10 MB



360 / 10 = \*\*36 images/day\*\*



This is the ideal theoretical capacity before protocol overhead.



\## 5. Preliminary Operational Data Target



Assumption: Four compressed images are planned per day, with one image allocated to each ground-station contact.



Daily data generated:



4 × 10 = \*\*40 MB/day\*\*



S-band transmission time:



40 × 8 / 2 = 160 seconds



\*\*Transmission time = 2.67 minutes/day\*\*



The planned daily data volume is below the theoretical communication capacity.



The 2.67-minute transmission time represents payload data transmission only and excludes protocol overhead, retransmissions and other communication delays.



\## 6. Imaging and Transmission Energy



Preliminary operating assumptions:



\- Imaging duration = 4 minutes/day

\- S-band transmission duration = 2.67 minutes/day

\- UHF transmission duration = 1 minute per pass, or 4 minutes/day



Camera energy:



3 × 4/60 = \*\*0.20 Wh/day\*\*



S-band energy:



8 × 2.67/60 = \*\*0.356 Wh/day\*\*



UHF energy:



2 × 4/60 = \*\*0.133 Wh/day\*\*



\## 7. Updated Daily Power Budget



| Load | Energy |

|---|---:|

| Continuous loads | 50.400 Wh |

| Camera | 0.200 Wh |

| S-band transmission | 0.356 Wh |

| UHF transmission | 0.133 Wh |

| \*\*Total\*\* | \*\*51.089 Wh/day\*\* |



Including 20% margin:



51.089 × 1.20 = \*\*61.31 Wh/day\*\*



Daily solar energy generation = \*\*209.16 Wh/day\*\*



Therefore, the preliminary daily energy balance passes.



\## 8. Conclusion



The planned 40 MB/day payload data volume can be transmitted within the available theoretical daily S-band contact capacity of 360 MB/day.



The preliminary daily energy budget also passes with a 20% design margin. Final battery verification must consider the timing of all loads during eclipse and sunlight.

