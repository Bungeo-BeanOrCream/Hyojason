

https://github.com/user-attachments/assets/74e8a051-8bce-4154-ac7e-cc36668956bf

# 효자손 · Hyojason

**가족이 통화 중 말해 준 버튼을 3초 안에 누르지 못하면, 화면에서 찾아 짚어 주는 Android Agent입니다.**

Trillion Labs Hackathon Track 1에서 개발하는 프로토타입입니다. [대회 안내](https://hackathon.trillionlabs.co/)

## 문서 안내

처음 방문했다면 [효자손 Wiki 홈](https://github.com/Bungeo-BeanOrCream/Hyojason/wiki)에서 전체 문서 목차를 볼 수 있습니다.

| 찾는 내용 | 읽을 문서 |
| --- | --- |
| 효자손이 하는 일과 지원하는 앱 | [제품과 지원 범위](https://github.com/Bungeo-BeanOrCream/Hyojason/wiki/Product-and-Scope) |
| 앱 설치부터 두 에뮬레이터로 통화하기까지 | [시작하기](https://github.com/Bungeo-BeanOrCream/Hyojason/wiki/Getting-Started) |
| 앱·서버·모델의 연결 구조와 노드별 역할 | [아키텍처와 계약](https://github.com/Bungeo-BeanOrCream/Hyojason/wiki/Architecture-and-Contracts) · [노드 참조](https://github.com/Bungeo-BeanOrCream/Hyojason/wiki/Node-Reference) |
| Zoro-1 판단과 Android 화면 안내가 동작하는 방식 | [판단 에이전트](https://github.com/Bungeo-BeanOrCream/Hyojason/wiki/Decision-Agent) · [Android 화면 안내](https://github.com/Bungeo-BeanOrCream/Hyojason/wiki/Android-Guidance) |
| 시연 순서, 테스트 기준, 배포 절차 | [검증과 시연](https://github.com/Bungeo-BeanOrCream/Hyojason/wiki/Verification-and-Demo) · [운영과 기여](https://github.com/Bungeo-BeanOrCream/Hyojason/wiki/Operations-and-Contributing) |

## 안내 미리보기

Android **런처의 앱 목록**에서 설정 앱을 여는 예시입니다. 오른쪽 화면의 빨간 테두리는 런처에 있는 **설정(Settings) 아이콘**을 가리킵니다.

한국어 Android 15(API 35)의 **기본 설정 앱 내부**에서는 시스템이 외부 오버레이를 숨깁니다. 안내 조건을 충족하면 도움받는 기기에 **효자손 화면 안내** 알림을 게시합니다. 팝업이 보이지 않으면 해당 기기의 알림창을 확인하세요. [Android 화면 안내](https://github.com/Bungeo-BeanOrCream/Hyojason/wiki/Android-Guidance)

| 안내 전 · 런처 앱 목록 | 안내 후 · 런처의 설정 아이콘 |
| :---: | :---: |
| <img src="docs/assets/voice-guidance/settings-before.webp" width="270" alt="안내가 뜨기 전, 여러 앱 사이에 설정 아이콘이 있는 Android 앱 목록"> | <img src="docs/assets/voice-guidance/settings-after.webp" width="270" alt="화면 상단에 설정 앱을 누르라는 안내문이 나타나고 오른쪽 아래 런처의 설정 아이콘에 빨간 테두리가 생긴 모습"> |

## Overview

> “엄마, 설정에서 디스플레이 눌러 줘.”
>
> “디스플레이가 어디 있어? 내 폰에는 안 보이는데.”

전화로 휴대폰 사용을 도울 때 가족은 상대가 어느 화면을 보고 있는지, 메뉴를 이미 눌렀는지 알기 어렵습니다. 같은 앱이라도 기기와 화면 상태에 따라 버튼이 다른 곳에 있거나 스크롤 아래에 숨어 있습니다. 간단한 설정 한 번에도 설명과 확인을 여러 번 주고받게 됩니다.

효자손은 가족을 연결하고 통화와 안내를 관리합니다. 도움받는 사람은 평소 쓰던 Android 설정이나 시계 앱으로 이동해 직접 조작합니다. **통화 중에는 가족이 지시하고, 사용자가 막혔을 때 효자손이 화면에 안내를 표시합니다.** 전화가 끊긴 뒤에는 통화에서 확인한 목표가 남아 있을 때 현재 화면부터 이어서 안내합니다.

## Why Hyojason?

| 상황 | 효자손이 하는 일 |
| --- | --- |
| 전화로 버튼 이름은 들었지만 위치를 모르겠어요. | 자녀가 말한 대상을 찾습니다. 지시가 기기에 적용된 뒤 3초가 지나도 올바른 조작이 확인되지 않으면, 현재 화면의 지원 범위에 따라 오버레이나 Android 알림으로 안내합니다. |
| 버튼을 이미 찾았거나 설명을 듣고 직접 눌렀어요. | 3초 이내에 올바른 조작이 확인되면 안내를 띄우지 않습니다. |
| 메뉴가 화면 아래에 있거나 다른 메뉴에 들어갔어요. | 화면 아래의 위치가 확인되면 **화면 내리기**, 잘못된 조작과 안전한 복귀 경로가 확인되면 **뒤로 가기**를 안내합니다. |
| 전화는 끝났는데 아직 알람을 맞추지 못했어요. | 통화에서 확인한 목표를 가져와 현재 화면에서 다음 행동을 한 단계씩 찾습니다. 목표에 도착한 것으로 보이면 상대에게 알려 줍니다. |

**기기를 조작하는 사람은 사용자입니다.** 효자손은 버튼 위치나 이동 방향을 보여 줍니다. 탭, 입력, 저장, 발송은 사용자가 직접 합니다. 되돌리기 어려운 동작에는 “되돌리기 어려운 동작이에요. 천천히 확인하세요”라는 문구만 띄웁니다. [개입 정책](docs/instruction-policy.md)

**한 번의 도움마다 새로 연결합니다.** 일회용 인증번호로 연결하고 이번에 도움받을 기기를 선택하는 흐름입니다. 발신자와 안내 대상은 따로 정합니다. 연결 상태는 도움 동안 서버 메모리에서 관리합니다. [역할 선택 설계 #6](https://github.com/Bungeo-BeanOrCream/Hyojason/issues/6)

**화면 분석은 도움받는 기기에서 합니다.** 동의한 상태에서 화면 종류와 버튼의 논리 ID, 확인 근거만 제어 서버에 보냅니다. 화면 원본·좌표·OCR 본문은 기기에 머뭅니다. 도움 주는 기기에는 통화 상태, 승인된 **현재 목적**, 도착 추정과 도움 완료 상태를 보여 줍니다. **전달된 안내**는 대상 기기가 표시를 보고한 경우에 갱신됩니다. 기본 설정 알림은 로컬 게시 경로를 사용하므로 대상 기기에서 직접 확인합니다. [화면 관찰 계약](docs/screen-observation-profile.md) · [공통 계약](docs/contracts.md)

## Workflow

### 시스템 구성

아래는 `main`의 통합 MVP 흐름입니다. `server.mvp:create_app`이 LiveKit 통화, RTZR 한국어 음성 인식, 도움 세션, Zoro-1 판단을 앱에 연결합니다. 통화가 끝난 뒤에는 승인된 목표와 동의가 유효한 도움을 이어갈 수 있습니다. [통합 서버 경로](server/mvp.py)

```mermaid
flowchart TD
    Helper["설명하는 사람의 Android 앱"]
    Assisted["도움받는 사람의 Android 앱"]
    Call["LiveKit 양방향 음성"]
    Speech["역할별 한국어 STT와 확정 발화"]
    Session["FastAPI 제어 서버 · 연결, 동의, 목표, 도움 상태"]
    Observe["기기 안에서 화면 관찰과 위치 확인"]
    Agent["Agent · 후보 탐색과 판단 검증"]
    Zoro["NVIDIA L40S에서 Zoro-1 판단"]
    Overlay["기기에서 3초 판단 · 오버레이 또는 설정 알림"]

    Helper -->|"일회용 코드·수락·완료"| Session
    Assisted -->|"일회용 코드·권한·중단"| Session
    Helper <-->|"음성"| Call
    Assisted <-->|"음성"| Call
    Call -->|"동의한 통화의 마이크 트랙"| Speech
    Speech -->|"확정 발화"| Session
    Assisted --> Observe
    Observe -->|"화면 종류·대상 ID·근거"| Session
    Observe -->|"기기 안의 위치와 조작 근거"| Overlay
    Session -->|"현재 지시·목표·화면 근거"| Agent
    Agent <-->|"승인된 후보 중 판단"| Zoro
    Agent -->|"위치·수행·다음 행동·도착 판단"| Session
    Session -->|"최신 지시와 안내 근거"| Overlay
    Overlay -->|"표시 결과"| Assisted
    Session -->|"현재 목적·도착 추정·도움 상태"| Helper
```

### 1. 연결과 동의

1. 한 사람이 효자손에서 **코드 만들기**를 누르고, 상대가 **코드 입력**에서 전달받은 번호를 입력합니다.
2. 양쪽이 연결을 승인한 뒤 이번에 **도움받는 사람**을 확인합니다. 예를 들어 부모님이 전화를 걸어도 부모님 기기에 안내를 표시할 수 있습니다.
3. 양쪽에서 AI 분석에 동의하고 통화를 연결합니다. 도움받는 기기에서 **화면 안내 시작**을 누르고 Android의 화면 공유를 승인합니다. 기본 설정 안내에는 알림 권한이, 일반 오버레이에는 다른 앱 위에 표시할 권한이 필요합니다. 분석 동의가 없을 때는 음성 통화를 이용할 수 있습니다.

### 2. 통화 중 · 가족이 주도하고 막힐 때 표시

자녀가 “디스플레이 눌러 줘”라고 말하면 한국어 음성 인식(STT)이 발화를 확정하고, Agent가 지시와 목표를 구분합니다. **3초는 부모님 기기가 새 지시를 처음 적용한 시각부터 셉니다.** 위치를 찾는 동안에도 부모님은 조작할 수 있습니다.

```mermaid
sequenceDiagram
    participant H as 자녀
    participant S as 세션 서버와 Agent
    participant P as 부모님 기기
    H->>S: 통화에서 디스플레이 눌러 줘
    S->>P: 새 지시 적용
    Note over P: 적용 시각부터 3초 시작
    par 대상 탐색
        P->>S: 정규화된 화면 관찰 결과
        S->>P: 대상 및 수행 판단
    and 기기에서 관찰
        P->>P: 화면 변화와 조작 근거 확인
    end
    alt 3초 이내 올바른 조작 확인
        P->>P: 표시 없이 지시 완료
    else 3초 경과 후 개입 근거 확인
        P->>P: 버튼, 화면 내리기 또는 뒤로 가기 표시
    else 화면 변화나 대상이 불확실함
        P->>P: 표시 보류
    end
```

오선택이 확인된 경우에도 3초 이후에 검증된 복귀 경로만 안내합니다. 새 자녀 지시가 오면 이전 안내와 타이머를 지우고 새 지시 기준으로 다시 판단합니다. 부모님의 발화만으로 새 지시나 개입을 시작하지 않습니다. 화면 권한을 철회하거나, 모델 응답 지연으로 근거가 오래됐거나, 현재 화면을 확실히 확인할 수 없으면 안내를 보류하거나 기존 표시를 정리합니다. [개입 순서와 조건](docs/instruction-policy.md)

### 3. 통화 후 · 남은 목표 이어받기

통화가 종료되면 승인된 목표와 동의가 유효할 때 같은 도움에서 안내를 이어갑니다. 시계 앱에서 “내일 오전 6시 알람 맞추기”를 시연하는 경로는 지원 화면 프로필과 알람 카드 증거를 사용하는 실험입니다. 통화 중 지시와 타이머는 정리하고, 이어받은 모드에서 화면이 안정되면 다시 3초를 셉니다. 현재 화면에서 필요한 행동 한 가지를 골라 안내합니다.

부모님이 알람을 저장하면 날짜·시각·활성 상태를 확인합니다. 목표 도착이 추정되면 도움 주는 기기에 알립니다. 도움 주는 사람이 결과를 확인하고 **도움 완료**를 누르면 세션을 정리합니다. 목표가 확인되지 않았으면 후속 안내를 시작하지 않습니다. 도움받는 사람은 언제든 **안내 끄기**를 선택할 수 있고, 다음 도움은 새 번호로 연결합니다. [상태 전이](docs/architecture.md) · [알람 데모 절차](docs/scenarios.md#라이브-b--통화-후-알람-안내-이어받기)

### 주요 구성 요소

| 구성 | 기술과 역할 |
| --- | --- |
| Android 앱 | Kotlin. 같은 APK에서 두 역할을 실행합니다. `MediaProjection`으로 동의한 기기의 화면을 관찰하고 화면에 따라 로컬 오버레이나 Android 알림으로 안내합니다. [Android 실행 안내](android/README.md) |
| 통화·음성 인식 | LiveKit으로 양방향 음성을 연결하고 RTZR의 역할별 한국어 STT 결과를 `speech.final`로 전달합니다. [음성 서버](server/voice/README.md) |
| 세션 제어 | FastAPI 통합 서버가 HTTP·WebSocket으로 통화와 도움 상태, 목표, 화면 관찰 이력, 역할별 표시 이벤트를 관리합니다. [통합 서버 실행](server/README.md) |
| Agent | Zoro-1은 목표, 버튼의 위치, 지시 수행 여부를 판단합니다. 통화 후에는 다음 행동과 목표 도착을 판단합니다. Agent가 후보를 제한하고 결과의 화면·지시 버전을 확인합니다. [판단 파이프라인](server/agent/README.md) · [Zoro-1 모델 카드](https://huggingface.co/trillionlabs/Zoro-1) |
| 리허설과 모델 운영 | N-24는 데모 환경을 점검하고, N-25는 기록을 평가합니다. N-26은 실제 모델 요청과 GPU 예산의 준비 상태를 점검합니다. [리허설 도구](demo/fixtures/README.md) · [모델 운영](server/ops/README.md) |

## Roadmap

현재 `main`에서 실제 음성 통화와 화면 안내를 연결하는 통합 MVP를 실행할 수 있습니다. 설정 앱은 한국어 API 35를 기준으로 확인하며, 시계의 알람 안내 등은 지원 화면과 기기별로 검증합니다. [제품과 지원 범위](https://github.com/Bungeo-BeanOrCream/Hyojason/wiki/Product-and-Scope) · [검증과 시연](https://github.com/Bungeo-BeanOrCream/Hyojason/wiki/Verification-and-Demo)

| 단계 | 목표와 검증 기준 |
| --- | --- |
| **모듈 기반** · 확인 | 모의 입력으로 Android 관찰·안내 정책, Agent 판단, 세션 상태를 검증합니다. 실제 Zoro-1은 NVIDIA L40S에서 다섯 판단을 각 1회 호출해 기대 선택과 일치했습니다. 워밍업 후 모델 API 왕복은 430–520ms였습니다. [실모델 스모크 결과 #12](https://github.com/Bungeo-BeanOrCream/Hyojason/issues/12) |
| **MVP 통합** · 구현 반영 | 페어·동의·LiveKit 통화와 RTZR 확정 발화를 도움 세션에 연결하고, 판단 결과를 대상 Android 기기의 안내에 사용합니다. [통합 실행](server/README.md) |
| **라이브 리허설** · 검증 목표 | 두 Android 에뮬레이터에서 **A. 설정 앱의 3초 개입**과 **B. 시계 앱의 통화 후 알람 안내**를 각각 5회 시도하고 4회 이상 완주하는 것을 목표로 합니다. 각 통화의 `trace_id`와 실제 모델 버전을 기록합니다. [검증 계획](docs/verification-plan.md) · [증거 연동 #5](https://github.com/Bungeo-BeanOrCream/Hyojason/issues/5) |
| **지원 화면 확대** · 계획 | 글자 크기, 화면 꺼짐, 알람, 지도 길찾기, 문자 보내기, Gmail 받은 메일 열기는 등록된 목표입니다. 사진 공유와 메일 초안 작성은 차기 후보입니다. 앱별 완료는 실제 화면에서 별도로 검증합니다. [지원 목표 표](docs/scenarios.md) |

워밍업 뒤 모델 API 왕복 시간과 실제 발화에서 대상 기기 안내까지 걸리는 시간은 따로 기록합니다. 실제 두 기기 완주에는 음성, STT, 모델 결과, 대상 기기의 표시와 사용자 조작 증거가 필요합니다. [후속 검증 #14](https://github.com/Bungeo-BeanOrCream/Hyojason/issues/14)

## How to Use?

### 데모에서 사용하는 방법

아래 순서로 두 기기를 연결해 재현할 수 있습니다. Android Studio와 백엔드 설정은 [시작하기](https://github.com/Bungeo-BeanOrCream/Hyojason/wiki/Getting-Started)를 참고하세요.

1. 두 기기에서 효자손을 엽니다. **코드 만들기 → 상대의 코드 입력 → 연결 승인**으로 이번 도움을 시작합니다.
2. 이번에 도움받는 사람을 고르고 양쪽에서 분석 동의 후 통화합니다. 대상 기기에서 **화면 안내 시작**을 누르고 화면 공유와 알림을 허용합니다.
3. **설정 데모**에서 도움받는 기기의 기본 설정을 열어 **디스플레이 및 터치** 항목이 보이게 합니다. 도움 주는 사람이 “설정 화면에서 디스플레이를 눌러 주세요”라고 말합니다. 먼저 지시가 적용된 뒤 3초 안에 누르면 안내가 뜨지 않는지 확인합니다. 새 지시로 반복해 기다렸을 때에는 대상 기기의 **효자손 화면 안내** 알림에서 “디스플레이 및 터치” 안내를 확인합니다.
4. **시계 데모(실험)**에서 자녀가 “내일 오전 6시 알람 맞추자”라고 말합니다. 부모님이 시계 앱을 연 뒤 통화를 종료하고, 화면 안내를 따라 직접 알람을 맞춥니다. 자녀가 도착 추정 알림을 확인하고 **도움 완료**를 누릅니다.

화면 설계는 [앱 레이아웃 시안 PDF](docs/assets/app-design/hyojason-app-layout.pdf), 데모에서 확인할 입력·표시·완료 기준은 [시나리오 문서](docs/scenarios.md)에서 볼 수 있습니다.

### 지금 재현할 수 있는 로컬 점검

**1. 코드를 내려받고 합성 데이터로 리허설을 점검합니다.** Python 3.11 이상이 필요합니다. 아래 명령은 LiveKit, Android 기기, GPU 연결 없이 실행됩니다.

```bash
git clone https://github.com/Bungeo-BeanOrCream/Hyojason.git
cd Hyojason/server/session

python3 -m hyojason_session.demo_verify prepare ../../demo/fixtures/manifest.fixture.json
python3 -m hyojason_session.demo_verify plan ../../demo/fixtures
python3 -m hyojason_session.demo_verify evaluate ../../demo/fixtures ../../demo/fixtures/evidence.fixture.json
```

`prepare`는 `success / fixtures_ready`를 반환합니다. 예제 증거에는 일부 사례만 들어 있어 `evaluate`는 `partial / evidence_incomplete`와 `live_pass_count=0`을 반환합니다. [예제와 리허설 기록 형식](demo/fixtures/README.md)

**2. Android 검증 화면을 실행합니다.** Android Studio, JDK 17 이상, Android SDK Platform 35와 Build Tools 35.0.0이 필요합니다. 저장소의 `android/` 폴더를 Android Studio에서 열고 API 35 이상 AVD에 `app`의 debug 구성을 설치합니다. 캡처와 테스트 테두리만 확인하려면 debug 전용 `.debug.VerificationActivity`를 실행합니다. Mac에서 AVD 36.1을 사용하는 절차는 [Mac 검증 체크리스트](docs/work/A-emulator-verification.md)에 있습니다. [Android 프로젝트 설정](android/README.md)

**3. `main`에서 실제 통화와 화면 안내를 실행합니다.** 저장소 루트의 Python 가상환경에서 아래 명령으로 통합 백엔드를 시작합니다. 양방향 음성에는 LiveKit 접속 설정과 두 기기의 마이크 권한이 필요합니다. 음성 지시를 화면 안내까지 연결하려면 RTZR 인증과 Zoro-1 엔드포인트·모델 리비전도 설정합니다. [통합 서버 실행](server/README.md) · [음성 설정](server/voice/README.md) · [모델 설정](server/ops/README.md)

```bash
python -m pip install -r server/voice/requirements.txt 'uvicorn[standard]==0.54.0'
PYTHONPATH=.:server/session:server/voice python -m uvicorn server.mvp:create_app --factory --host 127.0.0.1 --port 8000
```

Mac에서 `http://127.0.0.1:8000/healthz`가 응답하면 서버가 올라온 상태입니다. 두 AVD는 기본 설정에서 `http://10.0.2.2:8000`으로 Mac에 접속합니다. 두 기기에 같은 빌드를 설치한 뒤 위 데모 순서대로 실제 음성과 화면 안내를 확인하세요. 합성 리허설은 1번의 fixture 명령으로 실행합니다. [시작하기](https://github.com/Bungeo-BeanOrCream/Hyojason/wiki/Getting-Started)

[통합 MVP 실행](server/README.md) · [개발 문서](docs/README.md) · [전체 구조](docs/architecture.md) · [지원 목표와 시연](docs/scenarios.md) · [검증 계획](docs/verification-plan.md)

## 라이선스

[Apache License 2.0](LICENSE)을 따릅니다. 포함된 서드파티 구성 요소(GTCRN 잡음 제거 모델은 MIT, Gradle Wrapper는 Apache-2.0)는 각자의 라이선스를 따르며 [NOTICE](NOTICE)에 정리했습니다.
