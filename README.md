# 공간 격자 범위 확대와 중복 시야 검사 비용

미채택. 1,000마리 격자 밖 재검색은 531→0회, 470→0회로 줄었다. 10~30초 군집 계산은 두 쌍 모두 감소했으나 밀집 후 이점은 사라지고 서버 p95는 +8.78ms와 −3.91ms로 갈렸다.

[시험 보고서](reports/operations/pzl-grid-range-20270102.md) · [측정값](data/pzl-grid-range-20270102.json) · [인식 분산 비교](reports/operations/pzl-horde-cadence-20270102.md)

다음 작업은 중간층 밀침 호출 조건 분리다. 운영판 반영 없음.
