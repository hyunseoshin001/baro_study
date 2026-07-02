# 03. Posture Judge (자세 판정)

적용 버전: v1, v2, v3 공통 코어. 본 프로젝트의 기술적 핵심

## 책임
- 매 유효 프레임 4개 피처 계산 → EMA 스무딩 → 기준선 대비 편차 판정
- 구부정 지속 시 `posture:slouch` 이벤트 발행 (알림은 04 담당)
- 디버그 패널에 실시간 수치 노출 (임계 튜닝용)

## 피처 정의 (모두 scale-invariant, 어깨너비로 정규화)
```
shoulderWidth = dist(어깨L, 어깨R)
shoulderMid   = midpoint(어깨L, 어깨R)

f1 neckRatio      = (shoulderMid.y - 코.y) / shoulderWidth     // 감소 = 고개 떨굼
f2 shoulderTilt   = |atan2(...)| (도)                          // 증가 = 좌우 기울임
f3 earShoulderGap = avg(|귀y-어깨y|) / shoulderWidth           // 감소 = 어깨 움츠림/말림
f4 scale          = shoulderWidth                              // 증가 = 화면으로 다가옴(무너짐 프록시)
```
- 귀 visibility < 0.5면 f3 제외하고 판정 (정면에서 귀가 가려질 수 있음)

## 스무딩
- 각 피처에 EMA 적용: `ema = α*현재 + (1-α)*직전`, α 기본 0.3
- 부재→복귀 직후 EMA 리셋 (튐 방지)

## 판정 규칙 (기준선 대비 상대 편차)
| 신호 | 조건 (기본 마진) |
|---|---|
| 고개 떨굼 | ema.neckRatio < baseline.neckRatio × (1 - 0.15) |
| 좌우 기울임 | ema.shoulderTilt > baseline.shoulderTilt + 8(도) |
| 어깨 움츠림 | ema.earShoulderGap < baseline.earShoulderGap × (1 - 0.20) |
| 다가옴 | ema.scale > baseline.scale × (1 + 0.15) |
- **slouch 후보**: 위 4개 중 1개 이상 충족
- 상태 머신: good → (후보 `SLOUCH_HOLD_MS`=3000ms 연속) → slouch → (정상 2000ms 연속) → good
- slouch 진입 시점에 `posture:slouch` 발행. 단 직전 알림으로부터 `ALERT_COOLDOWN_MS`(기본 300000ms=5분) 이내면 이벤트는 발행하되 04가 무음 처리
- v3 집계용: good/slouch 상태별 체류 시간을 `state.session.goodMs/slouchMs`에 누적

## 디버그 패널
- 토글 가능한 우하단 패널. 표시 항목:
  - fps, 4피처의 (현재 EMA / 기준선 / 편차%) 표
  - 현재 상태(good/slouch), slouch 지속 ms, 쿨다운 잔여
  - 마진 4개를 슬라이더로 실시간 조정 가능 (튜닝 후 코드 기본값 갱신용)
- v1·v2: 기본 펼침 / v3: 기본 접힘

## 튜닝 절차 (사용자 직접 수행, README에 포함)
1. 캘리브레이션 후 의도적으로 고개 떨굼·기울임·움츠림·다가옴 각각 수행
2. 디버그 패널에서 각 동작 시 편차%가 마진을 넘는지 확인
3. 오탐(정상인데 경고)이 잦으면 해당 마진 ↑, 미탐이면 ↓

## 완성 체크리스트
- [ ] 고개를 푹 숙이면 3초 후 slouch 상태 진입
- [ ] 바로 앉으면 2초 후 good 복귀
- [ ] 어깨 한쪽 기울임·움츠림·화면 다가옴 각각 단독으로도 검출됨
- [ ] 디버그 패널 수치가 실시간 갱신되고 슬라이더 조정이 즉시 반영됨
- [ ] 5분 쿨다운 내 재발 시 알림 무음 확인
