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
        g-->>u: performance status(else alive)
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

# UC-03 : 목표대상 수집
```mermaid

sequenceDiagram
    participant Z as 카메라 Zynq 보드
    participant C as 적외선 카메라
    participant M as 중앙처리장치 

    loop Every 30ms
    Z->>C: 데이터 캡처 명령
    C-->>Z: 원시 데이터(Raw Data) 반환
    end
    
    Z->>Z: 목표물 수집 및 분석 (Target Acquisition)
    
    alt 인식 불량 (노이즈)
        Z->>Z: IR 노이즈 필터 알고리즘 적용
        
    else 인식 성공
      

    end


    Z->>Z: 목표물 중앙과 카메라 픽셀의 위치 오차 계산
    Z->>M: 위치 오차 전송
    

```

# UC-04 : 대상 리스트에서 목표 설정
# UC-05 : 타겟으로 종말유도
```mermaid
sequenceDiagram
    participant u@{"type" : "control"} as UI
    participant g as GCU
    participant s as Servo
    participant i as IMU/GPS
    
    loop Every 1s
        g->>+s: move (x,y,z)
        s-->>-g: servo moved (a,b,c)
    end

    loop Every 2s
        u->>+s: req) servo moved
        s-->>-u: send) servo moved(a,b,c)
    end

    loop Every 1s
        g->>+i: req) current status of HW
        i-->>-g: send) current status
    end

    loop Every 2s
        u->>+i: req) current status of HW
        i-->>-u: send) current status
    end    
```
