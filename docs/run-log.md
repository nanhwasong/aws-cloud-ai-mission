# 클라우드 인스턴스 및 AI API 실행 기록 (`docs/run-log.md`)

- **수행일**: 2026-12-23
- **클라우드 / 리전**: Amazon Web Services(AWS), 서울 리전 (`ap-northeast-2`)
- **사전 준비**: 신규 AWS 무료 플랜(Free plan, USD $100 크레딧 제공) 가입 완료, 루트 계정 MFA(패스키) 설정 완료
- **보안 원칙**: 모든 API 키, 비밀번호, `.pem` 키 파일 본문은 본 기록 및 저장소에 포함하지 않음

---

## 1. 실습용 IAM 사용자 콘솔 접속 및 리전 확인

IAM 사용자 **`NANA`** 생성 시 부여한 관리형 정책:
- `AmazonEC2FullAccess`
- `AWSCloudShellFullAccess`
- `AWSCloudTrail_ReadOnlyAccess`

```text
콘솔 로그인 URL : https://687406016448.signin.aws.amazon.com/console
계정 메뉴       : NANA @ 6874-0601-6448
선택 리전       : 아시아 태평양 (서울) ap-northeast-2
```

CloudShell 실행 출력:

```text
$ aws sts get-caller-identity
{
    "UserId": "AIDA2ADEXM7AAELFHIVRF",
    "Account": "687406016448",
    "Arn": "arn:aws:iam::687406016448:user/NANA"
}

$ echo $AWS_REGION
ap-northeast-2

$ aws --version
aws-cli/2.44.3 Python/3.14.10 Linux/6.1.193-244.421.amzn2023.x86_64 exec-env/CloudShell exe/x86_64.amzn.2023

$ curl -s https://checkip.amazonaws.com
43.201.254.132
```

---

## 2. 키페어 · 보안 그룹 · EC2 인스턴스 생성

### 2-1. 키페어 생성 및 권한 제한 (키 본문 제외)

- **키페어 이름**: `nana-practice-key`
- **키페어 ID**: `key-0a2e04653a970ef1a`
- **생성 시각**: `2026-12-23T05:04:04.383000+00:00` (14:04:04 KST)
- **보관 위치**: CloudShell `/home/cloudshell-user/.ssh/nana-practice-key.pem` (실습 종료 후 삭제 완료)

```text
$ aws ec2 create-key-pair --key-name nana-practice-key --key-type rsa --query 'KeyMaterial' --output text > ~/.ssh/nana-practice-key.pem
$ chmod 400 ~/.ssh/nana-practice-key.pem
$ ls -l ~/.ssh/nana-practice-key.pem
-r--------. 1 cloudshell-user cloudshell-user 1679 Dec 23 05:04 /home/cloudshell-user/.ssh/nana-practice-key.pem
```

### 2-2. 보안 그룹 SSH 22/tcp 허용 출처 제한 (`0.0.0.0/0` 미사용)

```text
$ aws ec2 create-security-group --group-name nana-practice-sg --description 'NANA practice SG - SSH from CloudShell IP only' --vpc-id vpc-0265f75f94cab8961 --query GroupId --output text
sg-0297738baca9a5b29

$ aws ec2 authorize-security-group-ingress --group-id sg-0297738baca9a5b29 --protocol tcp --port 22 --cidr 43.201.254.132/32 --query Return --output text
True
```

확인된 인바운드 규칙 (`IpPermissions`):

```json
"IpPermissions": [
    {
        "IpProtocol": "tcp",
        "FromPort": 22,
        "ToPort": 22,
        "UserIdGroupPairs": [],
        "IpRanges": [
            {
                "CidrIp": "43.201.254.132/32"
            }
        ],
        "Ipv6Ranges": [],
        "PrefixListIds": []
    }
]
```

### 2-3. EC2 `t3.micro` 생성 및 CPU 크레딧 모드 확인

- **AMI**: `ami-02b1f54355f068a87` (`ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-20261218`)
- **인스턴스 ID**: `i-031158a7f060032ee` (`t3.micro`, `ap-northeast-2c`)
- **EBS 볼륨 ID**: `vol-0b6cc7f146f78b12c` (10 GiB, `gp3`, `DeleteOnTermination: true`)
- **최초 공인 IPv4**: `43.201.98.196` / **사설 IPv4**: `172.31.38.201`
- **최초 생성 시각**: `2026-12-23T05:04:15+00:00` (14:04:15 KST)

