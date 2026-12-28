# GPX 가상변속 — Zwift Click V2 + KICKR Move + GPX 코스 HUD

브라우저에서 바로 여는 단일 HTML 앱입니다.

**라이브 주소:** https://roelsu.github.io/gpx-virtual-shift/

`index.html` 하나로 동작하는 **Zwift Click V2 + Wahoo KICKR Move(Zwift Cog) 가상변속 + GPX 코스 따라가기** Web Bluetooth 앱입니다.
지도(Leaflet + Esri 다크 / OpenStreetMap 타일)만 CDN에서 불러오고, 지도 타일·라이브러리를 못 불러오는 오프라인 환경에서는 같은 자리에 **인라인 SVG 경로 폴백**이 자동으로 표시됩니다. 그 밖의 UI·데모(시뮬레이션) 주행은 외부 의존 없이 그대로 동작합니다.

## 여는 방법

### 아이패드 / iPhone

1. App Store에서 **Bluefy – Browser for BLE** 설치 (iOS Safari는 Web Bluetooth 미지원).
2. Bluefy 주소창에 위 **HTTPS 주소**를 입력해 열기. `file://`·`http://`에서는 Web Bluetooth가 막힙니다.
3. **트레이너 연결** → `KICKR MOVE` 선택 → **클릭 V2 연결** → `Zwift Click` 선택 → (선택) **심박계 연결** → 심박계 선택.

### 데스크톱

Windows / macOS / Android의 크롬(Chrome)·엣지(Edge)에서 같은 HTTPS 주소를 열면 동일하게 동작합니다.
장비가 없어도 **시뮬레이션 모드**(기본 ON)로 데모 주행을 해 볼 수 있습니다.

## 주요 기능 (v2)

