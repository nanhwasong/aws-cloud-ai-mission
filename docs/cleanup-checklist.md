# 클라우드 자원 점검 및 정리 체크리스트 (`docs/cleanup-checklist.md`)

- **AWS 계정 ID**: `687406016448`
- **실습 IAM 사용자**: `NANA` (`arn:aws:iam::687406016448:user/NANA`)
- **리전**: 아시아 태평양(서울) `ap-northeast-2`
- **점검 및 정리 일시**: 2026-12-23 14:22~14:24 KST (UTC `05:22:23~05:24:24Z`)

---

## 1. 자원 점검 체크리스트

| 자원 | 식별자 | 생성 시각 (UTC / KST) | 과금 시작 시점 | 정리 후 조회 결과 |
| --- | --- | --- | --- | --- |
| EC2 인스턴스 | `i-031158a7f060032ee` | `2026-12-23T05:04:15+00:00` (14:04:15 KST) *(재시작 LaunchTime: `05:08:26+00:00`)* | 인스턴스가 `running` 상태가 되어 실행되는 시점부터 초/시간 단위 과금 시작 (`stopped` 시 컴퓨팅 요금 중지, `t3.micro`는 기본 `unlimited` CPU 크레딧 모드라 기준선 초과 시 추가 과금 가능) | **`terminated`** (`Code: 48`, `StateTransitionReason: User initiated (2026-12-23 05:22:26 GMT)`, 리전 전체 조회 시 이 종료 인스턴스 1건만 표시) |
| 키페어 | `nana-practice-key` (`key-0a2e04653a970ef1a`) | `2026-12-23T05:04:04.383000+00:00` (14:04:04 KST) | 무료 (과금 없음) | **`{"KeyPairs": []}`** (0건) 및 CloudShell `~/.ssh/nana-practice-key.pem` 삭제 확인 |
| EBS 볼륨 | `vol-0b6cc7f146f78b12c` (10 GiB, `gp3`) | `2026-12-23T05:04:16.594000+00:00` (14:04:16 KST) | 볼륨이 생성·프로비저닝된 시점부터 용량(GiB/월) 기준 과금 시작 (**EC2를 중지해도 EBS 볼륨 요금은 계속 발생**) | **`InvalidVolume.NotFound`** (`DeleteOnTermination: true`로 자동 삭제됨) / 전체 조회 **`{"Volumes": []}`** (0건) |
| 보안 그룹 | `sg-0297738baca9a5b29` (`nana-practice-sg`) | 해당 없음 (AWS EC2 `describe-security-groups` 응답에 생성 시각 필드 미제공) | 무료 (과금 없음) | 삭제 성공 (`"Return": true`) / 재조회 시 기본 보안 그룹 **`default` (`sg-0308a697e13da2fce`)** 1건만 남음 |
| 공인 IPv4 주소 | `3.34.199.180` *(보너스 과제 재시작 후 새로 할당된 주소; 최초 주소 `43.201.98.196`)* | 해당 없음 (동적 할당 주소로 별도 생성 시각 필드 없음) | 인스턴스에 연결되어 사용 중인 동안 시간당 과금 시작 (2024년 2월 이후 AWS 공인 IPv4 유료 정책; 무료 티어/크레딧 범위 확인 필요) | 인스턴스 **`terminated`** 전환 시 자동 해제 (`NetworkInterfaces: []`) |
| AI API 키 (환경변수) | `COURSE_API_KEY` *(교육장 API 콘솔 OpenAI 호환 가상 키, 값 비공개)* | 해당 없음 | 교육장 지급 토큰 차감 (초기 잔여 1,000,000 토큰, `gpt-5.4-mini` 0.5배수 → 49 토큰 사용) | 보안 일회성 금고(`secret_once`)에서 **`vault delete-secret COURSE_API_KEY`**로 즉시 영구 삭제 완료 *(참고: 사전 테스트용 `GEMINI_API_KEY`도 동일하게 영구 삭제 완료)* |

> ※ 참고: VPC(`vpc-0265f75f94cab8961`)와 기본 보안 그룹(`default`, `sg-0308a697e13da2fce`)은 계정 생성 시 기본 제공되는 자원이며 이번 실습에서 새로 생성한 자원이 아닙니다.

---

## 2. 정리 실행 및 재조회 출력 원문

### 2-1. EC2 인스턴스 종료 (`terminate-instances`)

```text
$ aws ec2 terminate-instances --instance-ids i-031158a7f060032ee
{
    "TerminatingInstances": [
        {
            "InstanceId": "i-031158a7f060032ee",
            "CurrentState": {
                "Code": 32,
                "Name": "shutting-down"
            },
            "PreviousState": {
                "Code": 16,
                "Name": "running"
            }
        }
    ]
}
(exit=0)

$ aws ec2 wait instance-terminated --instance-ids i-031158a7f060032ee
(wait exit=0)  finished at 2026-12-23T05:22:58Z UTC

$ aws ec2 describe-instances --instance-ids i-031158a7f060032ee --query 'Reservations[0].Instances[0].[InstanceId,State.Name,StateTransitionReason]' --output text
i-031158a7f060032ee	terminated	User initiated (2026-12-23 05:22:26 GMT)
```

