# DayZ 호드 · 1,000개체 후열 이동 단계별 비용 · 2026-12-26

두 번째 중앙 지면 조회 구간 전체가 갱신당 0.296ms였다. 같은 좌표는 27.7%였고 나머지는 높이 등을 다시 반영한 별도 입력이다. 기록 처리와 밀침 소비가 각각 1.64ms, 1.73ms여서 중앙 조회 캐시의 우선순위를 낮춘다.

## 1. 목표
반복처럼 보이는 지지 검사의 실제 입력과 비용을 확인하고 기존 정밀도에서 다음 변경 대상을 고른다.

## 2. 실제 수행
PZL1000B89 한 번, DayZ 1.30 전용 서버와 클라이언트, 1,000개체 중 초기 전열 16, 후열 984. 지상·저층·고층 각 10초씩 3주기, 전후열에 스크립트 피해, 감염자 자율 공격. B87의 배열 격자를 유지하고 후열 Drive에서 기존 Floor와 SupportStepClear 동작을 계측용으로 분리했다. 두 중앙 검사 모두 실행했고 같은 호스트의 연속 두 입력 XYZ 차가 0인 경우만 대조했다.

## 3. 측정
갱신 1,301회. 아래 시간은 TickCount 누계 환산 후 전체 갱신 수로 나눈 근삿값이다. 스크립트 호출과 계측을 포함하며 순수 CPU self-time은 아니다.

구간|호출|ms/갱신
---|---|---
중앙 첫 Floor|231,504|0.479
중앙 재조회|231,504|0.296
좌우 지지 Floor 합계|463,008|0.572
높이별 벽 SphereCast와 루프|694,298|1.278
RenderOrigin·시계·표시 이력 Push|미집계|1.644
ConsumeContact 호출 구간|미집계|1.727
후열 Drive 전체(상위)|별도 집계 없음|7.334

지지·벽 사전검사 통과 231,397건, 거절 107건. 최종 이동 승인과 구별한다. 서버 벽시계 p50/p95/p99 65.49/97.45/113.00ms, 클라이언트 앱 dt 23/51/80ms. 서버·클라 프로세스 CPU 1000.82/1308.27ms/실제 초. 1,000개체 모두 2m 이상 이동. 공격자 24, 적중자 24, 적중 47회. 고층/하강/재등반 22/18/16. 사망·사망 포즈 완료·시체 접촉 각 2회. 생존 불일치 0/86,943 표본.

## 4. 원인과 한계
중앙 입력 일치 64,139건, 해당 결과 불일치 0건. 입력이 달랐던 167,365건까지 재사용할 근거가 없다. 동일 입력만의 시간과 캐시 관리 비용은 미측정이다. 표시 기록에는 위치 계산도 포함돼 배열 삭제만의 비용은 아직 모른다. 낙하 35회 모두 착지했고 34회 FOLLOW 복귀, 117번은 EGRESS 중 종료됐다. 5번의 지연 사유 표본은 FOOT_X_SUPPORT 8건, ROOT_SUPPORT 1건이었다. B87의 구조물 점유 사례와 구분한다.

## 5. 검증 수준
단일 실행 진단 성공, 자율 전투 부분 통과. B87과 계측 조건이 달라 개선율을 산출하지 않았다. 서버 p95 20ms 미달. 수동 사격·시각 품질·장시간 수용 미검증.

## 6. 변경 사항
prepare-pzl-footcost.ps1, PZLFootCost.ps1, PZLFootCost.c.in, PZLFootCost.py, PZLreportFootCost.py. 격리 미션 SHA-256 57AD27C31DE2ED059FAF4DE05E66D6542C205873ACE70DE87564FAD8CA45E620. 원본과 서명 PBO는 보존했다.

## 7. 근거
net130/PZL1000B89의 server-role-lod0.chernarusplus/init.c, server-profile의 script 로그 PZL_FLOOR·PZL_FT·PZL_SCALE, pzl-cost.tsv, native-state-contract.tsv, native-combat-events.tsv, terminal-state.tsv, server-frame.tsv와 CPU CSV. [실행 집계](https://github.com/colskigurt/dayz-npc-public-data/blob/main/data/pzl-foot-cost-20261226.json) · [격자 비교](https://github.com/colskigurt/dayz-npc-public-data/blob/main/reports/operations/pzl-dense-grid-20261226.md)

## 8. 다음 작업
표시 이력의 검색·저장 비용을 줄이는 후보를 기존 보간 식, 시각 지연, 접촉과 피격 수신기 위치가 유지되는 조건으로 검토한다. 밀침과 지지 검사 생략은 적용하지 않는다.
