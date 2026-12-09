# 유리 내풍압 검토 — Codex 플러그인 (초안 0.1.1)

Codex에서 유리 내풍압 검토를 하게 해 주는 플러그인입니다. 계산은 스콘랩 서버가 하고, **직원 PC에는 프로그램을 설치하지 않습니다.** 플러그인은 작업 안내(스킬)와 스콘랩 서버 연결 주소만 담고 있습니다. 비밀값은 들어 있지 않습니다.

> 초안입니다. 지금은 **확인된 유리판 값으로 WGD 계산**만 됩니다. 도면을 올려 서버가 판독까지 하는 기능은 서버 쪽 연결이 준비된 뒤 추가됩니다.

## 들어 있는 것

| 파일 | 역할 |
|---|---|
| `.codex-plugin/plugin.json` | 플러그인 이름·설명·시작 예시 |
| `.mcp.json` | 스콘랩 WGD 계산 서버 주소 (`https://smart-con-lab.com/wgd-mcp/mcp`, 스콘랩 로그인(client_id `sconlab-glass-codex`, WGD 권한), 계산만) |
| `skills/glass-wind-review/SKILL.md` | Codex가 따를 작업 순서와 금지 사항 |

## 설치

저장소 맨 앞의 [설치 안내](../../README.md)를 따릅니다.

## 써 보기

- "유리 내풍압 검토 시작해 줘. 먼저 무엇이 필요한지 알려 줘."
- "외부 5mm+내부 5mm 복층유리, 1200x1500, 4변 지지, 정압 2.1kPa·부압 -2.6kPa로 강도와 처짐 계산해 줘."

결과는 계산값이며 설계 승인이 아닙니다. 담당 검토자가 확인한 뒤 사용합니다.

## 아이콘 출처

`assets/icon.svg`·`icon.png`는 [Lucide](https://lucide.dev) 아이콘 디자인 규칙(24 격자, 선 2, 둥근 끝)을 따라 새로 그렸고, 화살표 모양은 Lucide `arrow-right`를 참고했습니다. Lucide는 ISC 라이선스입니다(https://lucide.dev/license).
