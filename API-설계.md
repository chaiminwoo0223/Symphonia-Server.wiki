모든 경로는 `/api/v1`로 시작합니다. 상세 명세는 local과 dev의 Swagger UI에서 확인하고, prod에서는 명세를 만들지 않습니다.

## 인증 방식

| 방식 | 전달 | 쓰는 곳 |
|---|---|---|
| 회원 | `Authorization: Bearer <액세스 토큰>` | 회원, 모임장 기능 |
| 참여 | `X-Join-Token` 헤더 | 참여 화면, 참여, 철회, 정정, 링크 복구 |
| 개인 링크 | `X-Link-Token` 헤더 | 분담금, 수금 화면, 모임 페어링 피드백 |
| 없음 | | 약관 버전 조회, 가입, 로그인, 재발급, 맛집 조회 |
| 선택 | `Authorization` 헤더(로그인한 상태일 때) | 로그아웃, 페어링 추천 |

- 로그아웃과 페어링 추천은 액세스 토큰 없이도 호출할 수 있습니다. 토큰을 보내야 로그아웃은 그 토큰을 블랙리스트에 올리고, 추천은 회원이 싫어요를 남긴 조합을 뺍니다.
- 토큰은 경로에 넣지 않습니다. 접근 로그, 프록시, 모니터링 도구에 남기 때문입니다.
- 참여, 철회, 정정, 링크 복구는 참여 토큰과 함께 본문에 구글 ID 토큰도 담아야 합니다.
- 로그아웃 요청에 `deviceToken`을 담으면 그 기기에는 더 이상 [알림](알림)을 보내지 않습니다.

## 응답 형식

본문이 있는 응답은 `StandardResponse`로 감쌉니다. 204 응답에는 본문이 없습니다.

```json
{ "ok": true, "status": 200, "data": {} }
```

실패하면 `data`에 에러 코드와 메시지가 담기고, 입력 검증 실패는 필드별 `violations`를 담습니다.

## 에러 코드

| 상태 | 의미 | 예 |
|---|---|---|
| 400 | 보낸 값이나 시점이 규칙에 어긋남 | `INVALID_PHONE_NUMBER`, `CONSENT_REQUIRED` |
| 401 | 인증 필요 | `UNAUTHENTICATED`는 재발급, `REFRESH_TOKEN_NOT_FOUND`는 재로그인 |
| 403 | 권한 없음 | `NOT_GATHERING_HOST` |
| 404 | 대상 없음 | `GATHERING_NOT_FOUND`, `LINK_TOKEN_NOT_FOUND` |
| 409 | 현재 상태와 충돌 | `UNPAID_SHARE_CONFLICT`, `SETTLEMENT_SHARES_SENT` |
| 503 | 잠시 뒤 재시도 | `TOKEN_STORE_UNAVAILABLE`, `PESSIMISTIC_LOCKING_FAILURE` |

- 예외는 공통 베이스 `BusinessException`을 상속하고, HTTP 상태는 `ErrorCode`로만 정합니다.
- 에러 코드 이름은 클라이언트와의 계약입니다. 이름을 바꾸면 PR에 이전 이름과 새 이름을 함께 적습니다.

## 재시도에 안전한 요청

모바일 네트워크가 흔들리는 술자리에서는 같은 요청이 여러 번 갈 수 있습니다.

| 요청 | 처리 |
|---|---|
| 모임 열기, 정산 건 기록 | 클라이언트가 만든 `clientRequestId`로 중복 생성을 막음 |
| 차수 추가 | 같은 번호가 있으면 기존 차수를 반환 |
| 보냈어요, 확인 완료, 미입금 되돌리기, 취소, 기록 기간 연장 | 이미 그 상태면 성공으로 반환 |
| 로그아웃, 모임 삭제 | 이미 처리됐어도 성공 |
| 기기 토큰 등록 | 같은 토큰은 하나만 남고 마지막에 등록한 회원의 것이 됨 |

## 엔드포인트

| 영역 | 메서드와 경로 | 기능 |
|---|---|---|
| 인증 | `POST /auth/signup`, `/auth/login`, `/auth/refresh`, `/auth/logout` | 가입, 로그인, 재발급, 로그아웃 |
| 회원 | `GET /members/consent` | 가입 약관 버전 조회 |
| 회원 | `GET`, `PATCH`, `DELETE /members/me` | 조회, 수정, 탈퇴 |
| 회원 | `GET /members/me/withdrawal-check` | 탈퇴 전 확인 |
| 추천 | `GET /pairings/recommendations` | 페어링 추천 |
| 피드백 | `GET`, `POST /pairings/feedback` | 내 피드백 조회와 기록 |
| 맛집 | `GET /places/recommendations` | 맛집 조회 |
| 알림 | `PUT /device-tokens` | 기기 토큰 등록 |
| 모임장 | `POST`, `GET /gatherings` | 모임 열기, 내 모임 목록 |
| 모임장 | `PATCH`, `DELETE /gatherings/{gatheringId}` | 이름 수정, 삭제 |
| 모임장 | `POST /gatherings/{gatheringId}/join-token` | 참여 토큰 재발급 |
| 모임장 | `PUT /gatherings/{gatheringId}/pairing` | 모임 페어링 선택 |
| 모임장 | `PUT /gatherings/{gatheringId}/recording-extension` | 기록 기간 연장 |
| 모임장 | `POST /gatherings/{gatheringId}/rounds` | 차수 추가 |
| 모임장 | `GET /gatherings/{gatheringId}/settlements/form` | 기록 화면 |
| 모임장 | `POST /gatherings/{gatheringId}/settlements` | 정산 건 기록 |
| 모임장 | `PUT .../settlements/{settlementId}`, `POST .../{settlementId}/cancel` | 수정, 취소 |
| 모임장 | `GET`, `POST /gatherings/{gatheringId}/participants` | 참여자 목록, 모임장 참여 |
| 모임장 | `DELETE .../participants/{participantId}`, `POST .../{participantId}/link-token` | 제거, 개인 링크 재발급 |
| 참여 | `GET /gatherings/preview` | 참여 화면 |
| 참여 | `POST /participants`, `/participants/withdrawal`, `/participants/link-token` | 참여, 철회, 링크 복구 |
| 참여 | `PUT /participants/profile` | 이름과 휴대폰 정정 |
| 분담금 | `GET /shares`, `POST /shares/sent` | 분담금 조회, 보냈어요 |
| 결제자 | `GET /settlements` | 수금 화면 |
| 결제자 | `POST /settlements/{settlementId}/shares/{participantId}/confirm`, `/unpaid` | 확인 완료, 되돌리기 |
| 피드백 | `GET /participants/pairing`, `POST /participants/pairing/feedback` | 모임 페어링 조회, 익명 피드백 |

근거: [error-handling.md](https://github.com/chaiminwoo0223/Symphonia-Server/blob/develop/docs/decisions/error-handling.md)
