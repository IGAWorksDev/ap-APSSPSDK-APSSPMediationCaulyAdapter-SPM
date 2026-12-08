# APSSPMediationCauly

`Cauly` 미디에이션 어댑터 변경 이력

> **각 항목의 제목이 SPM 설치 시 입력하는 버전(태그)입니다.**
> SemVer 3자리 제약으로 어댑터 버전이 인코딩되어 발행됩니다. (`8.1.7.0` → `8010700.0.0`)

---

## 최소 요구사항

| 항목 | 요구 버전 |
|---|---|
| **APSSPSDK (코어)** | `3.4.0` 이상 |
| **iOS Deployment Target** | **`15.0` 이상** |
| Swift Tools | `5.9` 이상 |
| 네트워크 SDK | `CaulySDK` |

**설치**

```swift
.package(url: "https://github.com/IGAWorksDev/ap-APSSPSDK-APSSPMediationCaulyAdapter-SPM.git",
         exact: "3012500.0.2")
```

> `Other Linker Flags` 에 **`-ObjC`** 추가 필수. 미설정 시 어댑터가 런타임에 인식되지 않습니다.

---

> **iOS 15 전환 안내 (2026-12-07)**
> APSSPSDK 3.4.5 부터 최소 iOS 가 15.0 으로 변경되었습니다.
> - APSSPSDK **3.4.5+** 사용 시 → **`.0.2`** 태그를 선택하세요.
> - APSSPSDK **3.4.4 이하** 사용 시 → 기존 **`.0.0`** / **`.0.1`** 태그를 그대로 사용하세요.
> - 이후 신규 네트워크 SDK 버전은 **`.0.0`** 태그로 배포되며, iOS 15 이상을 요구합니다.


## 3012500.0.2

CaulySDK `3.1.25` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.5` 이상

2026-12-07


## 3012500.0.0

CaulySDK `3.1.25` 대응
어댑터 버전 `3.1.25.0`
APSSPSDK `3.4.0` 이상

2026-11-24

## 3012400.0.2

CaulySDK `3.1.24` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.5` 이상

2026-12-07


## 3012400.0.0

CaulySDK `3.1.24` 대응
어댑터 버전 `3.1.24.0`
APSSPSDK `3.4.0` 이상

2026-10-15

## 3012300.0.2

CaulySDK `3.1.23` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.5` 이상

2026-12-07


## 3012300.0.0

CaulySDK `3.1.23` 대응
어댑터 버전 `3.1.23.0`
APSSPSDK `3.4.0` 이상

2026-10-15

## 3012200.0.2

CaulySDK `3.1.22` 대응 · SPM 개별 배포 시작
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.5` 이상

2026-12-07


## 3012200.0.1

CaulySDK `3.1.22` 대응
어댑터 버전 `3.1.22.0`
APSSPSDK `3.4.0` 이상

2026-10-15

## 3012200.0.0

CaulySDK `3.1.22` 대응 · SPM 개별 배포 시작
어댑터 버전 `3.1.22.0`
APSSPSDK `3.4.0` 이상

2026-08-31

