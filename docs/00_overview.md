# 00. 프로젝트 개요 및 공통 규약

## 프로젝트 정의
- 명칭: 자세 교정 공부 웹앱 (가칭: BaroStudy)
- 목적: 정면 웹캠 기반 자세 추정으로 구부정한 자세를 감지·알림하고, 공부 시간 측정·코칭까지 제공하는 로컬 웹앱
- 배포 형태: 로컬 정적 사이트 (서버 코드 없음, 브라우저 단독 동작)
- 대상: 학생 1인 사용, 데스크 환경, 노트북 정면 웹캠

## 기술 스택 (변경 금지)
- 바닐라 HTML/CSS/JS, 버전당 단일 `index.html` 파일
- 포즈 추정: MediaPipe Pose Landmarker (`@mediapipe/tasks-vision` CDN, 모델 lite)
- 저장소: localStorage (v3에서만 사용)
- 외부 의존성: MediaPipe CDN 외 0개. 프레임워크/빌드도구/npm 금지
- 실행: `python -m http.server 8000` → `http://localhost:8000/v1/` 접속
  - file:// 직접 열기 금지 (getUserMedia가 secure context 요구, localhost는 충족)
  - venv 불필요 (표준 라이브러리만 사용)

## 폴더 구조
```
posture-study-app/
├── README.md          # 학생용 실행 안내
├── run.bat            # Windows 더블클릭 실행
├── run.sh             # Mac/Linux 실행
├── docs/              # 본 명세 문서들
├── v1/index.html      # 자세 교정 코어
├── v2/index.html      # + 공부 기록 (v1 복사 후 확장)
└── v3/index.html      # + 코칭·리포트 (v2 복사 후 확장)
```
- 각 버전은 완전히 독립 실행 가능해야 함 (상위 버전이 하위 버전 파일 참조 금지)
- v2는 v1 코드를 복사해 시작, v3는 v2를 복사해 시작 (발전 과정이 diff로 드러나야 함)

## 버전별 기능 경계 (명세 모듈 매핑)
| 기능 | v1 | v2 | v3 | 명세 |
|---|---|---|---|---|
| MediaPipe 연동·랜드마크 추출 | O | O | O | 01 |
| 사람 부재 감지 | O(표시만) | O(타이머 연동) | O | 01 |
| 캘리브레이션(기준선 캡처) | O(버튼식) | O(스트레칭 유도형) | O | 02 |
| 자세 판정(4신호+EMA+쿨다운) | O | O | O | 03 |
| 디버그 패널 | O | O | O(접힘 기본) | 03 |
| 자세 알림(배너+사운드) | O | O | O | 04 |
| 주기적 스트레칭 유도 | X | X | O | 04 |
| 공부 시작/끝, 시간 측정 | X | O | O | 05 |
| 일반/뽀모도로 2모드 | X | O | O | 05 |
| 세션 리포트·자세 점수 | X | X | O | 06 |
| 멘탈 케어 멘트 | X | X | O | 06 |
| localStorage 일별 누적 | X | X | O | 06 |

## 공통 상태 객체 (전 버전 공유 스키마)
```js
const state = {
  // 01 pose engine
  pose: { ready: false, present: false, lastSeenAt: 0, landmarks: null, fps: 0 },
  // 02 calibration
  calib: { done: false, baseline: null /* {neckRatio, shoulderTilt, earShoulderGap, scale} */ },
  // 03 judge
  judge: { features: null, ema: null, status: 'idle' /* idle|good|warning|slouch */, slouchStartedAt: 0, lastAlertAt: 0 },
  // 05 timer (v2+)
  timer: { mode: 'normal' /* normal|pomodoro */, running: false, paused: false,
           elapsedMs: 0, awayCount: 0, pomo: { phase: 'focus', cycle: 0, phaseEndsAt: 0 } },
  // 06 report (v3)
  session: { startedAt: 0, alertCount: 0, goodMs: 0, slouchMs: 0, stretchCount: 0 }
};
```
- 모듈 간 통신: 전역 state 직접 읽기 + 커스텀 이벤트(`document.dispatchEvent(new CustomEvent('posture:slouch'))` 등)
- 이벤트 명명: `posture:*`, `timer:*`, `calib:*`

## UI 공통 규약
- 색상: Navy `#333F50`(기본 텍스트/헤더), Gray `#888888`(보조), Red `#C04828`(경고), Blue `#185FA5`(액션), Green `#0F6E56`(정상)
- 배경: `#F7F8FA`, 카드 흰색 + 약한 그림자
- 레이아웃: 좌측 웹캠 프리뷰(랜드마크 오버레이 캔버스), 우측 컨트롤/상태 패널
- 폰트: 시스템 폰트 스택. 한국어 UI
- 웹캠 프리뷰는 좌우 반전(거울 모드) 표시, 단 좌표 계산은 원본 기준

## 구현 순서 (Claude Code 작업 지시)
1. v1: 01 → 02(버튼식) → 03 → 04(알림만) 순서로 단일 index.html에 통합
2. v2: v1 복사 → 05 추가 → 02를 스트레칭 유도형으로 교체 → 부재 감지를 타이머에 연동
3. v3: v2 복사 → 04에 스트레칭 유도 추가 → 06 추가
4. 각 버전 완성 시 체크리스트(각 모듈 md 하단) 검증 후 다음 버전 진행

## 금지 사항
- localStorage/sessionStorage를 v1·v2에서 사용 금지 (v3 전용)
- 외부 API 호출 금지 (멘탈 케어는 룰 기반)
- 영상/이미지 저장·전송 금지 (좌표만 메모리 처리, 프라이버시 원칙)
- z 좌표 사용 금지 (x, y, visibility만 사용)
