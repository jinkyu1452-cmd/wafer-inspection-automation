# 웨이퍼 모형 검사·분류 자동화 라인

웨이퍼 **모형**의 다이 검사·불량 마킹·분류·팔레트 적재·AGV 반출을 연결하는 7인 팀 프로젝트입니다. 이 저장소에는 팀 전체 소스를 담고, 김상원 담당인 **R4 로봇·CAM3**를 중심으로 설명합니다.

| 구분 | 내용 |
| --- | --- |
| 기간 | 2026.11.12 ~ 12.17 (팀 자료의 일정) |
| 담당 | 김상원 · R4 · `robot_teach/` |
| 주요 기술 | Python, myCobot 280, OpenCV, 로봇 티칭·시퀀스, 통신 시뮬레이션 |
| 시연 | [시연영상 보기·다운로드](https://github.com/jinkyu1452-cmd/wafer-inspection-automation/releases/download/demo-v1/demo.mp4) |
| 팀 원본 | [smlee11-hash/Moble-Final-Team-Project](https://github.com/smlee11-hash/Moble-Final-Team-Project) |
| 소스 기준 | 팀 main 커밋 `1eb43ea5b7023cb9400539a74d31a35dc779a819` |

## 내가 구현한 부분

| 담당 업무 | 관련 코드와 자료 |
| --- | --- |
| 로봇 티칭 | 관절 조그·자세 저장·시퀀스 구성·실행 — [robot_teach](robot_teach/README.md), [poses.py](robot_teach/poses.py), [sequences.py](robot_teach/sequences.py) |
| 안전 제어 | 관절 한계·속도 상한·정지 잠금·연결 감시 — [safety.py](robot_teach/safety.py) |
| 로봇 드라이버·재사용 | 가상/실물 드라이버와 라인 호출 인터페이스 — [drivers](robot_teach/drivers/), [robot_lib.py](robot_teach/robot_lib.py) |
| CAM3 영상 확인 | 픽업 원판과 팔레트 검출·위치/각도 확인 — [cam3_view](robot_teach/cam3_view/README.md) |
| 팔레트 이송·현장 시험 | CAM3와 로봇 이송을 연결한 실행·시험 경로 — [cam3_field](robot_teach/cam3_field/README.md), [r4_auto_cycle_pallet.py](robot_teach/cam3_field/r4_auto_cycle_pallet.py) |
| 통신 사전 점검 | 실제 장비 없이 라인 연동 흐름을 확인하는 [r4_comm_sim](robot_teach/r4_comm_sim/README.md) |

담당 근거는 [팀 역할표](README.original.md#담당과-폴더), [R4 README](robot_teach/README.md), [진행기록](robot_teach/docs/진행기록.md)입니다. 팀 공용 규격과 다른 담당 코드를 개인 단독 구현으로 표시하지 않습니다.

## 팀 전체 흐름

`공급 → CAM1 검사 → CAM3 확인·로봇 분류 → OK 팔레트 적재 / NG 마킹 → AGV 반출`

라인 컨트롤러·펌웨어·CAM1 검사·마킹·MES/AGV·WPF는 각 팀원의 공동 결과물로, 이 저장소에 함께 포함되어 있습니다.

## 실행과 검증 자료

- 장비별 설치·실행은 [팀 원본 README](README.original.md)와 각 담당 폴더 문서를 확인합니다. 전체 코드를 한 명령으로 실행하는 구성은 아닙니다.
- R4 가상 실행·라이브러리는 [robot_teach/README.md](robot_teach/README.md), CAM3 현장 실행은 [cam3_field/README.md](robot_teach/cam3_field/README.md)를 따릅니다.
- 가상 시험, 단독 실물 시험, 전체 라인 통합 시연은 서로 다른 확인 범위입니다. README의 이전 상태 설명과 이후 진행기록·제공 시연영상을 구분해 확인합니다.
- 제공 ZIP을 기준으로 정리했으며, 각 팀원 PC의 미업로드 변경·별도 브랜치는 포함하지 않습니다. 이번 정리에서 실제 로봇과 전체 라인을 재구동하지 않았습니다.

## 공개본 설정

실제 접속 설정·DB·가상환경·빌드 결과를 제외하고 사설 IP를 로컬 예시로 바꿨습니다. 보존한 티칭 값과 현장 기록은 당시 장비 배치 기준이므로 다른 배치에서 그대로 실행하지 않고 장비 문서에 따라 확인해야 합니다.

## 다른 프로젝트

[C# 굿즈샵 키오스크](https://github.com/jinkyu1452-cmd/csharp-goods-kiosk) · [AI 이미지 편집 프로그램](https://github.com/jinkyu1452-cmd/ai-image-editor) · [PIRATE DEFENSE — 실시간 협동 디펜스](https://github.com/jinkyu1452-cmd/pirate-defense) · [원격근무 업무처리 시스템](https://github.com/jinkyu1452-cmd/remote-work-management) · [라즈베리파이 무인 주차 정산·차단기 제어](https://github.com/jinkyu1452-cmd/raspberrypi-parking-system)

[소스·기여 안내](SOURCE_NOTICE.md)