- 상단 연결 바: 트레이너 연결 · 클릭 V2 연결 · **심박계 연결** · 시뮬레이션 모드 토글(기본 ON, 장비 없이 데모 주행)
- **BLE 심박계(Heart Rate Monitor)**: 표준 GATT **Heart Rate Service(`0x180D` / `'heart_rate'`)** 로 `requestDevice({ filters: [{ services: ['heart_rate'] }] })` 필터, **Heart Rate Measurement(`0x2A37`)** 알림 구독. `flags & 0x01`로 uint8(offset 1)/uint16 LE(offset 1..2) HR 파싱(20~250 bpm 범위 밖·0·잘린 프레임은 무시). 연결 중 버튼을 다시 누르면 해제(`disconnect`), `gattserverdisconnected` 처리와 디버그 로그 기록. 심박계 값이 들어오면 시뮬레이션 심박보다 **실제 값 우선**으로 표시·기록(TCX `HeartRateBpm`/Lap `AverageHeartRateBpm`·`MaximumHeartRateBpm`, CSV `hr_bpm`)되며, 끊기거나 5초 넘게 값이 없으면 기존 시뮬레이션 심박으로 돌아갑니다
- GPX 불러오기 — 버튼(`📁 GPX 불러오기`) 위에 실제 `<input type=file>`을 겹쳐 두는 방식(`opacity:0` 오버레이). `accept` 속성 없이 모든 파일을 고를 수 있고(아이패드 파일 앱에서 `.gpx`가 비활성화되지 않음), `label for=hidden input`을 쓰지 않아 Bluefy/WKWebView에서도 열립니다. 파일 이름·크기·읽기/파싱 성공·실패가 BLE 디버그 로그에 기록됩니다 + 내장 데모 코스(**실제 남산 순환로 근사**: 소월로 → 장충단로 → 퇴계로 → 소파로, **약 9.91 km, +232 m, −7.3% ~ +7.9%**, 회현 37.5604,126.9755 출발)
- Haversine 거리 → 5 m 리샘플 → 고도·경사 평활화(±25 m 중심차분, ±20 m 이동평균) → SVG 고도 프로파일 + 실시간 위치 마커
- **코스 지도 (Leaflet 1.9.4 + Esri World Dark Gray 다크 타일·Reference 라벨 / OpenStreetMap 표준 밝은 타일)**: GPX 경로 폴리라인 + 실시간 이동 마커, `전체 코스 보기` · `내 위치 따라가기` 버튼, `타일: 다크/밝게` 전환. 아이패드 가로 화면에서는 고도 프로파일과 지도가 2단으로 나란히, 세로·모바일에서는 세로 1단으로 표시
- **오프라인 SVG 경로 폴백**: Leaflet 로드 실패·오프라인(`navigator.onLine === false`)·타일 7초 무응답이면 지도 자리에 인라인 SVG 경로(시작·끝·현재 위치)가 자동 표시
- 실시간 계기판: 파워·케이던스·심박·가상 속도·경사도·경과 시간, 현재/다음 500m 경사, 진행/남은 거리, 고도, 주행 누적 상승
- **페달링 감지 · 자동 시작(Auto-Start) / 자동 일시정지(Auto-Pause) (v8)**: 앱을 여는 순간 타이머가 바로 흐르지 않고 **페달 대기** 상태로 기다립니다. 실기기(Zwift `HubRidingData` 또는 FTMS `Indoor Bike Data 0x2AD2`)에서 `cadence > 0 rpm` 또는 `power ≥ 10 W`(10W 미만 노이즈 무시)가 들어오면 즉시 **주행 중**이 되어 타이머·거리·기록이 시작되고, 주행 중 3초 동안 페달링이 감지되지 않으면 **일시정지(자동)** 로 타이머·거리·샘플(.fit/.tcx/.csv)이 멈춥니다(다시 페달을 돌리면 즉시 재개). 트레이너의 관성 잔여 속도에 속지 않도록 케이던스·파워 데이터가 있을 때는 속도를 보지 않고, 케이던스·파워 필드가 없는 FTMS 프레임에서만 `speed > 0.5 km/h` 를 보조로 씁니다. 수동 일시정지 버튼(`Space`)은 별도 **일시정지(수동)** 상태로 분리되어 페달이 돌아도 자동 재개되지 않습니다. 코스 카드의 상태 배지(`페달 대기` / `주행 중` / `일시정지(자동)` / `일시정지(수동)` / `완주`), 시뮬레이션 모드용 **`🚴 페달링 (시뮬)`** 버튼, 설정의 **페달링 감지 · 자동 일시정지** 스위치(기본 ON, `gpxVirtualShift.v2`의 `autoPause`로 저장)를 제공합니다
- **워크아웃 (ERG) 탭 (v9)** — 상단 `[GPX 코스 | 워크아웃 (ERG)]` 2탭. 장비 연결(트레이너·Click V2·심박계)과 `.fit/.tcx/.csv` 저장은 두 탭 공용이고, GPX 주행과 워크아웃 타이머는 각각 독립 상태로 유지됩니다. 순수 JS **`.zwo` 파서**가 `Warmup · Cooldown · Ramp · SteadyState · IntervalsT(Repeat×On/Off) · FreeRide`를 지원하고 `ftpOverride`·Power 비율로 와트를 계산합니다(목표 = FTP × 비율 × 바이어스%, 기본 FTP 227W, 설정에서 내 FTP 강제 가능). 내장 데모 **Build Tempo 66m - 3×16m (+20W Surge, max 200W)** 가 바로 로드되며 `＋ .zwo 불러오기`는 GPX와 같은 Bluefy 호환 투영 `input` 오버레이(accept 없음)입니다. 화면은 큰 **ERG 목표 파워(W)**·현재 블록 남은 시간/다음 구간·현재 파워(목표 대비)·케이던스·**속도(km/h)**·심박·전체 남은 시간/진행률·**누적 거리(km)**와 **존 색상 파워 그래프**(FTP·상한 점선, 현재 위치 커서, 지난 구간 디밍)로 구성됩니다. **속도·누적 거리 (v10)** 는 평지(0%) 가상 주행 모델로 `stepWorkout()` 이 계산해 기록 샘플에 넣는 `wk.speed`·`wk.distance` 를 그대로 표시합니다(표시용 물리 계산 없음). 일시정지 중에는 거리가 멈추고 속도는 0으로 수렴하며, `.fit/.tcx/.csv` 저장 직전에는 마지막 1초 샘플 뒤 남은 구간을 현재 값으로 flush 해 화면의 거리·속도와 파일의 마지막 record·total_distance 가 일치합니다. **바이어스 ±1%/±5%**(50~150%, `wkBias` 저장), **구간 스킵(이전/다음)** , **ERG ON/OFF** 토글, **페달링 감지·3초 자동 일시정지 공유**, 시뮬레이션 모드의 **🚴 페달링 (시뮬)** (현재 목표 파워 근처 가상 파워/케이던스)을 제공합니다. Click V2는 워크아웃 탭에서 `+`/`B`=바이어스 ±1%, `Z`=일시정지/재개, `Y`=다음 구간, `A`=이전 구간(키보드 `+`/`-`, `↑`/`↓` ±5%, `←`/`→`, Space). 워크아웃 기록은 위치 없이(가상 거리) 같은 `.fit`/`.tcx`/`.csv` 내보내기로 저장됩니다.
- **GitHub 보관함 (v11)** — 저장소 루트의 **`library.json`** 목록을 앱이 읽어, GPX 코스 탭과 워크아웃(ERG) 탭의 **`📚 보관함`** 드롭다운에서 파일 선택 없이 한 번에 불러옵니다. GPX 코스는 `courses/<파일>.gpx`, 워크아웃은 `workouts/<파일>.zwo`에 두고 `library.json`에 한 줄 추가하면 됩니다(`↻` 버튼으로 캐시 없이 새로고침). 보관함이 비었거나 오프라인·`file://`이면 드롭다운에 `보관함 (비어 있음)` / `보관함 (오프라인)`이 표시되고, 내장 데모·파일 불러오기는 그대로 동작합니다. 불러오기에 실패해도 지금 열려 있는 코스·워크아웃은 유지됩니다
- **기어 세팅 프리셋 (설정에서 전환, localStorage `gpxVirtualShift.v2`에 저장)**
  - **`SRAM 46-33 / 10-33` (기본값)**: SRAM AXS 12단 카세트 XG-1270 10-33T `10-11-12-13-14-15-17-19-21-24-28-33` × 체인링 33T(이너)/46T(아우터) = 24개 조합을 기어비(`front / rear`) 오름차순으로 1~24단에 매핑. `1단 33×33 = 1.00` ~ `24단 46×10 = 4.60` (예: `15단 46×17 = 2.71`). 현재 기어 카드에 **앞×뒤 조합(`46×19`)과 기어비(`2.42`)**를 함께 표시
  - **`Zwift 기본 24단`**: 기존 Zwift 가상 기어비 0.75 ~ 5.49
  - **`SRAM 46-33 / 10-33 시퀀셜 (16단)`**: 실차처럼 크로스체인 조합을 뺀 16단. `1~9단 33T(33×33 → 33×13)` → 9단→10단에서 앞변속 1회(`33T → 46T`, +6.7%) → `10~16단 46T(46×17 → 46×10)`. `9단 33×13 = 2.54`, `10단 46×17 = 2.71`. 기어 카드의 `/ 24` 표기와 기어 램프 바(24칸/16칸, 9단|10단 사이 앞변속 구분선+아우터 46T 구간 앰버 톤)가 프리셋에 따라 동적으로 바뀝니다. 프리셋을 전환하면 현재 기어비와 가장 가까운(비율의 로그거리 최소) 새 프리셋 단수로 자동 매핑되며 새 최대 단수로 clamp됩니다(예: 24단 15단 46×17 → 16단 10단 46×17, 24단 24단 46×10 → 16단 16단)
  - **`SRAM 46-33 / 10-33 수동 앞변속 (2×12단)` (id `sram2x12`)**: 뒤 12단(`1단 33T(가벼움) → 12단 10T(무거움)`: `33-28-24-21-19-17-15-14-13-12-11-10`)과 앞 체인링을 따로 다루는 순수 실차 수동 방식. `frontIdx 0 = 33T(이너 / 블루·시안)` · `1 = 46T(아우터 / 앰버·오렌지)`. 뒤는 **`+`(0x1000)/`ShiftUpR`(0x2000)** 로 무겁게(`rearIdx + 1`), **`B`(0x0020)/`Minus`(0x0100)** 로 가볍게(`rearIdx - 1`, 1~12단 clamp). **`Z`(0x0080)** 버튼은 앞드레일러 `33T ↔ 46T` 토글(엣지 트리거 + 90ms debounce, 길게 눌러도 1회, 다른 3개 프리셋에서는 로그만 남기고 무시). 보상 시프트 없이 뒤 단수는 그대로 두고 기어비만 바뀝니다(예: `33×17` 1.94 → `46×17` 2.71, 디버그 로그 `앞변속(Z): 33T → 46T (46×17 · 2.71)`). 기어 카드는 뒤 단수 `/ 12` + 조합 배지(`33×17`/`46×17`)이며 33T 이너는 시안, 46T 아우터는 앰버로 램프 바 색과 함께 구분됩니다. `sram2x12` 모드에서만 하단 컨트롤 행에 **`앞 33T ↔ 46T (Z)`** 버튼이 보이고(터치/클릭, 키보드 **`F`** 키도 동작) 기어 카드 크기 변동은 0px입니다. `gpxVirtualShift.v2`에 `gearPreset:'sram2x12'`, `frontIdx`, `rearIdx` 저장/복원. 프리셋 전환은 기어비가 가장 가까운 `(frontIdx, 뒤 단수)` 조합으로 매핑됩니다(예: `sram` 15단 46×17 → `sram2x12` 6단 아우터, 왕복 매핑 일치)
  - 구버전(`gpxVirtualShift.v1`) 저장값은 v2 키로 이전되며, 프리셋이 없던 기존 사용자도 새 기본값 SRAM으로 자연스럽게 전환됩니다
