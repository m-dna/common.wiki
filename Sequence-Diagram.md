# UC-01 : 사용자는 유도조종장치의 성능(통신)을 주기적으로 확인할 수 있다.
```mermaid
sequenceDiagram
    participant u@{"type" : "control"} as UI
    participant g as GCU
    participant s as SKR
    participant i as IMU
    participant a as ACT
    
    loop Every 1s
        s-->>g: I'm alive
        i-->>g: I'm alive
        a-->>g: I'm alive
        g-->>u: 성능지표 응답(else alive)
    end
```

# UC-02 : 사용자는 유도조종장치의 기능을 점검할 수 있다.
```mermaid
sequenceDiagram
    participant u@{"type" : "control"} as UI
    participant g as GCU
    participant s as SKR
    participant i as IMU
    participant a as ACT
    
    u->>+g: 기능점검 명령
    loop N회
        g->>+s: 데이터 요청
        s-->>-g: 데이터 응답
        g->>+i: 데이터 요청
        i-->>-g: 데이터 응답
        g->>g: 알고리즘 수행
        g->>+a: 제어 요청
        a->>-g: 제어 응답
    end

    g-->>-u: 기능점검 응답
```

# UC-03 : 사용자는 유도조종장치로부터 장치 및 각 부체계의 상태를 수신받을 수 있다.


# UC-04 : 사용자는 유도조종장치를 재부팅할 수 있다.