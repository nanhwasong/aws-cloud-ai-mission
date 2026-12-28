# 클라우드 자원 점검 및 정리 체크리스트 (`docs/cleanup-checklist.md`)

> 실습 리전: **아시아 태평양(서울) `ap-northeast-2`** · 계정 `687406016448` · IAM 사용자 `NANA`
> 보너스 과제로 바뀐 공인 IPv4 주소는 지침에 따라 재시작 이후 값(`13.209.97.106`)을 표에 기재했습니다.

---

## 1. 생성 자원 및 정리 점검 표

| 자원 | 식별자 | 생성 시각 (UTC) | 과금 시작 시점 | 정리 후 조회 결과 |
| --- | --- | --- | --- | --- |
| **EC2 인스턴스** | `i-0286b8b95cc9a7857` | `2026-12-24T05:40:22Z` (`RunInstances`) | 실행(`running`) 상태부터 시간/초당 과금 (`t3.micro` 프리 티어 월 750시간 한도 내 무료, Unlimited 모드 기준선 초과 CPU 크레딧 별도 과금 가능) | `terminated` (종료됨) |
| **키페어** | `nana-practice-key-v2` (`key-0437365dcc2bbc164`) | `2026-12-24T05:36Z` | 무료 (과금 없음) | 0건 (삭제 완료, CloudShell `.pem` 삭제) |
| **EBS 볼륨** | `vol-0490a628a61139ae1` (10GiB `gp3`) | 해당 없음 (EC2 생성 시 자동 연결) | 볼륨 생성·할당 시점부터 GiB-월 단위 과금 (인스턴스를 중지해도 계속 과금, 프리 티어 30GiB 한도 내 무료) | 0건 (EC2 종료 시 자동 삭제 확인) |
| **보안 그룹** | `sg-091fb6bc9a09e91d6` (`nana-practice-sg-v2`) | 해당 없음 | 무료 (과금 없음) | 삭제 완료 (`default` `sg-0308a697e13da2fce`만 잔존) |
| **공인 IPv4 주소** | `13.209.97.106` *(보너스 재시작 후 값; 중지 전 `13.209.43.29`)* | 해당 없음 | 공인 IPv4 할당 시 시간당 `$0.005` 과금 (AWS 프리 티어 EC2 월 750시간 동안 공인 IPv4 무료 포함, 초과 시 과금) | `None` (인스턴스 종료로 반환됨) |

---

## 2. 삭제 및 재조회 출력 원문

```text
~ $ aws ec2 terminate-instances --instance-ids i-0286b8b95cc9a7857 --region ap-northeast-2
{
    "TerminatingInstances": [
        {
            "InstanceId": "i-0286b8b95cc9a7857",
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
~ $ aws ec2 wait instance-terminated --instance-ids i-0286b8b95cc9a7857 --region ap-northeast-2

~ $ aws ec2 delete-key-pair --key-name nana-practice-key-v2 --region ap-northeast-2
{
    "Return": true,
    "KeyPairId": "key-0437365dcc2bbc164"
}
~ $ rm -f ~/.ssh/nana-practice-key-v2.pem
~ $ aws ec2 delete-security-group --group-id sg-091fb6bc9a09e91d6 --region ap-northeast-2
{
    "Return": true,
    "GroupId": "sg-091fb6bc9a09e91d6"
}
~ $ echo "=== CHECK AFTER DELETE ==="
=== CHECK AFTER DELETE ===
~ $ aws ec2 describe-instances --instance-ids i-0286b8b95cc9a7857 --region ap-northeast-2 --query 'Reservations[].Instances[].{Id:InstanceId,State:State.Name,PublicIp:PublicIpAddress}' --output text
i-0286b8b95cc9a7857     None    terminated
~ $ aws ec2 describe-volumes --filters Name=volume-id,Values=vol-0490a628a61139ae1 --region ap-northeast-2 --query 'Volumes[].VolumeId' --output text
~ $ aws ec2 describe-key-pairs --region ap-northeast-2 --query 'KeyPairs[].KeyName' --output text
~ $ aws ec2 describe-security-groups --region ap-northeast-2 --query 'SecurityGroups[].{Id:GroupId,Name:GroupName}' --output text
sg-0308a697e13da2fce    default
```

- EC2 인스턴스: `terminated` (종료된 인스턴스는 목록에 잠시 남아 있으므로 상태 값으로 확인)
- EBS 볼륨: 출력 없음 (0건)
- 키페어: 출력 없음 (0건, 로컬 `.pem` 파일 삭제 완료)
- 보안 그룹: 기본 보안 그룹 `default`(`sg-0308a697e13da2fce`)만 남고 실습용 `sg-091fb6bc9a09e91d6`은 삭제됨
- 교육장 API 콘솔 키: `aws-ec2-v2-test`(OpenAI 호환, 마지막 사용 `2026-12-28 11:12:35 KST`) **폐기됨** 처리 완료 (이전 키 `NANA`도 **폐기됨**, 활성 키 0개)

---

## 3. CloudTrail 이벤트 기록 (`i-0286b8b95cc9a7857`)

### 조회 결과 요약 (4건: 생성·중지·재시작·종료)

```text
~ $ aws cloudtrail lookup-events --lookup-attributes AttributeKey=ResourceName,AttributeValue=i-0286b8b95cc9a7857 --region ap-northeast-2 --query 'Events[].{Time:EventTime,Name:EventName,User:Username,EventId:EventId}' --output json
[
    {
        "Time": "2026-12-28T02:28:37+00:00",
        "Name": "TerminateInstances",
        "User": "NANA",
        "EventId": "a271b23f-5fa5-4916-a0ba-b8ade9dc192f"
    },
    {
        "Time": "2026-12-28T02:23:13+00:00",
        "Name": "StartInstances",
        "User": "NANA",
        "EventId": "4c98a6db-47e2-4dff-9269-5588601f2cf9"
    },
    {
        "Time": "2026-12-28T02:22:56+00:00",
        "Name": "StopInstances",
        "User": "NANA",
        "EventId": "0d15140e-b1b0-40fd-8021-e47c8b0fb281"
    },
    {
        "Time": "2026-12-24T05:40:22+00:00",
        "Name": "RunInstances",
        "User": "NANA",
        "EventId": "5d630658-8b53-4106-8a31-5c9cc6373afd"
    }
]
```

### `StartInstances` · `StopInstances` CloudTrail JSON 원문 (발췌)

```json
{
    "EventId": "4c98a6db-47e2-4dff-9269-5588601f2cf9",
    "EventName": "StartInstances",
    "EventTime": "2026-12-28T02:23:13+00:00",
    "Username": "NANA",
    "ResourceName": "i-0286b8b95cc9a7857"
}
{
    "EventId": "0d15140e-b1b0-40fd-8021-e47c8b0fb281",
    "EventName": "StopInstances",
    "EventTime": "2026-12-28T02:22:56+00:00",
    "Username": "NANA",
    "ResourceName": "i-0286b8b95cc9a7857"
}
```
