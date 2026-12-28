# 클라우드에 내 작업 공간 만들고 AI 붙여 보기 (AWS 서울 리전 실습)

> AWS 서울 리전(`ap-northeast-2`)에서 IAM 사용자 생성 → EC2 `t3.micro` 생성·보안 그룹 설정 → SSH 원격 접속·Nginx HTTP 200 확인 → **EC2 내부에서 교육장 API 콘솔(`gpt-5.4-mini`) 환경변수 호출** → 키 흔적 제거 확인 → 보너스(중지·재시작 비교) → 모든 자원 삭제·재조회 및 CloudTrail 검증까지 완료한 최종 보고서입니다.

## 📌 과제 항목별 요약 및 상세 문서 안내

> 각 표의 **상세 보기** 링크를 누르면 실제 명령어와 출력 원문이 기록된 문서로 이동합니다.

### 1) 미션에서 다루는 8가지

| 과제 원문 | 한눈에 이해 | 수행 내용 · 상세 |
| :--- | :--- | :--- |
| IAM 사용자 생성과 접근 권한 관리 | 알바 출입증 만들기 (마스터키 대신 실습용 계정 사용) | 루트에 패스키 MFA 설정 후 `NANA` IAM 사용자에 필수 정책 3개만 부여해 실습 · <a href="docs/run-log.md#1-실습용-iam-사용자-및-리전-확인" target="_blank" rel="noopener noreferrer">실행 기록</a> |
| 클라우드 인스턴스 생성과 키페어 접속 | 인터넷 컴퓨터 빌리고 열쇠로 들어가기 | 서울 리전 EC2 `i-0286b8b95cc9a7857`(`t3.micro`) 생성, `nana-practice-key-v2.pem` 권한 `-r--------` 확인 후 SSH 접속 · <a href="docs/run-log.md#2-키페어-권한-보안-그룹-ssh-22tcp-제한-및-ec2-원격-접속" target="_blank" rel="noopener noreferrer">실행 기록</a> |
| 보안 그룹으로 SSH 접근 범위 제한 | 내 자리에서만 문 열리게 잠그기 | `sg-091fb6bc9a09e91d6` SSH 22/tcp를 CloudShell IP(`/32`)로만 제한 (`52.78.214.117/32` → `3.36.14.136/32`) · <a href="docs/run-log.md#2-키페어-권한-보안-그룹-ssh-22tcp-제한-및-ec2-원격-접속" target="_blank" rel="noopener noreferrer">실행 기록</a> |
| 인스턴스 내부에서 웹 서버 응답 확인 | 빌린 컴퓨터 안에서 가게 문 열어 보기 | `nginx/1.24.0 (Ubuntu)` 실행 후 EC2 내부 `http://localhost`에서 `HTTP/1.1 200 OK` 확인 · <a href="docs/run-log.md#3-인스턴스-내부-웹-서버nginx-http-200-확인" target="_blank" rel="noopener noreferrer">실행 기록</a> |
| AI API 호출과 환경변수를 통한 키 관리 | 빌린 컴퓨터 안에서 AI 불러 보기 (키는 메모리에만 저장) | `read -s`로 `COURSE_API_KEY` 저장 후 EC2(`ip-172-31-46-95`)에서 `gpt-5.4-mini` 호출 `HTTP 200`(`42 tokens`), `unset`·흔적 `0` 확인 · <a href="docs/run-log.md#4-ec2-인스턴스-내부-ai-api-호출-및-환경변수-키-관리" target="_blank" rel="noopener noreferrer">실행 기록</a> |
| 클라우드 자원 정리와 비용 관리 | 요금 안 나가게 싹 반납하고 재확인하기 | EC2 `terminated` · EBS 0건 · 키페어 0건(`.pem` 삭제) · SG `default`만 잔존 · API 키 폐기 · <a href="docs/cleanup-checklist.md#1-생성-자원-및-정리-점검-표" target="_blank" rel="noopener noreferrer">정리 체크리스트</a> |
| CloudTrail 이벤트 기록으로 생성과 종료 확인 | CCTV 기록으로 시작·종료 시각 확인하기 | `RunInstances`·`StopInstances`·`StartInstances`·`TerminateInstances` 4건 모두 `NANA` 계정 기록 확인 · <a href="docs/cleanup-checklist.md#3-cloudtrail-이벤트-기록-i-0286b8b95cc9a7857" target="_blank" rel="noopener noreferrer">CloudTrail 기록</a> |
| 오류 메시지 분석과 조치 기록 | 에러 원문과 해결 방법을 짝지어 적기 | 실습 중 만난 `UnicodeEncodeError`, `400`, `401`, `403`, IP 변경 등 5건의 원문과 조치 정리 · <a href="docs/troubleshooting.md" target="_blank" rel="noopener noreferrer">오류·조치 기록</a> |

