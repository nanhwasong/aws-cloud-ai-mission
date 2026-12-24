# 클라우드에 내 작업 공간 만들고 AI 붙여 보기 (AWS 서울 리전 실습)

> AWS 서울 리전(`ap-northeast-2`)에서 IAM 사용자 생성 → EC2 `t3.micro` 생성·보안 그룹 설정 → SSH 원격 접속·Nginx HTTP 200 확인 → 교육장 API 콘솔(gpt-5.4-mini) 환경변수 호출 → 보너스(중지·재시작 비교) → 모든 자원 삭제·재조회 및 CloudTrail 검증까지 완료한 최종 보고서입니다.

## 📁 저장소 구조

```text
.
├── docs/
│   ├── cleanup-checklist.md   # 자원 점검·정리 체크리스트 및 CloudTrail 이벤트 2건
│   ├── run-log.md             # IAM·EC2·Nginx·AI API·보너스(중지/재시작) 실행 원문
│   └── troubleshooting.md     # 실제 발생 오류 메시지 원문 및 조치 기록
└── README.md                  # 발표·설명용 요약 및 배운 점
```

> **보안 준수**: API 키, 비밀번호, `.pem` 키 파일 본문은 저장소 어디에도 포함하지 않았습니다.

---

## 🎯 과제 목표별 핵심 설명 (발표용 가이드)

### 1. 루트 계정 대신 실습용 IAM 사용자로 콘솔 접근 & 리전 지정
- 루트 계정은 신규 가입 후 **패스키 기반 MFA**를 설정해 보호하고, 실제 작업은 **`NANA`** IAM 사용자(`arn:aws:iam::687406016448:user/NANA`, 계정 `687406016448`)로 수행했습니다.
- 부여 정책: `AmazonEC2FullAccess`, `AWSCloudShellFullAccess`, `AWSCloudTrail_ReadOnlyAccess`
- CloudShell에서 `aws sts get-caller-identity`와 `echo $AWS_REGION` (`ap-northeast-2`)로 계정과 서울 리전을 검증했습니다.

### 2. EC2 `t3.micro` 생성, 키페어·보안 그룹 설정, SSH 원격 접속
- 키페어 `nana-practice-key` (`key-0a2e04653a970ef1a`) 생성 후 `chmod 400`으로 본인 읽기 전용 권한 설정.
- 보안 그룹 `nana-practice-sg` (`sg-0297738baca9a5b29`) 인바운드 규칙을 **SSH 22/tcp ← `43.201.254.132/32`(CloudShell IP)만 허용**으로 제한 (`0.0.0.0/0` 미사용).
- Ubuntu 24.04 LTS(`ami-02b1f54355f068a87`), `t3.micro`, EBS 10GiB `gp3` 인스턴스 `i-031158a7f060032ee` 생성 후 SSH 접속 (`hostname: ip-172-31-38-201`, `whoami: ubuntu`).

### 3. 인스턴스 내부 웹 서버(Nginx) 실행 및 HTTP 200 확인
- `nginx 1.24.0` 설치·실행 및 `/var/www/html/index.html` 구성 후 `curl -I http://localhost`로 **`HTTP/1.1 200 OK`**, **`Server: nginx/1.24.0 (Ubuntu)`** 확인.

### 4. AI API 환경변수 호출 & 키 보안 관리
- 결제 수단 등록 없이 교육장에서 제공하는 **API 콘솔 (`https://copa.codyssey.kr/v1/chat/completions`, OpenAI 호환)** 가상 키를 선택하고, `os.environ["COURSE_API_KEY"]`로만 참조했습니다.
- **`gpt-5.4-mini`**(차감 배수 0.5)로 호출해 **`HTTP 200 OK`** (`total_tokens: 49`) 응답 원문을 확보했습니다.
- 실습 직후 일회성 보안 금고(`secret_once`)에서 키를 영구 삭제했습니다. *(사전 테스트용 Gemini 키도 삭제 완료)*

