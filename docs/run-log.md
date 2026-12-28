# 클라우드 인스턴스 및 AI API 실행 기록 (`docs/run-log.md`)

> 본 문서는 **AWS 서울 리전(`ap-northeast-2`)**에서 수행한 실습의 명령어와 출력 원문을 기록한 문서입니다.
> API 키, 비밀번호, `.pem` 키 파일 본문은 포함하지 않았습니다.

---

## 1. 실습용 IAM 사용자 및 리전 확인

- **AWS 계정 번호**: `687406016448`
- **IAM 사용자**: `NANA` (`arn:aws:iam::687406016448:user/NANA`)
- **리전**: 아시아 태평양(서울) `ap-northeast-2`
- **부여 정책**: `AmazonEC2FullAccess`, `AWSCloudShellFullAccess`, `AWSCloudTrail_ReadOnlyAccess`
- **루트 계정 보호**: 패스키 기반 MFA 설정 완료 (실습에는 미사용)
- **AI 서비스 데이터 정책 및 예상 비용**: 결제 수단 등록 없이 교육장 API 콘솔(`https://copa.codyssey.kr`, OpenAI 호환, 모델 `gpt-5.4-mini`)을 사용했으며, 입력 데이터는 교육장 API 정책을 따릅니다. 테스트 호출 1건 사용량은 `42 tokens`입니다.

---

## 2. 키페어 권한, 보안 그룹 SSH 22/tcp 제한 및 EC2 원격 접속

- **인스턴스 ID**: `i-0286b8b95cc9a7857` (`t3.micro`, Ubuntu 24.04.5 LTS, AMI `ami-02b1f54355f068a87`)
- **EBS 볼륨 ID**: `vol-0490a628a61139ae1` (10GiB `gp3`)
- **키페어 이름 / ID**: `nana-practice-key-v2` / `key-0437365dcc2bbc164`
- **키 파일 보관 위치**: CloudShell `~/.ssh/nana-practice-key-v2.pem` (실습 종료 후 삭제 완료, 저장소 미포함)
- **보안 그룹 ID**: `sg-091fb6bc9a09e91d6` (`nana-practice-sg-v2`) — SSH `22/tcp`를 CloudShell IP(`/32`)로만 허용 (`0.0.0.0/0` 미사용)
  - CloudShell IP가 세션 변경으로 `52.78.214.117` → `3.36.14.136`으로 바뀌어 기존 규칙을 제거하고 새 `/32`만 허용했습니다.

### 키 파일 권한 및 CloudShell IP 확인 (CloudShell)

```text
~ $ ls -l ~/.ssh/ && curl -s https://checkip.amazonaws.com; echo
total 12
-rw-------. 1 cloudshell-user cloudshell-user 1765 Dec 24 05:41 known_hosts
-rw-------. 1 cloudshell-user cloudshell-user 1025 Dec 24 05:41 known_hosts.old
-r--------. 1 cloudshell-user cloudshell-user 1679 Dec 24 05:36 nana-practice-key-v2.pem
3.36.14.136
```

### 보안 그룹 갱신 및 SSH 원격 접속

```bash
aws ec2 revoke-security-group-ingress --group-id sg-091fb6bc9a09e91d6 --protocol tcp --port 22 --cidr 52.78.214.117/32 --region ap-northeast-2
aws ec2 authorize-security-group-ingress --group-id sg-091fb6bc9a09e91d6 --protocol tcp --port 22 --cidr 3.36.14.136/32 --region ap-northeast-2
ssh -i ~/.ssh/nana-practice-key-v2.pem ubuntu@13.209.43.29
```

```text
Welcome to Ubuntu 24.04.5 LTS (GNU/Linux 7.0.0-1021-aws x86_64)
 System information as of Mon Dec 28 01:38:43 UTC 2026
  IPv4 address for ens5: 172.31.46.95
Last login: Thu Dec 24 05:44:42 2026 from 52.78.214.117
ubuntu@ip-172-31-46-95:~$
```

---

## 3. 인스턴스 내부 웹 서버(Nginx) HTTP 200 확인

- 웹 서버 `nginx/1.24.0 (Ubuntu)` 실행 및 `/var/www/html/index.html` 구성 후 인스턴스 내부에서 확인했습니다.

```text
HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
```

---

## 4. EC2 인스턴스 내부 AI API 호출 및 환경변수 키 관리

- **환경변수 설정 방식**: `read -s`로 `COURSE_API_KEY`를 화면에 표시되지 않게 입력하고 현재 셸 메모리에만 `export`했습니다. 코드나 파일, 셸 기록에는 키 값을 저장하지 않았습니다.
- **저장될 수 있는 위치 설명**: `export`로 설정한 환경변수는 해당 셸 프로세스와 자식 프로세스 메모리에만 존재하며 종료/로그아웃 시 사라집니다. 반면 `.bashrc`, `.env`, 소스 코드, 명령줄 인자(`KEY=... python3 ...`)에 직접 적으면 디스크나 `~/.bash_history`에 남을 수 있으므로 사용하지 않았습니다.

### 환경변수 확인 (키 값 제외)

```bash
read -s -p "COURSE_API_KEY 입력(안 보임): " COURSE_API_KEY && export COURSE_API_KEY && echo "" && printenv | grep -c "^COURSE_API_KEY="
```

```text
1
```