- 가상 기어 24단(또는 시퀀셜 16단 / 수동 2×12단) + 기어 램프(탭으로 바로 선택) + 큰 `−`/`+` 버튼 + 키보드 ←→ / ↑↓ / + − (수동 2×12단: `F` 앞변속, Space: 일시정지)
- 레이아웃: 기어 큰 숫자는 2자리 폭 고정(`width: 1.95ch`, `tabular-nums`, 우측 정렬)이라 `9`→`10` 전환에도 기어 카드 폭·`/ 24` 위치·조합 배지(`33×17`/`46×21`) 위치가 1px도 흔들리지 않음. 메인 그리드 컬럼은 `minmax(0, …)`, 카드·그리드 아이템은 `min-width: 0`으로 768·820·1024 폭에서 가로 오버플로우 없음. 고도 프로파일 x축 마지막 눈금이 끝 거리 라벨(`9.91 km`)과 겹치면 그 눈금 숫자를 생략
- 라이더 69 kg / 자전거 8 kg, 트레이너 난이도 25~100%(기본 100%), 경사 클램프 최소 −10% / 최대 +15% (localStorage 저장)
- **`라이딩 저장 (.fit)` (기본 버튼)** — Garmin FIT SDK 2.x 규격의 **FIT Activity 파일을 브라우저에서 직접 생성**합니다(외부 CDN·WASM 의존성 0). 14바이트 헤더(protocol `0x20`, profile `2132` = 21.32, `data_size`, `".FIT"`, 헤더 CRC-16) + `file_id`(0) → `event`(21, timer start) → 1 Hz `record`(20) → `event`(21, timer stop_all) → `lap`(19) → `session`(18) → `activity`(34) + 파일 끝 CRC-16. 파일명 `gpx-vshift-YYYYMMDD-HHMM.fit`, 샘플 수·바이트 크기·CRC16은 BLE 디버그 로그에 남습니다. 가민 커넥트·스트라바·Intervals.icu 업로드용이며, `file_id` 는 Garmin FIT Cookbook과 같이 정직하게 `manufacturer=255`(development) · `product=1` · `serial_number=0x47505853`으로 기록합니다(Garmin 제품 사칭 없음)
- **기존 `.tcx` / `CSV` 저장(보조 버튼)** — 세 버튼은 하단 설정 카드에 `flex-wrap`으로 나란히 배치되어 아이패드 세로에서도 넘치지 않습니다
- 접을 수 있는 `BLE 디버그 로그`(TX/RX hex, 반복 프레임 접기, "모든 프레임 기록" 옵션, 로그 복사)
- Web Bluetooth 미지원 브라우저용 안내 배너

