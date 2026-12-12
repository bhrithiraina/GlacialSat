\# GlacialSat — Subsystem Architecture



\## 1. Overview



GlacialSat is designed as a 3U CubeSat consisting of six primary functional subsystems integrated within a 10 × 10 × 34 cm spacecraft structure.



\## 2. Payload Subsystem



An optical imaging camera is used to capture images of the selected Himalayan glacial lake.



\- Function: Acquire lake imagery.

\- Power consumption: 3 W during imaging.

\- Compressed image size: 10 MB per image.

\- Planned imaging: 4 images per day.



\## 3. Onboard Computer (OBC)



The onboard computer coordinates spacecraft operations, manages payload data, and processes commands.



\- Function: Mission control and data handling.

\- Continuous power: 0.4 W.



\## 4. Attitude Determination and Control System (ADCS)



The ADCS determines and controls spacecraft orientation to support camera pointing and communication operations.



\- Function: Spacecraft orientation and pointing.

\- Continuous power: 1.2 W.



\## 5. Electrical Power System (EPS)



The EPS manages energy generation, storage, regulation, and distribution.



\- Solar panel output: 20 W facing the Sun.

\- Average sunlight power: 14 W.

\- Battery capacity: 40 Wh.

\- Maximum permitted eclipse discharge: 8 Wh.

\- Continuous power-system consumption: 0.2 W.



\## 6. Communication Subsystem



Two communication links are used:



\*\*UHF\*\*

\- Data rate: 9.6 kbit/s.

\- Purpose: Commands and spacecraft health data.

\- Transmission power: 2 W.



\*\*S-band\*\*

\- Data rate: 2 Mbit/s.

\- Purpose: Payload image transmission.

\- Transmission power: 8 W.



\## 7. Structural Subsystem



The structure houses and supports the spacecraft components within the specified 3U dimensions of 10 × 10 × 34 cm.



Maximum permitted spacecraft mass: 6 kg.



\## 8. Functional Integration



The solar panels supply energy to the EPS, which distributes regulated power to the spacecraft subsystems. The onboard computer coordinates mission operations, receives payload data, and manages communication. The ADCS supports camera pointing, while the communication subsystem transfers health information and payload images to the ground station.



The subsystem architecture is conceptual and will require detailed hardware selection and interface verification in a later design phase.

