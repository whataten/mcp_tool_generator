<p align="center">
  <img src="docs/banner.svg" alt="우수상 — Self-Evolving MCP Platform · POSCODX '26 2H 전사 AX 해커톤" width="100%">
</p>

# MCP Tool Generator

**기록된 브라우저 작업을 MCP tool로 만들어, LLM이 레거시 시스템을 직접 조작하게 합니다.**

> 🏆 **POSCODX '26 2H 전사 AX 해커톤 — 우수상** · Team SEMP
> 발표자료: [`Self-Evolving_MCP_Platform.html`](Self-Evolving_MCP_Platform.html)

---

## 무엇을 푸는가

사내 시스템용 Agent를 만들어도, **실제 등록·저장은 결국 사람이 손으로** 해야 합니다.
레거시 시스템에 연동 API가 없기 때문입니다. 새로 만들려면 개발·보안심의·예산이
선행되어야 해서, 노무비 입력이나 증명서 발급 같은 소규모 반복 업무는 우선순위에서
영원히 밀립니다.

**그래서 API를 기다리는 대신, 사람이 하던 브라우저 조작을 그대로 재현합니다.**
업무를 한 번 시연해 기록하면 그것이 MCP tool이 되고, MCP를 지원하는 어떤 Agent에서도
자연어로 호출할 수 있습니다.

이 저장소는 그 중 **실행기(Executor) + MCP 서버** 부분입니다. 기록된 시나리오 JSON을
읽어 Selenium으로 재현하고, MCP 표준으로 노출합니다.

---

## 핵심 아이디어

> **레코딩 JSON 하나 = MCP tool 하나.** 단, JSON이 코드로 변환되지는 않습니다.

| | 동작 |
|---|---|
| 서버 기동 시 | JSON을 검증해 데이터로 적재하고, tool 목록으로 등록 |
| tool 호출 시 | **하나의 공통 실행기**가 그 데이터를 해석하며 브라우저를 조작 |

레코딩이 100개로 늘어도 **실행 코드는 늘지 않습니다.** 해석할 데이터가 하나 더 생길 뿐이고,
액션을 하나 고치면 모든 레코딩에 동시에 반영됩니다.

```
[등록]  recordings/*.json  ──검증──▶  tool 목록 등록       (브라우저 안 뜸)

[실행]  자연어 요청 ──▶ LLM ──tools/call──▶ 실행기 ──▶ Selenium ──▶ 레거시 시스템
                                              └──▶ 결과 JSON + 화면 캡처
```

---

## 시작하기

```bash
pip install -r requirements.txt
python server.py
```

`server.py` 하나로 레코딩 스캔 · 검증 · tool 등록 · MCP 서버 기동이 전부 끝납니다.
MCP 클라이언트(Claude Desktop 등)에 등록해 쓰거나, 직접 MCP 클라이언트를 붙여도 됩니다.

**바로 확인해보기** — 저장소에 포함된 테스트 픽스처로 전 과정을 돌려볼 수 있습니다.

```bash
# 터미널 1 — 테스트용 웹페이지
cd test_page && python -m http.server 8000

# 터미널 2
python scripts/manual_test.py    # 인터프리터만 (MCP 없이)
python scripts/mcp_e2e_test.py   # 실제 MCP 프로토콜까지
```

요구사항: Python 3.13 · Edge 또는 Chrome

---

## 레코딩 JSON

규격 전문은 [`docs/recordings_rule.md`](docs/recordings_rule.md)에 있습니다.

```json
{
  "id": "place_purchase_order",
  "name": "Place Purchase Order",
  "description": "SKU로 품목을 검색하고 수량을 입력해 발주를 제출합니다.",
  "start_url": "https://example.com/orders",
  "variables": {
    "sku": { "type": "string", "required": true, "description": "발주할 품목의 SKU" }
  },
  "steps": [
    { "id": "enter_sku", "action": "input",
      "target": { "selectors": [{ "type": "css", "value": "#sku-input" }] },
      "value": { "type": "variable", "name": "sku" } },
    { "id": "click_search", "action": "click",
      "target": { "selectors": [{ "type": "css", "value": "#search-btn" }] } }
  ],
  "outputs": ["order_no"]
}
```