### 2) 최종 결과물 & 작성 규칙

| 과제 원문 | 한눈에 이해 | 수행 내용 · 상세 |
| :--- | :--- | :--- |
| `docs/cleanup-checklist.md` 자원·과금 시작 표 | 빌린 물건 영수증 & 반납표 | EC2·키페어·EBS·SG·공인 IPv4 5종 식별자·생성 시각·과금 시작 시점 정리 · <a href="docs/cleanup-checklist.md#1-생성-자원-및-정리-점검-표" target="_blank" rel="noopener noreferrer">정리 체크리스트</a> |
| 삭제 뒤 다시 조회해 정리 여부 확인 기록 | 진짜 다 치웠는지 재확인 도장 | `describe-*` 재조회 출력 원문 수록 · <a href="docs/cleanup-checklist.md#2-삭제-및-재조회-출력-원문" target="_blank" rel="noopener noreferrer">재조회 결과</a> |
| CloudTrail 생성·종료 이벤트 2건 | CCTV 출입 기록 2장 | 생성·종료 포함 총 4건의 EventId·시각·사용자 수록 · <a href="docs/cleanup-checklist.md#3-cloudtrail-이벤트-기록-i-0286b8b95cc9a7857" target="_blank" rel="noopener noreferrer">CloudTrail 기록</a> |
| `docs/run-log.md` IAM 계정 번호·ARN 확인 | 알바 출입증 인증 기록 | 계정 `687406016448`, `arn:aws:iam::687406016448:user/NANA` 기재 · <a href="docs/run-log.md#1-실습용-iam-사용자-및-리전-확인" target="_blank" rel="noopener noreferrer">실행 기록</a> |
| 인스턴스 ID·접속·키 권한·SG SSH 허용 출처 | 방 번호 + 열쇠 잠금 + 문지기 IP 기록 | `ls -l`, SG 갱신, SSH 접속 출력 원문 수록 · <a href="docs/run-log.md#2-키페어-권한-보안-그룹-ssh-22tcp-제한-및-ec2-원격-접속" target="_blank" rel="noopener noreferrer">실행 기록</a> |
| 키페어 이름과 보관 위치 (키 파일 제외) | 열쇠 이름표만 적고 진짜 열쇠는 제외 | 이름·ID·경로만 기재하고 `.pem` 본문 제외 · <a href="docs/run-log.md#2-키페어-권한-보안-그룹-ssh-22tcp-제한-및-ec2-원격-접속" target="_blank" rel="noopener noreferrer">실행 기록</a> |
| 웹 서버 실행 명령어 + HTTP 200 상태줄 | 가게 문 열고 영업 중(200) 받은 기록 | `HTTP/1.1 200 OK`, `Server: nginx/1.24.0 (Ubuntu)` 수록 · <a href="docs/run-log.md#3-인스턴스-내부-웹-서버nginx-http-200-확인" target="_blank" rel="noopener noreferrer">실행 기록</a> |
| AI API 요청·응답 원문 + 환경변수 기록 | AI 대화 원문 + 비밀키는 가린 기록 | `HTTP_STATUS: 200` JSON 원문 + `ENV_AFTER_UNSET=0` 수록 · <a href="docs/run-log.md#4-ec2-인스턴스-내부-ai-api-호출-및-환경변수-키-관리" target="_blank" rel="noopener noreferrer">실행 기록</a> |
| `docs/troubleshooting.md` 오류 원문·조치 | 에러 일기 | 실제 오류 5건 원문과 해결법 짝지어 수록 · <a href="docs/troubleshooting.md" target="_blank" rel="noopener noreferrer">오류·조치 기록</a> |
| `README.md` (선택) | 과제 표지·요약집 | 항목별 요약 표 4종과 각 문서 링크 연결 (현재 페이지) |
| 스크린샷 대신 출력 원문을 코드 블록에 기록 | 캡처 사진 말고 글자 그대로 복붙하기 | 모든 문서에 터미널 표준 출력 원문을 코드 블록으로 기재 |
| 자원 식별자 통일 (공인 IP만 새 값 반영) | 방 번호·이름 똑같이 맞추기 | 모든 문서 `i-0286b8b95cc9a7857` 통일, 체크리스트 IP는 재시작 후 `13.209.97.106` 반영 |
| API 키·비밀번호·키 파일 등 민감정보 제외 | 진짜 열쇠·비번은 GitHub에 절대 금지 | 저장소 내 `sk-` 키·비밀번호·`.pem`·실명 0건 검증 완료 |

