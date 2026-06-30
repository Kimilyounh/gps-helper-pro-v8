# GPS Helper Pro v8 Ultimate

대리운전 전용 GPS 안정화 보조 앱입니다.

## v8 Ultimate 주요 기능

- 스마트 알림바: GPS 정확도, 현재 속도, LTE/5G, 배터리, 마지막 갱신 상태 표시
- 화면 꺼짐/Doze 대응 강화: Foreground Service + WakeLock 기반 자동점검 유지
- 운행 자동 감지: 속도 기반 운행 시작/정차 판단 안내
- 지도 기록: 오늘 이동 경로, 마지막 정상 좌표, GPS 끊김 위치 표시 기반
- 즐겨찾기 좌표: 집, 차고지, 콜센터, 목적지 좌표 저장/복사
- GPS 건강 점수: 정확도, 끊김 횟수, LTE 상태, 평균 오차 기반 100점 점수화
- 차량 블루투스 연동: 블루투스 연결 상태 표시 및 음성 안내 강화
- 자동 백업: CSV, 설정, 운행 로그 백업/공유
- 음성 안내 강화: GPS 정상/약함/끊김/복구/LTE 약함/배터리 부족 안내
- 기사 전용 대시보드: 운행시간, 거리, 평균/최고 속도, GPS 안정도, 운행 횟수

## GitHub Actions

저장소에 업로드하면 `Build APK and AAB` 워크플로에서 APK/AAB를 생성합니다.

설치용은 `apk/debug/app-debug.apk`를 사용하세요.
`app-release-unsigned.apk`는 미서명 릴리스 APK입니다.
