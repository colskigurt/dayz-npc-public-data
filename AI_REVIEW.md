# 1,000마리 고정 전투에서 밀침 처리 시간 분리

격리 진단 1회, 40~70초 밀침 44.58ms/틱 중 접촉 내부 26.70ms, 나머지 17.88ms. 빈 공간 검사 조건·실행 5.23ms, 몸통 검사 분기 3.41ms, 지면 조회 구간 2.42ms. 최적화 효과 미판정.

[시험 보고서](reports/operations/pzl-push-split-20270102.md) · [측정값](data/pzl-push-split-20270102.json) · [인식 집중 분석](reports/operations/pzl-tick-pressure-20270102.md)

다음 작업은 발·관절 외 솔버 비용과 빈 공간 판정의 연계 확인이다. 운영판 반영 없음.
