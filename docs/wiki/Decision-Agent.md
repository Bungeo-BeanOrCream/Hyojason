# 판단 에이전트

## 입력과 출력의 경계

Zoro-1은 제한된 질문에 대해 사전 열거한 ID 중 선택한다. 현재 목표, 화면 종류, 탐지된 대상, 최신성 근거와 필요한 경우 한정된 최근 대화를 전달한다. 모델은 좌표를 반환하거나 Android 작업을 실행하지 않는다. 모델의 반환 ID는 서버가 현재 요청의 후보와 다시 맞추며, Android가 화면에서 실제 지점을 찾고 표시를 판단한다. [N-14 선택 계약](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/small-nodes/N-14.md) · [B-05 코드](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/server/agent/b05_workflow.py)

| 질문 | 호출하는 때와 근거 | 적용하는 결과와 보류 조건 |
| --- | --- | --- |
| `GOAL` | 동의된 도움의 확정 발화, 최신 발화 순서와 제한된 대화 문맥 | 지원 목표 또는 `NONE`의 분포. 점수·여유·필수 슬롯이 충족될 때 목표 후보 생성 |
| `TARGET_LOCATION` | 새 지시와 현재 화면이 있어 대상 후보를 비교할 수 있을 때 | visible/below fold/unknown 근거. 화면이 바뀌었거나 대상 ID를 맞출 수 없으면 보류 |
| `ACTION_MATCH` | 승인된 지시 및 해당 지시 뒤 관찰한 조작 전후 근거 | 지시대로 수행, 다른 조작, 근거 부족에 해당하는 결과. 이전 지시의 조작은 사용하지 않음 |
| `NEXT_ACTION` | 승인 목표 및 현재 화면 후보와 확인된 복구 근거 | 지원되는 한 단계. 후보 없음, 탐색 불완전, 보호 작업에서는 정책에 따라 대기·차단 |
| `ARRIVAL` | 현재 목표와 목표별 필수 증거가 재관찰됐을 때 | 도착 추정 또는 미도착·보류. 같은 목표와 화면인 경우에도 사용자의 완료와 별도 처리 |

## 지시와 목적 처리

1. STT가 역할이 붙은 확정 턴을 전달한다. 도움 주는 역할의 직접 지시는 가능한 행동과 등록된 대상 키로 제한한다. 도움받는 사람의 말로 직접 조작 지시나 3초 타이머를 만들지 않는다.
2. 현재 코드에는 직접 지시를 목표 추론 완료보다 먼저 세션에 전달할 수 있는 경로가 있다. 해당 세션의 최신 도움과 발화인지를 적용 직전에 검증한다.
3. 별도의 GOAL 판단에서는 두 역할의 최근 확정 발화를 사용할 수 있다. 예를 들어 “내일 아침에 알람 맞추자” 다음의 “오전 6시로”는 목표 슬롯을 채울 수 있다. 발화 하나에서 확정할 수 없는 시각을 추측해 채우지 않는다.
4. 후보 순위의 기본 기준은 최상위 확률 `0.70` 이상, 1위와 2위 차이 `0.15` 이상이다. 질문별 적용 정책과 슬롯 유효성 검사를 함께 본다. 직전의 같은 목표와 목적이 실제 변경된 경우를 구분한다.
5. 새 지시와 목표는 각자의 revision을 갖는다. 새 지시는 이전 타이머와 제안을 폐기한다. 실험 경로의 목표 기반 다음 버튼이 직접 지시를 가로채지 않도록 현재 지시·화면과 함께 판단한다.

[발화 판단 코드](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/server/agent/interpret_child_turn.py) · [모델 응답 검사](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/server/agent/infer_zoro_choice.py) · [직접 지시 우선](https://github.com/Bungeo-BeanOrCream/Hyojason/pull/33)

## 후보와 도착

- N-16은 현재 화면의 허용 후보와 검증된 이력으로 되돌아가는 후보를 열거한다. 화면 미지원, 최신 화면의 후보 0개, 복구 탐색 일부 누락을 구분한다.
- N-17은 필요한 경우에만 N-14를 호출한다. 정답이 불명확해졌을 때 재관찰을 기다린다. 결제·삭제 등 정책상 위험한 조작은 위치를 표시하지 않는다. 안내 가능한 보호 분기의 문구는 “되돌리기 어려운 동작이에요. 천천히 확인하세요”다.
- N-18의 목표별 증거는 분리돼 있다. 설정 글자 크기에서는 크기 변화, 알람에서는 지정 시각의 활성 카드, 지도에서는 맞는 목적지와 경로 화면을 확인한다.
- 엄격한 응답 계약에는 질문 종류, 후보 선택의 소속, 확률 값, 모델 리비전이 있다. 무효 ID·잘못된 응답·낮은 확률·타임아웃·오래된 Basis의 결과를 표시로 이어가지 않는다.
- 실험의 최소 재현 단위는 ‘승인 목표와 필수 슬롯 → 화면 및 관찰 근거 → 허용 후보 → 모델 증거 → Android 표시·도착 상태’다. 각 단계를 분리해 확인하면 모델 지연과 기기 관찰 문제를 가를 수 있다.

[N-16 후보 탐색](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/small-nodes/N-16.md) · [N-18 도착 추정](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/small-nodes/N-18.md) · [목표와 근거 정의](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/server/agent/profiles.py)
