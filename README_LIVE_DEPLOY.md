# ACPS 대학원생 3시간 양방향 특강 웹앱 배포·운영 매뉴얼 (`grad_interactive_web`)

> **신규 전용 GitHub Pages 라이브 배포 완료 (`LodeAngle/ax-grad-live`)**
> - **GitHub 저장소**: https://github.com/LodeAngle/ax-grad-live
> - **사전 안내 카드 (`demo.html`)**: https://lodeangle.github.io/ax-grad-live/demo.html
> - **실시간 강의실 (`live.html`)**: https://lodeangle.github.io/ax-grad-live/live.html
> - **발표자 제어실 (`#admin`)**: https://lodeangle.github.io/ax-grad-live/live.html#admin
> *(기존 홈페이지 저장소 `acps-lab-cwnu.github.io`와 완전 분리되어 독립 운영됩니다.)*

- **발표자 · 소속**: 박성주 · 동명대학교 전기제어학부 자율운항시스템전공 조교수 | ACPS Lab (Advanced Cyber-Physical Systems Laboratory) · `parksj0314@gmail.com`
- **향후 로드맵**: `2027.03~` 국립창원대학교 임용 예정 연계(G77 슬라이드 맥락 전용)
- **연동 슬라이드**: `AI_디지털전환시대_대학원생_연구혁신_특강_2026_ACPS.pptx` (`G01–G84`, 3시간/180분)

---

## 1. 패키지 구성 및 0분 로컬 즉시 리허설 가이드

| 파일명 | 역할 | 외부 의존성 |
|---|---|---|
| `demo.html` | 특강 전·후 8장 가로 스냅 프리뷰 카드뉴스 + 애니메이션 인라인 SVG + 순수 JS V1–V8 SVG QR 코드 | **0건** (단일 HTML) |
| `live.html` | 4개 그룹 게이트 + 300자 익명 Q&A + 6개 블라인드 예측 투표(`Poll #1~#6`) + 숨김 발표자 모드 + 1분 만족도 설문 | **0건** (단일 HTML) |
| `README_LIVE_DEPLOY.md` | 로컬 리허설 · GitHub Pages · Firebase Realtime Database(RTDB) 5분 연결 · 180분 통합 큐시트 | 문서 |

### 설정 없이 10초 만에 로컬 리허설하기
`CONFIG.DB_URL`이 비어 있는(`''`) 기본 상태 또는 URL 뒤에 `?mode=local`을 붙이면, 두 파일은 외부 서버 없이 **로컬 리허설 모드**로 즉시 동작합니다.

1. **브라우저 열기**: `grad_interactive_web` 폴더에서 간단한 로컬 웹 서버(`py -3 -m http.server 8000`)를 띄우거나, `demo.html` / `live.html`을 직접 엽니다. (멀티 탭 실시간 동기화 테스트 시 `http://localhost:8000/live.html` 권장)
2. **듀얼 창 리허설**:
   - **탭 1 (청중/학생 화면)**: `live.html` 접속 → 4개 그룹(`석사과정`, `박사·통합과정`, `학부연구생`, `연구원·교원`) 중 1개 선택 → 사전/현장 질문 작성 및 투표 참여.
   - **탭 2 (발표자/프로젝터 화면)**: `live.html#admin` 접속 (또는 일반 화면에서 **상단 ACPS 로고 1.5초 내 5회 연속 탭** / **`Alt+A`** 단축키).
3. **가상 청중 응답 시뮬레이터 활용**:
   - 관리자 **`운영`** 탭에서 **`가상 청중 응답 시뮬레이터`** 버튼을 클릭하면 `Poll #1~#9`별 그룹 경향에 맞춰 4개 그룹 28명의 가상 투표가 즉시 생성됩니다.
   - **`예시 질문 4건 추가`** 버튼으로 Q&A 답변/처리/삭제 리허설도 즉시 진행할 수 있습니다.
4. **동기화 메커니즘**: 동일 브라우저의 탭 간 상태는 `localStorage` + `BroadcastChannel('acps_live_sync')`(+ `storage` 이벤트 폴백)로 즉시 동기화됩니다.

