# Pleos Routines

Pleos Connect에서 배터리·기어·위치·시간에 맞춰 안내와 공조 동작을 실행하는 차량용 루틴 앱입니다.

## 시연 영상

### 1. 도착 전 송풍 실행 시연

https://github.com/user-attachments/assets/76c78940-5589-465c-9998-52b144adad3f

[원본 영상 다운로드 (MP4, 약 1분)](https://github.com/Akjxc/pleos-routines/raw/refs/heads/main/docs/routine-demo.mp4)

저장 위치에 진입하면 A/C가 꺼지고 공조 전원과 팬 3단이 유지되는 과정을 보여 줍니다.

### 2. 도착 전 송풍 루틴 편집 및 실행 시연

https://github.com/user-attachments/assets/896746e7-b56f-4bc5-be1a-af1753685e43

[원본 영상 다운로드 (MP4, 약 33초)](https://github.com/Akjxc/pleos-routines/raw/refs/heads/main/docs/routine-arrival-editing-demo.mp4)

도착 전 송풍 루틴의 감지 반경을 500m에서 700m로 수정한 뒤 루틴을 활성화하고, 위치 반경 진입 시 A/C가 꺼지고 공조 전원과 팬 3단이 유지되는 과정을 보여 줍니다.

## APK 설치

**[Pleos Routines 1.0 서명된 release APK 다운로드](https://github.com/Akjxc/pleos-routines/raw/refs/heads/main/apk/Akjxc_PleosRoutines_release.apk)** (13.3 MB)

SHA-256 `6ad300353d1a39c03c780d59d559739a7ac6767ece0773f60c55face6bf0933f`

실행 환경은 **Pleos Connect 에뮬레이터 v2.1.0** (Android 14, API 34, 2560 × 1440, 160 dpi)입니다.

1. [Pleos Connect 개발자 가이드](https://document.pleos.ai/docs/pleos-only/getting-started)에 따라 Pleos Connect 에뮬레이터를 설치하고 부팅합니다.
2. Android SDK의 `platform-tools`에 있는 `adb`를 사용합니다. 에뮬레이터 한 대를 연결한 상태에서 APK를 내려받은 폴더에서 실행합니다.

   ```sh
   adb devices
   adb install -r Akjxc_PleosRoutines_release.apk
   ```

3. 에뮬레이터의 앱 목록에서 **Pleos Routines**를 엽니다. 배터리·기어·공조 연결 상태를 확인하고, 필요한 경우 **다시 연결**을 누릅니다.

## 사용 방법

1. 기어를 **P**에 놓고 **+ 루틴 추가**를 누르거나 아래 템플릿을 편집합니다.
2. 실행 계기와 동작을 고릅니다. 추가 조건을 여러 개 설정하면 모두 충족해야 실행됩니다. 공조 동작은 원하는 영역을 선택하고, 위치 루틴은 앱의 **위치 권한**을 허용한 후 중심 위치와 반경을 설정합니다.
3. 저장하고 카드의 스위치를 켭니다. 기본 템플릿은 꺼진 상태로 제공됩니다.
4. 앱 화면을 열어 둔 상태에서 조건을 바꿉니다. 카드의 대기 이유와 최근 실행 기록에서 결과를 확인할 수 있습니다.

## 다섯 가지 루틴 시나리오

| 기본 템플릿 | 언제 쓰나 | 기본 동작 |
| --- | --- | --- |
| **출근 쾌적** | 출근 요일이 정해져 있고, 차에 타서 앱을 연 뒤 자주 쓰는 공조 설정을 한 번에 적용하고 싶을 때 | 평일 08:00에 설정 온도를 22°C로 바꾸고 A/C를 켠 뒤 안내합니다. |
| **에어컨 자동 건조** | 쇼핑이나 외출을 마치고 주차한 직후, 시동을 끄기 전에 냉방을 멈추고 바람을 유지하고 싶을 때 | 주행 기어에서 P단으로 바뀌면 A/C를 끄고 공조 전원과 기존 팬 세기를 유지합니다. |
| **도착 전 송풍** | 여름철 귀갓길에 집 근처에 들어오는 시점부터 주차하기 전까지 바람을 유지하고 싶을 때 | 저장한 위치의 반경에 진입하면 공조 전원, A/C, 팬 작동과 성에 제거 상태를 확인한 뒤 A/C만 끕니다. 기본 반경은 500m입니다. |
| **스마트 ECO 안내** | 전기차로 장거리 이동 중 충전 시점을 놓치지 않도록 배터리 잔량을 기준으로 알림을 받고 싶을 때 | 배터리가 30% 이하이면 충전 계획을 확인하고 ECO 모드 활용을 고려하라는 안내를 표시합니다. |
| **출발 준비** | 주말 외출처럼 출발 시각이 일정하지 않아, 주차 상태에서 필요할 때 바로 원하는 온도를 적용하고 싶을 때 | P단에서 카드의 **실행**을 눌러 선택한 공조 영역의 설정 온도를 23°C로 바꿉니다. |

월·수·금에 출근하고 나머지 평일에는 재택근무를 한다면, **출근 쾌적 → 편집**에서 실행 시각을 **월·수·금 07:20**으로 바꾸고 운전석 설정 온도를 **23°C**로 지정할 수 있습니다. **동작 추가**에서 **팬 속도 설정**을 넣거나, **조건 추가 → 배터리 범위**에서 최소값을 **40%**로 정해 배터리가 충분할 때만 실행하도록 구성할 수 있습니다. 공조 영역과 안내 문구도 편집할 수 있습니다. 각 동작의 값을 바꾼 뒤 **동작 적용**을 누르고, 루틴을 **저장**한 다음 스위치를 켭니다. 예약한 시각에 앱을 열어 두면 설정한 조건을 평가해 동작을 실행합니다.

직접 만드는 루틴은 수동 실행, 지정 요일·시각, 배터리 기준치 이하, 위치 진입·이탈, P단 진입·이탈을 지원합니다. 안내, 온도 설정, A/C 켜기, A/C 끄고 송풍 유지, 송풍 세기 변경을 한 루틴에서 순서대로 실행할 수 있습니다. 중간에 동작이 실패하면 나머지 동작을 건너뛰고, 이미 실행한 동작의 결과도 기록합니다.

## Pleos Virtual Console로 테스트

배터리·기어·공조 값을 바꿔 앱의 실행 결과를 확인하려면 **Pleos Connect 에뮬레이터와 Pleos Virtual Console**이 필요합니다.

1. Pleos Connect v2.1.0 에뮬레이터를 **Cold Boot**로 시작하고, ADB에서 기기가 보이는지 확인하고 Virtual Console 포트를 연결합니다. [Pleos 에뮬레이터 구성 가이드](https://document.pleos.ai/en/docs/connect/guide/getting-started/application-development/configure-pleos-connect-emulator)

   ```sh
   adb devices
   adb forward tcp:8088 tcp:8088
   ```

2. PC 브라우저에서 [Virtual Console](http://127.0.0.1:8088/)을 열어 둡니다. 화면 하단 **AVD**를 **Enabled**로 설정하고 **DDS ONLINE**을 확인합니다. [Pleos Virtual Console 설정 가이드](https://document.pleos.ai/en/docs/connect/guide/getting-started/application-development/use-vehicle-emulator)
3. **Emulation Controls**의 **Motion**에서 기어를 **P**, **Energy**에서 **Battery SOC**를 **50%**로 맞춥니다. 공조 테스트는 **Climate**에서 공조 전원을 켜고 전면 성에 제거와 최대 성에 제거를 끈 상태로 준비합니다. 송풍 전환 테스트에서는 A/C를 켜고 팬을 3단으로 설정합니다.
4. 앱을 열고 상단 상태에 콘솔 값이 들어오는지 확인합니다. 값이 없으면 콘솔의 **DDS ONLINE** 상태를 확인한 뒤 앱에서 **다시 연결**을 누릅니다. P단에서 테스트할 루틴을 편집·저장하고 켠 뒤, 앱을 화면에 둔 상태에서 아래 절차를 따릅니다.

| 루틴 | 테스트 방법 | 확인할 결과 |
| --- | --- | --- |
| 출근 쾌적 | 에뮬레이터의 오늘 요일과 1~2분 뒤 시각으로 바꾸고 지원 공조 영역을 선택합니다. 콘솔에서는 A/C를 끈 채 대기합니다. | 지정한 분에 목표 온도가 바뀌고 A/C가 켜지며 안내가 표시됩니다. |
| 에어컨 자동 건조 | 송풍 동작에 지원 공조 영역을 지정합니다. **Motion**에서 **D**로 바꾸고 앱에도 기어가 반영되면 **P**로 돌립니다. | A/C가 꺼지고 공조 전원과 팬 3단이 유지됩니다. |
| 도착 전 송풍 | 아래 가상 GPS 절차대로 저장 위치의 반경 밖에서 안으로 이동시킵니다. | A/C가 꺼지고 공조 전원과 팬 3단이 유지되며 앱에 안내가 표시됩니다. |
| 스마트 ECO 안내 | **Energy**에서 배터리를 **50% → 29%**로 내립니다. 반복 확인할 때는 **33% 이상**으로 올린 뒤 다시 **30% 이하**로 내립니다. | 안내 배너에 충전 계획과 ECO 모드 활용 안내가 뜨고 최근 실행 기록에 결과가 남습니다. |
| 출발 준비 | **Climate**에서 현재 목표 온도를 **22°C**로 맞춥니다. 앱에서 공조 영역을 선택하고 P단에서 카드의 **실행**을 누릅니다. | 콘솔의 목표 온도가 **23°C**로 바뀌고 앱에 **적용 확인**이 표시됩니다. |

여러 루틴을 연속으로 확인할 때는 실행할 루틴만 켜고, 다음 테스트의 시작값을 콘솔에서 다시 맞춥니다.

### 도착 전 송풍에 사용할 가상 GPS

앱에서 **위치 권한**을 허용하고 `adb emu geo fix 127.0 37.0`으로 중심 좌표를 보냅니다. 앱에 좌표가 표시되면 **도착 전 송풍 → 편집 → 현재 위치를 기준으로 사용**을 선택하고 반경을 **500m**로 저장합니다. 송풍 동작의 공조 영역을 설정해 **동작 적용**을 누른 뒤 저장하고 루틴을 켭니다.

`adb emu geo fix 127.0 37.01`로 반경 바깥 좌표를 보냅니다. 앱에서 위치가 갱신된 것을 확인한 뒤 `adb emu geo fix 127.0 37.0`으로 돌아옵니다. `geo fix`에는 **경도, 위도** 순으로 입력합니다. [Android 에뮬레이터 위치 명령](https://developer.android.com/studio/run/emulator-console#geo)

## 개발자용 빌드와 테스트

<details>
<summary>Gradle 빌드, release 서명, 계측 테스트 안내</summary>

| 항목 | 환경 |
| --- | --- |
| 빌드 | Android SDK Platform API 37, Gradle 9.6.0, Android Gradle Plugin 9.5.1, Gradle JVM JDK 25 |
| Pleos SDK | Vehicle 2.3.2, FusedLocation 1.1.3 |
| 앱 ID · 최소 API | `com.example.pleos_routines` · API 28, Automotive 필수 |

### 소스 빌드

Windows에서는 영문 경로에 복제합니다. Android Studio에서 저장소 루트를 열어 Gradle을 동기화하거나 PowerShell에서 아래 명령을 실행합니다.

```powershell
git clone https://github.com/Akjxc/pleos-routines.git
cd pleos-routines
.\gradlew.bat :app:testDebugUnitTest :app:assembleDebug
```

macOS와 Linux에서는 `bash ./gradlew :app:testDebugUnitTest :app:assembleDebug`를 사용합니다. 디버그 APK 경로는 `app/build/outputs/apk/debug/app-debug.apk`입니다.

release APK를 만들려면 Android Studio의 **Generate Signed App Bundle or APK**에서 **APK → release**를 선택하고 배포 키로 서명합니다.

### 계측 테스트

[Pleos Virtual Console 테스트 환경](#pleos-virtual-console로-테스트)을 준비한 뒤 PowerShell에서 `.\gradlew.bat :app:connectedDebugAndroidTest`를 실행합니다. macOS와 Linux에서는 `bash ./gradlew :app:connectedDebugAndroidTest`를 사용합니다.

위치 연동 테스트는 `adb emu geo fix 127.0 37.01`로 시작합니다. Logcat에 `GEOFENCE_LISTENING`이 표시되면 `adb emu geo fix 127.0 37.0`을 실행합니다.

</details>

## 동작 범위

- 자동 루틴은 앱 화면이 열려 있는 동안 상태를 감시합니다. 시간 루틴은 설정된 분에 평가하며, 위치·기어 루틴은 앱이 실행된 후 실제 진입·이탈을 감지해 실행합니다.
- 루틴 편집, 삭제, 활성 상태 변경 및 수동 실행에는 P단이 필요합니다. 자동 공조 동작은 주행 기어에서도 실행될 수 있으며, 성에 제거가 켜져 있거나 그 상태를 확인할 수 없으면 공조 제어를 보류합니다.
- 에어컨 자동 건조는 A/C를 끄고 기존 송풍을 유지합니다. 종료 타이머와 건조 완료 감지는 제공하지 않습니다. 스마트 ECO는 안내를 표시하며 주행 모드를 변경하지 않습니다.
- 루틴은 기기에 최대 30개까지 저장하며, 최근 실행 기록은 최대 20건을 표시합니다. 제어할 수 있는 공조 영역과 범위는 Pleos SDK가 연결된 차량 환경에서 반환한 지원 정보에 따릅니다.
