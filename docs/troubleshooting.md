# 오류 및 조치 기록 (`docs/troubleshooting.md`)

실습 중 실제로 마주친 오류 메시지와 경고를 원문 그대로 옮겨 적고, 원인 분석과 수행한 조치를 짝지어 기록했습니다.

---

## 1. Gemini API 호출 시 `400 API_KEY_INVALID`

- **발생 시점**: AI API 첫 번째 호출 테스트
- **원인**: 보안 카드에 잘못 잘린 26자리 문자열이 입력됨 (정상 Google AI Studio 키는 전체 문자열이 필요).
- **오류 메시지 원문**:

```json
MODEL=gemini-2.5-flash HTTP_ERROR=400
{
  "error": {
    "code": 400,
    "message": "API key not valid. Please pass a valid API key.",
    "status": "INVALID_ARGUMENT",
    "details": [
      {
        "@type": "type.googleapis.com/google.rpc.ErrorInfo",
        "reason": "API_KEY_INVALID",
        "domain": "googleapis.com",
        "metadata": {
          "service": "generativelanguage.googleapis.com"
        }
      },
      {
        "@type": "type.googleapis.com/google.rpc.LocalizedMessage",
        "locale": "en-US",
        "message": "API key not valid. Please pass a valid API key."
      }
    ]
  }
}
```

- **조치**: `vault delete-secret GEMINI_API_KEY`로 잘못 저장된 일회성 키를 즉시 삭제한 뒤, Google AI Studio에서 복사 버튼으로 전체 키(53자)를 다시 입력받아 재시도하여 인증을 통과함.

---

## 2. Gemini API 호출 시 `404 NOT_FOUND` (구버전 모델 종료 안내)

- **발생 시점**: 유효한 API 키 입력 후 `gemini-2.5-flash`, `gemini-2.0-flash`, `gemini-2.5-flash-lite` 호출
- **원인**: 신규 사용자 기준으로 구버전 모델이 비활성화되어 대체 모델(`gemini-3.5-flash-lite`, `gemini-3.8-flash`) 사용이 요구됨.
- **오류 메시지 원문**:

```json
MODEL=gemini-2.5-flash HTTP_ERROR=404
{
  "error": {
    "code": 404,
    "message": "This model models/gemini-2.5-flash is no longer available to new users. Please update your code to use models/gemini-3.5-flash-lite for the latest features and improvements. We recommend you to use the Interactions API (https://aistudio.google.com/docs/get-started).",
    "status": "NOT_FOUND"
  }
}
```

- **조치**: 오류 메시지가 안내한 **`gemini-3.5-flash-lite`** 모델로 엔드포인트를 변경해 재호출했고, **`HTTP 200 OK`** (`totalTokenCount: 36`) 정상 응답을 확인함.

---

## 3. AWS CloudShell에서 키페어 사전 조회 시 `InvalidKeyPair.NotFound`

- **발생 시점**: 키페어 생성 전 중복 확인 (`aws ec2 describe-key-pairs --key-names nana-practice-key`)
- **원인**: 아직 `nana-practice-key`를 만들기 전이라 AWS가 존재하지 않는다는 정상 오류를 반환함.
- **오류 메시지 원문**:

```text
aws: [ERROR]: An error occurred (InvalidKeyPair.NotFound) when calling the DescribeKeyPairs operation: The key pair 'nana-practice-key' does not exist
(exit=254)
```

- **조치**: 기존 중복 키페어가 없음을 확인한 뒤 `aws ec2 create-key-pair`로 새 키페어 `nana-practice-key` (`key-0a2e04653a970ef1a`)를 1개만 생성함.

---

## 4. `aws configure get region` 빈 값 반환

- **발생 시점**: Step 1 리전 확인
- **원인**: AWS CloudShell은 기본 `~/.aws/config` 파일 대신 환경변수 `$AWS_REGION`으로 현재 리전을 관리함.
- **오류/출력 원문**:

```text
$ aws configure get region

$ echo $AWS_REGION
ap-northeast-2
```

- **조치**: `$AWS_REGION` 및 콘솔 상단 리전 선택기(`아시아 태평양 (서울)`)가 `ap-northeast-2`임을 확인하고, 이후 모든 명령을 서울 리전 기준으로 실행(CloudTrail 조회 시 `--region ap-northeast-2` 명시).

---

## 5. `describe-instances` 응답에 `CreditSpecification` 미표시

- **발생 시점**: Step 2 `t3.micro` CPU 크레딧 모드(`unlimited`/`standard`) 확인
- **원인**: 기본 `describe-instances` JSON 응답에서 `CreditSpecification` 항목이 생략(`null`)됨.
- **조치**: 전용 API **`aws ec2 describe-instance-credit-specifications --instance-ids i-031158a7f060032ee`**를 호출하여 **`"CpuCredits": "unlimited"`**를 정확히 확인함.

---

## 6. 정리 후 EBS 볼륨 단건 조회 시 `InvalidVolume.NotFound`

- **발생 시점**: EC2 종료(`terminated`) 후 `vol-0b6cc7f146f78b12c` 잔존 여부 검증
- **원인**: 인스턴스 생성 시 `DeleteOnTermination: true`로 설정되어 있어 종료와 동시에 볼륨이 자동 삭제됨.
- **오류 메시지 원문**:

```text
aws: [ERROR]: An error occurred (InvalidVolume.NotFound) when calling the DescribeVolumes operation: The volume 'vol-0b6cc7f146f78b12c' does not exist.
(exit=254)
```

- **조치**: 전체 목록 `aws ec2 describe-volumes --output json`을 추가 조회해 **`{"Volumes": []}`** (0건)임을 교차 검증함.

---

## 7. 기타 환경 특이사항 (비오류 경고)

- **원격 자동화 로그인 시 루트 MFA 패스키 제한**: 루트 계정에 기기 귀속 패스키가 등록되어 원격 브라우저에서 직접 로그인이 불가 → 미션 원칙대로 최소 권한 **IAM 사용자(`NANA`)**를 생성해 우회(보안상 더 올바른 방식).
- **Nginx 설치 중 `debconf` 경고**: 비대화형 SSH 셸에서 `Dialog`/`Readline` 프론트엔드를 찾지 못해 `Teletype`으로 대체된 경고(설치 `exit=0`, 서비스 `active` 정상).
- **CloudShell 유휴/화면 깨짐 1회**: 브라우저 새로고침으로 복구했으며, 홈 디렉터리 파일과 IAM 세션은 그대로 유지됨.
