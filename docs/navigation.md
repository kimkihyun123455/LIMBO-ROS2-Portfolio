# 자율주행 개발

## 개발 범위

Gazebo에서 로봇 모델과 센서 데이터를 확인하고 ROS 2 / Nav2 기반 주행을 검증했다. 지도 생성 및 위치 추정, 경로 추종과 동적 장애물 회피를 주행 관점에서 다루었다.

| 단계 | 확인 사항 |
| --- | --- |
| 모델 및 환경 | URDF, Gazebo 월드, 센서·TF 연결 |
| 지도 및 위치 | SLAM 지도 생성, AMCL 및 odometry 확인 |
| 경로 계획 | 목표 지점 전달과 전역 경로 확인 |
| 제어 | MPPI Controller, Costmap, 경로 추종 및 장애물 회피 |
| 검증 | RViz2와 Gazebo에서 로봇 반응 및 파라미터 변경 결과 비교 |

## MPPI 조정

MPPI는 여러 제어 입력에 따른 후보 궤적을 평가하고 비용이 낮은 제어를 선택한다. 팀에서 사용한 Nav2 설정은 차동 구동 모델을 사용한다.

경유지 도달 전 감속·정지, 회피 시작 시점, 회전 반응 등을 관찰하며 비용 함수와 제어 파라미터를 검토했다. 단순히 장애물 회피 여부만 확인하는 것이 아니라, 경로 추종과 정지 동작에 파라미터가 어떻게 관여하는지 함께 확인했다.

세부 문제 사례는 [문제 해결 기록](troubleshooting.md)에 정리했다.

## 코드 근거

- [개인 커밋: 주행 경로 예측](https://github.com/jakemoti0n/final_team7/commit/92907cec6bd02b72b9a3467bf336e0f6add8e104) — 김기현 GitHub 계정으로 작성된 변경 이력. Nav2 설정, URDF 및 순회 노드 관련 변경 포함.
- [Nav2 파라미터 (kkh)](https://github.com/jakemoti0n/final_team7/blob/kkh/limbo/src/limbo_navigation/config/nav2_params.yaml)
- [시뮬레이션 launch (kkh)](https://github.com/jakemoti0n/final_team7/blob/kkh/limbo/src/limbo_bringup/launch/start_simulation.launch.py)
- [순회 노드 (jetson, 팀 구현)](https://github.com/jakemoti0n/final_team7/blob/jetson/limbo/src/limbo_patrol/limbo_patrol/patrol_node.py)

브랜치의 전체 파일은 팀 프로젝트 구현이다. 개인 작성 여부는 커밋 이력과 구분해 확인할 수 있도록 링크했다. 실측 성능 수치 및 반복 시험 로그는 확보하지 않아 기재하지 않았다.
