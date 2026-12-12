

flowchart TB



&#x20;   SUN\["Sunlight"]



&#x20;   subgraph SAT\["3U CubeSat Structure — Mechanical Enclosure"]

&#x20;       direction TB



&#x20;       SOLAR\["Solar Panels"]

&#x20;       BAT\["40 Wh Battery"]

&#x20;       EPS\["Electrical Power System"]



&#x20;       OBC\["Onboard Computer"]

&#x20;       ADCS\["Attitude Determination and Control"]

&#x20;       CAM\["Optical Camera"]

&#x20;       UHF\["UHF Radio"]

&#x20;       SBAND\["S-band Radio"]



&#x20;       SOLAR -->|Power| EPS

&#x20;       BAT <-->|Charge / Discharge| EPS



&#x20;       EPS -->|Power| OBC

&#x20;       EPS -->|Power| ADCS

&#x20;       EPS -->|Power| CAM

&#x20;       EPS -->|Power| UHF

&#x20;       EPS -->|Power| SBAND



&#x20;       CAM -.->|Image data| OBC

&#x20;       ADCS <-->|Telemetry and commands| OBC

&#x20;       OBC <-->|Commands and health data| UHF

&#x20;       OBC -->|Payload data| SBAND

&#x20;   end



&#x20;   SUN -->|Solar energy| SOLAR



&#x20;   UHF <-->|UHF link| GS\["Ground Station"]

&#x20;   SBAND -->|Image downlink| GS



&#x20;   classDef power fill:#d9ead3,stroke:#38761d,color:#000

&#x20;   classDef data fill:#cfe2f3,stroke:#1155cc,color:#000



&#x20;   class SOLAR,BAT,EPS power

&#x20;   class OBC,ADCS,CAM,UHF,SBAND,GS data



&#x20;   style SAT fill:#ffffff,stroke:#444444,stroke-width:2px



&#x20;   linkStyle 0,1,2,3,4,5,6,11 stroke:#38761d,stroke-width:2px

&#x20;   linkStyle 7,8,9,10,12,13 stroke:#1155cc,stroke-width:2px,stroke-dasharray:5 5

