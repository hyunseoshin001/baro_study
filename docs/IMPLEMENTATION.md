# BaroStudy 구현 상세 문서 (완성본 기준)

> 이 문서는 `docs/00~07` 설계 명세가 실제 코드(`v1/`, `v2/`, `v3/index.html`)로 어떻게
> 구현됐는지를 **함수·상수·수식 단위까지** 정리한 완성 보고서입니다.
> 설계 명세(왜/무엇)와 구현(어떻게)을 1:1로 대조할 수 있도록 구성했습니다.

---

## 목차
1. [프로젝트 개요](#1-프로젝트-개요)
2. [실행 방법](#2-실행-방법)
3. [파일 구조와 버전 경계](#3-파일-구조와-버전-경계)
4. [공통 아키텍처](#4-공통-아키텍처)
5. [모듈 01 — Pose Engine](#5-모듈-01--pose-engine)
6. [모듈 02 — Calibration](#6-모듈-02--calibration)
7. [모듈 03 — Posture Judge (기술 핵심)](#7-모듈-03--posture-judge-기술-핵심)
8. [모듈 04 — Nudge](#8-모듈-04--nudge)
9. [모듈 05 — Timer](#9-모듈-05--timer)
10. [모듈 06 — Report](#10-모듈-06--report)
11. [상수 총람](#11-상수-총람)
12. [이벤트 흐름도](#12-이벤트-흐름도)
13. [완성 체크리스트 (전 모듈)](#13-완성-체크리스트-전-모듈)
14. [자세 감지 튜닝 가이드](#14-자세-감지-튜닝-가이드)
15. [한계 및 향후 과제](#15-한계-및-향후-과제)

---

## 1. 프로젝트 개요

| 항목 | 내용 |
|---|---|
| 명칭 | BaroStudy — 자세 교정 공부 웹앱 |
| 목적 | 정면 웹캠으로 자세를 추정해 구부정한 자세를 감지·알림하고, 공부 시간 측정·코칭까지 제공 |
| 형태 | 로컬 정적 사이트 (서버 코드 없음, 브라우저 단독 동작) |
| 대상 | 학생 1인, 데스크 환경, 노트북 정면 웹캠 |
| 기술 스택 | 바닐라 HTML/CSS/JS + MediaPipe Pose Landmarker(lite) CDN. 프레임워크·빌드도구·npm 없음 |
| 프라이버시 | 영상/이미지 저장·전송 없음. 좌표만 메모리에서 처리. z 좌표 미사용 |

**핵심 설계 결정**
- 절대 임계값이 아닌 **개인 캘리브레이션 기준선 대비 상대 편차**로 판정 → 라벨 불필요·개인화.
- 4개 피처를 모두 **어깨너비로 정규화**(scale-invariant) → 카메라 거리·해상도에 강건.
- 시간 계산은 `performance.now()` **구간 합산** → 탭 백그라운드 드리프트 방지.

---

## 2. 실행 방법

`file://` 직접 열기는 카메라(getUserMedia)가 secure context를 요구하므로 **불가**. 반드시 localhost로 서빙.

**Windows**
```cmd
cd C:\Users\<사용자>\Downloads\posture-study-app\posture-study-app
run.bat
```
또는 직접:
```cmd
python -m http.server 8000
```

**Mac/Linux**
```bash
./run.sh          # 또는  python3 -m http.server 8000
```

**접속 주소**
- `http://localhost:8000/v1/` — 자세 교정 코어
- `http://localhost:8000/v2/` — + 공부 타이머
- `http://localhost:8000/v3/` — + 리포트·코칭

> 첫 실행 시 브라우저 **카메라 권한 허용** 필요. MediaPipe 모델 CDN 로드를 위해 **인터넷 연결** 필요. 종료는 cmd에서 `Ctrl+C`.

---

## 3. 파일 구조와 버전 경계

```
posture-study-app/
├── README.md              # 학생용 실행 안내
├── run.bat / run.sh       # 실행 스크립트 (python http.server 8000)
├── docs/                  # 설계 명세 + 본 구현 문서
├── v1/index.html          # 자세 교정 코어              (약 25KB)
├── v2/index.html          # + 공부 기록 (v1 복사 후 확장)  (약 31KB)
└── v3/index.html          # + 코칭·리포트 (v2 복사 후 확장)(약 44KB)
```

각 버전은 **독립 실행**(상위→하위 참조 없음). 발전 과정이 diff로 드러나도록 v1→v2→v3 순서로 확장.

### 버전별 기능 경계

| 기능 | v1 | v2 | v3 | 명세 |
|---|:--:|:--:|:--:|:--:|
| MediaPipe 연동·랜드마크 추출 | ✅ | ✅ | ✅ | 01 |
| 사람 부재 감지 | 표시만 | 타이머 연동 | ✅ | 01 |
| 캘리브레이션 | 버튼식 | 스트레칭 유도형 | 스트레칭 유도형 | 02 |
| 자세 판정(4신호+EMA+쿨다운) | ✅ | ✅ | ✅ | 03 |
| 디버그 패널 | 펼침 | 펼침 | 접힘 | 03 |
| 자세 알림(배너+사운드) | ✅ | ✅ | ✅ | 04 |
| 주기적 스트레칭 유도 | ❌ | ❌ | ✅ | 04 |
| 공부 시간 측정 | ❌ | ✅ | ✅ | 05 |
| 일반/뽀모도로 2모드 | ❌ | ✅ | ✅ | 05 |
| 세션 리포트·자세 점수 | ❌ | ❌ | ✅ | 06 |
| 멘탈 케어 멘트 | ❌ | ❌ | ✅ | 06 |
| localStorage 일별 누적 | ❌ | ❌ | ✅ | 06 |

---

## 4. 공통 아키텍처

### 4.1 전역 상태 객체 (00 스키마)

전 버전 공유. v1은 `timer`·`session` 미포함, v2는 `session` 미포함.

```js
const state = {
  pose:  { ready, present, lastSeenAt, landmarks, fps },
  calib: { done, baseline /* {neckRatio, shoulderTilt, earShoulderGap, scale} */ },
  judge: { features, ema, status /* idle|good|slouch */, slouchStartedAt, lastAlertAt },
  timer: { mode /* normal|pomodoro */, running, paused, elapsedMs, awayCount,
           pomo:{ phase /* focus|break */, cycle, phaseEndsAt } },   // v2+
  session: { startedAt, alertCount, goodMs, slouchMs, stretchCount }, // v3
};
```

### 4.2 모듈 간 통신 — 커스텀 이벤트

| 이벤트 | 발행 | 구독 | 의미 |
|---|---|---|---|
| `pose:away` | 01 | 상태표시(v1) / 타이머(v2+) | 부재 확정 |
| `pose:back` | 01 | 상태표시 / 타이머 | 복귀 확정 (EMA 리셋 동반) |
| `calib:done` | 02 | 판정 활성화 | 기준선 캡처 완료 |
| `posture:slouch` | 03 | 04 | 구부정 진입 |
| `timer:break` | 05 | 04 | 뽀모도로 휴식 시작 → 스트레칭 유도 |
| `timer:stretchDue` | 05 | 04 | 일반모드 50분 경과 → 스트레칭 유도 |

### 4.3 렌더 파이프라인

```
requestAnimationFrame(loop)
  └ performance.now() 타임스탬프
     └ (fps<15면 2프레임당 1회) poseLandmarker.detectForVideo()
        └ handleResult()
            ├ lmValid() 유효성 검사
            ├ updatePresence()  → pose:away / pose:back
            ├ computeFeatures() → (캡처 중이면 수집) / (calib 완료면 runJudge())
            └ draw() 오버레이 + renderDebug() 패널
```

### 4.4 UI 공통 규약

- **색상**: Navy `#333F50`(텍스트/헤더), Gray `#888888`(보조), Red `#C04828`(경고), Blue `#185FA5`(액션), Green `#0F6E56`(정상). 배경 `#F7F8FA`, 카드 흰색.
- **레이아웃**: 좌측 웹캠 프리뷰(오버레이 캔버스) + 우측 컨트롤/상태 패널. 820px 이하 1열.
- **거울 모드**: 프리뷰·오버레이 `transform: scaleX(-1)`, 좌표 계산은 원본 기준.
- 한국어 UI, 시스템 폰트 스택.

---

## 5. 모듈 01 — Pose Engine

**책임**: MediaPipe 로드·초기화, 웹캠 스트림, 프레임 루프, 랜드마크 추출, 부재 판정, 오버레이 렌더.

### 5.1 초기화 (`init` → `startCamera`)
```js
const vision = await FilesetResolver.forVisionTasks(".../wasm");
poseLandmarker = await PoseLandmarker.createFromOptions(vision, {
  baseOptions:{ modelAssetPath:".../pose_landmarker_lite/float16/1/pose_landmarker_lite.task",
                delegate:"GPU" },
  runningMode:"VIDEO", numPoses:1
});
// 카메라
navigator.mediaDevices.getUserMedia({ video:{ width:640, height:480 }, audio:false });
```

### 5.2 프레임 루프 & fps 자동 절감 (`loop`)
- `requestAnimationFrame` + `detectForVideo(video, performance.now())`.
- 1초마다 프레임 수로 `state.pose.fps` 계산.
- **fps < 15면 `frameSkip=true` → 2프레임당 1회 추론**(`skipToggle`)으로 부하 절감.

### 5.3 사용 랜드마크 (인덱스 고정)
```js
const LM = { NOSE:0, EAR_L:7, EAR_R:8, SHO_L:11, SHO_R:12 };
```
- **z 좌표 미사용** — x, y, visibility만 사용.
- **유효 프레임 조건** (`lmValid`): 코·좌어깨·우어깨 `visibility ≥ 0.5`. 미달 프레임은 판정 제외(직전 값 유지).

### 5.4 부재 감지 (`updatePresence`)
- **부재 확정**: 무효 상태가 `AWAY_GRACE_MS=5000ms` 연속 → `state.pose.present=false`, `pose:away` 발행.
- **복귀 확정**: 유효 프레임이 `BACK_HOLD_MS=1000ms` 연속 → `present=true`, **EMA 리셋**, `pose:back` 발행.
- 추적 변수: `invalidSince`, `validSince`, `lastValidTs`.
- v1은 뱃지 표시만 / v2+는 타이머가 이 이벤트로 자동 일시정지·재개.

### 5.5 오버레이 렌더 (`draw`)
- 사용 5점(코·양귀·양어깨) 점 + 어깨선 1개 라인만 그림(전신 스켈레톤 없음).
- 상태별 색: 미캘리브레이션 Gray / 정상 Green / 구부정 Red.

### 5.6 에러 처리 (`showError`)
- **카메라 권한 거부**: 안내 + "다시 시도" 버튼(`retryCam`).
- **file:// 접속**: `location.protocol==='file:'` 감지 시 실행 안내.
- **MediaPipe 로드 실패**: try/catch로 네트워크(CDN) 확인 안내.

---

## 6. 모듈 02 — Calibration

**책임**: "바른 자세" 기준선을 캡처해 `state.calib.baseline`에 저장. 03은 이 기준 대비 편차로만 동작.

### 6.1 기준선 스키마
```js
baseline = {
  neckRatio,       // (어깨중점y - 코y) / 어깨너비
  shoulderTilt,    // |atan2(우어깨y-좌어깨y, 우어깨x-좌어깨x)| (도)
  earShoulderGap,  // avg(|귀y - 같은쪽 어깨y|) / 어깨너비  (귀 미검출 시 null)
  scale            // 어깨너비 (정규화 좌표계)
}
```

### 6.2 캡처 방식 (공통)
- `CALIB_DURATION_MS=3000ms` 동안 유효 프레임의 각 피처를 수집.
- **중앙값(`median`)** 사용 — 평균 금지, 순간 튐에 강건.
- **유효 프레임 30개 미만이면 실패 처리** → 재시도 안내.
- 완료 시 `calib:done` 발행, 패널에 기준값 4개 표시(`showBaseline`).

### 6.3 v1 — 버튼식
- 흐름: **[기준 자세 캡처]** → 3초 카운트다운 오버레이("바른 자세를 유지하세요") → 3초 캡처 → 완료.
- **재캘리브레이션 버튼 상시 노출**(자리·의자 변경 대응).
- 캘리브레이션 전에는 판정 비활성(`status:'idle'`).

### 6.4 v2+ — 스트레칭 유도형 (`runStretchCalibration`)
- **[공부 시작]과 통합**. 흐름:
  1. 스트레칭 3단계 자동 진행 (`STRETCH_STEPS`)
     - "팔을 위로 쭉 뻗어 기지개를 켜세요" (5초)
     - "목을 좌우로 천천히 돌려주세요" (8초)
     - "허리를 펴고 정면을 바라보세요" (3초)
  2. 마지막 직후 **"그 자세 그대로!"** → 3초 캡처
  3. 캡처 완료 → **타이머 자동 시작**
- **설계 의도**: 스트레칭이 사용자를 자연스럽게 바른 자세로 유도 → 캡처 품질 향상.
- **건너뛰기**(`btnSkip`): 이미 캘리브레이션된 세션 재시작 시. 첫 세션에는 숨김.
- 단계 전환은 타이머 기반 자동(동작 인식 검증 없음 — 공수 절감, v3 한계점).

---

## 7. 모듈 03 — Posture Judge (기술 핵심)

**책임**: 유효 프레임마다 4피처 → EMA → 기준 대비 편차 판정 → `posture:slouch` 발행 + 디버그 수치 노출.

### 7.1 피처 정의 (`computeFeatures`, 모두 scale-invariant)
```
shoulderWidth = dist(어깨L, 어깨R)
shoulderMid.y = (어깨L.y + 어깨R.y)/2

f1 neckRatio      = (shoulderMid.y - 코.y) / shoulderWidth   // 감소 = 고개 떨굼
f2 shoulderTilt   = |atan2(우어깨y-좌어깨y, 우어깨x-좌어깨x)| (도) // 증가 = 좌우 기울임
f3 earShoulderGap = avg(|귀y-어깨y|) / shoulderWidth          // 감소 = 어깨 움츠림/말림
f4 scale          = shoulderWidth                            // 증가 = 화면으로 다가옴
```
- 귀 `visibility < 0.5`면 해당 귀 제외, 둘 다 없으면 `earGap=null`(f3 판정 제외).

### 7.2 스무딩 (`emaStep`)
```
ema = α·현재 + (1-α)·직전     // α = EMA_ALPHA = 0.3
```
- 부재→복귀 직후 `state.judge.ema=null`로 리셋(첫 프레임을 그대로 시드).

### 7.3 판정 규칙 (기준선 대비 상대 편차, 기본 마진)

| 신호 | 조건 |
|---|---|
| 고개 떨굼 | `ema.neckRatio < baseline.neckRatio × (1 − 0.15)` |
| 좌우 기울임 | `ema.shoulderTilt > baseline.shoulderTilt + 8°` |
| 어깨 움츠림 | `ema.earShoulderGap < baseline.earShoulderGap × (1 − 0.20)` |
| 다가옴 | `ema.scale > baseline.scale × (1 + 0.15)` |

- **slouch 후보** = 위 4개 중 1개 이상 충족.
- 마진 4개는 디버그 슬라이더로 실시간 조정(`margins` 객체), v3는 localStorage 저장.

### 7.4 상태 머신
```
idle ──calib:done──▶ good
good  ──(후보 SLOUCH_HOLD_MS=3000ms 연속)──▶ slouch   [posture:slouch 발행]
slouch──(정상   GOOD_HOLD_MS=2000ms   연속)──▶ good
```
- `slouchStartedAt` / `goodStartedAt`로 지속 시간 측정.

### 7.5 쿨다운 (`fireSlouch`)
- slouch 진입 시 항상 `posture:slouch` **발행**.
- 단 직전 알림으로부터 `ALERT_COOLDOWN_MS=300000ms(5분)` 이내면 **04가 무음 처리**(배너·비프 없음). 5분 초과 시 `lastAlertAt` 갱신 후 알림.

### 7.6 v3 집계
- good/slouch 상태 체류 시간을 프레임 간 `dt`로 `state.session.goodMs/slouchMs`에 누적.
- **실제 공부 중(`counting()`)일 때만** 누적(휴식·정지 제외). `dt<1000ms`만 반영(부재 갭 방지).
- 동시에 리포트용 **10분 버킷**(`buckets[]`)에 good/slouch 분배.

### 7.7 디버그 패널
- fps, 현재 상태, slouch 지속 ms, 쿨다운 잔여 s.
- 4피처 (현재 EMA / 기준선 / 편차%) 표 — 편차가 마진 초과 시 Red.
- 마진 4개 슬라이더(즉시 반영). **v1·v2 기본 펼침 / v3 기본 접힘.**

---

## 8. 모듈 04 — Nudge

**책임**: `posture:slouch` 수신 → 배너+사운드. v3는 주기적 스트레칭 유도.

### 8.1 자세 알림 (v1+, `nudge`)
- **배너**: 상단 슬라이드다운, Red 배경 흰 글자, **8초 자동 닫힘** + X 버튼(`showBanner`).
- **멘트 풀 5종** 랜덤(`MESSAGES`):
  - "허리 펴자! 목이 앞으로 나오고 있어요"
  - "잠깐, 자세 점검! 어깨를 펴볼까요"
  - "모니터에 너무 가까워요. 한 뼘 뒤로!"
  - "고개를 들어 정면을 봐주세요"
  - "지금 자세 그대로 10분이면 목이 고생해요"
- **사운드** (`beep`): WebAudio로 880Hz→660Hz **2음 비프** 합성(외부 오디오 파일 없음). **음소거 토글**(`soundOn`).
- 브라우저 Notification API 미사용(탭 활성 사용 전제).

### 8.2 억제 규칙 (`alertSuppressed`)
- 뽀모도로 **휴식 중**에는 자세 배너 억제(03 판정은 동작, 04만 무시).
- v3: **스트레칭 오버레이 활성 중**(`stretchActive`)에는 배너 억제(오버레이 우선).

### 8.3 주기적 스트레칭 유도 (v3, `triggerStretch`)
- **트리거**:
  - 뽀모도로: 휴식 phase 시작 시 `timer:break`.
  - 일반: 연속 공부 `STRETCH_INTERVAL_MS=50분`마다 `timer:stretchDue`.
- **표시**: 중앙 반투명 오버레이(`#stretchModal`), 02의 3단계 안내 재사용.
- **"지금 안 할래요"**(`sLater`) → `stretchAbort`로 닫고 다음 주기 연기.
- 정상 완료 시 `state.session.stretchCount++`.

---

## 9. 모듈 05 — Timer (v2+)

**책임**: 공용 타이머 코어 + 모드(일반/뽀모도로) 정책. 부재 자동 연동.

### 9.1 시간 계산 원리 (드리프트 방지)
`setInterval` 카운트 누적 금지 → `performance.now()` **구간 합산**.
```js
studyAccumMs   // 누적된 순공부(집중) 시간
studyRunStart  // 현재 측정 구간 시작 시각(0이면 미측정)
studyMs() = studyAccumMs + (studyRunStart ? now - studyRunStart : 0)

counting() = running && !paused && (mode==='normal' || pomo.phase==='focus')
```
- `refreshClocks()`: 상태 변경 시마다 **직전 구간을 flush 후 재무장** → 어떤 순서로 pause/resume/phase 전환이 와도 정확.
- phase 클럭(`phaseAccumMs`)도 동일 방식으로 뽀모도로 phase 전환 판정. **탭 백그라운드 1분에도 드리프트 없음.**
- UI는 250ms ticker로 갱신(HH:MM:SS, `fmt`).

### 9.2 동작
- `onStart`: 캘리브레이션(스트레칭) 성공 후 running 시작, 카운터 초기화.
- `onPauseToggle`: 수동 pause↔resume (`pauseReason='manual'`).
- `onStop`: flush 후 v2는 요약 alert / v3는 리포트 호출.

### 9.3 부재 연동
- `pose:away` 수신 → 자동 pause(`pauseReason='away'`) + **awayCount++**. away로 멈춘 시간은 순공부에 미산입.
- `pose:back` 수신 → **away 사유일 때만** 자동 resume(수동 pause는 유지 = 수동 우선).
- 수동 pause 중 away 발생 시 awayCount만 증가.

### 9.4 모드: 일반
- 무한 스톱워치. `stop`까지 누적.
- v3: 연속 집중 50분 경과 시 `timer:stretchDue` 발행 후 카운터(`lastStretchStudyMs`) 리셋.

### 9.5 모드: 뽀모도로
- 기본 25분 집중 / 5분 휴식, 분 단위 조절(v2 세션 내 유지, **v3 localStorage 저장**).
- phase 자동 전환: focus 종료 → `timer:break` + 휴식 카운트다운 → 종료 시 focus 복귀 + `cycle++` (`startPhase`).
- 휴식 중: 자세 배너 억제, **부재여도 awayCount 미증가**(휴식의 자리 비움은 정상).
- **집중 phase의 경과만 순공부(elapsedMs)에 산입**.
- UI: 진행 링(SVG, focus=Blue/break=Green), phase 라벨, 사이클 수.

### 9.6 UI 상태 표시
- `▶ 진행` / `⏸ 일시정지(수동)` / `🚶 자리 비움(자동)`.
- 모드 토글은 **start 전에만** 변경 가능(`lockMode`).

---

## 10. 모듈 06 — Report (v3)

**책임**: [공부 끝] 시 리포트 화면, 자세 점수, 멘탈 케어, localStorage 일별 누적, 주간 추이.

### 10.1 자세 점수 (`showReport`)
```
postureScore = round( goodMs / (goodMs + slouchMs) × 100 )
// goodMs + slouchMs == 0 이면 "측정 불가"
```
- 등급(`gradeOf`): 90+ 훌륭(Green) / 70+ 양호(Blue) / 50+ 분발(Amber) / 미만 주의(Red).

### 10.2 리포트 항목 (6지표)
순공부시간(HH시간 MM분) · 모드(일반/뽀모도로 N사이클) · 자리 이탈 횟수 · 자세 알림 횟수 · 스트레칭 완료 횟수 · 오늘 세션 수.

### 10.3 시간대별 추이 (`renderBucketChart`)
- 세션을 **10분 버킷**으로 나눠 버킷별 good 비율을 **인라인 SVG 막대**로 표시(차트 라이브러리 없음).
- 색: ≥70% Green / ≥50% Blue / 그 외 Red.

### 10.4 멘탈 케어 (`pickMental`, 룰 기반·외부 API 없음)
우선순위 매칭(위에서부터 첫 일치), 각 룰당 2~3종 랜덤:

| 우선순위 | 조건 | 톤 |
|---|---|---|
| 1 | 공부 ≥3h && 점수 ≥80 | 최고 칭찬 |
| 2 | 공부 ≥3h | 노력 인정 + 자세 한마디 |
| 3 | 점수 ≥80 | 자세 칭찬 + 시간 독려 |
| 4 | 알림 ≥5회 | 위로 + 환경 점검 제안 |
| 5 | 공부 <30m | 부담 덜기 |
| 6 | 기본 | 무난한 격려 |

- 멘트는 친근체, 1~2문장, 단정·비난 금지.

### 10.5 localStorage 스키마
```js
// key: "barostudy.days"
{ "2026-06-10": { studyMs, score, scoreWeight, awayCount, alertCount, stretchCount, sessions } , ... }
// key: "barostudy.settings"
{ focusMin, breakMin, muted, margins:{neck,tilt,gap,scale} }
```
- **같은 날 다중 세션**: `studyMs` 합산, `score`는 **시간 가중 평균**
  (`scoreWeight`에 측정 가능 세션의 studyMs만 누적해 가중).
- 자리 이탈·알림·스트레칭·세션 수 누적.

### 10.6 주간 추이 (`renderWeekChart`)
- 최근 7일 `studyMs`·`score`를 **인라인 SVG 이중 막대**로 표시(공부시간 Blue / 점수 Green, 범례 포함).

### 10.7 기타
- **[기록 초기화]**(`rReset`): confirm 후 `barostudy.days` 삭제.
- 설정(뽀모도로 분·음소거·마진 4개)은 변경 즉시 `saveSettings()`로 저장, 로드 시 `loadSettings()`로 복원.
- 디버그 패널 **기본 접힘**.

---

## 11. 상수 총람

| 상수 | 값 | 의미 | 모듈 |
|---|---|---|---|
| `VIS_MIN` | 0.5 | 랜드마크 유효 visibility 하한 | 01/03 |
| `AWAY_GRACE_MS` | 5000 | 부재 확정 유예 | 01 |
| `BACK_HOLD_MS` | 1000 | 복귀 확정 지속 | 01 |
| `CALIB_DURATION_MS` | 3000 | 기준선 캡처 시간 | 02 |
| `CALIB_MIN_FRAMES` | 30 | 캡처 최소 유효 프레임 | 02 |
| `EMA_ALPHA` | 0.3 | EMA 계수 | 03 |
| `SLOUCH_HOLD_MS` | 3000 | good→slouch 지속 | 03 |
| `GOOD_HOLD_MS` | 2000 | slouch→good 지속 | 03 |
| `ALERT_COOLDOWN_MS` | 300000 | 알림 무음 쿨다운(5분) | 03/04 |
| `STRETCH_INTERVAL_MS` | 3000000 | 일반모드 스트레칭 주기(50분) | 04/05 |
| `BUCKET_MS` | 600000 | 리포트 버킷(10분) | 06 |
| `margins.neck` | 0.15 | 고개 떨굼 마진 | 03 |
| `margins.tilt` | 8 | 좌우 기울임 마진(도) | 03 |
| `margins.gap` | 0.20 | 어깨 움츠림 마진 | 03 |
| `margins.scale` | 0.15 | 다가옴 마진 | 03 |

---

## 12. 이벤트 흐름도

```
[카메라] ─▶ MediaPipe ─▶ 랜드마크
   │
   ├─ 유효성(lmValid) ─┬─ 유효 ─▶ computeFeatures ─┬─ (캡처중) 샘플 수집 ─▶ baseline
   │                   │                            └─ (calib완료) runJudge
   │                   └─ 무효 ─▶ 부재 타이머
   │
   ├─ updatePresence ─▶ pose:away / pose:back ─▶ [타이머 pause/resume]  (v2+)
   │
   └─ runJudge ─▶ posture:slouch ─▶ [Nudge 배너+비프]   (쿨다운/휴식/스트레칭 시 억제)

[타이머] ─▶ timer:break / timer:stretchDue ─▶ [스트레칭 오버레이]  (v3)
[공부 끝] ─▶ 세션 집계 ─▶ 리포트(점수·추이·멘탈) ─▶ localStorage 누적  (v3)
```

---

## 13. 완성 체크리스트 (전 모듈)

**01 Pose Engine**
- [ ] 카메라 켜지고 5점 + 어깨선 실시간 오버레이
- [ ] 사라지면 5초 후 "자리 비움", 복귀 1초 후 해제
- [ ] fps 디버그 표시
- [ ] file:// 접속 시 안내 문구

**02 Calibration**
- [ ] (v1) 버튼 → 3초 카운트다운 → 기준값 4개 표시
- [ ] (v1) 캡처 중 이탈 시 실패 + 재시도 안내 / 재캘리브레이션 동작
- [ ] (v2) 공부 시작 → 스트레칭 3단계 → 캡처 → 타이머 시작이 끊김 없이 이어짐 / 건너뛰기

**03 Judge**
- [ ] 고개 푹 숙이면 3초 후 slouch, 바로 앉으면 2초 후 good
- [ ] 기울임·움츠림·다가옴 각각 단독 검출
- [ ] 디버그 수치 실시간 갱신 + 슬라이더 즉시 반영
- [ ] 5분 쿨다운 내 재발 시 무음

**04 Nudge**
- [ ] slouch 시 배너+비프, 8초 자동 닫힘, 멘트 매번 다름 / 음소거 토글
- [ ] (v3) 뽀모도로 휴식 진입 시 스트레칭 오버레이
- [ ] (v3) 일반모드 50분 경과 시 표시 / 연기 동작

**05 Timer**
- [ ] 일반: 시작→측정→이탈 5초 후 자동 멈춤→복귀 재개, 이탈 횟수 증가
- [ ] 뽀모도로: 25분→휴식 자동 전환, 휴식 중 배너 미표시, 사이클 카운트
- [ ] 휴식·이탈 시간이 순공부에 미산입
- [ ] 탭 1분 백그라운드에도 드리프트 없음

**06 Report**
- [ ] 공부 끝 → 6지표 + 추이 차트
- [ ] 멘트 조건별 상이
- [ ] 새로고침 후 주간 기록 유지, 같은 날 2세션 합산
- [ ] 기록 초기화 동작

> 위 항목들은 **명세대로 구현 완료** 상태이며, 라이브 웹캠 검출·타이밍은 실제 실행 시 이 체크리스트로 확인하고 필요하면 마진 슬라이더로 튜닝합니다.

---

## 14. 자세 감지 튜닝 가이드

1. 캘리브레이션 후 우하단 **디버그 패널** 열기.
2. 의도적으로 **고개 떨굼 / 좌우 기울임 / 어깨 움츠림 / 화면 다가옴**을 각각 수행.
3. 각 동작 시 해당 피처 **편차%가 마진을 넘는지** 확인.
4. **오탐**(정상인데 경고)이 잦으면 해당 마진 슬라이더 **↑**, **미탐**(못 잡음)이면 **↓**.
5. v3는 조정한 마진이 자동 저장되어 다음 실행에도 유지됨.

권장 정량 테스트: 4가지 불량 자세 각 10회 수행 시 검출률, 정상 자세 30분 중 오탐 횟수를 표로 기록(보고서 평가 항목).

---

## 15. 한계 및 향후 과제

- **정면 카메라의 깊이(z) 한계** — z 미사용 정책상 전후 기울기 판별은 `scale`(다가옴) 프록시에 의존. 측면/45도·깊이 센서로 확장 여지.
- **스트레칭 동작 미검증** — 타이머식 자동 진행이라 실제 수행 여부는 확인하지 않음. 동작 인식 추가 여지.
- **룰 기반 판정** — 개인 데이터 누적 후 이상탐지/분류 모델 학습 여지.
- **단일 사용자 전제** — 다중 사용자·기기 확장 여지.
- **CDN 의존** — MediaPipe 모델을 인터넷에서 로드. 오프라인 미지원.

> 이 한계들은 최종 보고서(`docs/07_report_paper.md`)의 "6. 한계 및 향후 과제"와 직접 연결됩니다.
