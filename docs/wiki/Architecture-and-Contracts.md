# 아키텍처와 계약

## 프로세스 경계

~~~mermaid
flowchart LR
  H["도움 주는 Android"] <-->|"양방향 음성"| LK["LiveKit"]
  P["도움받는 Android"] <-->|"양방향 음성"| LK
  H <-->|"세션과 역할별 상태"| API["FastAPI 통합 백엔드"]
  P <-->|"관찰 요약, 판단 제안, 표시 확인"| API
  LK -->|"참여자 음성 트랙"| Voice["음성 수집 및 RTZR STT"]
  Voice -->|"확정 발화 이벤트"| API
  API -->|"후보 선택 요청"| Z["Zoro-1 결정 API"]
  Z -->|"후보 ID 및 확률"| API
  P -->|"화면 원본은 기기 내부"| Obs["관찰 → 게이트 → 알림 또는 오버레이"]
~~~

| 구성 | 책임과 진입점 |
| --- | --- |
| Android `android/app` | 동일 APK에서 가족 역할, 동의, 통화, 도움 UX 조립. `Assistance.kt`에서 투영, 관찰 요약, 로컬 표시 연결 |
| Android `contract / observer / overlay` | 공통 계약, 화면 감지와 전환 안정화, 안내 시점과 UI의 안전 검사 |
| Android `rtc / child` | 통화 연결과 음성 경로, 도움 주는 화면의 기능 경계 |
| `server/voice` | LiveKit 룸·토큰·웹훅, 참여자 트랙과 STT 턴 |
| `server/mvp.py` | `create_app()`가 음성·세션 라우터를 같은 FastAPI 앱으로 연결. 음성 서버 ID를 도움 세션에서 재사용 |
| `server/session` | `AssistedSessionHub`가 최신 접근 범위·화면·지시·목표 상태를 확인하고 B-05 실행과 결과 반영을 맡음 |
| `server/agent` | 유형별 후보를 좁히고 Zoro-1 응답을 검증해 안내·도착을 제안 |
| `server/ops / demo/fixtures` | 운영 점검, 비용 및 실모델 증거, 합성 시나리오와 회귀 시험 |

[통합 MVP 진입점](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/server/mvp.py) · [AssistedSessionHub](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/server/session/hyojason_session/api/assist.py) · [설계 원본](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/architecture.md)

## 공개 API 경계

| 메서드와 경로 | 작업 |
| --- | --- |
| `GET /healthz` | 서버 응답 확인 |
| `POST /v1/pairs/invite`, `/v1/pairs/claim`, `/v1/pairs/unpair` | 제한 시간 코드 발급·등록·연결 해제 |
| `GET /v1/consent`, `POST /v1/consent` | 두 사람의 현재 동의 및 변경, 분석 범위 갱신 |
| `POST /v1/calls`, `/v1/calls/{call_id}/accept`, `/v1/calls/{call_id}/end` | 호출·수락·종료 및 해당 통화 범위 검증 |
| `GET /v1/calls/current`, `POST /v1/calls/{call_id}/rtc-token` | 활성 통화 조회 및 역할을 검증한 RTC 토큰 |
| `GET /v1/help/current`, `WS /v1/events` | 도움 스냅샷 조회, 역할별 상태·제안·확인 이벤트 교환 |
| `POST /v1/livekit/webhook` | LiveKit에서 전달된 룸·참가자 라이프사이클 |
| `/v1/dev/*` | 시험 모드 전용 합성 입력 주입과 출력 확인 |

인증과 세션 범위를 맞춘 다음 데이터를 보낸다. API의 성공은 요청의 수락을 뜻한다. 기기 표시는 해당 기기의 같은 `decision_id` 보고와 최종 화면 확인으로 검사한다. [Wire 계약](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/contracts.md) · [음성 API](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/server/voice/hyojason_voice/app.py) · [세션 API](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/server/session/hyojason_session/api/app.py)

## 이벤트, 식별자, 최신성 검사

