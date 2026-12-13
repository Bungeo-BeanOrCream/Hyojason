# Android 화면 안내

## 관찰에서 표시까지

1. 이번 도움의 대상 기기에서 분석 동의와 Android MediaProjection 승인을 확인한다. 화면 안내를 껐다 켜거나 시스템이 종료하면 투영 epoch를 바꾼다.
2. B-03이 기기에서 화면 종류와 로컬 조작 위치를 감지한다. 연속 관찰을 이용해 화면 전환을 안정화한 후 화면 종류, 대상 ID, 증거 코드만 서버에 보낸다.
3. B-05의 판단 후보가 돌아오면 도움·동의·모드·화면·지시·목표 중 필요한 revision을 맞춘다. 기기에서 화면 위치를 다시 찾고 로컬 입력 상태를 검사한다.
4. 기기의 단조 시각 기준으로 현 지시의 적용 시점부터 3,000ms를 센다. 중복 지시 수신·위치 계산·새 프레임·부모 발화로 시계를 재시작하지 않는다.
5. 3,000ms와 함께 올바른 수행의 증거가 들어오면 증거 처리가 우선이다. 현재 프레임 허용 나이는 게이트 코드에서 2,500ms다. 비신선·전환·동의 철회가 생기면 보류하거나 기존 표시를 정리한다.
6. 현재 화면의 표시 수단을 고른다. 일반 오버레이가 실제 렌더 성공을 반환하면 해당 `decision_id`의 `guide.shown`을 보낸다. Settings 알림 분기는 로컬 게시만 수행하므로 보호자 카드에서 이 일반 오버레이 ACK를 기다리는 흐름과 별개로 확인한다.

[화면 관찰 프로필](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/docs/screen-observation-profile.md) · [GuideGate 코드](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/android/overlay/src/main/kotlin/com/hyojason/app/overlay/gate/GuideGate.kt) · [Android 표시 분기](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/android/app/src/main/kotlin/com/hyojason/app/Assistance.kt)

## 표시 위치와 표면

| 화면·상황 | 기대 수단과 조건 |
| --- | --- |
| 대상이 현재 화면에 있음 | 오버레이가 허용되는 화면에 테두리. 로컬 위치와 화면이 최신일 때만 표시 |
| 화면 아래에 있음 | 해당 화면의 스크롤 안내. 런처에서는 앱 목록을 여는 방향의 안내가 실험으로 포함됨 |
| 다른 조작 뒤 검증된 복구 이력 | 되돌아갈 수 있는 화면에서만 이전 화면 안내 |
| API 35 기본 설정의 `settings_*` | 기기의 **효자손 화면 안내** Android 알림. 채널 `settings_guidance`, ID `302`, 허용된 메뉴 이름과 동작만 본문에 포함 |
| 시계 알람 편집 등의 지원 실험 | 알람 탭과 시간 선택 화면이 올바르게 식별된 경우에 한해 해당 단계 표시 |
| 보호 작업, 확인할 수 없는 위치, 오래된 결과 | 안전 경고가 허용되는 경우 고정 문구만 제공. 그 외에는 보류하고 표시 제거 |

설정 앱은 OS 수준에서 타사 오버레이를 숨길 수 있다. `canDrawOverlays`가 참이거나 창 생성이 성공해도 화면에서 보이는지는 별개다. 현재 설정용 알림은 `IMPORTANCE_HIGH`, `VISIBILITY_PUBLIC`, 최대 15초의 제한과 로컬 게시를 사용한다. 채널의 표시 설정, 알림 권한, 방해 금지, 잠금 및 화면 공유 정책에 따라 팝업이 없을 수 있어 알림창에서도 확인한다. [Settings 알림 코드](https://github.com/Bungeo-BeanOrCream/Hyojason/blob/main/android/app/src/main/kotlin/com/hyojason/app/SettingsGuidanceNotification.kt) · [설정 보호 화면 실험](https://github.com/Bungeo-BeanOrCream/Hyojason/issues/37)

## 보이지 않을 때 확인 순서

| 관측 | 다음 검사 |
| --- | --- |
| 화면 안내가 켜졌다고 표시됐지만 캡처 근거가 없음 | 실제 도움 대상의 기기인지, 전체 화면 공유 승인과 활성 캡처가 유지되는지 확인. 새 도움에 옛 투영 승인을 재사용하지 않음 |
| 음성이 들리지만 지시가 없거나 잘못 인식됨 | 실제 도움 주는 장치의 트랙에서 RTZR 확정 턴이 있는지, 같은 도움 범위의 `instruction.accepted`가 대상 기기에 도착했는지 확인 |
| 지시는 적용됐지만 `target.located`가 없음 | 지원 프로필의 한국어·앱 버전·화면 종류와 현재 대상 ID 확인. 느린 모델, 오래된 화면, 미지원 화면을 구분 |
| 판단이 왔지만 표시 없음 | `STALE_BASIS`, `CAPTURE_GAP`, 올바른 조작 억제, 권한 상태를 확인. 보호 기본 설정에서는 부모 쪽 알림창 확인 |
| 로그는 게시됐지만 부모가 보지 못함 | 부모 앱에 **알림 허용 → 화면 안내 채널**이 켜졌는지와 Android 알림창 확인. 실제 눈으로 본 결과를 따로 남김 |
| 자녀 기기에서 본 표시만 있음 | 두 AVD의 serial과 역할을 표기. SDK 통화 알림·보호자 목적 카드와 대상 기기의 화면 안내 알림을 분리해 재현 |
| 이전 안내가 새 화면에 남음 | 화면 revision, 지시 교체, 알림 정리 상태를 살핀다. 회귀 케이스에는 변화 직전과 직후의 revision 및 렌더 결과를 남김 |

기기 로그를 볼 때 필요한 태그, 정해진 코드, 시간 차이만 기록한다. 원본 화면, 좌표, 원문 발화, 운영 토큰은 팀 이슈에 첨부하지 않는다. 오버레이와 화면 공유만 따로 점검할 때는 debug APK의 검증 Activity를 사용한다.

~~~bash
adb devices -l
adb -s emulator-5554 shell am start -n com.hyojason.app/.debug.VerificationActivity
~~~

여기서 그린 시험 테두리는 권한 및 렌더 경로의 증거다. 통화, 실제 지시 입력, 모델 결과와 시간 조건까지 검증하려면 [검증과 시연](./Verification-and-Demo.md)의 실사용 흐름을 따로 실행한다. [AVD 검증 이슈](https://github.com/Bungeo-BeanOrCream/Hyojason/issues/15)
