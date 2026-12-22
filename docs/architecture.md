# 시스템 구성

LIMBO는 실내 행사장을 순회하는 자율주행 분리수거 로봇이다. ROS 2 기반 주행 시스템과 분리수거 인식·안내 기능을 결합한 팀 프로젝트이며, 이 문서는 주행 시스템을 중심으로 정리한다.

## 주행 데이터 흐름

```mermaid
flowchart TD
  L["MID-360 LiDAR"] --> F["PointCloud 필터링"]
  F --> S["LaserScan /scan"]
  S --> A["AMCL 위치 추정"]
  S --> C["Costmap"]
  R["RGB-D 카메라"] --> P["PointCloud 다운샘플링"]
  P --> C
  E["Encoder / IMU"] --> O["Odometry / EKF"]
  O --> A
  W["순회 목표 지점"] --> N["Nav2 계획 및 MPPI 제어"]
  A --> N
  C --> N
  N --> V["/cmd_vel"]
  V --> D["구동 노드 / RoboClaw"]
  D --> M["차동 구동 바퀴"]
  M --> E
```

위 도식은 팀 저장소의 시뮬레이션 및 실물 구현을 종합한 논리적 구조다. 실제 launch 구성과 센서 입력은 브랜치 및 실행 환경에 따라 달라질 수 있다.

## 구성 요소

| 구성 | 역할 |
| --- | --- |
| Gazebo / RViz2 | 로봇 모델과 주행 환경 검증, 센서·경로·좌표계 확인 |
| SLAM Toolbox | 2D 지도 생성 |
| AMCL | 생성된 지도 기반 위치 추정 |
| Nav2 / MPPI | 경로 계획 및 차동 구동 로봇의 속도 제어 |
| PointCloud 처리 | 로봇 자체 및 불필요한 점 제거, 다운샘플링, LaserScan 변환 |
| Jetson / RoboClaw | 주행 명령 전달 및 바퀴 제어 |

## 확인한 코드

- [시뮬레이션 launch (kkh)](https://github.com/jakemoti0n/final_team7/blob/kkh/limbo/src/limbo_bringup/launch/start_simulation.launch.py)
- [Nav2 파라미터 (kkh)](https://github.com/jakemoti0n/final_team7/blob/kkh/limbo/src/limbo_navigation/config/nav2_params.yaml)
- [팀 프로젝트 README](https://github.com/jakemoti0n/final_team7/blob/dev/README.md)
- [실물 구동 노드 (jetson)](https://github.com/jakemoti0n/final_team7/blob/jetson/limbo/src/limbo_hardware/limbo_hardware/drive_node.py)

## 개인 경험과 팀 구현 구분

개인 역량을 설명하는 핵심 범위는 시뮬레이션 주행 환경 구성, Nav2 파라미터 검토·조정, 센서 및 실물 구동부 연동 경험이다. 위 도식은 팀 전체 시스템이며, 모든 모듈을 개인이 단독 구현했다는 의미는 아니다.
