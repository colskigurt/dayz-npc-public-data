# DayZ 1,000개체 · 고층 추적 시 상세 후열 비용 · 2026-12-27

B161 진단 1회. 상세 후열 이동은 지상 20.61→고층 36.69ms/갱신. 증가분 16.08ms 중 지상 계획 0.57ms, 접촉 2.21ms, 그 외 약 13.30ms. 서버 p95 166.04ms. 20ms 미달. 최적화 미적용.

[시험 보고서](reports/operations/pzl-detailmeter-20261227.md) · [측정값](data/pzl-detailmeter-20261227.json) · [직전 연구](reports/operations/pzl-width-repeat-20261227.md)

 다음 판단
현재 결과로는 지상 계획 주기나 지지 검사를 일괄 줄이지 않는다. 기존 DGBNativeTraversal.Follow에서 PlanConnection→DGBFixturePlanner.Select의 링크 순회와 DGBNativeAdmission.Choose의 독립적인 입구 투영·지지 확인, 일반 지상 보행 및 밀침을 분리한다. 같은 고층 장면에서 상세 이동 잔여 시간이 어느 호출에 집중되는지 확인된 뒤 해당 계산만 국소 변경한다. 공격·밀침·착지와 지속적인 재시도는 유지한다.