## 보관함 (`library.json`) — v11

저장소 루트의 `library.json`이 보관함 목차입니다. 파일을 추가하고 목차에 항목을 더한 뒤 `main`과 `gh-pages`를 푸시하면 앱의 `📚 보관함` 드롭다운에 바로 나타납니다(앱의 `↻` 버튼으로 새로고침).

```json
{
  "version": 1,
  "updated": "2026-12-28",
  "courses": [
    { "id": "some-course", "name": "코스 이름", "file": "courses/Some_Course.gpx", "distanceKm": 42.0, "elevationM": 850 }
  ],
  "workouts": [
    { "id": "build-sst-63m", "name": "Build SST 63m - 3×15m (max 200W)", "file": "workouts/Build_SST_63m.zwo", "durationSec": 3780, "tss": 68, "ftp": 227, "date": "2026-12-27" }
  ]
}
```

- `id`: 드롭다운 값(고유). 없으면 파일명에서 만들어지고, 중복이면 `-2` 같은 접미사가 붙습니다.
- `name`: 드롭다운에 보이는 이름. `durationSec`·`tss`(워크아웃)는 `이름 · 1:03:00 · TSS 68`처럼, `distanceKm`·`elevationM`(코스)은 `이름 · 12.3 km · ↗450 m`처럼 표시됩니다. 값이 없으면 이름만 보입니다.
- `file`: **저장소 기준 상대 경로만** 허용합니다 — `courses/<ASCII 파일명>.gpx` 또는 `workouts/<ASCII 파일명>.zwo`(하위 폴더·`..`·외부 URL·쿼리·인코딩 기호 금지). URL 인코딩 문제를 피하려고 파일명은 ASCII로 두는 것을 권장합니다.
- 목록은 종류당 200개까지 읽고, 형식이 깨진 항목·허용되지 않는 경로는 조용히 건너뛰니다. `library.json` 자체가 깨져도 앱은 내장 데모로 그대로 동작합니다.
- 현재 `workouts/` 에는 최근 `Build` 워크아웃 2개(`Build_Tempo_66m.zwo` 3960초·TSS 61, `Build_SST_63m.zwo` 3780초·TSS 68)가 들어 있고, `courses/` 는 비어 있습니다(`courses/.gitkeep`).