### 2-2. EBS 볼륨 삭제 확인

```text
$ aws ec2 describe-volumes --volume-ids vol-0b6cc7f146f78b12c --output json

aws: [ERROR]: An error occurred (InvalidVolume.NotFound) when calling the DescribeVolumes operation: The volume 'vol-0b6cc7f146f78b12c' does not exist.
(exit=254)

$ aws ec2 describe-volumes --output json
{
    "Volumes": []
}
(exit=0)
```

### 2-3. 키페어 및 로컬 `.pem` 파일 삭제 확인

```text
$ aws ec2 delete-key-pair --key-name nana-practice-key
{
    "Return": true,
    "KeyPairId": "key-0a2e04653a970ef1a"
}
(exit=0)

$ rm -f ~/.ssh/nana-practice-key.pem
(exit=0)

$ ls -la ~/.ssh/
total 16
drwxr-xr-x.  2 cloudshell-user cloudshell-user 4096 Dec 23 05:23 .
drwxrwxrwx. 10 cloudshell-user cloudshell-user 4096 Dec 23 05:22 ..
-rw-------.  1 cloudshell-user cloudshell-user  931 Dec 23 05:08 known_hosts
-rw-r--r--.  1 cloudshell-user cloudshell-user   95 Dec 23 05:06 known_hosts.old

$ aws ec2 describe-key-pairs --output json
{
    "KeyPairs": []
}
(exit=0)
```

### 2-4. 보안 그룹 삭제 및 전체 재조회 확인

```text
$ aws ec2 delete-security-group --group-id sg-0297738baca9a5b29
{
    "Return": true,
    "GroupId": "sg-0297738baca9a5b29"
}
(exit=0)

$ aws ec2 describe-instances --query 'Reservations[].Instances[].[InstanceId,State.Name,InstanceType]' --output text
i-031158a7f060032ee	terminated	t3.micro

$ aws ec2 describe-security-groups --query 'SecurityGroups[].[GroupId,GroupName,VpcId]' --output text
sg-0308a697e13da2fce	default	vpc-0265f75f94cab8961
```

---

## 3. CloudTrail 이벤트 기록 (인스턴스 생성 및 종료 검증)

`ap-northeast-2` 리전에서 `i-031158a7f060032ee` 리소스 기준 `lookup-events` 조회 결과 **4건**이 모두 확인되었습니다 (필수 `RunInstances`, `TerminateInstances` + 보너스 `StopInstances`, `StartInstances`).

| EventTime (UTC) | EventTime (KST) | EventName | Username | Instance ID | EventId |
| --- | --- | --- | --- | --- | --- |
| `2026-12-23T05:04:15+00:00` | 2026-12-23 14:04:15 | **`RunInstances`** | `NANA` | `i-031158a7f060032ee` | `ef085124-bda6-4b74-a4e9-e2b7392ab3fc` |
| `2026-12-23T05:07:51+00:00` | 2026-12-23 14:07:51 | `StopInstances` | `NANA` | `i-031158a7f060032ee` | `314ea115-5d64-425f-ac00-8a4379c52328` |
| `2026-12-23T05:08:26+00:00` | 2026-12-23 14:08:26 | `StartInstances` | `NANA` | `i-031158a7f060032ee` | `87e5ea5c-ca80-44e2-b7a0-600d81bca5c0` |
| `2026-12-23T05:22:26+00:00` | 2026-12-23 14:22:26 | **`TerminateInstances`** | `NANA` | `i-031158a7f060032ee` | `95d95fe9-92b2-4cb0-bf63-710d3a016408` |

```text
$ aws cloudtrail lookup-events --lookup-attributes AttributeKey=ResourceName,AttributeValue=i-031158a7f060032ee --region ap-northeast-2 --output json
- RunInstances:
    EventId: 05:04:15Z / ef085124-bda6-4b74-a4e9-e2b7392ab3fc
    userIdentity: IAMUser / arn:aws:iam::687406016448:user/NANA
    awsRegion: ap-northeast-2
    sourceIPAddress: 43.201.254.132
    requestId: 4790d4b9-aed0-4c4f-9da5-cb3a1fb98996

- TerminateInstances:
    EventId: 05:22:26Z / 95d95fe9-92b2-4cb0-bf63-710d3a016408
    userIdentity: IAMUser / arn:aws:iam::687406016448:user/NANA
    awsRegion: ap-northeast-2
    sourceIPAddress: 43.201.254.132
    requestId: eb39f88c-8949-499d-95fd-170bae762e16
    previousState: running (16) -> currentState: shutting-down (32)
```
