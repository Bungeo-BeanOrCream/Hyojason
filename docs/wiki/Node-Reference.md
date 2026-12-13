# 노드 참조

Big Node는 책임이 이어지는 기술 경계다. 팀원 수와 노드 수는 독립적이다. Small Node는 독립적으로 입력·결과·실패를 검증할 수 있는 호출 단위다. 아래의 검증은 대표적인 재현 항목이다. 노드별 입력 타입, 상세 기대 상태와 허용 오류는 각 원본 문서에 있다.

## Big Node

| 노드 | 주요 입력 → 출력 | 실행 및 다음 단계 |
| --- | --- | --- |
| [B-01](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/big-nodes/B-01.md) 연결·동의·통화 | 코드·역할·동의 → 검증된 Pair, Call, Consent | 서버에서 현재 접근 범위를 승인한 뒤 B-02와 B-04에 상태 제공 |
| [B-02](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/big-nodes/B-02.md) 참여자 발화 | 역할이 확인된 음성 트랙 → 한국어 확정 턴 | 라이브 분석 동의가 유효할 때만 턴을 확정. B-04/B-05로 전달 |
| [B-03](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/big-nodes/B-03.md) 화면 근거 | 활성 투영과 로컬 프레임 → 화면 종류·대상·증거 | 화면 반영 조건을 안정화. B-04에는 요약, B-06에는 로컬 근거 제공 |
| [B-04](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/big-nodes/B-04.md) 도움 상태 | 페어·통화·화면·발화 이벤트 → 최신 도움과 방문 근거 | 순서·권한·동의 확인 후 최신 상태 커밋. B-05가 읽음 |
| [B-05](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/big-nodes/B-05.md) 판단 | 확정 턴·후보·관찰과 Basis → 지시·목표·위치·수행·다음 행동·도착 제안 | 후보 제한 → 모델 응답 검증 → 최신성 재검증. B-06/B-07에서 안전 조건을 다시 검사 |
| [B-06](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/big-nodes/B-06.md) 대상 화면 표시 | 판단 제안·로컬 화면·시계 → 표시/대기/억제 | 3초 게이트와 권한 확인 후 표시. 같은 판단의 결과를 B-04에 반환 |
| [B-07](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/big-nodes/B-07.md) 상태 카드·종료 | 도움 상태·표시 증거·점검 → 역할별 요약과 종료 | 도착 추정과 명시적인 완료를 별도로 기록하고 세션을 정리 |
| [B-08](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/big-nodes/B-08.md) 실험·운영 | 테스트 시나리오, trace, 모델 리비전과 비용 → 검증 결과 | FIXTURE와 LIVE를 분리해 시연·회귀 결과 및 모델 비용을 관리 |

## 연결·발화·화면 관찰

| 노드 | 입력 | 산출과 대표 검증 |
| --- | --- | --- |
| [N-01](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/small-nodes/N-01.md) 페어 확인 | 코드, 역할, 현재 페어 | 새 Pair 또는 상태. 만료·동일 역할 신청·중복의 상태 변화 검사 |
| [N-02](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/small-nodes/N-02.md) 동의 확인 | 두 역할의 선택, 최신 consent revision | 분석 범위. 한쪽 거절·철회에서 분석 차단과 통화 분리 확인 |
| [N-03](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/small-nodes/N-03.md) 통화 시작·종료 | 승인된 페어, 발신·수락·종료 | Call과 RTC 접근 범위. 잘못된 페어의 토큰 거부와 중복 종료의 멱등성 확인 |
| [N-04](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/small-nodes/N-04.md) 음성 입력 | 참가자와 오디오 트랙, 통화·동의 | 역할이 붙은 음성 입력. 다른 룸의 트랙 또는 동의 없는 입력 제외 |
| [N-05](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/small-nodes/N-05.md) 한국어 STT | 허용된 스트림과 역할 | RTZR 인식 턴. 중간/확정 구분과 타임아웃 시 상태 검사 |
| [N-06](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/small-nodes/N-06.md) 턴 확정 | 최종 STT, 시간·순서·역할 | ID와 순서를 가진 확정 턴. 중복, 늦은 버전, 발화자 혼선을 확인 |
| [N-07](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/small-nodes/N-07.md) 투영 열기·닫기 | OS 승인, 동의, 도움 범위 | 새 projection epoch 또는 닫힘. 철회·재승인 시 이전 프레임 무효화 |
| [N-08](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/small-nodes/N-08.md) 프레임 준비 | 장치 내부의 최신 프레임 | 감지용 로컬 입력. 비어 있거나 구형이면 보류, 원본 외부 전송 차단 |
| [N-09](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/small-nodes/N-09.md) 화면·대상 감지 | 프로필, 준비한 프레임 | 화면 종류·stable target ID. unknown, 오인식, 보호 상태를 구분 |
| [N-10](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/small-nodes/N-10.md) 전환 확인 | 연속 관찰, 이전 화면 종류와 revision | 안정 화면 및 새 revision. 전환 직후 불안정 상태를 근거로 쓰지 않음 |