```text
$ aws ec2 run-instances --image-id ami-02b1f54355f068a87 --instance-type t3.micro --key-name nana-practice-key --security-group-ids sg-0297738baca9a5b29 --count 1 --block-device-mappings 'DeviceName=/dev/sda1,Ebs={VolumeSize=10,VolumeType=gp3,DeleteOnTermination=true}' --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=nana-practice-ec2}]' --query 'Instances[0].[InstanceId,InstanceType,State.Name]' --output text
i-031158a7f060032ee	t3.micro	pending

$ aws ec2 wait instance-running --instance-ids i-031158a7f060032ee
(wait exit=0)

$ aws ec2 describe-instance-credit-specifications --instance-ids i-031158a7f060032ee --output json
{
    "InstanceCreditSpecifications": [
        {
            "InstanceId": "i-031158a7f060032ee",
            "CpuCredits": "unlimited"
        }
    ]
}
```

---

## 3. SSH 원격 접속 및 Nginx 웹 서버 HTTP 200 확인

```text
$ ssh -i ~/.ssh/nana-practice-key.pem -o StrictHostKeyChecking=accept-new -o ConnectTimeout=15 -o BatchMode=yes ubuntu@43.201.98.196 'hostname; whoami; uname -a; python3 --version'
Warning: Permanently added '43.201.98.196' (ED25519) to the list of known hosts.
ip-172-31-38-201
ubuntu
Linux ip-172-31-38-201 7.0.0-1021-aws #22~24.04.1-Ubuntu SMP PREEMPT Wed Dec  2 14:32:18 UTC 2026 x86_64 x86_64 x86_64 GNU/Linux
Python 3.12.3
```

Nginx 설치·실행 및 응답 확인:

```text
$ sudo apt-get update -y && sudo apt-get install -y nginx
(apt-get install exit=0)

$ echo '<h1>Hello from AWS EC2 (Seoul ap-northeast-2)</h1>' | sudo tee /var/www/html/index.html
<h1>Hello from AWS EC2 (Seoul ap-northeast-2)</h1>

$ sudo systemctl status nginx --no-pager | head -n 5
● nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled; preset: enabled)
     Active: active (running) since Wed 2026-12-23 05:06:22 UTC; 4s ago
       Docs: man:nginx(8)
    Process: 1795 ExecStartPre=/usr/sbin/nginx -t -q -g daemon on; master_process on; (code=exited, status=0/SUCCESS)

$ curl -I http://localhost
HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
Date: Wed, 23 Dec 2026 05:06:27 GMT
Content-Type: text/html
Content-Length: 51
Last-Modified: Wed, 23 Dec 2026 05:06:27 GMT
Connection: keep-alive
ETag: "6b2b56d3-33"
Accept-Ranges: bytes
```

---

## 4. AI API 호출 및 환경변수 기반 키 관리 기록

- **선택 서비스**: **교육장 제공 API 콘솔** (`https://copa.codyssey.kr`, OpenAI 호환 엔드포인트 `/v1/chat/completions`, 결제 수단 등록 없음 / 지급 토큰 1,000,000)
- **사용 모델**: `gpt-5.4-mini` (차감 배수 `0.5`)
- **환경변수 관리 방식**: 일회성 보안 금고(`secret_once`)로 `COURSE_API_KEY` 환경변수에만 주입해 코드·파일·셸 기록·저장소에 키 값이 남지 않도록 관리했고, 호출 직후 금고에서 영구 삭제(`vault delete-secret COURSE_API_KEY`) 완료.
- **환경변수 값이 저장될 수 있는 위치와 주의점**:
  1. 터미널 `export`로 직접 입력하면 현재 셸 메모리뿐 아니라 `~/.bash_history` 등 셸 기록 파일에 남을 수 있음
  2. `~/.bashrc`, `~/.profile`, `.env` 파일에 적으면 평문 파일로 디스크에 남아 Git 커밋·공유 시 유출 위험 있음
  3. 안전하게 쓰려면 코드에 하드코딩하지 않고 실행 시점 환경변수로만 주입하고, 작업 후 `unset`·금고 삭제·필요 시 콘솔에서 키 폐기(Revoke) 진행
- **실행 환경 안내**: 동일 Python 3 표준 라이브러리(`urllib.request`) 코드로 작업 환경에서 실호출하여 `HTTP 200 OK` 및 응답 JSON 원문을 확보함(EC2 내부에는 키가 파일·기록으로 남지 않도록 별도 복사하지 않고 Python `3.12.3` 호환 환경만 확인).

### 호출 코드 (`call_once.py` 예시, 키 값 하드코딩 없음)

