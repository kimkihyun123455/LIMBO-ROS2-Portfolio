<div align="center">

# LIMBO

**실내 행사장을 위한 자율주행 분리수거 로봇**

광주인공지능사관학교 7기 · 피지컬 AI · 팀 프로젝트

<img src="limbo.png" alt="LIMBO 실물 로봇" height="330" />
&nbsp;
<img src="https://github.com/user-attachments/assets/6438ee30-f627-487b-b169-69d5d5611eb1" alt="LIMBO 실내 자율주행 시연 GIF" height="330" />

<sub>실물 로봇 LIMBO · 실내 자율주행 시연</sub>

![ROS 2](https://img.shields.io/badge/ROS%202-Jazzy-22314E?style=flat-square)
![Gazebo](https://img.shields.io/badge/Gazebo-Harmonic-CA7221?style=flat-square)
![Nav2](https://img.shields.io/badge/Nav2-MPPI-287C8E?style=flat-square)

[프로젝트 소개](#프로젝트-소개) · [담당 업무](#담당-업무) · [시스템 구성](#시스템-구성) · [문제 해결](#문제-해결) · [개발 기록](#개발-기록)

</div>

<details>
<summary>실내 자율주행 전체 영상 보기</summary>

https://github.com/user-attachments/assets/9b076786-234f-461f-b120-a22ccff7d7b0

[원본 MP4 다운로드](indoor-driving.mp4)

</details>

## 프로젝트 소개

행사장에서 쓰레기를 버리기 위해 고정된 쓰레기통을 직접 찾아가야 한다는 점에서 출발한 프로젝트입니다. LIMBO는 방문객이 있는 공간을 스스로 순회하며 쓰레기 배출을 돕는 이동형 로봇입니다. 단순히 쓰레기통을 이동시키는 데 그치지 않고, 분리수거 결과에 대한 피드백과 로봇의 현재 위치를 확인할 수 있는 서비스를 결합했습니다.

**주요 기능**

- **자율 순회 주행** — 지정된 경유지를 따라 이동하며 동적 장애물을 회피합니다.
- **분리수거 피드백** — 쓰레기 인식 결과를 디스플레이에 제공해 올바른 분리수거를 유도합니다.
- **Dashboard** — 방문객이 로봇의 현재 위치를 확인할 수 있는 지도 기반 서비스를 제공합니다.

## 담당 업무

저는 팀 내에서 로봇의 자율주행과 실물 구동부 연동을 중심으로 작업했습니다. 시뮬레이션에서 주행 환경을 구성한 뒤, 로봇이 실제 모터와 센서를 통해 이동하기까지의 과정에 참여했습니다.

### 자율주행 환경 구축

- URDF와 Gazebo를 활용한 차동 구동 로봇의 시뮬레이션 환경 구성
- SLAM을 통한 지도 생성, RViz2에서 지도 및 주행 상태 확인
- Nav2의 경유지 기반 주행 및 MPPI Controller 파라미터 조정

### 센서 및 실물 로봇 연동

- 3D LiDAR와 RGB-D 카메라의 PointCloud 데이터 처리 및 ROS 2 연동
- LaserScan 변환, 센서 데이터와 Costmap 간의 연결 확인
- Jetson 환경에서 `/cmd_vel` 기반 주행 명령과 RoboClaw 구동부 연동 및 테스트

[개인 작업 브랜치 (kkh)](https://github.com/jakemoti0n/final_team7/tree/kkh) · [개인 커밋: 주행 경로 예측](https://github.com/jakemoti0n/final_team7/commit/92907cec6bd02b72b9a3467bf336e0f6add8e104)

## 시스템 구성

<details open>
<summary>ROS 2 Navigation Pipeline</summary>

```mermaid
flowchart TD
    subgraph Perception["Sensor Processing"]
        L["MID-360 LiDAR"] --> F["PointCloud Filter"]
        F --> S["LaserScan"]
        C["RGB-D Camera"] --> P["Voxel Filter"]
    end
    subgraph Navigation["Localization & Navigation"]
        S --> A["AMCL"]
        M["SLAM Map"] --> A
        S --> CM["Costmap"]
        P --> CM
        O["Odometry / IMU"] --> A
        A --> N["Nav2"]
        CM --> MP["MPPI Controller"]
        W["Waypoints"] --> N
        N --> MP
    end
    subgraph Control["Drive Control"]
        MP --> V["/cmd_vel"]
        V --> D["Drive Node / RoboClaw"]
        D --> R["Differential Drive"]
    end
```

센서 입력부터 실제 모터 구동까지의 주요 데이터 흐름입니다. 시뮬레이션과 실물 실행 구성은 일부 다릅니다.

</details>

| 구분 | 사용 기술 |
| :--- | :--- |
| 개발 환경 | ROS 2 Jazzy, Python, Ubuntu |
| 시뮬레이션 | Gazebo Harmonic, RViz2, URDF |
| 지도 및 위치 추정 | SLAM Toolbox, AMCL, EKF |
| 자율주행 | Nav2, MPPI, Costmap |
| 센서 | MID-360 LiDAR, RGB-D Camera, PointCloud |
| 실물 구동 | Jetson, RoboClaw |

## 문제 해결

### 경유지에 도달하기 전 로봇이 멈추는 현상

순회 경로 중 일부 경유지에서 로봇이 목표에 충분히 접근하지 않은 상태로 감속하거나 정지했습니다. 목표 지점 주변에서 MPPI의 GoalCritic이 작용하는 범위와 경유지 판정 방식을 검토하고 관련 설정을 조정했습니다. 조기 정지 현상이 줄어드는 것을 확인했으며, 경유지 전달 방식도 함께 검토했습니다.

→ [Nav2 설정 확인](https://github.com/jakemoti0n/final_team7/blob/kkh/limbo/src/limbo_navigation/config/nav2_params.yaml)

### 시뮬레이션과 실물 주행 간 차이

실물 로봇의 바퀴 회전이 불안정한 상황에서 속도 제어 명령만 살펴보는 대신, 모터 구동 상태와 축의 지지 구조도 함께 점검했습니다. 주행 문제가 소프트웨어와 하드웨어 양쪽에서 발생할 수 있다는 점을 확인한 경험입니다.

→ [구동부 연동 기록](docs/hardware.md)

## 개발 기록

자세한 내용은 주제별 문서에서 확인할 수 있습니다.

| 문서 | 내용 |
| :--- | :--- |
| [시스템 아키텍처](docs/architecture.md) | ROS 2 노드와 센서 데이터 흐름 |
| [Navigation](docs/navigation.md) | Gazebo 환경, Nav2 및 MPPI 설정 |
| [Hardware](docs/hardware.md) | 센서, 차동 구동 및 모터 제어 |
| [Troubleshooting](docs/troubleshooting.md) | 주행 중 발생한 문제와 대응 과정 |

### 주요 소스 코드

| 소스 | 역할 |
| :--- | :--- |
| [start_simulation.launch.py](https://github.com/jakemoti0n/final_team7/blob/kkh/limbo/src/limbo_bringup/launch/start_simulation.launch.py) | 주행 시뮬레이션 통합 실행 |
| [nav2_params.yaml](https://github.com/jakemoti0n/final_team7/blob/kkh/limbo/src/limbo_navigation/config/nav2_params.yaml) | Nav2 및 MPPI 파라미터 구성 |
| [patrol_node.py](https://github.com/jakemoti0n/final_team7/blob/jetson/limbo/src/limbo_patrol/limbo_patrol/patrol_node.py) | 경유지 기반 순회 주행 |
| [drive_node.py](https://github.com/jakemoti0n/final_team7/blob/jetson/limbo/src/limbo_hardware/limbo_hardware/drive_node.py) | 속도 명령의 좌우 바퀴 제어 변환 |

---

본 저장소는 개인 개발 기록입니다. 연결된 소스 코드는 팀 프로젝트의 구현이며, 개인 작업 이력은 브랜치와 커밋으로 확인할 수 있습니다. 전체 프로젝트 실행 방법은 [팀 원본 저장소](https://github.com/jakemoti0n/final_team7)를 참고해 주세요.