## 프로토콜 요약 (출처)

| 항목 | 값 | 출처 |
|---|---|---|
| Zwift Trainer Service | `00000001-19CA-4651-86E5-FA29DCDD09D1` (Async `…0002` notify / Control Point `…0003` write / SyncTx `…0004` indicate) | Makinolo "Zwift Trainer protocol"(2024-10-20), swift-gears, Zwift 특허 EP4478753 |
| RideOn 핸드셰이크 | SyncRX에 `52 69 64 65 4F 6E`("RideOn") → SyncTx로 같은 바이트 에코 | Makinolo, swift-gears |
| HubRidingData `0x03` | field1 Power, field2 Cadence, field3 SpeedX100, field4 HR, field5/6 Unknown | Makinolo (예시 `03 08 be 01 10 50 …` → 190W / 80rpm / 8.29 / HR 0) |
| HubCommand Physical `0x04` field 5 | GearRatioX10000=2, BikeWeightx100=4, RiderWeightx100=5 | Makinolo 예시 `04 2A 08 10 00 20 81 05 28 C4 3B`, swift-gears |
| HubCommand Simulation `0x04` field 4 | InclineX100=2 (sint32 ZigZag, %×100), CWa=3 (5100), Crr=4 (400) | Makinolo, swift-gears `flatRoad`, qdomyos 예시 `04 22 02 10 1A`(ZigZag 26 → 0.13%) |
| Click V2 활성화 | `52 69 64 65 4F 6E 02 03` → `00 08 00` → `00 08 10` → (300ms) `FF 04 00` | zwiftboard, ClickTamer, FreeShift, openzclick |
| keepalive / 유휴 리셋 | 3초마다 `RideOn`, Async 프레임 55초 없으면 `18`(Pod reset), 15초 무응답 시 재연결 | qdomyos PR #4743/#5551, zwiftboard, FreeShift |
| 키패드 `0x23` | field1 = 32bit 비트맵(active-low, 0=눌림): `+`=0x1000, `B`=0x0020, `A/Y/Z`=0x10/0x40/0x80, `Minus`=0x0100 (`Z`=수동 2×12단 앞변속 토글) | Makinolo "Zwift Ride protocol", openzclick 실측 캡처, FreeShift |
| **HubCommand PowerTarget `0x04` field 3 (ERG, v9)** | `04` + field 3 `varint`(와트): `195W → 04 18 C3 01` (Zwift ERG 실제 트래픽도 `04 18 <uleb128 watts>`) | Makinolo "Zwift Trainer protocol" `optional uint32 PowerTarget = 3`, qdomyos `zwift_hub.proto`, Berg0162/Kickr-Virtual-Shifting `processZwiftSyncRequest`(0x04/0x18 → 대상 전압 그대로 watts), ZRKC `TrainerCodec.powerTarget`("하드웨어 미검증" 주석) |
| **FTMS Set Target Power `0x05` (ERG 보조, v9)** | Fitness Machine Service `0x1826` / Control Point `0x2AD9`: Request Control `00` → `80 00 01` · Set Target Power `05 <sint16 LE W>` (예: 200W `05 C8 00`) → `80 05 01` | Bluetooth SIG FTMS 4.16 (Table 4.15), opulion FTMS 가이드 |
| Zwift 24단 기어비 | 0.75 0.87 0.99 1.11 1.23 1.38 1.53 1.68 1.86 2.04 2.22 2.40 2.61 2.82 3.03 3.24 3.49 3.74 3.99 4.24 4.54 4.84 5.14 5.49 | Zwift Insider, SHIFTR, swift-gears |
| SRAM XG-1270 10-33T 카세트 | 10-11-12-13-14-15-17-19-21-24-28-33 (12단) | SRAM 공식 스펙, HLC / True Bicycles / Bikeinn 카탈로그 |
| Heart Rate Service `0x180D` / Heart Rate Measurement `0x2A37` | flags bit0: 0 → uint8 HR @1, 1 → uint16 LE HR @1..2 (bit1–2 센서 접촉, bit3 Energy, bit4 RR) | Bluetooth SIG GATT Specification Supplement / Heart Rate Service 1.0 |
| FTMS Indoor Bike Data `0x2AD2` (페달링 감지용 파서) | flags(uint16 LE) bit0=1 이면 Instantaneous Speed 없음(More Data) · bit1 평균 속도(0.01 km/h) · bit2 Instantaneous Cadence(0.5 rpm) · bit3 평균 케이던스 · bit4 총 거리(uint24 m) · bit5 저항(sint16) · bit6 Instantaneous Power(sint16 W) · bit7 평균 파워 | Bluetooth SIG Fitness Machine Service 1.0 |

