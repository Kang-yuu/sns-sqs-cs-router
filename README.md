# AWS를 활용한 고객 문의 활용 서비스 설계

SNS 토픽 하나로 업무별 SQS 큐에 문의를 나눠 보내는 이벤트 라우터입니다. 문의는 DynamoDB에 저장하고, 각 팀은 Streamlit 화면에서 자기 큐의 문의를 처리·완료합니다.

## 배경

쇼핑몰에 CS 문의가 대량으로 들어온다는 가정을 세우고, 그 문의를 SNS와 SQS로 업무별 팀에 나눠 처리하도록 구성했습니다.

- **SNS 팬아웃**: 토픽 하나에 발행한 메시지를 업무별 SQS 큐(CS팀, 물류팀) 여러 개로 동시에 전달
- **SQS 점유(visibility timeout)**: 같은 큐를 여러 창구(CS 1팀·2팀)가 함께 봐도 같은 건을 중복 처리하지 않음
- **메시지 수명 관리**: 처리 완료 시 삭제, 반납 시 즉시 다시 보이게, 시간 초과 시 자동으로 큐에 복귀
- **큐와 DB의 역할 분리**: 큐에는 처리할 건의 키만 싣고, 실제 내용은 DynamoDB를 원본으로 사용

## 주요 기능

- **CSV 업로드(문의 접수)**: 고객 문의가 자동으로 들어오는 창구를 대신하는 입력 수단입니다. 업로드 자체가 핵심 기능은 아니며, CSV의 문의를 DynamoDB에 저장하고 건마다 SNS 토픽에 발행합니다. `inquiry_id`·`event_id`가 빠진 행은 건너뜁니다. UTF-8(BOM 포함)과 CP949 인코딩을 읽습니다.
- **전체 문의**: DynamoDB의 문의 목록과 상태(대기 중 / 진행 중 / 완료)를 보여 주고, 상세 내용을 볼 수 있습니다.
- **SQS 문의(창구별 처리)**: 사이드바에서 창구를 골라 큐의 문의를 처리합니다. 큐 지표(대기·처리중·지연)도 표시합니다.
  - `claim` 방식(CS 1팀, CS 2팀): 한 번에 2건(`CLAIM_BATCH`)을 가져와 10분(`CLAIM_VISIBILITY`) 동안 점유합니다. 같은 큐를 보는 다른 창구와 같은 건을 집지 않습니다. 반납하면 바로 큐로 돌아갑니다.
  - `all` 방식(물류팀): 대기 중인 메시지를 여러 번 수신해 전량을 모아 봅니다. 점유하지 않습니다.
- **완료 처리**: SQS 메시지의 `event_id`가 DynamoDB 항목의 `event_id`와 같을 때만 완료합니다. DynamoDB를 먼저 갱신하고, 성공하면 SQS 메시지를 삭제합니다. 모든 팀(현재 2개)이 완료하면 상태가 `DONE`이 됩니다.

## 동작 흐름

```
CSV 업로드 ─┬─▶ DynamoDB (customer_inquiries)  ◀── 화면 표시·완료 기록
            └─▶ SNS (inquiry-topic)
                    ├─▶ SQS support-queue  ─▶ CS 1팀 / CS 2팀 (claim)
                    └─▶ SQS product-queue  ─▶ 물류팀 (all)
```

SNS 메시지에는 `inquiry_id`와 `event_id`만 담깁니다. 제목·본문 등 화면에 보이는 값은 항상 DynamoDB에서 읽습니다.

### 설계 자료

원본 슬라이드: [AWS를 활용한 고객 문의 활용 서비스 설계.pdf](<docs/AWS를 활용한 고객 문의 활용 서비스 설계.pdf>)

![설계 자료 01쪽](docs/design/01.png)
![설계 자료 02쪽](docs/design/02.png)
![설계 자료 03쪽](docs/design/03.png)
![설계 자료 04쪽](docs/design/04.png)
![설계 자료 05쪽](docs/design/05.png)
![설계 자료 06쪽](docs/design/06.png)
![설계 자료 07쪽](docs/design/07.png)
![설계 자료 08쪽](docs/design/08.png)
![설계 자료 09쪽](docs/design/09.png)
![설계 자료 10쪽](docs/design/10.png)
![설계 자료 11쪽](docs/design/11.png)
![설계 자료 12쪽](docs/design/12.png)
![설계 자료 13쪽](docs/design/13.png)

## 폴더 구조

```
app.py                 Streamlit 화면 (전체 문의, CSV 업로드, SQS 문의, 상세·완료 처리)
db.py                  DynamoDB 조회·일괄 저장·팀별 완료 처리
queue_client.py        AWS 설정, AssumeRole, SNS 발행, SQS 수신·점유·반납·삭제
test_queue_client.py   queue_client 자체 점검 (가짜 SQS/SNS 사용, AWS 호출 없음)
requirements.txt       의존성
docs/                  설계 자료 PDF
docs/design/           설계 자료 이미지
```

## 설치·실행

Python 3와 pip가 필요합니다.

```bash
pip install -r requirements.txt
streamlit run app.py
```

자체 점검(AWS에 접속하지 않음):