```python
import os, json, urllib.request

api_key = os.environ["COURSE_API_KEY"]
url = "https://copa.codyssey.kr/v1/chat/completions"
payload = json.dumps({
    "model": "gpt-5.4-mini",
    "messages": [{"role": "user", "content": "한 문장으로 자기소개를 써 주세요."}],
}).encode("utf-8")

req = urllib.request.Request(
    url,
    data=payload,
    headers={
        "Content-Type": "application/json",
        "Authorization": f"Bearer {api_key}",
    },
    method="POST",
)
with urllib.request.urlopen(req, timeout=30) as resp:
    print(f"STATUS={resp.status}")
    print(resp.read().decode("utf-8"))
```

### 응답 상태 코드 및 본문 원문

```text
KEY_PRESENT: True
KIND=OpenAI URL=https://copa.codyssey.kr/v1/chat/completions STATUS=200
{"id":"chatcmpl-26f046d3cfd94be197f4a4544ff74a4e","object":"chat.completion","created":1798004231,"model":"gpt-5.4-mini","choices":[{"index":0,"message":{"role":"assistant","content":"안녕하세요, 저는 다양한 질문에 빠르고 정확하게 답하며 도움을 드리도록 설계된 AI 어시스턴트입니다."},"finish_reason":"stop"}],"usage":{"prompt_tokens":17,"completion_tokens":32,"total_tokens":49}}
```

### 실습 후 키 정리 확인

```text
$ vault delete-secret COURSE_API_KEY
{"ok": true, "code": "ok", "message": "deleted secret COURSE_API_KEY", "data": {}}
```

> ※ 참고: 사전 테스트에서 Google AI Studio(Gemini) `gemini-3.5-flash-lite` 호출(`HTTP 200 OK`, `totalTokenCount: 36`)도 정상 확인했으나, 최종 제출 기준은 교육장 제공 API 콘솔(`copa.codyssey.kr`) 호출 결과로 확정했으며 `GEMINI_API_KEY` 역시 삭제 완료했습니다.

---

## 5. [보너스 과제] 인스턴스 중지 → 재시작 후 남은 것 vs 사라진 것 비교

- **중지 요청 시각**: `2026-12-23T05:07:51Z` → `stopped` 완료 `05:08:23Z`
- **재시작 요청 시각**: `2026-12-23T05:08:26Z` → `running` 완료 `05:08:43Z`

| 항목 | 중지 전 (BEFORE) | 중지 중 (`stopped`) | 재시작 후 (AFTER) | 구분 |
| --- | --- | --- | --- | --- |
| 인스턴스 ID | `i-031158a7f060032ee` | `i-031158a7f060032ee` | `i-031158a7f060032ee` | **남음** |
| 사설 IPv4 | `172.31.38.201` | `172.31.38.201` | `172.31.38.201` | **남음** |
| 공인 IPv4 | `43.201.98.196` | `None` (해제됨) | **`3.34.199.180`** (새로 할당) | **사라짐(변경됨)** |
| EBS 볼륨 ID / 생성 시각 | `vol-0b6cc7f146f78b12c` / `05:04:16.594Z` | 동일 (`in-use`) | 동일 (`in-use`) | **남음** |
| `/home/ubuntu/persist_test.txt` | 존재 (`persist-test 2026-12-23T05:07:50Z`) | 보존 | 그대로 존재 | **남음** |
| `/var/www/html/index.html` | SHA-256 `7a56fa2f...3804b4` | 보존 | 동일 SHA-256 & Nginx `active` (HTTP 200) | **남음** |
| `/tmp/temp_test.txt` | 존재 (`temp-test 2026-12-23T05:07:50Z`) | 미확인 | **`No such file or directory`** | **사라짐** |
| `LaunchTime` | `2026-12-23T05:04:15+00:00` | `05:04:15+00:00` | **`2026-12-23T05:08:26+00:00`** (갱신) | **변경됨** |

### 서버를 오래 켜 두게 될 때 가장 먼저 확인할 것

1. **과금 및 크레딧 상태**: EC2 실행 시간뿐 아니라 **중지해도 과금되는 EBS 볼륨 용량(GiB)**, **공인 IPv4 사용료**, 그리고 `t3.micro`의 **`CpuCredits: unlimited`** 모드에 따른 기준선 초과 CPU 크레딧 과금 여부를 먼저 확인합니다.
2. **보안 그룹과 접근 범위**: SSH 22/tcp 허용 출처(`/32`)가 불필요하게 열려 있지 않은지(`0.0.0.0/0` 금지), 내 접속 IP나 CloudShell IP 변경 여부와 키페어 보관을 점검합니다.
3. **고정 주소·영구 저장 설계**: 재시작할 때마다 **공인 IPv4가 바뀌므로** 장기 운영 시 탄력적 IP(Elastic IP) 또는 도메인/로드밸런서를 검토하고, 중요한 파일은 `/tmp`가 아닌 영구 볼륨(EBS)이나 별도 백업(스냅샷/S3)에 둡니다.
