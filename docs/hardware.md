# 센서 및 실물 구동 연동

## 실물 시스템

- NVIDIA Jetson 기반 ROS 2 환경
- MID-360 LiDAR, RGB-D 카메라
- RoboClaw 모터 컨트롤러 및 차동 구동 바퀴

개인 경험 범위는 센서 드라이버·데이터 흐름 확인과 실물 주행부 연동 및 테스트다. 아래 구동 코드 설명은 팀 구현을 대상으로 한다.

## 센서 데이터

| 입력 | 처리 및 활용 |
| --- | --- |
| LiDAR PointCloud | 자체 로봇 점 제거 및 LaserScan 변환, 지도·장애물 인식 |
| RGB-D PointCloud | 다운샘플링을 통한 처리량 관리 및 장애물 정보 활용 |
| IMU / odometry | 로봇 이동 및 위치 추정에 사용 |

팀 시뮬레이션 구성에서 확인한 대표 토픽은 `/mid360/points`, `/mid360/points_filtered`, `/scan`, `/rgbd_camera/points_raw`, `/rgbd_camera/points`, `/imu`, `/odom`이다. 실물 환경에서는 드라이버와 launch 설정을 함께 확인해야 한다.

## 속도 명령에서 모터까지

Nav2의 `/cmd_vel`(Twist)을 좌우 바퀴의 목표 속도로 변환한다.

```text
v_left  = v - ω × L / 2
v_right = v + ω × L / 2
wheel angular velocity = wheel linear velocity / r
```

- v: 로봇의 선속도
- ω: 로봇의 각속도
- L: 좌우 바퀴 사이 거리
- r: 바퀴 반지름

팀 구동 노드는 목표 속도를 엔코더 단위로 변환하고, 호스트 PI 제어 또는 보드 속도 제어 모드에 따라 명령을 전달한다. 엔코더 피드백을 odometry 계산에 활용한다. 목표 속도와 측정 속도는 구분해야 한다.

## 코드 근거 (팀 구현)

- [drive_node.py](https://github.com/jakemoti0n/final_team7/blob/jetson/limbo/src/limbo_hardware/limbo_hardware/drive_node.py)
- [drive_preview_core.py](https://github.com/jakemoti0n/final_team7/blob/jetson/limbo/src/limbo_hardware/limbo_hardware/drive_preview_core.py)
- [roboclaw_drive.py](https://github.com/jakemoti0n/final_team7/blob/jetson/limbo/src/limbo_hardware/limbo_hardware/roboclaw_drive.py)
- [구동 브리지 구현 이력 — 팀원 작성](https://github.com/jakemoti0n/final_team7/commit/72a0b603494034df569f4fd223de0ecb9fec4e0d)

구동부 소스의 공동 작업 이력은 원본에서 확인할 수 있다. 개인 포트폴리오에서는 전체 드라이버의 단독 구현이 아니라 실제 연동·시험 경험과 시스템 이해를 설명한다.
