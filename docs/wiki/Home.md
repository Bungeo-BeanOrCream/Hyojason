# 효자손 개발 위키

효자손은 가족 통화 중 스마트폰 조작을 돕는 Android 해커톤 MVP다. 도움 주는 사람이 음성으로 설명하면, 도움받는 사람이 직접 조작한다. 지시가 기기에 적용된 뒤 3초 동안 올바른 수행이 확인되지 않으면, 효자손이 현재 화면에 한해 조작 위치나 되돌아갈 방법을 알려준다. 통화가 끝나도 승인된 목적과 동의가 유효하면 도움을 이어갈 수 있다.

가족이 같은 화면을 보고 있지 않으면 “설정 아이콘이 어디 있어?” 같은 질문이 반복된다. 효자손은 통화를 유지하면서 대상 기기에서 조작 지점을 짚고, 도움 주는 쪽에는 현재 목적과 확인할 상태를 요약한다. 화면 좌표와 안내 표시 위치는 도움받는 기기에서 다룬다.

## 어디서 시작하나요?

| 찾는 내용 | 페이지 |
| --- | --- |
| 제품의 지원 범위, 실제로 보여 줄 기능, 실험 범위 | [제품과 지원 범위](./Product-and-Scope.md) |
| 앱 설치, Android Studio 초기 설정, 두 AVD 라이브 통화 | [시작하기](./Getting-Started.md) |
| 구성 요소, 호출 관계, 이벤트·실패 계약 | [아키텍처와 계약](./Architecture-and-Contracts.md) |
| Big Node와 Small Node별 입력·출력·검증 | [노드 참조](./Node-Reference.md) |
| Zoro-1 후보 선택, 한국어 지시·목표 판단, 도착 추정 | [판단 에이전트](./Decision-Agent.md) |
| 화면 감지, 3초 게이트, Settings 안내 및 알림 진단 | [Android 화면 안내](./Android-Guidance.md) |
| 두 기기 시연 대본, 시험 명령, 성공 기준 | [검증과 시연](./Verification-and-Demo.md) |
| GPU와 앱 배포, 장애 대응, 협업과 문서 유지 | [운영과 기여](./Operations-and-Contributing.md) |

## 처음 읽을 때 알아둘 점

- 초기 라이브 기준은 한국어 Android 15(API 35) Pixel 계열 AVD 두 대다. 실제 휴대폰 설치와 통화 검증은 기기·앱 버전별로 기록한다.
- 운영체제가 외부 오버레이를 숨기는 기본 설정 화면에서는 Android 알림을 사용한다. 런처 아이콘, 시계 등 오버레이가 허용되는 화면의 표시와 구분해서 확인한다.
- 자동 화면 조작은 제공 범위 밖이다. 실제 탭, 스크롤, 계정 선택, 알람 저장, 전송은 사용자에게 맡긴다.
- 통합 테스트의 합성 발화·화면과 실제 라이브 음성·기기 표시를 같은 검증 결과로 집계하지 않는다.
- 이 위키의 구현 읽기 기준은 `main`의 `8eadcac`다. 여기서 ‘구현’은 경로가 코드에 있다는 뜻이다. 실제 시연 성공 여부는 [검증과 시연](./Verification-and-Demo.md)의 증거 수준을 따른다. [기준 커밋](https://github.com/Bungeo-BeanOrCream/Hyojason/commit/8eadcac)

최신 설치 파일과 팀 문서에는 각각 GitHub Releases와 저장소 `docs/`에서 접근할 수 있다. [릴리스](https://github.com/Bungeo-BeanOrCream/Hyojason/releases) · [기술 문서 목차](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/README.md)
