
## 01. PID 시뮬레이터 API

- 3가지(hogi, pid, date) 파라미터로 시뮬레이터를 실행하여 결과값들을 반환하는 기능

- **URL**: `https://vault-in.hdel.co.kr:8070/simulateup/simulatePidAsOf`
- **HTTP Method**: `POST`
- **필수 파라미터**:
  - hogi : 호기명 (예시: N29738L01)
  - pid : PID명 (예시: EL_PA101A)
  - date : 원하는일자 (예시: 20260101)
  
- **호출 예시**:
  ```text
  POST https://vault-in.hdel.co.kr:8070/simulateup/simulatePidAsOf
  ```
  
- **반환형식**
PID 시뮬 결과 OUTPUT값들을 모두 MAP<KEY,VALUE> 형식으로 반환한다.