## 상태와 Zoro-1 판단

| 노드 | 입력 | 산출과 대표 검증 |
| --- | --- | --- |
| [N-11](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/small-nodes/N-11.md) 상태 전이 | 승인된 이벤트와 최신 도움 | Help 상태와 revision. 중복·순서 역전·만료 이벤트 적용 차단 |
| [N-12](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/small-nodes/N-12.md) 검증되거나 방문한 경로 기록 | 이전·이후 화면, 전환 증거 | 검증된 연결과 근거. 추측한 전환을 BACK 후보로 쓰지 않음 |
| [N-13](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/small-nodes/N-13.md) 재접속·상태 재조정 | 역할, 연결 복원 정보, 현재 서버 상태 | 유효한 도움의 최신 뷰. 통화 재연결과 확정 종료를 구분 |
| [N-14](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/small-nodes/N-14.md) Zoro 선택 | 결정 유형, Basis, 한정 후보 | 동일 후보 집합의 확률·선택. 미등록 ID, revision 불일치, 느린 응답 검사 |
| [N-15](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/small-nodes/N-15.md) 발화 해석 | 역할·확정 턴·최근 대화와 목표 프로필 | 지시 초안·목표 믿음/목표 초안. 부모 발화와 보호자 지시 권한 분리 |
| [N-16](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/small-nodes/N-16.md) 현재·복구 후보 열거 | 목표·화면 요약·방문 근거·Basis | 유효 후보와 coverage. 완전한 빈 목록과 탐색 일부 누락을 구분 |
| [N-17](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/small-nodes/N-17.md) 통화 후 다음 행동 제안 | N-16 후보, 지원 목표, 최신 화면 | 다음 한 단계/대기/차단. 후보 밖 선택과 위험 작업을 거부 |
| [N-18](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/small-nodes/N-18.md) 도착 추정 | 목표·필수 증거·최신 관찰 | 추정/미도착/보류. 알람 시각·활성 상태 등 목표별 검증 |
| [N-27](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/small-nodes/N-27.md) 지시 대상 찾기 | 승인 지시, 현재 화면과 후보 | 보이는 대상/화면 아래/불명. 대상 ID와 같은 화면인지 확인 |
| [N-28](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/small-nodes/N-28.md) 지시 수행 판정 | 해당 지시와 전후 관찰 근거 | 맞게 수행/다른 조작/근거 부족 등의 판정. 이전 지시와의 혼선 차단 |

## 안내·권한별 상태·시험

| 노드 | 입력 | 산출과 대표 검증 |
| --- | --- | --- |
| [N-19](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/small-nodes/N-19.md) 기기 내 표시 게이트 | 제안·동의·기기의 단조 시각·최신 화면 | 표시 가능/대기/억제. 2999ms 전 표시 없음, 3000ms 동시 근거 우선 |
| [N-20](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/small-nodes/N-20.md) 화면 알림·표시 | 게이트 결과·기기 권한·렌더 컨텍스트 | 대상 기기의 테두리/알림/정리. 자녀 기기에서 동일 조작 안내가 안 뜨는지 확인 |
| [N-21](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/small-nodes/N-21.md) 역할별 뷰 | 현재 도움과 제공 가능한 필드 | 각 역할의 최소 정보. 캡처 원본과 비공개 단계·좌표 노출 검사 |
| [N-22](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/small-nodes/N-22.md) 도착·완료 상태 | 최신 도착 근거, 명시 완료 요청 | 추정/철회/완료. 중복 요청과 목표 변경 보호 |
| [N-23](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/small-nodes/N-23.md) 종료·초기화 | 종료 트리거와 세션 상태 | 캐시와 UI 정리, 새 페어 준비. 이전 지시 재사용 금지 |
| [N-24](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/small-nodes/N-24.md) 시연 입력 준비 | 시나리오와 기대값 | 재현 가능한 fixture. 실제 사용자 정보 없이 구성 |
| [N-25](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/small-nodes/N-25.md) 통합 평가 | 실행 증거, 출처, 기대 결과 | 케이스별 통과·실패·미검증. FIXTURE와 LIVE 별도 집계 |
| [N-26](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/small-nodes/N-26.md) 모델 런타임·예산 | 모델 리비전, 실요청, 운영자 확인 비용 | N-14 결과와 비용 진단. 예산 가드 및 실모델 근거 검증 |

노드 경계 변경은 기존 소비자 계약과 함께 검토한다. 예를 들어 N-27이 대상 ID를 찾았더라도 N-19가 최신 화면과 로컬 위치를 다시 맞춰야 표시가 가능하다. N-25는 N-26의 모델 실측만으로 실제 앱 시연이 끝났다고 집계하지 않는다. [모듈 경계](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/implementation-contract.md) · [작업 배분](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/work-plan.md)
