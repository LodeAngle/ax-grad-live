# ACPS 대학원생 3시간 양방향 특강 웹앱 (`ax-grad-live`)

ACPS Lab 대학원생 대상 **AI·디지털 전환(AX) 시대 연구혁신 특강**에서 사용하는 무빌드·무로그인 양방향 강의 웹앱입니다.

## 배포 주소 (GitHub Pages)
- **사전 안내 카드 (오프닝)**: https://lodeangle.github.io/ax-grad-live/demo.html
- **실시간 질문·투표 방 (청중용)**: https://lodeangle.github.io/ax-grad-live/live.html
- **발표자·프로젝터 제어실 (관리자)**: https://lodeangle.github.io/ax-grad-live/live.html#admin *(또는 헤더 ACPS 로고 5회 연속 탭 / `Alt+A`)*

## 실시간 다중 스마트폰 연동 (Firebase Realtime Database)
- 기본 URL로 접속 시 동일 브라우저/기기 리허설(`localStorage` + `BroadcastChannel` + 가상 청중 시뮬레이터)이 즉시 동작합니다.
- 실제 강의실에서 다수의 청중 스마트폰과 실시간 동기화하려면, Firebase Realtime Database URL을 쿼리로 붙이거나 `live.html` / `demo.html` 상단 `CONFIG.DB_URL`에 입력하면 됩니다:
  - 예: `https://lodeangle.github.io/ax-grad-live/live.html?db=https://<your-project>-default-rtdb.asia-southeast1.firebasedatabase.app`
  - 발표자 제어실: `https://lodeangle.github.io/ax-grad-live/live.html?db=https://<your-project>-default-rtdb.asia-southeast1.firebasedatabase.app#admin`
