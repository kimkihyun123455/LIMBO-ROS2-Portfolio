# LIMBO | ROS 2 자율주행 로봇

**실내 행사장을 순회하는 자율주행 분리수거 로봇 — 개인 개발 포트폴리오**

광주인공지능사관학교 7기 피지컬 AI 팀 프로젝트. 행사장 내 이동 중 장애물을 회피하고 지정된 경로를 순회하며, 분리수거 인식 및 피드백 기능을 제공하는 로봇을 개발했다.

## 개인 담당 및 경험

| 분야 | 수행 내용 |
| --- | --- |
| 자율주행 시뮬레이션 | Gazebo 기반 로봇 모델 및 환경 구성, ROS 2 센서 데이터와 주행 동작 확인 |
| 경로 추종 및 장애물 회피 | Nav2 / MPPI 설정 검토 및 조정, 경유지 도달 전 감속·정지 문제 분석 |
| 실물 로봇 연동 | LiDAR·RGB-D 센서 데이터 처리, Jetson·RoboClaw 기반 구동부 연동 및 테스트 |

관심 직무: ROS 2 기반 로봇 소프트웨어 및 자율주행 개발.

## 주행 시스템

```mermaid
flowchart LR
  S["LiDAR / RGB-D"] --> M["지도·위치 추정 / Costmap"]
  M --> N["Nav2 / MPPI"]
  N --> D["구동 노드 / RoboClaw"]
  D --> R["차동 구동 로봇"]
```

**관련 기술:** ROS 2, Python, Gazebo, RViz2, Nav2, MPPI, SLAM Toolbox, PointCloud, Jetson, RoboClaw

## 기술 기록

| 문서 | 주요 내용 |
| --- | --- |
| [시스템 구성](docs/architecture.md) | 센서 입력부터 구동까지의 데이터 흐름 |
| [자율주행 개발](docs/navigation.md) | 시뮬레이션, Nav2 구성 및 MPPI 조정 |
| [센서 및 실물 구동 연동](docs/hardware.md) | 센서 처리, 속도 명령과 모터 구동 구조 |
| [문제 해결 경험](docs/troubleshooting.md) | 경유지 조기 정지, 실물 구동 불안정 사례 |

## 코드 및 개발 이력

- [개인 커밋 — 주행 경로 예측](https://github.com/jakemoti0n/final_team7/commit/92907cec6bd02b72b9a3467bf336e0f6add8e104)
- [팀 프로젝트 원본 저장소](https://github.com/jakemoti0n/final_team7)
- [Nav2 설정 (kkh 브랜치)](https://github.com/jakemoti0n/final_team7/blob/kkh/limbo/src/limbo_navigation/config/nav2_params.yaml)
- [실물 구동 노드 (jetson 브랜치, 팀 구현)](https://github.com/jakemoti0n/final_team7/blob/jetson/limbo/src/limbo_hardware/limbo_hardware/drive_node.py)

이 저장소는 실행용 소스 코드 저장소가 아닌 개인 개발 경험을 정리한 포트폴리오다. 팀 전체 구현과 개인 기여를 구분하고, 원본 저장소 및 커밋을 통해 관련 코드를 확인할 수 있도록 구성했다. 정량적 시험 성과는 확인 가능한 기록 없이 기재하지 않았다.