---

## 2. GitHub Pages 정적 배포 (3분)

외부 빌드 도구(Node, Webpack, Vite 등)가 전혀 필요 없는 순수 정적 HTML이므로 그대로 업로드하면 즉시 서비스됩니다.

1. GitHub 저장소(예: `acps-lab-cwnu.github.io` 또는 전용 repo `grad-workshop`)의 원하는 경로(예: `/grad-live/`)에 `demo.html`과 `live.html`을 커밋·푸시합니다.
2. **Settings → Pages**에서 배포 브랜치(`main`) 및 폴더를 지정하면 1~2분 내 `https://<username>.github.io/<repo>/demo.html` 주소가 활성화됩니다.
3. **상단 `CONFIG` 설정 업데이트 (선택 사항)**:
   - `demo.html` 상단 `CONFIG`:
     ```js
     const CONFIG = {
       DEMO_URL: 'https://<domain>/demo.html',
       LIVE_URL: 'https://<domain>/live.html',
       DB_URL: 'https://<your-project>-default-rtdb.asia-southeast1.firebasedatabase.app',
     };
     ```
   - `live.html` 상단 `CONFIG`에도 동일한 `DEMO_URL`, `LIVE_URL`, `DB_URL` 및 특강 시작 시각 `EVENT_START` (`Date.parse('2026-12-02T09:00:00+09:00')`)를 반영합니다.
4. **코드 수정 없이 URL 파라미터로 즉시 덮어쓰기**:
   - 카드뉴스의 라이브 링크·QR 변경: `demo.html?live=https://<domain>/live.html&db=https://<firebase-rtdb-url>`
   - 라이브 강의실의 DB 즉시 연결: `live.html?db=https://<firebase-rtdb-url>`
   - 발표자 전용 바로가기: `live.html?db=https://<firebase-rtdb-url>#admin`

> **Pure-JS QR 자동 스케일링**: `demo.html` Card 8의 내장 QR 생성기는 ISO/IEC 18004 표준 V1~V8(Byte 모드, 오류 정정 Level M 우선 + 장문 URL 시 Level L 자동 전환, 4모듈 여백)을 지원하므로 `?db=` 파라미터가 포함된 120바이트 이상 URL도 손실 없이 스캔 가능한 `<svg>`로 렌더링됩니다.

---

## 3. Firebase Realtime Database(RTDB) 5분 연결 & 보안 규칙

실제 강의장에서는 청중 스마트폰(모바일 데이터/와이파이)과 발표자 프로젝터 간 실시간 동기화를 위해 Firebase Realtime Database(Spark 무료 요금제)를 연결합니다.

