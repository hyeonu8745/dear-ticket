# DEAR TICKET — 중복 예매를 막는 티켓팅 시스템
 
> 사람이 한꺼번에 몰려도 같은 좌석이 두 번 팔리지 않도록, 대기열과 분산 락, 서버 이중화를 적용한 공연 예매 서비스입니다.
 
**포트폴리오 PDF:** [DEAR TICKET 포트폴리오 보기](https://drive.google.com/file/d/1ypziRylpATF8RrXUZd8YDHWnvrTNFYrq/view?usp=sharing) (구성·장애 실험·부하 테스트·문제 해결, 17장)
 
| 부하 테스트 중 좌석 화면 | Grafana 모니터링 |
|---|---|
| ![좌석 선택 화면](docs/images/seat.png) | ![Grafana 대시보드](docs/images/grafana.png) |
 
- 기간: 2026.3 ～ 6 (3학년 1학기 캡스톤 디자인, 1인 개발)
- 배포: 개인 PC에서 Nginx와 Cloudflare Tunnel로 직접 배포
 
| 저장소 | 내용 | 기술 | 빌드 |
|---|---|---|---|
| [ticketing-server](https://github.com/hyeonu8745/ticketing-server) | 백엔드 | Java 21, Spring Boot 4, MySQL 8, Redis, Redisson | ![CI](https://github.com/hyeonu8745/ticketing-server/actions/workflows/ci.yml/badge.svg) |
| [ticketing-frontend](https://github.com/hyeonu8745/ticketing-frontend) | 화면 | React 19, React Router 7 | ![CI](https://github.com/hyeonu8745/ticketing-frontend/actions/workflows/ci.yml/badge.svg) |
| [ticketing-ai](https://github.com/hyeonu8745/ticketing-ai) | AI 서버 4개 | Python 3.11, FastAPI, PyTorch, Ollama | ![CI](https://github.com/hyeonu8745/ticketing-ai/actions/workflows/ci.yml/badge.svg) |
 
## 주요 기능
 
| 기능 | 내용 |
|---|---|
| 대기열 | 공연마다 500명까지 입장, 나머지는 Redis 대기열에서 순서대로 입장. 입장 후 5분이 지나면 자리를 비움 |
| 좌석 예매 | 등급별 좌석 선택, 포인트 결제, 좌석 변경, 예매 취소와 환불 |
| 중복 예매 방지 | 좌석마다 Redisson 분산 락을 걸고, DB의 중복 불가 조건으로 한 번 더 차단 |
| 공연 정보 | KOPIS(공연예술통합전산망) 공연 동기화, 검색, 분류별 순위 |
| 후기 | 예매한 회원만 공연당 1개 작성 |
| 관리자 | 공연·예매·회원·후기 관리, 매출 요약 |
| AI 부가 기능 | 비슷한 공연 추천, 시간대별 혼잡도 예측, 고객센터 챗봇, 봇 점검(실험) |
| 모니터링 | 요청 수, 응답 시간, 오류율, JVM, DB 연결을 Grafana에서 확인 |
 
## 예매가 처리되는 순서
 
![예매 처리 순서](docs/images/reservation_flow.png)
 
- **락은 트랜잭션 바깥에서 잡습니다.** DB에 저장이 끝난 뒤 락을 풀어야, 다음 요청이 바뀐 좌석 상태를 읽습니다.
- **서버가 두 대여도 락은 하나입니다.** Java의 `synchronized`는 서버 한 대 안에서만 통하므로 Redis에 락을 둡니다.
- **AI 서버가 멈춰도 예매는 됩니다.** AI 호출이 실패하면 그 단계를 건너뜁니다.
 
## 시스템 구성
 
![시스템 구성](docs/images/architecture.png)
 
- Nginx가 화면 파일을 보내고, API 요청은 Spring Boot 두 대(8080·8081)로 나눕니다. 설정: [docs/nginx/default.conf](docs/nginx/default.conf)
- Cloudflare Tunnel을 써서 공유기 포트를 열지 않고 HTTPS로 공개합니다.
- MySQL, Redis, Prometheus, Grafana, Ollama는 Docker Compose로 실행합니다.
- push할 때마다 GitHub Actions가 백엔드는 빌드와 예매 테스트, 화면은 빌드, AI 서버는 문법을 검사합니다.
 
## 데이터베이스
 
![데이터베이스 구조](docs/images/erd.png)
 
`active_seat_id`에는 확정된 예매만 좌석 번호를 넣고 중복을 막습니다. 락에 문제가 생겨도 한 좌석에 확정 예매가 두 건 저장되지 않고, 취소하면 값을 비워 다른 사람이 다시 예매할 수 있습니다.
 
## 부하 테스트 (2026년 5～6월)
 
JMeter로 가상 사용자 10,000명을 **2분에 걸쳐** 투입했습니다(초당 약 83명). 각 사용자는 로그인 → 대기열 확인 → 100석 중 무작위 좌석 예매를 한 번씩 합니다.
 
| 항목 | 1차 | 2차 |
|---|---|---|
| 전체 요청 | 39,400건 | 30,001건 |
| 평균 응답 | 155ms | 326ms |
| 최대 응답 | 2,286ms | 7,663ms |
| 처리량 | 초당 311건 | 초당 242건 |
| 예매 성공 | 100건 | 85건 |
| **초과 예매** | **0건** | **0건** |
 
![1차 결과](jmeter_result.png)
 
![2차 결과](docs/images/jmeter_2.png)
 
- 예매 요청의 오류율 99%는 이미 팔린 좌석 요청을 거절한 결과입니다. 좌석은 100석이고 요청은 10,000건입니다.
- JMeter와 서버를 같은 PC(Ryzen 7 7800X3D, 32GB)에서 실행했으므로, 서버를 따로 두었을 때의 성능과는 다를 수 있습니다.
- 아래의 12월 수정 전 버전으로 측정했습니다.
 
## 장애 실험 (2026년 12월)
 
20명이 1분 동안 계속 요청하는 중에 Spring Boot 한 대를 강제로 끄고 15초 뒤 다시 켰습니다. 같은 실험을 4회 반복했습니다.
 
- **요청 40,415건 중 13건 실패.** 모두 꺼지는 순간 처리 중이던 로그인 요청이고, 공연 조회는 한 건도 실패하지 않았습니다.
- Nginx는 이미 보낸 로그인·예매 요청을 다른 서버에 다시 보내지 않습니다. 같은 예매가 두 번 처리되는 것을 막는 동작이라 그대로 두었습니다.
- 다시 켠 서버는 설정을 바꾸지 않아도 요청을 나눠 받았습니다.
 
| 멈춘 것 | 서비스에 생기는 일 | 확인 방법 |
|---|---|---|
| Spring Boot 한 대 | 남은 한 대가 처리 | 실험 |
| AI 서버 | 추천·예측만 빠지고 예매는 이어짐 | 코드 |
| Redis | 공연 조회는 되고 예매는 멈춤, 다시 켜면 회복 | 실험 |
| MySQL, Nginx, PC | 전체 중단 | 구성 |
 
운영하던 PC가 아닌 테스트 환경에서, 이 저장소의 Nginx 설정으로 실험했습니다.
 
## 다시 점검하며 고친 문제 (2026년 12월)
 
학기가 끝난 뒤 코드를 다시 점검해 문제를 테스트로 재현하고 고쳤습니다. 재현에 쓴 테스트는 백엔드에 남겨 push할 때마다 실행합니다.
 
| 문제 | 원인 | 해결 |
|---|---|---|
| 취소한 좌석을 다시 예매할 수 없음 | 취소 기록까지 좌석당 1건으로 제한 | 확정된 예매만 1건으로 제한 |
| 두 번 취소하면 환불도 두 번 | 이미 취소했는지 확인하지 않음 | 상태 확인, 회원별 락 추가 |
| 다른 회원의 좌석을 바꿀 수 있음 | 예매한 본인인지 확인하지 않음 | 본인 확인 추가 |
| 대기열 정원 500명을 넘겨 입장 | 빈 자리와 관계없이 1초마다 100명씩 입장 | 빈 자리만큼만 입장, 5분 뒤 자리 비움 |
 
## AI 서버
 
| 서버 | 방식 | 상태 |
|---|---|---|
| 공연 추천 | TF-IDF + 코사인 유사도 | 동작 |
| 수요 예측 | 추세(선형 회귀) + 시간대 패턴 | 동작. 예매 이력이 없으면 현재 예매율로 추정 |
| 챗봇 | Ollama로 실행한 Qwen3 8B | 동작 |
| 봇 점검 | GraphSAGE 구조 신경망 | **실험.** 학습 데이터가 없어 실제 탐지 성능은 없음 |
 
## 실행 방법 (Windows cmd)
 
준비물: JDK 21, Docker Desktop, Node.js 20, Python 3.11 (챗봇은 NVIDIA GPU 필요)
 
백엔드:
 
```
git clone https://github.com/hyeonu8745/ticketing-server.git
cd ticketing-server
copy .env.example .env
```
 
`.env`에 값을 채운 뒤 실행합니다. 공연 정보를 받으려면 KOPIS API 키가 필요합니다.
 
```
docker compose up -d
gradlew.bat bootRun
```
 
NVIDIA GPU가 없으면 첫 줄을 `docker compose up -d ticketing-mysql ticketing-redis prometheus grafana`로 바꿉니다(챗봇 제외).
 
화면:
 
```
git clone https://github.com/hyeonu8745/ticketing-frontend.git
cd ticketing-frontend
copy .env.example .env
npm install
npm start
```
 
AI 서버 실행 방법은 [ticketing-ai](https://github.com/hyeonu8745/ticketing-ai)에 있습니다. 켜지 않아도 예매는 됩니다.
 
## 알려진 한계
 
- **단일 장애 지점:** Spring Boot만 두 대이고 Nginx, MySQL, Redis와 PC는 하나입니다.
- **수정 후 부하 테스트 없음:** 12월에 고친 버전은 50명 동시 예매 테스트까지만 확인했고, 10,000명 부하 테스트는 다시 하지 않았습니다.
- **화면 테스트 없음:** 자동 테스트는 백엔드의 예매와 대기열에만 있습니다.
 
## 만든 방식
 
코드는 대부분 AI가 작성했습니다. 저는 만들 기능과 방향을 정하고, 직접 실행하고 부하 테스트를 하며 문제를 찾아 고치게 하고, 배포를 맡았습니다.
 
## 데이터 출처
 
공연 정보와 포스터: [KOPIS 공연예술통합전산망](https://www.kopis.or.kr) (재단법인 예술경영지원센터)
 