- `pair_id`는 연결, `call_id`는 통화, `help_id`는 도움 범위다. 재연결 때 같은 도움을 이어갈 수 있으므로 연결·통화·도움의 수명을 각각 확인한다.
- `trace_id`는 여러 노드 호출을 한 인과 사슬로 묶는다. 통합 과정에서 음성 서버의 값을 도움 세션이 재사용한다. `run_id`는 노드의 한 번 실행이다. `event_id`는 중복 처리를 막고 `event_seq`는 이벤트 순서를 추적한다.
- Basis 필수 키 11개는 `pair_id`, `call_id`, `help_id`, `event_seq`, `consent_revision`, `goal_revision`, `mode_revision`, `instruction_revision`, `projection_epoch`, `screen_revision`, `utterance_seq`다. 생성 전이거나 적용 대상 밖이면 계약에 따라 `null`을 넣는다.
- 입력을 받는 순간 Basis를 고정하고, 모델 응답을 적용하기 직전과 Android에서 실제 표시하기 직전에 유효한 키를 다시 비교한다. 기기는 자체 레이아웃·캡처 신선도·조작 중 여부도 판단한다.
- 서버에는 `screen_kind`, `target_ids`, `evidence_codes` 같은 요약을 보낸다. 모델은 후보 이름 중 하나를 고른다. 픽셀 위치는 Android에서 다시 찾는다.
- 렌더 ACK는 `guide.shown`과 원래 `decision_id`를 연결한다. 보류·제거도 진단으로 남긴다. 보호자 카드는 현재 목적과 자기 역할에 허용된 요약만 읽는다.
- 동의 철회나 종료 시 이후 결과를 적용하지 않고 표시를 정리한다. 새 도움에서 이전 이력·근거를 그대로 가져오지 않는다.

~~~mermaid
sequenceDiagram
  participant H as 도움 주는 기기
  participant S as 세션 백엔드
  participant M as Zoro-1
  participant P as 도움받는 기기
  H->>S: LiveKit 및 STT를 통한 확정 발화
  S->>P: instruction.accepted
  P->>P: 최신 지시 적용, 로컬 t0 시작
  P->>S: screen 및 관찰 근거 요약
  S->>M: Basis와 허용 후보를 포함한 판단 요청
  M-->>S: 후보 ID 및 확률
  S->>S: 현재 Basis를 비교해 결과 반영
  S-->>P: 동일 도움 범위의 판단과 decision_id
  P->>P: 3초, 올바른 조작, 최신 화면, 권한 검사
  P-->>S: guide.shown 또는 suppressed
  S-->>H: 역할에 허용된 요약만 갱신
~~~

## NodeResult와 실패 분류

| 실행 상태 | 업무 결과와 데이터 | 호출자가 할 일 |
| --- | --- | --- |
| `success` | `outcome`과 계약상 데이터. 정상 안내뿐 아니라 대기·후보 없음·차단을 포함 | outcome별로 적용하거나 현재 상태 유지 |
| `partial` | 확보된 데이터만, 실패 단계와 탐색 범위를 Diagnostic으로 명시 | 검증된 범위만 사용. 근거가 불완전한 복구 경로는 제안하지 않음 |
| `error` | `outcome=null`, `data=null`, terminal error의 code·step·retryable | 부수 효과 차단. 새 유효 이벤트에서 조건 재검사 |

| 상황 | 발생 조건 | 처리 원칙 |
| --- | --- | --- |
| `NO_CANDIDATES` | 필요한 탐색이 완료됐고 유효 후보가 0개 | 정상 빈 결과. 현재 상태에서 보류 |
| `SEARCH_INCOMPLETE` | 화면 요약이나 방문 경로 일부를 검증할 수 없음 | coverage를 남기고 확인된 후보만 검토 |
| `LOW_CONFIDENCE` | 후보는 있으나 모델 점수 또는 결정 여유가 충분하지 않음 | 위치나 목표를 추측해 게시하지 않음 |
| `STALE_BASIS` | 응답 시점에 관련 revision 또는 scope가 바뀜 | 해당 시도를 폐기. 새 유효 입력에서 새 run |
| `CAPTURE_GAP` / `PROTECTED_SCREEN` | 프레임 공백·비신선 상태 또는 보호되는 대상 | 오래된 표시를 제거. Settings의 고정 알림은 별도 엄격한 분기에서 판단 |
| `TIMEOUT` / `DEPENDENCY_UNAVAILABLE` | STT·모델·전송의 응답 지연 또는 불가 | 통화 범위와 실제 장애를 구분하고 안내는 보류 |
| `NO_CONSENT` / `UNAUTHORIZED` | 동의 철회·권한·대상 역할 불일치 | 요청과 표시에 효력을 주지 않음 |
| `DUPLICATE` / `ALREADY_ENDED` | 재전송 또는 종료된 도움에 대한 요청 | 기존 결과를 존중하며 표시와 종료를 한 번만 처리 |

Diagnostic은 `trace_id`·`run_id`·`node_id`·`source`·`basis`·`input_refs`·`duration_ms`·`steps`·`terminal_error`로 추적한다. 서로 다른 프로세스의 단조 시각을 빼서 지연을 계산하지 않는다. 실행 전에 조건이 안 맞으면 상위 단계가 `skipped`로 기록한다. 실행한 뒤 판단 보류가 나온 경우 해당 노드의 정상 업무 결과를 보존한다. [공통 결과 계약](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/node-result-contract.md)