### EC2 내부(`ip-172-31-46-95`)에서 AI API 호출 및 응답 원문

```text
Mon Dec 28 02:12:35 UTC 2026
ip-172-31-46-95
ubuntu
HTTP_STATUS: 200
{"id":"chatcmpl-2653577bc0ff4917a67965172a5ee800","object":"chat.completion","created":1798423957,"model":"gpt-5.4-mini","choices":[{"index":0,"message":{"role":"assistant","content":"다양한 주제에 대해 빠르고 정확하게 도움을 드리는 AI 어시스턴트입니다."},"finish_reason":"stop"}],"usage":{"prompt_tokens":16,"completion_tokens":26,"total_tokens":42}}
```

### 실습 후 키 제거 및 파일·셸 기록 흔적 확인

```text
ubuntu@ip-172-31-46-95:~$ unset COURSE_API_KEY
ubuntu@ip-172-31-46-95:~$ echo "ENV_AFTER_UNSET=$(printenv | grep -c '^COURSE_API_KEY=' || true)"
ENV_AFTER_UNSET=0
ubuntu@ip-172-31-46-95:~$ echo "HISTORY_SK_COUNT=$(grep -c 'sk-' ~/.bash_history 2>/dev/null || echo 0)"
HISTORY_SK_COUNT=0
0
ubuntu@ip-172-31-46-95:~$ echo "CALL_ONCE_SK_COUNT=$(grep -c 'sk-' ~/call_once.py 2>/dev/null || echo 0)"
CALL_ONCE_SK_COUNT=0
0
ubuntu@ip-172-31-46-95:~$ rm -f ~/call_once.py
```

---

## 5. [보너스 과제] 인스턴스 중지 → 재시작 비교

- 요구사항 5의 정리 전에 동일 인스턴스(`i-0286b8b95cc9a7857`)로 수행했습니다.

### 실행 출력 원문

```text
~ $ echo "BEFORE_IP=$(aws ec2 describe-instances --instance-ids i-0286b8b95cc9a7857 --region ap-northeast-2 --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)"
BEFORE_IP=13.209.43.29
~ $ aws ec2 stop-instances --instance-ids i-0286b8b95cc9a7857 --region ap-northeast-2
... "CurrentState": {"Code": 64, "Name": "stopping"}, "PreviousState": {"Code": 16, "Name": "running"}
~ $ aws ec2 wait instance-stopped --instance-ids i-0286b8b95cc9a7857 --region ap-northeast-2
~ $ aws ec2 start-instances --instance-ids i-0286b8b95cc9a7857 --region ap-northeast-2
... "CurrentState": {"Code": 0, "Name": "pending"}, "PreviousState": {"Code": 80, "Name": "stopped"}
~ $ aws ec2 wait instance-running --instance-ids i-0286b8b95cc9a7857 --region ap-northeast-2
{
    "Id": "i-0286b8b95cc9a7857",
    "PublicIp": "13.209.97.106",
    "PrivateIp": "172.31.46.95",
    "Vol": "vol-0490a628a61139ae1"
}

~ $ ssh -o StrictHostKeyChecking=no -i ~/.ssh/nana-practice-key-v2.pem ubuntu@13.209.97.106 'echo "TMP=$(cat /tmp/temp_test.txt 2>&1)"; echo "HOME=$(cat ~/persist_test.txt 2>&1)"; curl -sI http://localhost | head -n 2'
TMP=cat: /tmp/temp_test.txt: No such file or directory
HOME=persist-before-stop
HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
```

### 남은 것 vs 사라진 것 비교표

| 항목 | 중지 전 | 재시작 후 | 결과 |
| --- | --- | --- | --- |
| **Instance ID** | `i-0286b8b95cc9a7857` | `i-0286b8b95cc9a7857` | 유지됨 |
| **Private IPv4** | `172.31.46.95` | `172.31.46.95` | 유지됨 |
| **EBS Volume ID** | `vol-0490a628a61139ae1` | `vol-0490a628a61139ae1` | 유지됨 |
| **공인 IPv4** | `13.209.43.29` | `13.209.97.106` | **변경됨** |
| **`/tmp/temp_test.txt`** | `temp-before-stop` | `No such file or directory` | **사라짐** |
| **`~/persist_test.txt`** | `persist-before-stop` | `persist-before-stop` | 유지됨 |
| **Nginx (`http://localhost`)** | `HTTP/1.1 200 OK` | `HTTP/1.1 200 OK` | 유지됨 |

### 서버를 오래 켜 두게 될 때 먼저 확인할 것

1. **과금 및 예산 알림**: EC2 `t3.micro`(Unlimited 모드 CPU 크레딧 초과분), EBS 볼륨(중지 중에도 과금), 공인 IPv4 주소(할당 시 시간당 `$0.005`, 프리 티어 무료 범위 초과 시 과금)를 확인하고 예산 알림을 설정합니다.
2. **보안 그룹 접근 범위**: SSH 22/tcp는 내 IP(`/32`)로만 최소화하고, 변경된 CloudShell IP 등 불필요한 과거 규칙은 바로 제거합니다.
3. **고정 IP 및 영구 저장소**: 재시작마다 바뀌는 공인 IP가 문제가 되면 탄력적 IP(EIP)를 검토하고, 사라지면 안 되는 데이터는 `/tmp` 대신 EBS 영구 경로에 둡니다.