## 테스트 (로컬 사본 기준)

```bash
python3 tests/test_all.py
```

- esprima 4.0.1 로 `<script>` 구문 검사
- QuickJS 로 Core(순수 함수) 실행 후 394개 단위 테스트(바이트 단위 인코더/디코더, GPX·경사 평활화, 물리 모델, TCX/CSV, **FIT Activity 바이너리 — 헤더·헤더/파일 CRC-16·정의/데이터 메시지·scale/offset/semicircles/epoch 역변환·무효 센티널·normalized_power**, 엣지 트리거, SRAM 프리셋·정렬·조합 라벨·저장값 이전, **시퀀셜 16단 테이블·앞변속 1회(9단 33×13 → 10단 46×17)·크로스체인 제외·최대단 clamp·기어비 최근접 매핑**, **수동 2×12단 프리셋·33T/46T 앞변속·Z(0x0080) 엣지/debounce·(frontIdx, 단수) 왕복 매핑·GearRatioX10000**, 데모 코스 남산 좌표, Heart Rate Measurement `0x2A37` uint8/uint16/비정상값 파싱·hrSummary, **v8 페달링 감지 임계값·노이즈/관성 잔여 속도 무시·FTMS `0x2AD2` 파서·자동 시작/3초 유예 후 자동 일시정지/재페달링 재개/수동 일시정지 우선/토글 OFF 상태 머신·오토포즈 제외 .fit 기록 일관성**, **v10 워크아웃 속도·누적 거리 표시(formatSpeedKmh/formatDistanceKm·화면 문자열=FIT/TCX/CSV 값 일치·190W 평지 주행 시뮬·저장 flush·3열×2행 지표 타일)**, **v11 보관함 매니페스트 파싱/정규화·안전 상대 경로·오류 폴백·매니페스트–.zwo 일치·1024px 전체 남은 시간 타일 폭**)
- `tests/test_all.py` 에 자체 엄격 FIT 디코더를 포함해 바이트 단위로 검증하며, Garmin 공식 `garmin-fit-sdk` · `fitparse` 가 설치되어 있으면 같은 파일을 두 디코더로도 교차 파싱합니다(2026-12-26: garmin-fit-sdk 21.223.0 `check_integrity()` 통과·decode 오류 0건, fitparse 1.2.0 파싱 성공). 결과 파일: `tests/sample_output.tcx`, `tests/sample_output.csv`, `tests/sample_output.fit`

