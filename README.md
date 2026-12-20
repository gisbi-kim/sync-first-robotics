# 로봇에 ‘비동기’부터 들이대는 순간, 엔지니어링은 이미 진 것이다

동기·순차의 원칙을 잃고 ‘4 Hz 비동기 파이프라인’에 매달리는 로보틱스 개발 관행을 비판하며 — **Giseop Kim**

- **Live Essay**: https://gisbi-kim.github.io/sync-first-robotics/
- **Essays Index**: https://gisbi-kim.github.io/essays/

## 핵심 3원칙

1. **기본은 동기적이고 순차적으로 작성한다.**
2. **비동기는 예측 불가능한 I/O 대기를 숨기는 데만 쓴다.**
3. **멀티스레딩은 독립적인 데이터에 동일한 연산을 한꺼번에 나눠 주고 취합하는 데이터 병렬성(SIMD적 패턴)에만 쓴다.**
