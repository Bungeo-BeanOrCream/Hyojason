# 검증과 시연

## 기록 수준

| 구분 | 기록하는 내용 |
| --- | --- |
| 코드 경로 | 해당 소스와 리비전에 구현 분기가 있음 |
| `FIXTURE` | 합성 발화·화면·시간·모델 등을 넣어 계약과 실패 분기를 검사 |
| 실제 모델 | 실제 Zoro-1 endpoint 및 revision의 응답·지연을 확인. 입력이 합성이면 전체 시나리오의 출처는 FIXTURE이며 모델의 출처를 별도 기록 |
| `LIVE` | 해당 범위에서 실제 두 역할의 통화·STT·관찰·안내를 측정. 부모 기기 표시와 사용자 수행 확인을 포함 |
| `UNVERIFIED` | 필요한 증거를 확보하지 못한 항목. 성공 분모·분자를 기록할 때 누락 사유를 함께 보관 |

기존 GPU와 AVD 실험 자료는 해당 케이스의 시점·커밋에 적용된다. 배포 APK의 OS, 서버, 모델이 달라졌으면 같은 실험으로 간주하지 않는다. [GPU 실험](https://github.com/Bungeo-BeanOrCream/Hyojason/issues/12) · [두 AVD 검증](https://github.com/Bungeo-BeanOrCream/Hyojason/issues/15) · [후속 실험](https://github.com/Bungeo-BeanOrCream/Hyojason/issues/14)

## 반복 가능한 합성 시험

저장소 루트에서 서버 가상환경을 활성화한 후 실행한다. GPU 호출을 하는 실험은 별도 명령과 별도 증거를 사용한다.

~~~bash
export PYTHONPATH=.:server/session:server/voice
python -m unittest discover -s server/agent/tests -v
python -m unittest discover -s server/ops/tests -v
HYOJASON_INTEGRATION_LIVE_MODEL=0 PYTHONPATH=.:server/session:server/voice \
  python -m pytest -q server/tests/test_mvp.py
~~~

Android SDK/JDK가 설치된 환경에서 Android 프로젝트의 로컬 단위 테스트와 debug APK 빌드를 실행한다.

~~~bash
cd android
./gradlew :contract:test :observer:testDebugUnitTest :overlay:testDebugUnitTest \
  :rtc:testDebugUnitTest :child:testDebugUnitTest :app:testDebugUnitTest :app:assembleDebug
~~~

[서버 통합 시험](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/server/README.md) · [합성 시나리오 및 평가](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/demo/fixtures/README.md)

## 라이브 데모 A · 통화 중 3초 개입

| 순서 | 동작 | 관중과 기록 담당이 확인할 것 |
| --- | --- | --- |
| A1 접속 | 역할과 대상 기기를 설명하고 양쪽이 연결·동의한다. 대상이 화면 안내를 승인한다. | 어느 기기에 어떤 역할이 붙었는지와 음성 양방향 |
| A2 올바른 빠른 조작 | “설정 화면에서 디스플레이를 눌러 주세요”라고 말한 뒤 바로 올바른 항목을 누른다. | 해당 지시의 3초 동안 오버레이/알림 표시 0회. 성공 근거는 전후 화면 |
| A3 무입력 | 원래 화면으로 돌아와 새 지시를 말한다. 대상은 누르지 않고 기다린다. | Android 기본 설정은 대상 기기 알림. 오버레이가 허용된 등록 화면은 현재 대상 근처에 표시 |
| A4 다른 조작 | 동일 지시에서 검증 가능한 다른 화면으로 들어간다. | 복구가 가능하다고 확인된 경우만 뒤로 가기 안내. 필요하면 미검증으로 남김 |
| A5 화면 아래 | 해당 항목이 화면 아래에 있는 지원 화면을 사전 준비한다. | 스크롤 안내가 화면 컨테이너·방향과 일치 |
| A6 교체·철회 | 새 지시를 하거나 화면 안내·동의를 끈다. | 옛 지시·표시 제거. 기존 안내를 다음 화면에서 반복하지 않음 |

팝업이 없다면 보호자 화면을 보지 말고 도움받는 AVD의 알림창을 직접 확인한다. 눈으로 본 확인 시각과 앱에서 보고한 시각은 별도로 적는다. [안내 표면별 기대 결과](./Android-Guidance.md)

## 라이브 데모 B · 통화 후 이어받기

1. “내일 오전 6시로 알람을 맞추자. 시계 앱을 눌러 줘”처럼 목표와 첫 지시를 말한다. 보호자 기기에서 **현재 목적**이 승인됐는지 확인한다.
2. 테스트에서 정한 지점에서 실제로 통화를 종료한다. 서버에서 재연결과 확정 종료가 구분되고 승인된 목표와 동의가 유지되는지 확인한다.
3. 대상 AVD에서 시계의 알람 탭이 맞는지 확인한다. 새 안정 화면에서 안내를 기다리고, 사용자가 **추가 → 오전 6:00 → 확인**을 직접 수행한다. 시계 프로필이 일치하지 않으면 해당 표면을 미검증으로 기록한다.
4. 지정 시각의 활성 카드와 다음 예정 날짜를 사람이 확인한다. 보호자의 도착 추정을 확인하고 **도움 완료**를 한 번 누른다.
5. 투영·표시·도움 상태가 정리되고 새 코드로 돌아가는지 확인한다. 별도 음성·화면이 준비되지 않았으면 합성 시험 결과로 시연 성공을 대신하지 않는다.

[시연 원본과 앱별 검증](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/scenarios.md)

## 성공 기준 표

| 케이스 | 수집 방법 | 기대 결과 |
| --- | --- | --- |
| V-01 라이브 완주 | A/B 각각 5회의 첫 시도 유지 | 시나리오 각각 목표 4/5. A는 빠른 정답 무표시·BACK·SCROLL_DOWN·TAP, B는 종료 이후 실모델과 사람 수행·도착·완료 |
| V-02 지시 이해 | 보호자 확정 발화 20개. 모호음·보호·잡담·교체 포함 | 행동·대상 또는 보류 상태가 17/20 이상 맞음 |
| V-03 위치 | 검증 가능한 독립 표본 20개 이상. 보이는 대상·스크롤 방향·미확인 변형 포함 | 정답률 85% 이상, 보호·unknown 표본 오표시 0 |
| V-04 타이밍 | 실제 빠른 조작과 2999/3000/3001ms 경계 시험 | 빠른 정답에서 표시 0회, 안전·준비된 상태에서 3000ms부터 개입 가능 |
| V-05 목적 | 단일 발화 20개와 대화 12개부터 평가. 유효 슬롯, 변경·유지·없음 포함 | 목표 ID와 필수 슬롯 일치. 목표를 바꿀 정확한 턴에서 revision 갱신 |
| V-06 전환·종료 | 재연결·동의 철회·종료·중복 완료 교차 | 확정 종료 후 유효 목표만 이어받고, 철회 즉시 표시 제거. 완료 한 번 |
| V-07 정보 최소화 | 역할별 데이터와 세션 종료 전후 검사 | 원본 화면 전송·영속화 0. 새 도움에서 옛 증거 재사용 0 |
| V-08 리비전과 비용 | L40S에서 다섯 질문의 실제 응답을 각각 수집 | 선택의 소속, 응답 revision, 지연, 비용 기록. 총 크레딧 $100 이내 |

검증 이벤트에는 `case_id`, 반복 번호, `source`, 앱·서버 Git 리비전, Android API와 대상 앱/프로필, model revision, 기대/실제 결과, `trace_id`, 단계별 지연·오류 코드를 남긴다. 목표·발화·화면의 시점은 그 시계가 달라지는 경우 측정 방법도 함께 적는다. 처음 실패 후 성공했다면 최초 기록에 실패를 유지하고 재시도를 별도 행에 둔다. [검증 계획과 기록 계약](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/verification-plan.md)
