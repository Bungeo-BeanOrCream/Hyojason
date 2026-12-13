# 시작하기

## 설치 방식 고르기

공개 데모 설치만 할 때는 Releases의 Android APK를 사용한다. `v0.1.0-phone`과 `v0.1.0-demo`는 프리릴리스다. APK가 사용하는 백엔드가 운영 중인지 확인한다. Android 버전, 서명, 기기 정책이 설치 조건에 맞아야 한다. 최초 설치 권한은 믿을 수 있는 팀 배포본에 한해 기기 설정에서 승인한다. [공개 릴리스와 설치 파일](https://github.com/Bungeo-BeanOrCream/Hyojason/releases)

팀 개발과 시연 리허설에는 같은 Git 리비전으로 앱, 백엔드, 시나리오를 맞춘다. 서버 테스트만 한다면 AVD 없이 [검증과 시연](./Verification-and-Demo.md)의 합성 입력 경로를 먼저 사용할 수 있다.

## 1. 저장소와 개발 환경 준비

~~~bash
git clone https://github.com/Bungeo-BeanOrCream/Hyojason.git
cd Hyojason
git rev-parse --short HEAD
~~~

| 구성 | 기본값 |
| --- | --- |
| Android Studio 프로젝트 | 저장소 루트 아래 `android/` |
| 실행 구성과 모듈 | Android App의 `app` 모듈, debug 변형, Launch **Default Activity** |
| Android SDK | Platform API 35, Build-Tools 35.0.0, Platform-Tools, Android Emulator |
| Gradle JDK | Java 17 이상 |
| Mac의 AVD | Apple Silicon에서 ARM64 API 35 AVD 두 대. 설정 재현용은 시스템 언어 한국어 |
| 앱 ID | `com.hyojason.app` |
| 서버 | Python 3.11 이상, 기본 HTTP 포트 `8000` |

Android Studio **File → Open**에서 `android/`를 열고 Gradle Sync가 끝날 때까지 기다린다. 메뉴 **Tools → Device Manager**에서 두 AVD를 준비한다. 상단의 `app` 드롭다운은 실행 구성 목록이고, 단말은 별도 기기 선택 메뉴에서 고른다. `MvpActivity is not an Activity subclass or alias`가 나오면 **Run → Edit Configurations → app → Launch → Default Activity**로 재설정하고 Gradle Sync 결과를 확인한다. 필요하면 **+ → Android App**으로 `app` 모듈의 새 실행 구성을 만든다. [저장소의 Android 안내](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/android/README.md)

## 2. Mac에서 통합 백엔드 실행

서버 기동과 실제 음성·모델 연결을 구분한다. 실행 전 팀에서 제공한 환경 변수 값을 터미널 환경에 설정한다. 환경 파일에는 키 값만 로컬로 보관하고, Git이나 이슈에 첨부하지 않는다.

| 환경 변수 | 용도 |
| --- | --- |
| `LIVEKIT_URL`, `LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET` | 라이브 룸 연결과 토큰·웹훅 처리 |
| `RTZR_CLIENT_ID`, `RTZR_CLIENT_SECRET` | 라이브 한국어 음성 인식 |
| `ZORO_DECIDE_URL`, `ZORO_MODEL_REVISION` | 실모델 요청 주소와 응답 모델 리비전 검증 |
| `ZORO_DECIDE_TOKEN` | 모델 앞단에 인증 프록시를 붙였을 때 사용 |
| `HYOJASON_SPEND_CENTS` | GPU 비용을 확인한 운영자가 평가 도구에 제공하는 누적 금액 |

~~~bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r server/voice/requirements.txt 'uvicorn[standard]==0.54.0'
PYTHONPATH=.:server/session:server/voice \
  python -m uvicorn server.mvp:create_app --factory --host 127.0.0.1 --port 8000
~~~

별도 터미널에서 `curl -fsS http://127.0.0.1:8000/healthz`를 실행한다. 성공하면 FastAPI 응답까지 확인한 상태다. 두 AVD의 기본 백엔드 주소는 Mac 호스트에 접근하는 `http://10.0.2.2:8000`이다. GPU가 원격이고 백엔드는 Mac인 경우, 모델 포트만 SSH 터널로 가져온다. [서버 시작 문서](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/server/README.md) · [음성 설정](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/server/voice/README.md)

## 3. 두 AVD에서 앱 실행

1. AVD 한 대를 시작하고 Android 홈이 뜨는지 확인한다. 기기 선택 메뉴에서 해당 AVD를 고른 뒤 `app` 옆 **Run ▶**을 누른다. 다른 AVD에도 반복한다.
2. **View → Tool Windows → Running Devices** 또는 기기 선택 메뉴로 화면을 확인한다. 각각 독립된 창이 필요하면 **Settings → Tools → Emulator → Launch in the Running Devices tool window**를 끄고, 필요 시 AVD를 정상 종료 후 다시 시작한다.
3. 기기 이름과 ADB 시리얼을 표에 적어 역할을 고정한다. 하나가 로고 화면에서 오래 멈추면 부팅 완료 여부를 검사한다. 개인 데이터가 남은 AVD를 초기화하기 전에 Device Manager의 **Cold Boot Now**를 사용한다.

~~~bash
adb devices -l
adb -s emulator-5554 shell getprop sys.boot_completed
adb -s emulator-5554 shell pm path com.hyojason.app
~~~

`emulator-5554`는 예시다. `sys.boot_completed`는 정상 부팅 뒤 `1`, `pm path`는 설치 후 APK 경로를 반환한다. `offline`이면 AVD와 ADB 연결부터 확인한다. 둘 다 정상이지만 홈 아이콘이 실행되지 않으면 Logcat에서 `com.hyojason.app`과 `AndroidRuntime`을 검사한다.

## 4. 연결하고 마이크를 확인

1. 한 기기 **부모님**, 다른 기기 **자녀**를 선택한다. 한쪽 코드 생성, 다른 쪽에서 해당 코드 입력 후 양쪽 **동의해요**를 누른다.
2. **이번 도움 → 도움받는 사람 변경**에서 이 리허설의 부모 기기를 선택한다. 발신 쪽과는 별개다.
3. 전화를 걸고 반대쪽에서 받는다. 양쪽 앱의 Android 마이크 권한, 앱 내 음소거, macOS의 **시스템 설정 → 개인정보 보호 및 보안 → 마이크**를 확인한다.
4. 음성을 넣으려는 AVD에서 **⋯ → Microphone → Enable Host Microphone Access**를 켠다. 상대 기기에서 들리는지 역할을 바꿔 가며 각각 확인한다. 같은 Mac에서 동시에 켜면 울림이 날 수 있어 실험할 쪽만 켠다.
5. 도움받는 기기에서 알림을 허용하고 **화면 안내 시작**을 누른 뒤 **전체 화면 공유**를 승인한다. 관찰 대상은 해당 기기이며 가족에게 화면 영상이 송출되는 흐름은 없다.
6. 부모 AVD의 기본 설정 홈에서 **디스플레이 및 터치**가 보이게 한다. 자녀 AVD에서 “설정 화면에서 디스플레이를 눌러 주세요”라고 말한다. 정답 즉시 선택과 무입력 두 경우를 별도 실행한다. 무입력의 기대 결과는 기본 설정의 부모 기기용 안내 알림이다.

통화 자체는 들리는데 안내가 없다면 마이크 권한을 계속 바꾸기보다 STT 확정 발화, 지시 승인, 정상 화면 발행, 판단 응답, 로컬 표시 순으로 본다. [Android 화면 안내](./Android-Guidance.md) · [검증과 시연](./Verification-and-Demo.md)
