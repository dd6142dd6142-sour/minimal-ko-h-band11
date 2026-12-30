# MinimalKoH_Band11

Minimal horizontal digital watchface for the **Xiaomi Smart Band 11** (212 × 520 AMOLED).
한 줄 가로 배열이 화면 폭을 꽉 채우는 미니멀 가로형 디지털 워치페이스입니다.

![cover](cover.png)

## Features / 기능

- Time: one-line `HH MM` (white hour, grey minute, Sofia Sans Extra Condensed) — 한 줄 가로 배열 시간, 흰색 시·그레이 분
- Date: `MM/DD` + Korean weekday (일~토) — 월/일 + 한글 요일
- Top bar: lightning icon + battery level 0–100% — 상단 번개 아이콘 + 배터리 잔량
- Pure-black AMOLED background — 순수 블랙 배경
- No AOD (always-on display) — AOD 없음 (화면이 꺼지면 밴드 기본 동작을 따릅니다)

## Supported devices / 지원 기기

| Device | ID |
| --- | --- |
| Xiaomi Smart Band 11 | `xmb11` |

Tested on a real Xiaomi Smart Band 11. / 샤오미 스마트 밴드 11 실기기에서 설치·표시 확인 완료.

## Files / 파일

| File | Description |
| --- | --- |
| `band11_watchface_ko_horiz_v2.bin` | Watchface package for Band 11 (native `.bin`) |
| `manifest_v2.json` | AstroBox v2 resource manifest |
| `manifest.json` | Legacy v1 manifest |
| `icon.png` | 500 × 500 icon |
| `cover.png` | 1200 × 800 cover (3:2) |
| `preview_01_device.png` | Preview: device mock-up |
| `preview_02_states.png` | Preview: states grid |
| `preview_03_details.png` | Preview: detail cards |

## Version / 버전

- `1.0.0` (versionCode `65536`)

## Fonts / 글꼴

Sofia Sans Extra Condensed, Noto Sans KR — both licensed under the SIL Open Font License 1.1.

## Author / 작성자

haruhana