`variables`가 그대로 **tool의 입력 파라미터**가 되고, `description`은 LLM이 tool을 고르는
근거가 됩니다.

### 지원 액션

| 분류 | 액션 |
|---|---|
| 탐색 · 탭/창 | `navigate` `back` `forward` `reload` `open_tab` `switch_tab` `close_tab` `resize_window` |
| 마우스 · 키보드 · 폼 | `click` `dblclick` `right_click` `hover` `drag_and_drop` `input` `clear` `key_press` `select_option` `check` `uncheck` `radio_select` `upload_file` |
| 다이얼로그 · 컨텍스트 | `alert` `iframe_enter` `iframe_exit` `scroll` `focus` `blur` |
| 추출 · 검증 | `extract` `assert` `screenshot` `wait` |

### 실제 시스템에서 버티기 위한 것들

레거시 시스템을 상대하며 하나씩 부딪혀 해결한 것들입니다.

- **셀렉터 폴백** — 한 요소에 여러 셀렉터를 두고 순서대로 시도. 문법이 깨졌거나 모르는
  타입이면 건너뛰고 다음 것으로
- **숫자 id 자동 교정** — `#73456`은 CSS 문법 위반이라 `[id="73456"]`으로 변환
- **숨은 요소 클릭** — 포털이 창을 띄울 때 쓰는 보이지 않는 런처 앵커 대응
- **다이얼로그 처리** — `alert`/`confirm`/`prompt`를 명시적·자동 양쪽으로 처리
- **새 창 추적** — 탭 레지스트리로 팝업을 이름에 묶고 focus 전환
- **중첩 iframe · contenteditable** — 메일 편집기 같은 구조에 입력
- **실패 진단** — 어느 스텝에서 어떤 셀렉터로 찾았는지 + 그 순간 화면 캡처

---

## 결과 형태

```json
{
  "scenario_id": "place_purchase_order",
  "status": "success",
  "results": { "order_no": "PO-2026-000317" },
  "failed_step": null,
  "step_log": [{ "step_id": "enter_sku", "status": "success", "duration_ms": 45 }],
  "screenshot_path": "screenshots/place_purchase_order_final_....png",
  "browser": { "browser_version": "131.0.2903.146", "driver_version": "131.0.2903.146" }
}
```

실패해도 **항상 이 형태로** 돌아옵니다. 브라우저가 아예 안 뜨는 경우까지 포함해서요.

---

## 설계상의 안전장치

| 결정 | 이유 |
|---|---|
| **로그인은 사람이 직접** | 자격증명을 저장하지 않기 위해. 자동 로그인 설계를 폐기하고 재설계했습니다 |
| **되돌릴 수 없는 동작 앞에 승인** | tool별 실행 전 승인 설정 (HITL) |
| **레코딩은 데이터로만 취급** | 코드 생성·`eval` 없음. 계산식도 허용된 함수만 |
| **오프라인 동작** | 드라이버·패키지를 미리 받아두면 외부 통신 없이 동작 |
| **하나가 깨져도 전체는 유지** | 잘못된 레코딩 1개가 나머지 tool을 막지 않음 |

---

## 문서

| 문서 | 내용 |
|---|---|
| [`ARCHITECTURE.md`](ARCHITECTURE.md) | 코드 구조, 흐름, 확장 지점, 깨뜨리면 안 되는 규칙 |
| [`INTERNAL_TEST_GUIDE.md`](INTERNAL_TEST_GUIDE.md) | 설치부터 실행·문제 해결까지 운영 가이드 |
| [`docs/recordings_rule.md`](docs/recordings_rule.md) | 레코딩 JSON 규격 명세 |

## 구성

```
server.py              조립 + MCP stdio 서버 기동
├─ recording_loader.py   recordings/*.json 스캔·검증
├─ schema.py             JSON 규격 (Pydantic)
├─ mcp_registration.py   MCP tool 등록·호출 수신
├─ interpreter.py        스텝 순회, 에러 정책, 결과 조립
├─ selenium_runner.py    실제 브라우저 조작
├─ result_models.py      결과 JSON 형태
└─ config.py             환경변수 읽기·검증
```

---

<sub>POSCODX '26 2H 전사 AX 해커톤 우수상 · Team SEMP</sub>
