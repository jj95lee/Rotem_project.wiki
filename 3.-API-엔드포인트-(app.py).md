# 주행 관련

| 엔드포인트 | 메서드 | 설명 |
|------------|--------|------|
| `/get_action` | POST | 현재 위치 기반 주행 명령 반환 |
| `/set_destination` | POST | 목적지 좌표 설정 |
| `/update_obstacle` | POST | 장애물 정보 업데이트 |
| `/status` | GET | 시스템 상태 조회 |

# 전투 관련

| 엔드포인트 | 메서드 | 설명 |
|------------|--------|------|
| `/detect` | POST | 이미지 내 객체 탐지 |
| `/combat_action` | POST | 전투 액션 실행 (FIRE, RESCAN 등) |
| `/set_scan_direction` | POST | 스캔 방향 설정 (Q/E) |

# 시각화

| 엔드포인트 | 메서드 | 설명 |
|------------|--------|------|
| `/view_costmap` | GET | Costmap 이미지 |
| `/view_path` | GET | 경로 이미지 |
| `/view_seq4_detailed` | GET | SEQ4 상세 시각화 |
| `/monitor` | GET | 웹 모니터링 UI |