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
# UC-02 : 목적지 이동 명령
# UC-03 : 목표대상 수집
# UC-04 : 대상 리스트에서 목표 설정
# UC-05 : 타겟으로 종말유도

