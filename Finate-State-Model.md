# GCU
```mermaid
stateDiagram-v2
    [*] --> Init
    Init --> Move
    Init --> Crash
    Move --> Collect
    Move --> Crash
    Collect --> LockOn
    Collect --> Crash
    LockOn --> Persuit
    LockOn --> Crash
    Persuit --> [*]
    Persuit --> Crash
```
# CAM/IR
# GPS/INU
# Servo
# UI