# 유리 내풍압 검토 — Codex 플러그인 설치 안내

Codex에서 "유리 내풍압 검토"를 쓰게 해 주는 플러그인입니다. 계산은 스콘랩 서버가 합니다. **PC에 프로그램을 따로 설치하지 않습니다.** 이 저장소에는 작업 안내 글과 서버 주소만 들어 있습니다.

> VS Code 같은 개발 도구 안의 Codex에서는 플러그인이 안 됩니다. **Codex 앱** 또는 **Codex CLI(명령창)** 에서 씁니다.

## Codex 앱에서

1. 왼쪽 메뉴에서 **플러그인** 화면을 열고 **마켓플레이스 추가(Add marketplace)** 를 누릅니다.
2. 주소(Source) 칸에 `munki4562-cmyk/sconlab-glass-plugin` 을 넣고 추가합니다.
3. 목록에 나온 **유리 내풍압 검토** 를 설치하고, **새 대화**를 엽니다.

## Codex CLI(명령창)에서

1. 아래 줄을 붙여 넣고 Enter를 누릅니다.
   ```
   codex plugin marketplace add munki4562-cmyk/sconlab-glass-plugin
   ```
2. 이어서 아래 줄을 붙여 넣고 Enter를 누릅니다.
   ```
   codex plugin add glass-wind-review@sconlab-glass
   ```
3. Codex를 새로 열고 시작합니다.

## DWG 도면을 쓰려면 (선택)

DWG 도면을 Codex가 읽게 하려면 PC에 **ODA File Converter**(무료) 설치를 권장합니다. 설치는 선택이며, 설치하지 않으면 도면을 PDF나 DXF로 주면 됩니다. 계산은 그대로 스콘랩 서버가 합니다.

- 공식 내려받기: https://www.opendesign.com/guestfiles/oda_file_converter (Windows 10 이상 64비트는 Windows용 설치 파일)
- 설치하면 Codex가 DWG를 같은 PC 안에서 DXF로 바꿔 읽습니다. 도면을 서버로 보내 변환하지 않습니다.
- 설치하지 않은 PC에서 DWG를 주면 Codex가 "ODA를 설치하시겠어요, PDF로 주시겠어요?"라고 묻습니다. 허락 없이 설치하지 않습니다.

## 써 보기

- "유리 내풍압 검토 시작해 줘. 먼저 무엇이 필요한지 알려 줘."
- "외부 5mm+내부 5mm 복층유리, 1200x1500, 4변 지지, 정압 2.1kPa·부압 -2.6kPa로 강도와 처짐 계산해 줘."

결과는 계산값이며 설계 승인이 아닙니다. 담당 검토자가 확인한 뒤 사용합니다.

## 새 버전 받기

- 앱: 플러그인 화면에서 마켓플레이스를 새로 고칩니다.
- CLI: `codex plugin marketplace upgrade`