### 3) 과제 목표 6가지

| 과제 원문 | 한눈에 이해 | 수행 내용 · 상세 |
| :--- | :--- | :--- |
| 루트 대신 IAM 사용자로 접근·리전 지정 | 마스터키 대신 알바 출입증으로 서울 지점 들어가기 | `NANA` IAM 계정 + 서울 리전(`ap-northeast-2`) 지정 확인 · <a href="docs/run-log.md#1-실습용-iam-사용자-및-리전-확인" target="_blank" rel="noopener noreferrer">실행 기록</a> |
| EC2 생성·키페어 접속·내부 명령어 실행 | 인터넷 컴퓨터 빌리고 열쇠로 들어가 일 시키기 | 키 권한 `-r--------` + SG `/32` 설정 후 SSH 접속 성공 · <a href="docs/run-log.md#2-키페어-권한-보안-그룹-ssh-22tcp-제한-및-ec2-원격-접속" target="_blank" rel="noopener noreferrer">실행 기록</a> |
| 인스턴스 내부 웹 서버 실행·응답 확인 | 빌린 컴퓨터 안에서 가게 문 열고 200 확인하기 | Nginx 실행 후 내부 `curl -I http://localhost` `200 OK` · <a href="docs/run-log.md#3-인스턴스-내부-웹-서버nginx-http-200-확인" target="_blank" rel="noopener noreferrer">실행 기록</a> |
| AI API 1회 호출 및 환경변수 키 관리 | 비밀번호 안 들키게 AI와 인사하고 대답 받기 | `read -s` → 메모리 `export` → `HTTP 200` → `unset` 및 흔적 `0` 확인 · <a href="docs/run-log.md#4-ec2-인스턴스-내부-ai-api-호출-및-환경변수-키-관리" target="_blank" rel="noopener noreferrer">실행 기록</a> |
| 자원 추적·정리·재확인 및 과금 시점 설명 | 다 반납했는지 확인하고 언제부터 돈 나가는지 알기 | 자원별 과금 시작 시점·공인 IPv4 `$0.005/hr` 정리 및 재조회 0건 확인 · <a href="docs/cleanup-checklist.md#1-생성-자원-및-정리-점검-표" target="_blank" rel="noopener noreferrer">정리 체크리스트</a> |
| 오류 메시지 원인 파악 및 조치와 짝지어 기록 | 에러 뜨면 원인 찾아 해결법까지 짝지어 적기 | `400`·`401`·`403` 등 실제 메시지 해석 → 수정 → 검증 기록 · <a href="docs/troubleshooting.md" target="_blank" rel="noopener noreferrer">오류·조치 기록</a> |

### 4) 보너스 과제 (중지 → 재시작 실험)

| 과제 원문 | 한눈에 이해 | 수행 내용 · 상세 |
| :--- | :--- | :--- |
| 요구사항 2의 인스턴스를 그대로 사용 | 새로 만들지 말고 아까 빌린 컴퓨터로 실험하기 | 동일 인스턴스 `i-0286b8b95cc9a7857`로 중지 → 재시작 수행 · <a href="docs/run-log.md#5-보너스-과제-인스턴스-중지--재시작-비교" target="_blank" rel="noopener noreferrer">보너스 기록</a> |
| 요구사항 5의 정리를 하기 전에 수행 | 반납(삭제)하기 전에 먼저 해 보기 | `TerminateInstances`(`02:28:37Z`) 전 `Stop`(`02:22:56Z`) → `Start`(`02:23:13Z`) 완료 · <a href="docs/cleanup-checklist.md#3-cloudtrail-이벤트-기록-i-0286b8b95cc9a7857" target="_blank" rel="noopener noreferrer">CloudTrail 기록</a> |
| 껐다가 다시 켜고 남은 것·사라진 것 확인 | 전원 OFF → ON 해 보고 살아남은 것·날아간 것 찾기 | `/tmp/temp_test.txt` 사라짐, `~/persist_test.txt`·Nginx·Private IP·EBS 유지 · <a href="docs/run-log.md#5-보너스-과제-인스턴스-중지--재시작-비교" target="_blank" rel="noopener noreferrer">보너스 기록</a> |
| 공인 IPv4 주소를 재시작 후 값으로 수정 | 바뀐 집 주소(공인 IP)를 반납표에 새로 적기 | `13.209.43.29` → `13.209.97.106`으로 체크리스트에 반영 · <a href="docs/cleanup-checklist.md#1-생성-자원-및-정리-점검-표" target="_blank" rel="noopener noreferrer">정리 체크리스트</a> |
| 비교 표 한 장을 `docs/run-log.md`에 추가 | 실험 결과 비교표를 실행 일기 맨 아래에 붙이기 | 7개 항목 전/후 비교표 수록 완료 · <a href="docs/run-log.md#남은-것-vs-사라진-것-비교표" target="_blank" rel="noopener noreferrer">비교표 보기</a> |
| 장기 운영 시 먼저 확인할 사항 작성 | 계속 켜 둘 때 확인할 체크 메모 남기기 | 과금·예산 알림, SG `/32` 최소 허용, EIP·영구 경로 3가지 정리 · <a href="docs/run-log.md#서버를-오래-켜-두게-될-때-먼저-확인할-것" target="_blank" rel="noopener noreferrer">체크 항목 보기</a> |

