# 데이터베이스 상태

- 스캔 시각: 2026-12-20 12:21:52 KST

| 프로젝트 | DB 사용 여부 | 추정 DB | 실행 상태 | 관련 포트 | 관련 컨테이너 |
| --- | --- | --- | --- | --- | --- |
| 자료 | 아니오 | 확인 불가 | 확인 불가 | 확인 불가 | 확인 불가 |
| AiSilverBridgeSky | 아니오 | 확인 불가 | 정지 | 1280, 3099, 4306, 4747, 8000, 14122 | 확인 불가 |
| backups | 아니오 | 확인 불가 | 확인 불가 | 확인 불가 | 확인 불가 |
| CharacterAi | 아니오 | 확인 불가 | 정지 | 확인 불가 | 확인 불가 |
| ChatSilverBridge | 아니오 | 확인 불가 | 정지 | 8010, 8090 | 확인 불가 |
| ChatSilverBridge-deploy | 예 | MySQL | 실행 중 | 3306, 3307, 6012, 6015, 6516 | 확인 불가 |
| ChatSilverBridgeTest | 아니오 | 확인 불가 | 정지 | 8010 | 확인 불가 |
| docs | 아니오 | 확인 불가 | 확인 불가 | 확인 불가 | 확인 불가 |
| dongyang | 예 | Redis, PostgreSQL | 실행 중 | 1260, 3000, 4000, 4747, 5432, 6379, 8192, 8765, 8888, 11001, 11002, 11004, 16384, 25000 | 확인 불가 |
| project-check | 예 | MySQL, PostgreSQL, MongoDB, Redis, SQLite, MSSQL, Oracle | 실행 중 | 1000, 1024, 1234, 1280, 1400, 1433, 1500, 1521, 2026, 2700, 3306, 5432, 6379, 8080, 8456, 26214, 27017 | 확인 불가 |
| RaceRL | 아니오 | 확인 불가 | 확인 불가 | 확인 불가 | 확인 불가 |
| RemotionVideo | 아니오 | 확인 불가 | 정지 | 1500, 44100 | 확인 불가 |
| SilverBridgeAi | 아니오 | 확인 불가 | 정지 | 1000, 1234, 1280, 1500, 2026, 2700, 8080, 8456 | 확인 불가 |
| SilverBridgeAiServer | 예 | PostgreSQL, SQLite | 정지 | 1000, 1800, 2000, 5428, 5432, 6012, 6017, 6019, 14892, 40000 | 확인 불가 |
| SilverBridgeBe | 예 | PostgreSQL, Redis | 정지 | 1024, 1536, 2000, 3000, 5173, 5432, 6011, 6013, 6014, 6015, 6379, 6510, 6511, 6513, 6514, 8080, 10000, 10485, 18000, 52428, 60480 | 확인 불가 |
| SilverBridgeFe | 아니오 | 확인 불가 | 실행 중 | 1200, 1900, 2000, 2500, 3000, 6000, 6010, 6015, 6510, 8000, 30000, 31536, 60836 | 확인 불가 |
| SilverBridgeJH | 아니오 | 확인 불가 | 정지 | 확인 불가 | 확인 불가 |
| SilverBridgeReservation | 예 | SQLite | 정지 | 2026, 5173, 6015, 6017, 6018 | 확인 불가 |
| SilverBridgeSky | 예 | PostgreSQL, Redis | 실행 중 | 3000, 5432, 6379, 6501, 8000, 8080 | 확인 불가 |
| SilverBridgeSSOBe | 예 | MySQL, Redis | 실행 중 | 3306, 6379, 6501, 18000, 60480 | 확인 불가 |
| SilverBridgeStreamTestFe | 아니오 | 확인 불가 | 정지 | 1012, 6018 | 확인 불가 |
| TestSilverBridge | 아니오 | 확인 불가 | 확인 불가 | 확인 불가 | 확인 불가 |
| WhitehouseBE | 예 | PostgreSQL | 실행 중 | 5432, 6701, 7084 | whitehousebe-api-1, whitehousebe-db-1 |
| WhiteHouseBELJH | 예 | PostgreSQL | 실행 중 | 5432, 6700, 6706, 9090, 10000, 18000 | 확인 불가 |
| WhitehouseFE | 아니오 | 확인 불가 | 실행 중 | 1024, 1280, 2026, 3000 | whitehousefe-web |
| xai | 예 | SQLite, PostgreSQL | 실행 중 | 1000, 1096, 1109, 1124, 1134, 1147, 1166, 1173, 1206, 1462, 1504, 1653, 1654, 1900, 2000, 3000, 3485, 4000, 5000, 5382, 5400, 5432, 6006, 6007, 6008, 6009, 6400, 6418, 8000, 8501, 8556, 8734, 10000, 10500, 11156, 11344, 12750, 16879, 16941, 17281, 17465, 17895, 17987, 18440, 20000, 21000, 21875, 22500, 24803, 25035, 32596, 40000, 50708, 52000, 55000, 65192, 65290 | xai-mlflow, xai-credit-scoring-dashboard-1, xai-credit-scoring-api-1 |
| xai-credit-scoring_sky | 예 | PostgreSQL, SQLite | 정지 | 1000, 2000, 5000, 5432, 8000, 8501, 10150, 15000 | 확인 불가 |