```bash
python test_queue_client.py   # 성공하면 "ok" 출력
```

## 설정

### 환경 변수 (`.env` 파일 지원)

`python-dotenv`로 프로젝트 폴더의 `.env`를 읽습니다. `.env`는 `.gitignore`에 들어 있습니다.

| 변수 | 기본값 | 설명 |
|---|---|---|
| `AWS_ACCOUNT_ID` | (없음, **필수**) | SQS 큐 URL과 SNS 토픽 ARN을 만드는 AWS 계정 ID |
| `AWS_DEFAULT_REGION` | `ap-northeast-2` | 모든 AWS 리소스의 리전 |
| `AWS_ROLE_ARN` | (없음) | 설정하면 STS AssumeRole로 받은 임시 자격 증명을 씁니다. 없으면 boto3 기본 자격 증명(환경 변수, `~/.aws` 등)을 씁니다. |
| `AWS_ROLE_SESSION_NAME` | `dynamo-streamlit-app` | AssumeRole 세션 이름 |
| `LOG_LEVEL` | `INFO` | 로그 수준. `DEBUG`로 두면 SNS 페이로드도 출력합니다. |

### 코드 안의 설정

- `queue_client.py`
  - `TEAM_QUEUES`: 팀 이름 → SQS 큐 URL. 팀 수가 완료(`DONE`) 판정 기준입니다.
  - `TOPIC_ARN`: 발행할 SNS 토픽.
  - `WORKSPACES`: 화면의 창구 이름 → (팀 이름, 작업 방식 `claim`/`all`).
  - `CLAIM_BATCH`, `CLAIM_VISIBILITY`, `RECEIVE_ROUNDS`, `RECEIVE_VISIBILITY`, `RECEIVE_IDLE_ROUNDS`: 수신 건수·점유 시간·반복 횟수.
- `db.py`
  - `TABLE_NAME`: DynamoDB 테이블 이름.

### 필요한 AWS 리소스

코드는 아래 리소스가 이미 있다고 가정하며, 만들지는 않습니다. 아래 이름은 예시이며, 실제 이름은 `db.py`의 `TABLE_NAME`과 `queue_client.py`의 `TEAM_QUEUES`·`TOPIC_ARN`에 맞춰야 합니다.

- DynamoDB 테이블 `customer_inquiries` (파티션 키 `inquiry_id`, 문자열)
- SNS 토픽 `inquiry-topic`
- SQS 큐 `support-queue`, `product-queue` — 둘 다 위 토픽을 구독해야 합니다. 코드가 SNS 봉투(`Message` 필드)를 벗겨 읽으므로 원시 메시지 전송(raw message delivery)은 끈 상태여야 합니다.
- 실행 자격 증명(또는 `AWS_ROLE_ARN`의 역할)에 필요한 권한: DynamoDB `Scan`·`GetItem`·`UpdateItem`·`BatchWriteItem`, SNS `Publish`, SQS `ReceiveMessage`·`DeleteMessage`·`ChangeMessageVisibility`·`GetQueueAttributes`. `AWS_ROLE_ARN`을 쓰면 `sts:AssumeRole`도 필요합니다.

### CSV 형식

첫 줄은 열 이름입니다. 행은 그대로 DynamoDB 항목이 됩니다.

| 열 | 필수 | 설명 |
|---|---|---|
| `inquiry_id` | 예 | 파티션 키 |
| `event_id` | 예 | 완료 처리 때 큐 메시지와 대조하는 값 |
| `subject` | | 목록·상세에 표시되는 제목 |
| `message` | | 상세에 표시되는 본문 |
| `state` | | `WAIT` / `PROCESS` / `DONE`. 없으면 `WAIT`로 표시 |
| `confirmed_teams` | | 완료한 팀 목록. 쉼표로 구분한 문자열도 읽습니다. |

## 주의 사항

- **같은 `inquiry_id`를 다시 업로드하면 항목 전체를 덮어씁니다.** CSV에 `state`·`confirmed_teams`가 없으면 진행 상태가 사라지고, SNS에 다시 발행되어 큐에 새 메시지가 생깁니다.
- 완료 처리는 DynamoDB를 읽은 뒤 쓰는 방식이라 원자적이지 않습니다. 두 팀이 같은 건을 동시에 완료하면 한쪽 기록이 빠질 수 있습니다.
- 전체 문의 목록은 `Scan`을 한 번만 호출합니다(페이지 처리 없음). 데이터가 1MB를 넘으면 일부만 보입니다.
- `AWS_ROLE_ARN`을 설정하면 AWS 클라이언트를 만들 때마다 AssumeRole을 호출합니다.
- `claim` 창구에서 가져온 작업 목록은 브라우저 세션에만 저장됩니다. 새로고침 등으로 세션이 끊기면 목록은 사라지고, 메시지는 점유 시간(10분)이 지난 뒤 큐로 돌아갑니다. 점유 시간이 지난 건은 목록에서 자동으로 빠지므로 다시 가져와야 합니다.
- `all` 창구의 조회는 메시지를 60초 동안 숨깁니다. 그 사이 다른 사용자의 조회에는 보이지 않을 수 있습니다.
- `.env`와 자격 증명을 저장소에 올리지 마세요.
