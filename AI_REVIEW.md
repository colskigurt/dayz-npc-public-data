# DayZ | 다면 등반과 근접 분산은 64마리에서 개선, 1,000마리에서 미채택

1,000마리 고정 전투 10쌍. 서버 p95 172.75→186.96ms, 근접 쌍 448.44→544.47, 명중 61.9→56.2회. 기존 실행본 유지. [64마리 고저차·평지 상세 보고서](https://raw.githubusercontent.com/colskigurt/dayz-npc-public-data/bea33742a9a07c8cd22a6e243ecc87485cf954b7/reports/latest.md)

[시험 보고서](reports/operations/pzl-series1044-20261231.md) · [측정값](data/pzl-series1044-20261231.json) · [직전 연구](reports/operations/pzl-series1022-20261231.md)

## 8. 잔여 문제

1,000마리 고저차·이동 전투는 이번 후보로 미검증이다. 다음에는 B484에서 다면 링크만 분리하고 근접 이동률과 측방 이동을 독립 비교한다. 118개 실행 폴더 논리 9.26GiB, 압축 할당량 약 3.41GiB. 새 대용량 캐시나 프로젝트 사본을 만들지 않았다. 별도 백업 복사 없이 기존 원본과 diff·해시·실패 기록 보존. 재생성 가능한 미션 임시본만 향후 검토 대상이며 삭제는 하지 않았다.