## 점검 메모

- 자료: DB 사용 흔적 없음
- AiSilverBridgeSky: DB 사용 흔적 없음
  - 근거: requirements.txt 확인, .env 키 55개 확인
- backups: DB 사용 흔적 없음
- CharacterAi: DB 사용 흔적 없음
  - 근거: package.json 확인
- ChatSilverBridge: DB 사용 흔적 없음
  - 근거: requirements.txt 확인, .env 키 42개 확인
- ChatSilverBridge-deploy: MySQL 사용 추정
  - 근거: docker-compose.yml 확인, 추정 DB: MySQL
- ChatSilverBridgeTest: DB 사용 흔적 없음
  - 근거: package.json 확인
- docs: DB 사용 흔적 없음
- dongyang: Redis, PostgreSQL 사용 추정
  - 근거: docker-compose.yml 확인, requirements.txt 확인, package.json 확인, .env 키 18개 확인, 추정 DB: Redis, PostgreSQL
- project-check: MySQL, PostgreSQL, MongoDB, Redis, SQLite, MSSQL, Oracle 사용 추정
  - 근거: requirements.txt 확인, package.json 확인, .env 키 8개 확인, 추정 DB: MySQL, PostgreSQL, MongoDB, Redis, SQLite, MSSQL, Oracle
- RaceRL: DB 사용 흔적 없음
- RemotionVideo: DB 사용 흔적 없음
  - 근거: package.json 확인
- SilverBridgeAi: DB 사용 흔적 없음
  - 근거: requirements.txt 확인, .env 키 8개 확인
- SilverBridgeAiServer: PostgreSQL, SQLite 사용 추정
  - 근거: docker-compose.yml 확인, requirements.txt 확인, .env 키 262개 확인, 추정 DB: PostgreSQL, SQLite
- SilverBridgeBe: PostgreSQL, Redis 사용 추정
  - 근거: docker-compose.yml 확인, application.yml 확인, 추정 DB: PostgreSQL, Redis
- SilverBridgeFe: DB 사용 흔적 없음
  - 근거: docker-compose.yml 확인, package.json 확인, .env 키 16개 확인
- SilverBridgeJH: DB 사용 흔적 없음
- SilverBridgeReservation: SQLite 사용 추정
  - 근거: docker-compose.yml 확인, package.json 확인, .env 키 13개 확인, 추정 DB: SQLite
- SilverBridgeSky: PostgreSQL, Redis 사용 추정
  - 근거: docker-compose.yml 확인, package.json 확인, .env 키 1개 확인, 추정 DB: PostgreSQL, Redis
- SilverBridgeSSOBe: MySQL, Redis 사용 추정
  - 근거: docker-compose.yml 확인, application.yml 확인, 추정 DB: MySQL, Redis
- SilverBridgeStreamTestFe: DB 사용 흔적 없음
  - 근거: docker-compose.yml 확인, package.json 확인, .env 키 11개 확인
- TestSilverBridge: DB 사용 흔적 없음
- WhitehouseBE: PostgreSQL 사용 추정
  - 근거: docker-compose.yml 확인, application.yml 확인, 추정 DB: PostgreSQL
- WhiteHouseBELJH: PostgreSQL 사용 추정
  - 근거: docker-compose.yml 확인, application.yml 확인, .env 키 3개 확인, 추정 DB: PostgreSQL
- WhitehouseFE: DB 사용 흔적 없음
  - 근거: docker-compose.yml 확인, package.json 확인
- xai: SQLite, PostgreSQL 사용 추정
  - 근거: docker-compose.yml 확인, requirements.txt 확인, .env 키 59개 확인, 추정 DB: SQLite, PostgreSQL
- xai-credit-scoring_sky: PostgreSQL, SQLite 사용 추정
  - 근거: docker-compose.yml 확인, requirements.txt 확인, .env 키 24개 확인, 추정 DB: PostgreSQL, SQLite