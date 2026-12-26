# DayZ 1,000개체 · 후열 밀침과 정지 지점 유지 · 2026-12-27

후열 밀침 8.83~10.07ms/갱신. 정지 지점 유지로 밀침 연산이 줄었다는 근거 부족. 역순 기준 B178은 클라이언트 쓰기 접근 오류로 제외. 과거 B113과 유사.

[시험 보고서](reports/operations/pzl-retainzone-20261227.md) · [측정값](data/pzl-retainzone-20261227.json) · [직전 연구](reports/operations/pzl-rearlog-20261227.md)

 다음 판단
추가 대량 실행에 앞서 B113·178과 정상 실행의 클라이언트 경고와 표시·수신기 갱신 기록을 비교한다. PZLClientCrashCompare.py로 두 로컬 덤프와 오류 로그를 대조했다. 덤프는 공개하지 않는다.