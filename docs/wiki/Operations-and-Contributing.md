# 운영과 기여

## 백엔드와 모델 배치

Mac은 Android Studio와 두 AVD, 개발용 통합 서버를 실행할 수 있다. L40S VM은 Zoro-1을 서빙한다. 개발 시 Mac과 VM 사이에 SSH 터널을 둬 모델 API를 로컬 포트에서 접근할 수 있다. 하나의 VM이 둘을 실행한다면 내부 포트에서 모델을 호출하고 Android가 사용하는 제어 서버 포트만 승인된 경로로 전달한다.

| 운영 확인 순서 | 근거 |
| --- | --- |
| 1. VM 기동 | VM이 Running이며 **그 VM에 연결한 셸에서** `nvidia-smi`가 지정 GPU를 확인 |
| 2. 모델 준비 | 가중치 로드 완료와 모델 API의 정상 응답, 기대 revision |
| 3. 통합 서버 | `GET /healthz` 성공, 필요 환경 설정 주입, WebSocket 연결 가능 |
| 4. 라이브 경로 | 연결·동의 후 두 사람 음성, STT 확정 이벤트, 모델 선택, 대상 기기의 실제 안내를 순서대로 확인 |
| 5. 비용과 종료 | 콘솔의 실청구 누적 확인. 실험 후 VM 정지 상태와 지속되는 스토리지 비용 확인 |

Android 앱이나 B-05 Python 로직만 변경됐고 모델 API 계약이 같다면 해당 APK·통합 백엔드를 새 파일로 배포하고 리비전을 확인한다. 모델 서빙 코드, 모델 버전, 의존성 또는 엔드포인트 계약이 바뀌면 GPU 런타임도 그 변경에 맞춰 재배포한다. [통합 실행 방식](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/server/README.md) · [운영 엔트리포인트](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/server/ops/README.md)

## GPU 실행과 비용

| 범위 | 운영에서 남길 것 |
| --- | --- |
| 시작 전 | 조직 크레딧 잔액, 시작 누적 사용액, GPU SKU, 리비전과 실행 ID |
| 준비 확인 | 실제 GPU가 배정됐는지, 서버가 기대 모델을 반환하는지, 다섯 질문의 고유 결과 |
| 중간 | 모델 요청의 성공·타임아웃·스키마 오류를 나눠 집계하고 p50/p95에 포함한 표본 표시 |
| 누적 $70 이상 | 새 실험 요청 중지. 이미 얻은 증거는 보존 |
| 누적 $100 | 제공 크레딧 소진. 초과 기록은 운영 오류로 분류 |
| 종료 후 | VM 상태와 종료 누적 사용액. 인스턴스 종류에 따라 정지 중 스토리지 비용도 확인 |

아래는 운영자가 콘솔에서 확인한 센트 단위 누적 금액과 정상 모델 endpoint를 환경에 설정한 뒤 실행한다. 출력은 매 실행 새 경로를 쓴다.

~~~bash
python3.11 -m server.ops.runtime_smoke \
  --gpu-sku L40S \
  --spend-cents "$HYOJASON_SPEND_CENTS" \
  --evidence-json /tmp/hyojason-v08-run01.json
python3.11 -m server.ops.goal_conversation_eval \
  --spend-cents "$HYOJASON_SPEND_CENTS" \
  --evidence-json /tmp/hyojason-v05-run01.json
~~~

V-08의 모델 응답 지연, 발화 끝에서 승인까지 걸리는 시간, 대상 기기의 3초 게이트 지연은 별도 지표다. 모델 smoke 성공을 음성·표시 포함 종합 지연으로 사용하지 않는다. [N-26 운영 계약](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/small-nodes/N-26.md) · [실모델 운영 문서](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/server/ops/README.md)

## 외부 APK 배포

1. 공개 백엔드의 HTTPS `/healthz`와 WSS `/v1/events`, LiveKit 및 STT의 역할별 접근을 확인한다.
2. `android/`에서 공개 백엔드 origin을 Gradle 속성으로 넣어 빌드한다. 주소는 승인된 배포 환경에 맞춘다.
3. 배포용 서명으로 만든 APK를 새 기기에 설치하고 연결부터 통화·화면 안내까지 점검한다. APK 서명이 기존 설치와 다를 때는 업데이트와 신규 설치를 구분한다.
4. 릴리스에 태그·코드 리비전·Android 최소 버전·알려진 제한·백엔드 가용 조건을 기록한다. GitHub에 서명 키와 운영 환경 값을 넣지 않는다.

~~~bash
cd android
./gradlew :app:assembleRelease -PhyojasonBackendUrl=https://demo.example.com
~~~

[Android 외부 배포](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/android/README.md#외부-시연용-apk) · [외부 시연 배포 변경](https://github.com/Bungeo-BeanOrCream/Hyojason/pull/42) · [Apache-2.0 라이선스](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/LICENSE) · [제3자 고지](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/NOTICE)

## 팀 협업과 장애 기록

| 슬롯 | GitHub 담당 | 경계 |
| --- | --- | --- |
| A | Nonmaju | B-03 화면 인식, B-06 로컬 안내 |
| B | Bellashin | B-01 연결·통화, B-02 음성·STT |
| C | Jungminii-1114 | B-05 모델 판단, B-08 모델·GPU |
| D | wnddnr0914 | B-04 백엔드 도움 상태, B-07 피드백, B-08 통합 검증 |

변경을 시작할 때 최신 `main`을 기준으로 작업 브랜치를 만들고, 영향받는 담당자의 모듈과 계약을 확인한다. 공통 계약 필드 변경은 송신자·수신자와 함께 검토한다. 경합이 날 경우 최신 `main`을 작업 브랜치에 반영하며 팀원의 브랜치를 강제 덮어쓰지 않는다. 테스트 결과와 변경 이유가 있는 PR을 올리고, `main` 병합은 팀 규칙에 따른다. [저장소 팀 규칙](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/AGENTS.md)

장애 이슈에는 재현 순서와 대상 역할·기기, 예상과 실제, 가장 앞에서 누락된 이벤트, 최근 정상 리비전, 다음 검증 케이스를 쓴다. 외부 배포와 시연에서는 실계정·원문·운영 주소를 제거한 근거만 공유한다.

| 바뀐 항목 | 함께 검토할 문서 |
| --- | --- |
| 지원 앱·알림 표면·보호자 카드 | [제품과 지원 범위](./Product-and-Scope.md), [Android 화면 안내](./Android-Guidance.md), [검증과 시연](./Verification-and-Demo.md) |
| API·이벤트·상태 revision | [아키텍처와 계약](./Architecture-and-Contracts.md), [노드 참조](./Node-Reference.md), 해당 설계 원본 |
| 모델 endpoint·후보·비용 | [판단 에이전트](./Decision-Agent.md), 이 페이지의 운영 절차 |
| 개발 환경·공개 배포 | [시작하기](./Getting-Started.md), 플랫폼 README와 GitHub Releases |

위키는 개별 API 명세와 노드 계약을 찾아가는 상세 안내다. 제품의 검증 상태를 갱신할 때는 리비전, 케이스 ID, 증거 수준을 함께 바꾼다.
