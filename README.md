# Pleos Routines

Pleos Connect에서 배터리·기어·위치·시간에 맞춰 안내와 공조 동작을 실행하는 차량용 루틴 앱입니다.

## 시연 영상

[![Pleos Connect에서 도착 전 송풍 루틴이 실행된 화면](docs/routine-demo-preview.jpg)](https://github.com/Akjxc/pleos-routines/raw/refs/heads/main/docs/routine-demo.mp4)

[루틴 기능 시연 영상 보기·다운로드 (MP4, 약 1분)](https://github.com/Akjxc/pleos-routines/raw/refs/heads/main/docs/routine-demo.mp4)

저장 위치에 진입하면 A/C가 꺼지고 공조 전원과 팬 3단이 유지되는 과정을 보여 줍니다.

## APK 설치

**[Pleos Routines 1.0 서명된 release APK 다운로드](https://github.com/Akjxc/pleos-routines/raw/refs/heads/main/apk/Akjxc_PleosRoutines_release.apk)** (13.3 MB)

SHA-256 `6ad300353d1a39c03c780d59d559739a7ac6767ece0773f60c55face6bf0933f`

1. [Pleos Connect 개발자 가이드](https://document.pleos.ai/docs/pleos-only/getting-started)에 따라 Pleos Connect 에뮬레이터를 설치하고 부팅합니다.
2. Android SDK의 `platform-tools`에 있는 `adb`를 사용합니다. 에뮬레이터 한 대를 연결한 상태에서 APK를 내려받은 폴더에서 실행합니다.

   ```sh
   adb devices
   adb install -r Akjxc_PleosRoutines_release.apk
   ```

3. 에뮬레이터의 앱 목록에서 **Pleos Routines**를 엽니다. 배터리·기어·공조 연결 상태를 확인하고, 필요한 경우 **다시 연결**을 누릅니다.

같은 앱 ID의 디버그 APK가 설치돼 있으면 서명 차이로 업데이트할 수 없습니다. 기존 루틴이 필요하면 유지할 에뮬레이터를 그대로 두고 별도의 에뮬레이터에 release APK를 설치하세요.

## 사용 방법

1. 기어를 **P**에 놓고 **+ 루틴 추가**를 누르거나 아래 템플릿을 편집합니다.
2. 실행 계기와 동작을 고릅니다. 추가 조건을 여러 개 설정하면 모두 충족해야 실행됩니다. 공조 동작은 원하는 영역을 선택하고, 위치 루틴은 앱의 **위치 권한**을 허용한 후 중심 위치와 반경을 설정합니다.
3. 저장하고 카드의 스위치를 켭니다. 기본 템플릿은 꺼진 상태로 제공됩니다.
4. 앱 화면을 열어 둔 상태에서 조건을 바꿉니다. 카드의 대기 이유와 최근 실행 기록에서 결과를 확인할 수 있습니다.

| 기본 템플릿 | 실행 계기와 동작 |
| --- | --- |
| 출근 쾌적 | 평일 08:00 → 22°C 설정 → A/C 켜기 → 안내 |
| 에어컨 자동 건조 | P단 진입 → A/C 끄고 기존 송풍 유지 → 안내 |
| 도착 전 송풍 | 저장 위치 진입 → 공조 전원과 A/C가 켜져 있고 성에 제거가 꺼져 있으면 A/C를 끄고 기존 송풍 유지 → 안내 |
| 스마트 ECO 안내 | 배터리 30% 이하 → 충전 계획과 ECO 모드 활용 안내 |
| 출발 준비 | 수동 실행 → 23°C 설정 |

직접 만드는 루틴은 수동 실행, 지정 요일·시각, 배터리 기준치 이하, 위치 진입·이탈, P단 진입·이탈을 지원합니다. 안내, 온도 설정, A/C 켜기, A/C 끄고 송풍 유지, 송풍 세기 변경을 한 루틴에서 순서대로 실행할 수 있습니다. 중간에 동작이 실패하면 나머지 동작을 건너뛰고, 이미 실행한 동작의 결과도 기록합니다.

## 에뮬레이터에서 확인하기

1. `adb forward tcp:8088 tcp:8088`을 실행하고 PC 브라우저에서 [Pleos Virtual Console](http://127.0.0.1:8088/)을 열어 둡니다. 콘솔에서 **AVD**를 **Enabled**로 켜고 **DDS ONLINE**을 확인합니다.
2. 콘솔의 **Motion → Gear Selection**을 **P**, **Energy → Battery SOC**를 **50%**로 설정합니다.
3. 앱에서 **스마트 ECO 안내**를 켠 뒤 배터리를 **29%**로 낮춥니다. 안내 배너와 실행 기록이 표시되는지 확인합니다. 다시 시연하려면 배터리를 **33% 이상**으로 올린 뒤 **30% 이하**로 내립니다.
4. 공조를 시연하려면 **Climate**에서 공조 전원을 켜고, 전면 성에 제거 및 최대 성에 제거를 끕니다. 앱에서 **출발 준비**를 편집해 지원되는 공조 영역을 선택한 다음 활성화하고 **실행**을 누릅니다. 최근 실행의 **적용 확인**과 콘솔의 목표 온도를 확인합니다.

## 소스 빌드와 테스트

| 항목 | 환경 |
| --- | --- |
| Pleos Connect 에뮬레이터 | v2.1.0, Android 14 (API 34), 2560 × 1440, 160 dpi |
| 빌드 | Android SDK Platform API 37, Gradle 9.6.0, Android Gradle Plugin 9.5.1, Gradle JVM JDK 25 |
| Pleos SDK | Vehicle 2.3.2, FusedLocation 1.1.3 |
| 앱 ID · 최소 API | `com.example.pleos_routines` · API 28, Automotive 필수 |

Windows에서는 영문 경로에 저장소를 복제합니다. Android Studio에서 저장소 루트를 열고 Gradle을 동기화하거나 PowerShell에서 아래 명령을 실행합니다.

```powershell
git clone https://github.com/Akjxc/pleos-routines.git
cd pleos-routines
.\gradlew.bat :app:testDebugUnitTest :app:assembleDebug
```

macOS와 Linux에서는 `bash ./gradlew :app:testDebugUnitTest :app:assembleDebug`를 사용합니다. 디버그 APK는 `app/build/outputs/apk/debug/app-debug.apk`에 생성됩니다. release APK를 새로 만들려면 Android Studio의 **Generate Signed App Bundle or APK**에서 **APK → release**를 선택하고 해당 배포 키로 서명합니다.

전체 계측 테스트 명령은 `:app:connectedDebugAndroidTest`입니다. 공조·위치 연동 테스트에는 DDS 연결과 테스트가 요구하는 위치 이동이 필요합니다.

## 동작 범위

- 자동 루틴은 앱 화면이 열려 있는 동안 상태를 감시합니다. 시간 루틴은 설정된 분에 평가하며, 위치·기어 루틴은 앱이 실행된 후 실제 진입·이탈을 감지해 실행합니다.
- 루틴 편집, 삭제, 활성 상태 변경 및 수동 실행에는 P단이 필요합니다. 자동 공조 동작은 주행 기어에서도 실행될 수 있으며, 성에 제거가 켜져 있거나 그 상태를 확인할 수 없으면 공조 제어를 보류합니다.
- 에어컨 자동 건조는 A/C를 끄고 기존 송풍을 유지합니다. 종료 타이머와 건조 완료 감지는 제공하지 않습니다. 스마트 ECO는 안내를 표시하며 주행 모드를 변경하지 않습니다.
- 루틴은 기기에 최대 30개까지 저장하며, 최근 실행 기록은 최대 20건을 표시합니다. 제어할 수 있는 공조 영역과 범위는 Pleos SDK가 연결된 차량 환경에서 반환한 지원 정보에 따릅니다.