## 알려진 한계 (v2)

- 실제 KICKR MOVE / Click V2 하드웨어 미검증 — 커뮤니티 역공학 문서 기반 구현이며, 로그 패널로 프레임을 바로 확인·매핑 수정 가능.
- BLE 심박계도 표준 GATT 프로토콜(파서 단위 테스트만 검증) 기준 구현이며 실기기 연동은 미검증입니다.
- 왼쪽 Click V2 포드는 Zwift 앱의 24시간 언락이 필요(오른쪽 `+`/`B`만으로 변속 가능하도록 설계).
- 가상 속도는 단순 1D 물리 모델(CdA 0.51 m², Crr 0.004, 구동효율 97%)로 계산합니다.
- FIT 파일은 Garmin 공식 SDK와 커뮤니티 디코더(fitparse) 파싱까지 검증했으며, 가민 커넥트·스트라바·Intervals.icu 실제 업로드는 미검증입니다. `manufacturer=255`(development)라 가민 커넥트에서는 기기명이 표시되지 않고 Training Effect·VO₂ Max 같은 Garmin 기기 전용 지표는 제공되지 않습니다. `record.grade`(sint16, scale 100)와 `enhanced_altitude`/`enhanced_speed` 필드는 표준 프로파일 필드이며, 30초 미만 라이딩의 `normalized_power` 는 무효값(`0xFFFF`)으로 기록됩니다.
- 지도 타일은 온라인일 때만 표시됩니다. 오프라인에서는 SVG 경로 폴백만 보이고, 타일 전환(다크/밝게)은 온라인일 때 반영됩니다.
- 실기기 트레이너 연결은 Zwift Trainer Service(`0002`/`0003`)의 `HubRidingData`(power·cadence)를 사용하며, FTMS `Indoor Bike Data 0x2AD2` 파서(`Core.parseIndoorBikeData`)는 순수 함수로 제공하고 단위 테스트만 검증했습니다(실제 FTMS GATT 구독 경로는 연결하지 않음). v8 페달링 감지·오토포즈의 실기기 동작(트레이너 0W/0rpm 시 자동 일시정지, 재페달링 시 재개)은 아직 실기기에서 검증하지 않았습니다.
- **워크아웃 ERG 실제 전송은 실기기(KICKR MOVE) 미검증입니다.** 앱은 트레이너가 FTMS Control Point(`0x2AD9`)를 노출하면 `Request Control → Set Target Power(0x05)`를 쓰고, 없거나 거부·응답 없음이면 Zwift `HubCommand PowerTarget(0x04 field 3, 와트)`로 대체합니다. `04 18 <watts>`는 Makinolo 문서와 Berg0162의 Zwift 트래픽 파서로 확인된 규격이지만, KICKR MOVE 펌웨어가 이 명령을 ERG로 받아들이는지는 실기기 테스트가 필요합니다(로그에서 `FTMS Set Target Power …` 또는 `트레이너 ERG 목표 … (Zwift HubCommand PowerTarget 0x04 field 3)` TX 바이트로 확인).
- `.zwo` `Cooldown`은 `PowerLow`=시작, `PowerHigh`=끝(램프다운) 규격으로 해석합니다(예: `PowerLow 0.704 → PowerHigh 0.44` = 160W→100W). `IntervalsT`는 반복마다 On/Off 구간으로 펼쳐 그래프·스킵 대상이 됩니다.
- 내장 데모 코스의 좌표는 OpenStreetMap 남산 도로 형상을 약 10 m 허용오차로 단순화한 근사값입니다.
- **v11 보관함(`📚 보관함`·`↻`)은 로컬 HTTP 서버와 데스크톱 브라우저에서 검증했고, 아이패드 Bluefy 실기기에서는 아직 확인하지 않았습니다.** 보관함 `fetch`는 같은 출처의 상대 경로(`./library.json`, `./workouts/…`)만 사용하며 외부 서버에 의존하지 않습니다.

## 라이선스 / 사용

개인용 프로토타입입니다. `index.html`을 그대로 호스팅하며, 지도 라이브러리(Leaflet, BSD-2-Clause)와 타일(© Esri — Esri, DeLorme, NAVTEQ / © OpenStreetMap contributors) 외에는 외부 라이브러리를 사용하지 않습니다.