---

## 📁 저장소 구조

```text
.
├── docs/
│   ├── cleanup-checklist.md   # 자원 점검·정리 체크리스트 및 CloudTrail 이벤트 4건
│   ├── run-log.md             # IAM·EC2·Nginx·EC2 내부 AI API·보너스 실행 원문
│   └── troubleshooting.md     # 실제 발생 오류 메시지 원문 및 조치 기록
└── README.md                  # 항목별 요약 표 + 상세 문서 링크
```

> **보안 준수**: API 키, 비밀번호, `.pem` 키 파일 본문은 저장소 어디에도 포함하지 않았습니다.

---

## 🎯 핵심 실습 요약 (v2 최종 검증본 · 서울 `ap-northeast-2`)

| 항목 | 결과 |
| :--- | :--- |
| 계정 / IAM 사용자 | 계정 `687406016448` · `arn:aws:iam::687406016448:user/NANA` (루트 패스키 MFA 설정) |
| EC2 인스턴스 | `i-0286b8b95cc9a7857` (`t3.micro`, Ubuntu 24.04 LTS, EBS `vol-0490a628a61139ae1` 10GiB `gp3`) |
| 키페어 / 권한 | `nana-practice-key-v2` (`key-0437365dcc2bbc164`, `-r--------` 본인 읽기 전용) |
| 보안 그룹 (SSH 22/tcp) | `sg-091fb6bc9a09e91d6` — CloudShell IP(`/32`)만 허용 (`52.78.214.117/32` → `3.36.14.136/32` 갱신) |
| 웹 서버 (EC2 내부) | `nginx/1.24.0 (Ubuntu)` · `HTTP/1.1 200 OK` |
| AI API (EC2 내부 호출) | `https://copa.codyssey.kr/v1/chat/completions` · `gpt-5.4-mini` · `HTTP_STATUS: 200` (`total_tokens: 42`) |
| 키 흔적 점검 | `ENV_AFTER_UNSET=0` · `HISTORY_SK_COUNT=0` · `CALL_ONCE_SK_COUNT=0` · 콘솔 키 `aws-ec2-v2-test` 폐기됨 |
| 보너스 (중지 → 재시작) | 공인 IP `13.209.43.29` → `13.209.97.106` · `/tmp/temp_test.txt` 사라짐 · `~/persist_test.txt` 및 Nginx 유지 |
| 정리 후 재조회 | EC2 `terminated` · EBS 0건 · 키페어 0건 · SG `default`만 잔존 |
| CloudTrail 이벤트 | `RunInstances` · `StopInstances` · `StartInstances` · `TerminateInstances` 4건 모두 확인 |

---

## 🌱 프로젝트를 진행하며 배운 점

1. **권한 분리(IAM)의 중요성**: 루트 계정은 MFA로 잠가 두고 평소 실습·작업은 필요한 정책만 연결한 IAM 사용자로 수행해야 실수나 유출 피해를 줄일 수 있음을 체감했습니다.
2. **네트워크·비용 기본기**: CloudShell의 임시 IP는 세션마다 바뀔 수 있어 `/32`로 다시 제한해 접속했고, 인스턴스를 중지해도 EBS 볼륨 요금은 계속 발생하며 공인 IPv4 주소가 바뀐다는 점을 직접 확인했습니다.
3. **API 키 보안과 오류 읽기**: `400`(제어문자), `401`(키 중복 붙여넣기), `403`(호환 방식 불일치) 같은 실제 오류 원문을 읽어 원인을 좁히고, 환경변수(`read -s`)로 다룬 뒤 `unset`과 파일/기록 점검(`0`), 콘솔 키 폐기까지 마쳤습니다.
4. **감사 로그(CloudTrail) 검증**: 단순히 삭제만 하는 것이 아니라 리소스 재조회와 CloudTrail 이벤트 기록(`RunInstances`, `TerminateInstances`)까지 확인해야 비로소 클라우드 운영 사이클이 완성된다는 것을 배웠습니다.
