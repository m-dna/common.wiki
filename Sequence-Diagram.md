# UC-01 : 장치정보 수집
```mermaid
sequenceDiagram
    actor UI
    participant GCU
    participant CAM
    participant GPS
    participant Servo
    
    GCU->>+CAM: are you alive?
    CAM->>-GCU: I'm alive

    GCU->>+GPS: are you alive?
    GPS->>-GCU: I'm alive

    GCU->>+Servo: are you alive?
    Servo->>-GCU: I'm alive

    GCU-->>UI: module status : all ok

```
