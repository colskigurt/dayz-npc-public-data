# 발 지지 검사 위치 배열 재사용의 실제 비용

1,000마리 고정 전투 2쌍에서 고정 배열 준비 시간은 평균 0.336→0.062ms/틱으로 줄었지만 서버 p95 평균은 168.66→183.47ms로 늘었다. 전체 CPU·처리량 개선 미입증, 미채택.

[시험 보고서](reports/operations/pzl-offset-reuse-20270102.md) · [측정값](data/pzl-offset-reuse-20270102.json) · [밀침 비용 분리](reports/operations/pzl-push-split-20270102.md)

다음 작업은 접촉 내부 타이머에서 분리되지 않은 10.79ms/틱의 귀속 확인이다. 운영판 반영 없음.
