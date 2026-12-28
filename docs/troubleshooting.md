# 오류 및 조치 기록 (`docs/troubleshooting.md`)

> 실습 중 실제로 발생한 오류 메시지 원문과, 원인을 좁혀 해결한 조치를 짝으로 기록한 문서입니다.

---

## 1. `read -s` 입력 중 스크립트 본문이 변수에 들어가 발생한 `UnicodeEncodeError`

- **상황**: `read -s`로 `COURSE_API_KEY`를 입력받을 때 여러 줄을 한 번에 붙여 넣어, 파이썬 코드 본문(970자, 한글 포함)이 `COURSE_API_KEY` 변수에 저장됨.
- **오류 메시지 원문**:

```text
KEY_LEN: 970 HAS_STAR: True STARTS_SK: False
UnicodeEncodeError: 'latin-1' codec can't encode character '\ud55c' in position 354: ordinal not in range(256)
```

- **조치**: `unset COURSE_API_KEY`로 변수를 비운 뒤, `read -s` 한 줄만 따로 실행하고 키 값만 단독으로 입력함.

---

## 2. CloudShell 터미널 붙여넣기 제어문자 혼입으로 인한 `HTTP 400 – Bad Request`

- **상황**: 키 값은 `sk-`로 시작하고 공백·비ASCII 문자도 없었으나, 제어문자(`CTRL: True`)가 섞여 서버가 요청 헤더를 거부함.
- **오류 메시지 원문**:

```text
HTTP_STATUS: 400
ERROR_BODY: <!doctype html><html lang="en"><head><title>HTTP Status 400 – Bad Request</title>...
```

- **진단 출력 원문 (키 값 미노출)**:

```text
LEN: 392 STRIP: 392 NON_ASCII: False CTRL: True SPACE: False STAR: False SK: True
```

- **조치**: 파이썬에서 ANSI 이스케이프와 제어문자를 제거(`re.sub` + 가시 ASCII 필터)한 뒤 재요청함.

---

## 3. 보이지 않는 입력(`read -s`)에서 키가 3회 중복 붙여넣기되어 발생한 `HTTP 401`

- **상황**: 제어문자 제거 후 길이를 확인하자 56자 키가 3회 연속(168자) 들어간 것이 확인됨.
- **오류 메시지 원문**:

```text
CLEAN_KEY_LEN: 168 STARTS_SK: True
HTTP_STATUS: 401
ERROR_BODY: {"error":{"message":"Authentication is required.","type":"authentication_error","code":"authentication_failed"}}
```

- **조치**: `clean[:56] == clean[56:112] == clean[112:168]`로 3회 동일 반복(`THREE_SAME: True`)을 확인하고 앞 56자만 추출해 재요청함.

---

## 4. 키 호환 방식 불일치로 인한 `HTTP 403 – permission_denied`

- **상황**: 인증은 통과했으나 새로 발급한 키의 호환 설정이 OpenAI 호환 API용이 아니어서 거부됨.
- **오류 메시지 원문**:

```text
CLEAN_LEN: 168 THREE_SAME: True
HTTP_STATUS: 403
ERROR_BODY: {"error":{"message":"This API key is not allowed for the OpenAI-compatible API. Use an OpenAI-compatible key.","type":"permission_error","code":"permission_denied"}}
```

- **조치**: 교육장 API 콘솔에서 해당 키의 호환 방식을 `OpenAI`로 수정·저장한 뒤 동일 요청을 다시 실행해 **`HTTP_STATUS: 200`** 응답을 받음.

---

## 5. CloudShell 세션 IP 변경으로 인한 SSH 접속 제한

- **상황**: 12월 24일(`52.78.214.117`)과 12월 28일(`3.36.14.136`) 사이에 CloudShell의 공인 IPv4가 바뀜.
- **조치**: 보안 그룹 `sg-091fb6bc9a09e91d6`에서 이전 IP(`52.78.214.117/32`)를 `revoke`하고, 현재 CloudShell IP(`3.36.14.136/32`)만 `authorize`해 최소 권한을 유지한 채 접속함.