### 5. [보너스] 인스턴스 중지 → 재시작 비교
- 중지 전 공인 IP `43.201.98.196` → 재시작 후 **`3.34.199.180`**으로 변경됨.
- `/tmp/temp_test.txt`는 재부팅 시 사라졌고, `InstanceId`·`PrivateIpAddress`·`VolumeId`·`/home/ubuntu/persist_test.txt`·`/var/www/html/index.html`은 유지됨.
- 장기 운영 시에는 **EBS·공인 IPv4·`t3.micro unlimited` 크레딧 과금**, **SG 접근 범위**, **고정 IP(EIP)·영구 저장소 설계**를 먼저 확인해야 합니다.

### 6. 자원 정리·재조회 및 CloudTrail 검증
- 종료/삭제 완료: EC2 `i-031158a7f060032ee`(`terminated`), EBS `vol-0b6cc7f146f78b12c`(0건), 키페어 `nana-practice-key`(0건, `.pem` 파일 삭제), 보안 그룹 `sg-0297738baca9a5b29`(`default`만 잔존).
- CloudTrail 조회(`ap-northeast-2`)로 `RunInstances` (`05:04:15Z`), `StopInstances` (`05:07:51Z`), `StartInstances` (`05:08:26Z`), `TerminateInstances` (`05:22:26Z`) 4건의 시각·사용자(`NANA`)·EventId를 모두 확인했습니다.

---

## 💻 핵심 실행 코드 요약

```bash
# 1) IAM / 리전 확인
aws sts get-caller-identity
echo $AWS_REGION   # ap-northeast-2

# 2) 키페어 권한 & SSH 접속
chmod 400 ~/.ssh/nana-practice-key.pem
ssh -i ~/.ssh/nana-practice-key.pem ubuntu@43.201.98.196

# 3) Nginx 설치 및 내부 HTTP 200 확인
sudo apt-get update -y && sudo apt-get install -y nginx
echo '<h1>Hello from AWS EC2 (Seoul ap-northeast-2)</h1>' | sudo tee /var/www/html/index.html
curl -I http://localhost

# 4) 자원 정리 & CloudTrail 확인
aws ec2 terminate-instances --instance-ids i-031158a7f060032ee
aws ec2 delete-key-pair --key-name nana-practice-key
aws ec2 delete-security-group --group-id sg-0297738baca9a5b29
aws cloudtrail lookup-events --lookup-attributes AttributeKey=ResourceName,AttributeValue=i-031158a7f060032ee --region ap-northeast-2
```

---

## 🌱 프로젝트를 진행하며 배운 점

1. **권한 분리(IAM)의 중요성**: 루트 계정은 MFA로 잠가 두고 평소 실습·작업은 필요한 정책만 연결한 IAM 사용자로 수행해야 실수나 유출 피해를 줄일 수 있음을 몸소 체감했습니다.
2. **네트워크·비용 기본기**: 보안 그룹에서 SSH 22/tcp를 내 IP(`/32`)로만 제한하는 방법, 그리고 인스턴스를 **중지(Stop)**해도 EBS 볼륨 요금은 계속 발생하고 공인 IPv4 주소가 바뀐다는 차이를 실제 `stop → start` 비교로 확실히 이해했습니다.
3. **API 키 보안과 오류 읽기**: 키는 절대 코드나 저장소에 적지 않고 환경변수로 다뤄야 하며, HTTP 400(`API_KEY_INVALID`)·404(구버전 모델 종료 안내)처럼 오류 메시지 원문을 읽으면 바로 해결 방향이 보인다는 점을 익혔습니다.
4. **감사 로그(CloudTrail) 검증**: 단순히 "삭제 버튼을 눌렀다"에서 끝내지 않고, 리소스 재조회와 CloudTrail 이벤트 기록(`RunInstances`, `TerminateInstances`)까지 확인해야 비로소 클라우드 운영 사이클이 완성된다는 것을 배웠습니다.

## 🏁 프로젝트를 마치며

처음에는 AWS 계정 구조, 리전, IAM, EC2, 보안 그룹 용어가 낯설고 어렵게 느껴졌지만, 직접 계정을 만들고 서버 한 대를 띄워 Nginx와 AI API까지 연결한 뒤 깨끗하게 정리까지 마쳐 보니 클라우드 전체 흐름이 한눈에 그려졌습니다. 특히 중간에 만난 실제 오류들을 숨기지 않고 원인과 조치로 기록해 두어, 앞으로 새로운 클라우드 실습이나 서비스 운영을 할 때도 같은 기준으로 안전하게 다룰 수 있을 것 같습니다.
