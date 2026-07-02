# 01. Pose Engine (MediaPipe 래퍼 + 부재 감지)

적용 버전: v1, v2, v3 공통 코어

## 책임
- MediaPipe Pose Landmarker 로드·초기화
- 웹캠 스트림 획득, 프레임 루프 실행
- 매 프레임 33개 랜드마크 추출 → `state.pose.landmarks` 갱신
- 사람 존재/부재 판정 → `state.pose.present` 갱신 + 이벤트 발행
- 프리뷰 캔버스에 랜드마크 오버레이 렌더

## 초기화
```js
import { PoseLandmarker, FilesetResolver } from
  "https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@latest";
// modelAssetPath: pose_landmarker_lite.task (CDN)
// runningMode: "VIDEO", numPoses: 1
```
- 카메라: `getUserMedia({ video: { width: 640, height: 480 } })`
- 루프: `requestAnimationFrame` + `detectForVideo(video, timestamp)`
- 추론 주기: 매 프레임 추론하되, 성능 미달 시(15fps 미만) 2프레임당 1회로 자동 절감
- fps 계산해 `state.pose.fps`에 기록 (디버그 패널 표시용)

## 사용 랜드마크 (인덱스 고정)
| 부위 | idx |
|---|---|
| 코 | 0 |
| 좌/우 귀 | 7 / 8 |
| 좌/우 어깨 | 11 / 12 |
- z 좌표 사용 금지. x, y, visibility만 사용
- 프레임 유효 조건: 코·양어깨 visibility ≥ 0.5. 미달 프레임은 판정에서 제외(직전 값 유지)

## 부재 감지
- 부재 정의: 포즈 미검출 또는 핵심 랜드마크(코·양어깨) visibility < 0.5 상태가 `AWAY_GRACE_MS`(기본 5000ms) 연속 지속
- 복귀 정의: 유효 프레임이 1000ms 연속 지속 (깜빡임 복귀 오탐 방지)
- 이벤트: 부재 확정 시 `pose:away`, 복귀 확정 시 `pose:back` 발행
- v1: 상태 패널에 "자리 비움" 표시만
- v2+: 05 타이머가 이 이벤트 구독해 자동 일시정지/재개 + awayCount 증가

## 프리뷰 렌더
- video 요소 위에 canvas 오버레이, 거울 모드(CSS transform: scaleX(-1))
- 사용 랜드마크 5점만 점 표시 + 어깨선 1개 라인 (전신 스켈레톤 불필요)
- 상태별 점 색상: 정상 Green, 경고 Red, 미캘리브레이션 Gray

## 에러 처리
- 카메라 권한 거부: 안내 문구 + "다시 시도" 버튼 (앱 진행 차단)
- localhost 아닌 file:// 접속 감지(`location.protocol === 'file:'`): 실행 안내 문구 표시
- MediaPipe 로드 실패: 네트워크 확인 안내 (CDN 의존 명시)

## 완성 체크리스트
- [ ] 카메라 켜지고 랜드마크 5점 + 어깨선이 실시간 오버레이됨
- [ ] 화면에서 사라지면 5초 후 "자리 비움" 표시, 복귀 1초 후 해제
- [ ] fps가 디버그 패널에 표시됨
- [ ] file:// 접속 시 안내 문구 노출
