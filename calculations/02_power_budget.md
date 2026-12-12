\# GlacialSat — Preliminary Power Budget



\## 1. Given Parameters



\- Solar panel output = 20 W

\- Average sunlight output factor = 70%

\- Average solar power = 14 W

\- Battery capacity = 40 Wh

\- Maximum permitted eclipse discharge = 20% = 8 Wh



\## 2. Continuous Power Consumption



| Subsystem | Power |

|---|---:|

| Onboard computer | 0.4 W |

| Power system | 0.2 W |

| Attitude control | 1.2 W |

| UHF listening | 0.3 W |

| \*\*Total\*\* | \*\*2.1 W\*\* |



\## 3. Sunlight Duration



Orbital period = 94.47 minutes



Longest eclipse = 35.69 minutes



Sunlight duration per orbit:



94.47 − 35.69 = \*\*58.78 minutes\*\*



Daily sunlight duration:



24 × (58.78/94.47) = \*\*14.94 hours/day\*\*



\## 4. Solar Energy Generation



Average solar power:



20 × 0.70 = \*\*14 W\*\*



Daily solar energy:



14 × 14.94 = \*\*209.16 Wh/day\*\*



\## 5. Continuous Daily Energy Consumption



2.1 × 24 = \*\*50.4 Wh/day\*\*



Including 20% design margin:



50.4 × 1.20 = \*\*60.48 Wh/day\*\*



The available solar energy exceeds the baseline continuous-load requirement.



\## 6. Battery Eclipse Check



Maximum permitted battery discharge:



40 × 0.20 = \*\*8 Wh\*\*



Continuous eclipse consumption:



2.1 × (35.69/60) = \*\*1.249 Wh\*\*



Including 20% design margin:



1.249 × 1.20 = \*\*1.499 Wh\*\*



Since 1.499 Wh is less than 8 Wh, the battery passes the preliminary continuous-load eclipse check.



\## 7. Eclipse Operating Strategy



During sunlight:

\- Solar panels generate electrical power and recharge the battery.

\- Camera imaging is scheduled when the target is suitably illuminated and visible.

\- UHF and S-band transmissions are scheduled during available ground-station passes.



During eclipse:

\- The satellite operates in low-power mode.

\- The onboard computer, power system, ADCS and UHF receiver remain active.

\- Camera imaging and radio transmission are not scheduled.



\## 8. Preliminary Conclusion



The continuous spacecraft loads require 50.4 Wh/day, or 60.48 Wh/day with a 20% design margin. Estimated solar energy generation is 209.16 Wh/day.



The eclipse battery requirement is 1.499 Wh, including margin, which is below the permitted 8 Wh discharge.



These results indicate preliminary feasibility for the continuous loads. Camera imaging and UHF/S-band transmission energy must also be included before confirming the complete power budget.



\*\*Note:\*\* These are preliminary energy calculations using the simplified sunlight and eclipse model specified in the project brief. Payload operations are assumed to occur during sunlight.



\## 9. Payload and Communication Energy Consumption



The following preliminary operational assumptions are used:



\- Four compressed images acquired per day.

\- Each image requires approximately one minute of camera operation.

\- Each image has a compressed size of 10 MB.

\- S-band transmission takes approximately 2.67 minutes per day.

\- UHF transmission is scheduled for one minute during each of four daily ground-station passes.



\### 9.1 Camera Energy



Camera power = 3 W



Total imaging duration = 4 minutes/day



Energy:



E\_camera = 3 × (4/60)



\*\*E\_camera = 0.20 Wh/day\*\*



\### 9.2 S-band Transmission Energy



S-band transmission power = 8 W



Transmission duration = 2.67 minutes/day



Energy:



E\_S-band = 8 × (2.67/60)



\*\*E\_S-band = 0.356 Wh/day\*\*



\### 9.3 UHF Transmission Energy



UHF transmission power = 2 W



Total transmission duration = 4 minutes/day



Energy:



E\_UHF = 2 × (4/60)



\*\*E\_UHF = 0.133 Wh/day\*\*



\### 9.4 Total Daily Energy Consumption



| Subsystem / Operation | Energy |

|---|---:|

| Continuous spacecraft loads | 50.400 Wh |

| Camera imaging | 0.200 Wh |

| S-band transmission | 0.356 Wh |

| UHF transmission | 0.133 Wh |

| \*\*Total\*\* | \*\*51.089 Wh/day\*\* |



Including a 20% design margin:



E\_design = 51.089 × 1.20



\*\*E\_design = 61.307 Wh/day\*\*



\### 9.5 Overall Power Feasibility



Available solar energy per day = 209.16 Wh



Daily energy requirement including margin = 61.307 Wh



Energy balance:



209.16 − 61.307 = \*\*147.853 Wh/day\*\*



The estimated daily solar energy generation exceeds the total daily energy requirement, including the 20% design margin.



\### 9.6 Final Power Budget Conclusion



The preliminary GlacialSat power budget indicates that the assumed solar array can support the continuous spacecraft loads, camera imaging and communication operations.



The battery eclipse check also remains within the permitted discharge limit, provided imaging and radio transmission are scheduled during sunlight.



This establishes preliminary energy feasibility under the assumptions of the project brief. Detailed verification of solar-array orientation, conversion losses, battery charging efficiency and operational scheduling will be required during a future engineering design phase.