1. [Firebase Console](https://console.firebase.google.com/) → **프로젝트 추가** (Google Analytics 비활성화 가능).
2. 좌측 메뉴 **빌드 → Realtime Database → 데이터베이스 만들기**.
3. **리전 선택**: 한국에서 지연 시간이 가장 짧은 **`asia-southeast1` (싱가포르)** 권장 (또는 `asia-northeast1`).
4. 초기 테스트 모드로 생성한 뒤, **규칙(Rules)** 탭에 아래 `rules.json`을 붙여넣어 **게시**합니다 (`live/` 하위 경로만 허용하고 질문 글자 수 `<= 300`, 설문 별점 `1..5`를 강제 검증).

```json
{
  "rules": {
    "live": {
      ".read": true,
      "meta": {
        ".write": true
      },
      "questions": {
        "$qid": {
          ".write": true,
          ".validate": "newData.val() === null || (newData.hasChildren(['cid', 'aff', 'text', 't']) && newData.child('text').isString() && newData.child('text').val().length >= 2 && newData.child('text').val().length <= 300)"
        }
      },
      "polls": {
        "$pid": {
          ".write": true
        }
      },
      "surveys": {
        "$cid": {
          ".write": true,
          ".validate": "newData.val() === null || (newData.hasChildren(['stars', 'helpful', 't']) && newData.child('stars').isNumber() && newData.child('stars').val() >= 1 && newData.child('stars').val() <= 5)"
        }
      }
    }
  }
}
```

5. **데이터(Data)** 탭 상단에 표시되는 URL(예: `https://acps-grad-live-default-rtdb.asia-southeast1.firebasedatabase.app`)을 복사해 `CONFIG.DB_URL`에 입력하거나 `?db=<URL>` 쿼리로 접속합니다.

### 3-1. 현재 운영 설정 (2026-12-02 연결 완료)

| 항목 | 값 |
|---|---|
| Firebase 프로젝트 | `acps-grad-live` (Spark 무료 요금제, 싱가포르 `asia-southeast1`) |
| `live.html` `CONFIG.DB_URL` | `https://acps-grad-live-default-rtdb.asia-southeast1.firebasedatabase.app` |
| 자동 연결 도메인 `CONFIG.DB_AUTO_HOSTS` | `lodeangle.github.io` (배포본 `https://lodeangle.github.io/ax-grad-live/live.html`) |
| 보안 규칙 | 위 `rules.json` 게시 완료 (루트 읽기·`live/` 외부 쓰기 차단, 질문 2~300자 검증) |

- **청중 QR(`live.html?poll=N`)은 별도 `?db=` 없이 자동으로 Firebase에 연결**되며, 상단 배지가 "로컬·리허설 모드" 대신 실시간 연결 상태로 표시됩니다.
- `localhost`·`file://`(오프라인 리허설·E2E 테스트)에서는 실서비스 DB가 오염되지 않도록 **로컬 리허설 모드를 유지**합니다. 로컬에서 실 DB로 리허설하려면 `live.html?db=<URL>`로 명시 접속합니다.
- 강의 당일 어떤 기기에서도 `?mode=local`을 붙이면 항상 로컬 모드로 강제됩니다.
- **특강 종료 후 잠금**: 규칙 탭에서 `meta`·`questions`·`polls`·`surveys`의 `".write": true`를 `false`로 바꿔 게시하면 읽기 전용 기록으로 보존됩니다. 데이터를 지우려면 데이터 탭에서 `live` 노드를 삭제합니다.

---

## 4. QR 운영 · 듀얼 스크린 · 현장 트러블슈팅 체크리스트

### 듀얼 스크린 UI 규격
- **청중 모바일 뷰 (`max-width: 520px`)**: 1열 카드 레이아웃 + 하단 바텀시트(Bottom Sheet, 상단 드래그 그립 `.grip` 및 `safe-area-inset-bottom` 대응).
- **발표자 프로젝터 뷰 (`min-width: 900px`)**: 기본 폰트 `18px`, `.app` 폭 `760px`, 모달 중앙 대형 카드(`max-width: 820px`), `2×2` 그룹 비교 그리드(`.gcards` 좌측 큰 비율 + 우측 그룹명).
- **조명 환경 대응**: OS `prefers-color-scheme` 자동 추적 + 우측 상단 **`☀ 라이트 / 🌙 다크`** 수동 토글(강의장 조명이 밝으면 라이트, 어두우면 다크 전환 권장).

### 현장 안전장치 & 장애 대응
- **SSE 자동 폴백**: 기관 방화벽이 Server-Sent Events(`EventSource`)를 차단(HTTP 4xx/5xx 즉시 종료 또는 2회 연속 오류 감지)해도 자동으로 **2.5초 주기 REST 폴링**으로 전환되며 상단에 안내 배너가 표시됩니다.
- **투표 상호 배타 오픈**: 관리자 모드에서 새 Poll의 **`열기`**를 누르면 기존에 열려 있던 다른 Poll은 자동으로 **`마감`** 처리됩니다.
- **블라인드 → 공개 리허설**: 투표 `진행 중`에는 `그룹 A~D`로만 집계되어 편승 효과를 막고, **`마감 · 소속 공개`**를 누르면 4개 과정명(`석사과정`, `박사·통합과정`, `학부연구생`, `연구원·교원`), 정답 태그(`[정답]`), `reveal_data`, `reveal_note`, `group_insight_hint`가 일괄 공개됩니다.
- **2단계 초기화 보호**: 관리자 **`위험 구역`**의 `투표만 초기화`·`전체 초기화`는 5초 내 재클릭해야 실행되므로 오조작을 방지합니다.
- **강의 직전 점검 4항목**: ① `demo.html` Card 8 QR 스마트폰 스캔 테스트 ② `live.html#admin` 진입 및 `Poll #1` 열기/마감/시뮬레이션 확인 ③ 초기화 후 `접수 단계: 사전 → 현장` 전환 확인 ④ 5개 YouTube 영상 브라우저 탭 사전 로딩.

---

## 5. 180분(3시간) 대학원생 특강 통합 진행 큐시트 (`G01–G84`)

> **시간 배분 기준**: `grad_deck[1..84]`의 개별 슬라이드 최대 권장 시간(`notes_guidance` 합계 `243분`)을 실제 **3시간(180분) 운영 시계(휴식 2회 포함, 유효 강의 약 160분, 슬라이드당 평균 1.9분)**에 맞춰 재조정했습니다. 표의 **`[Fast-Pass]`** 표시 슬라이드는 Q&A가 길어질 경우 1분 내외로 요약 통과해 모든 **6개 Poll**과 **3개 YouTube 클립**을 정시에 소화합니다.

### Intro + Session 1 (`00:00–00:52`, 52분) + Break 1 (`00:52–01:00`, 8분)

| 시각 | 슬라이드 | 파트 | 핵심 내용 및 진행 액션 | 인터랙티브 장치 (Poll / YouTube) |
|---|---|---|---|---|
| `00:00–00:04` | `G01–G02` | Intro | 소속 안내(동명대 자율운항시스템전공), 3세션 6파트 로드맵, `demo.html`·`live.html` QR 입장 | `live.html` 그룹 선택 게이트 |
| **`00:04–00:09`** | **`G03`** | **Opening** | **[체크포인트 #1]** 내 연구의 생성형 AI 활용 좌표 자가진단 | **`Poll #1` (`00:05`)** · 정답 없음(주도권 진단) |
| `00:09–00:22` | `G04–G10` | S1 · Part 1 | AI 전환(AX)·물리 지능(Physical AI)·확장현실(XR) 및 공간 컴퓨팅 ROI (`G08`, `G10` **[Fast-Pass]**) | `gif_s05_ship_dt.gif` 선박 디지털 트윈 시연 |
| **`00:22–00:27`** | **`G10–G11`** | **S1 · Part 1** | **[체크포인트 #2]** 한국은행(BOK) 2026-19·WEF 2026 수치 예측 → 청년 -28.5만(94% 집중) vs 50대 +23.0만 공개 | **`Poll #2` (`00:28`)** · 정답 **C** |
| **`00:27–00:31`** | **`G13`** | **S1 · Part 1** | **[YouTube #1]** 자율운항선박 국제표준 경쟁 | **채널i 산업뉴스 [INDUSTRY NEWS] (`01:04` 전체)** `https://www.youtube.com/watch?v=hASa3wkxKns` (보조: TH AutoReviews `https://www.youtube.com/watch?v=GtyuXmpRfUg`, `00:45–03:15`) |
| `00:31–00:43` | `G14–G18` | S1 · Part 2 | 경총·KRRC 2026 숫자, HD현대 AI역검·아비커스·한화오션·한화시스템·LIG넥스원/D&A 직무기술서(JD) 분석 | 5사 공개 JD 스택 비교 |
| **`00:43–00:47`** | **`G14`** | **S1 · Part 2** | **[체크포인트 #3]** 채용 최우선 요소(직무경험 67.6% · AI 과장 검증 41%) 예측 & 5사 교집합 매트릭스 | **`Poll #3` (`00:45`)** · 정답 **C** |
| `00:47–00:50` | `G21–G23` | S1 · Part 2 | UNIST AX·SK AIGEN 역순학습, As-Is vs To-Be 갭(`G22` **[Fast-Pass]**), 외골격 비유 | 포지셔닝 맵 (`fig_06`) |
| **`00:50–00:52`** | **`G24–G25`** | **S1 · Part 2** | **[YouTube #2]** 유·무인 복합체계(MUM-T) 시연 & Session 1 요약 | **한화시스템 Hanwha Systems (`00:59` 전체)** `https://www.youtube.com/watch?v=z8Gs7p-6xaQ` (보조: LIG Defense&Aerospace `https://www.youtube.com/watch?v=nZdWfoZ97m8`, `03:52–06:55 / 06:55–09:47`) |
| `00:52–01:00` | `Break 1` | 휴식 (8분) | 1차 휴식 · 발표자 모드 `질문` 탭에서 사전/Session 1 질문 선별 및 답변 입력 | `live.html` 질문판 정리 |

### Session 2 (`01:00–01:52`, 52분) + Break 2 (`01:52–02:00`, 8분)

| 시각 | 슬라이드 | 파트 | 핵심 내용 및 진행 액션 | 인터랙티브 장치 (Poll / YouTube) |
|---|---|---|---|---|
| `01:00–01:04` | `G26–G27` | S2 · Part 3 | OECD 2026 과제 점수와 학습의 차이(Performance ≠ Learning) 도입 | `fig_02` 확산 격차 그래프 |
| **`01:04–01:09`** | **`G27–G28`** | **S2 · Part 3** | **[체크포인트 #4]** Wharton(-17%) & MIT 뇌파(EEG) 자기 글 인용률(12% vs 89%) 예측 및 데이터 공개 | **`Poll #4` (`01:05`)** · 정답 **C** |
| `01:09–01:19` | `G30–G35` | S2 · Part 3 | 인지 부채, 공학도 직업 진화(`G31` **[Fast-Pass]**), 해외 5선·국내 4선 대학, 하버드 AI 튜터 실험(점수 3.5→4.5) | `gif_demo_harvard_pipe.gif` |
| **`01:19–01:24`** | **`G36`** | **S2 · Part 3** | **[YouTube #3]** 거대언어모델(LLM) 작동 원리와 환각 통제 직관 | **3Blue1Brown (`00:00–04:00`)** `https://www.youtube.com/watch?v=LPZh9BOjkQs` |
| `01:24–01:29` | `G37–G40` | S2 · Part 4 | AI 사용 규칙, `PROMPT_LOG.md` 재현성, Brain-First 5단계 가드레일 | `fig_14` 가드레일 도식 |
| **`01:29–01:33`** | **`G40`** | **S2 · Part 4** | **[체크포인트 #5]** 마감 전 연구 윤리·보안 딜레마 (기밀 데이터 외부 LLM 입력 차단) | **`Poll #5` (`01:25` 목표)** · 정답 **B** |
| `01:33–01:40` | `G42–G46` | S2 · Part 4 | 탐색형(Explorable) 수업, MIT·Brown·Georgia Tech(`G44` **[Fast-Pass]**), 생성형 UI(GenUI) 체험관 2종 실연 | 라이브 HTML 체험관 조작 |
| **`01:40–01:44`** | **`G47`** | **S2 · Part 4** | **[YouTube #4]** GenUI — 즉석 시뮬레이터 생성 패러다임 | **NNgroup (`01:00–03:24`)** `https://www.youtube.com/watch?v=4pbYHXAe7Tg` (보조: Decoded AI `https://www.youtube.com/watch?v=DMRvJ9zXEdA`, `00:00–02:30`) |
| **`01:44–01:52`** | **`G47–G48–G49`** | **S2 · Part 4** | 즉석 검증 위젯 프롬프트 패턴(`G47`) + **[체크포인트 #6]** 연구실 AI 최고 역할 합의(`G48`) + Session 2 요약(`G49`) | **`Poll #6` (`01:45`)** · 정답 **B** |
| `01:52–02:00` | `Break 2` | 휴식 (8분) | 2차 휴식 · 중간 질문 응답 처리 및 Session 3 데모 준비 | `live.html` 질문판 실시간 답변 |

### Session 3 (`02:00–03:00`, 60분)

| 시각 | 슬라이드 | 파트 | 핵심 내용 및 진행 액션 | 인터랙티브 장치 (Poll / YouTube) |
|---|---|---|---|---|
| `02:00–02:08` | `G51–G57` | S3 · Part 5 | 역순설계 수직 모델, 저학년 스캐폴딩, 구조 디지털 트윈(IoT) · 물리정보신경망(PINN, `EI·d⁴w/dx⁴`) 아키텍처 | `fig_11`, `fig_12`, `gif_c1_*` |
| **`02:08–02:13`** | **`G58–G60`** | **S3 · Part 5** | **[YouTube #5]** Physical AI & Sim-to-Real Gap + 블라인드 테스트 + IMO 강화학습(`G60` **[Fast-Pass]**) | **NVIDIA Omniverse (`00:00–03:00`)** `https://www.youtube.com/watch?v=OTQIS-GTdV4` |
| **`02:13–02:17`** | **`G60`** | **S3 · Part 5** | **[체크포인트 #7]** 순수 ML 외삽 발산 vs PINN & 실물 무인수상정(USV) Sim-to-Real 갭 원인 | **`Poll #7` (`02:05` 목표)** · 정답 **B** |
| `02:17–02:27` | `G62–G68` | S3 · Part 5 | Unity–ROS2 USV DT, Quest Pro VR 관제, ProDO 1·2세대, RISE Open UIC, OpenFAST 잔존유효수명(24.79년) · 매뉴얼북 정리 | `gif_c3_usv_*`, `gif_c4_*` |
| **`02:27–02:31`** | **`G68`** | **S3 · Part 5** | **[체크포인트 #8]** 면접관이 가장 신뢰하는 최종 포트폴리오(폐루프 시연 + 트러블슈팅 매뉴얼북) | **`Poll #8` (`02:25` 목표)** · 정답 **C** |
| `02:31–02:44` | `G70–G77` | S3 · Part 6 | 4주 JD 역산법, HD현대 AI역검 대응, 1인 구술 디펜스 4단계, 석/박사 주기(`G74` **[Fast-Pass]**), 3+3(`G75` **[Fast-Pass]**), 프롬프트 로그 체크리스트, ACPS Lab 로드맵(`G77`: 동명대 현재 → `2027.03~` 국립창원대 임용 예정) | R5 소속 로드맵 명확 구분 |
| `02:44–02:49` | `G78–G80` | S3 · Part 6 | 실시간 질문판 FAQ 답변 + 5개 핵심 결론 + 1-Week / 1-Month / 1-Semester Action Plan | `live.html` FAQ 실시간 연계 |
| **`02:49–02:53`** | **`G80`** | **S3 · Part 6** | **[체크포인트 #9]** 1-Week Action Plan 퇴장 서약 (과정별 선호 실행 비교) | **`Poll #9` (`02:45` 목표)** · 정답 없음 |
| **`02:53–02:57`** | **`G82`** | **S3 · Part 6** | **1분 만족도·한줄소감 설문 오픈** & 미답변 질문 최종 응답 | 관리자 **`1분 설문 모달 열기`** 클릭 |
| `02:57–03:00` | `G83–G84` | Ref · Closing | 출처·체험관 QR(`G83` **[Fast-Pass]**) & 최종 질의응답·마무리 (`G84`) | `demo.html` / `live.html` 사후 공유 |

### 5개 YouTube 클립 시청 가이드 요약 (주 영상 5종 + 보조 영상 3종)

| 번호 | 슬라이드 | 영상 제목 (채널) | 재생 구간 | URL · 시청 전 질문 (요지) |
|---|---|---|---|---|
| **YT #1** | `G13` | ‘자율운항선박’ 시대… ‘데이터’로 국제표준 경쟁 맞선다 (채널i 산업뉴스 [INDUSTRY NEWS]) | `00:00–01:04` (전체) | `https://www.youtube.com/watch?v=hASa3wkxKns` · 조선·해양 엔지니어의 핵심 경쟁력은 선체 설계 vs 운항 데이터·국제표준? |
| **YT #2** | `G24` | 한화시스템 ‘해양무인체계’ 총출동! AI 기반 ‘유·무인 복합 전투체계’ 시연 (한화시스템 Hanwha Systems) | `00:00–00:59` (전체) | `https://www.youtube.com/watch?v=z8Gs7p-6xaQ` · 단일 무인정 자율주행 vs 유·무인 복합체계(MUM-T) 통합 지휘통제의 SW 역량 차이는? |
| **YT #3** | `G36` | Large Language Models explained briefly (3Blue1Brown) | `00:00–04:00` | `https://www.youtube.com/watch?v=LPZh9BOjkQs` · LLM이 다음 토큰 확률 예측 기계임을 알 때, 환각을 어떻게 통제할 것인가? |
| **YT #4** | `G47` | GenUI: AI-Generated Interfaces (NNgroup) | `01:00–03:24` | `https://www.youtube.com/watch?v=4pbYHXAe7Tg` · 텍스트 챗봇 vs 즉석 인터랙티브 시뮬레이터(GenUI)는 연구 직관을 어떻게 바꾸는가? |
| **YT #5** | `G58` | Physical AI for the Real World: A Vision From NVIDIA Robotics Research (NVIDIA Omniverse) | `00:00–03:00` | `https://www.youtube.com/watch?v=OTQIS-GTdV4` · 시뮬레이션에서 완벽하던 제어기가 실물 로봇·선박에서 실패하는 이유(Sim-to-Real Gap)는? |

#### 보조(Companion) YouTube 클립 3종 (`content_spec.json` · 특강 슬라이드 연동)

| 연계 번호 | 슬라이드 | 영상 제목 (채널) | 총 길이 / 재생 구간 | URL |
|---|---|---|---|---|
| **YT #1 보조** | `G13` | 현대 스마트십 리뷰 \| 자율운항 선박 시스템의 혁신 (`TH AutoReviews`) | `05:30` / `00:45–03:15` | `https://www.youtube.com/watch?v=GtyuXmpRfUg` |
| **YT #2 보조** | `G24` | LIG T.M.I.(Tech Master Insight) Ep.02. Unmanned & Future (`LIG Defense&Aerospace`) | `14:09` / `03:52–06:55 / 06:55–09:47` | `https://www.youtube.com/watch?v=nZdWfoZ97m8` |
| **YT #4 보조** | `G47` | A2UI 해부하기: 생성형 UI의 혁명 (`Decoded AI`) | `06:23` / `00:00–02:30` | `https://www.youtube.com/watch?v=DMRvJ9zXEdA` |

---

## 6. R5 소속 · 보안 및 개인정보준수 확인

- **소속 표기 원칙(R5)**: 웹앱(`demo.html`, `live.html`) 및 매뉴얼 전반에서 발표자 현재 소속은 **`동명대학교 전기제어학부 자율운항시스템전공 조교수`**로 일관 표기합니다. `국립창원대학교`는 `G77` 등 미래 로드맵(`2027.03~ 임용 예정`) 맥락에서만 사용합니다.
- **기밀·보안 준수(R5)**: 조선·방산 기업 사례는 공개된 채용 공고, 인재상, 산업 동향만 다루며 군사·선박 기밀 제원이나 상세 무기체계 스펙을 포함하지 않습니다.
- **익명성 및 최소 수집 원칙**: `live.html`은 이름·학번·이메일·전화번호 등 개인식별정보(PII)를 일절 수집하지 않으며, 브라우저 로컬 임의 클라이언트 ID(`u_...`)와 선택 그룹(`석사과정` 등 4종)만 저장해 강의 종료 후 안전하게 초기화(`위험 구역 → 전체 초기화`)할 수 있습니다.

## 투표 한 번에 열기 (2026-12-11 추가)
- 발표자 화면 → [모든 투표 한 번에 열기]: 투표 1~6을 모두 '진행 중'으로 열고 동시 열기 모드로 바뀜.
- 동시 열기 모드에서는 하나를 열어도 다른 투표가 자동 마감되지 않음. 학생은 각 슬라이드 QR(`live.html?poll=N`)로 들어오면 그 투표가 바로 뜸.
- 결과 공개는 투표별 [마감 · 소속 공개]. 마감하면 그 투표에 참여한 학생 화면에 결과가 자동으로 뜸.
- [한 개씩 여는 방식으로 돌아가기] 또는 투표 초기화로 기존 방식 복귀.
