# MyToDo

바이브코딩 입문용 **할 일 목록** 정적 웹앱입니다. **Samsung One UI** 개발자 문서의 구조·색·테마 개념을 참고해 스타일을 잡았고, **추가·삭제·통계·테마**는 **바닐라 JavaScript**(`script.js`)로 처리합니다. 외부 라이브러리는 사용하지 않습니다.

## 기술 스택

- HTML5, CSS3(사용자 선호 `prefers-color-scheme` + `data-theme` 수동 테마)
- JavaScript(ES5 호환 위주 API: `DOMContentLoaded`, 이벤트 위임 등)

## 구성

- **상단 바**: **라이트 / 다크** 전환(우측). 저장 전에는 **OS 테마**를 따르고, 선택 후 **`localStorage`** 키 `mytodo-theme`에 `light` / `dark`가 저장됩니다.
- **제목·설명** → **입력 + 추가** → **통계 패널**(전체 → 완료 → 진행 중).
- **통계**: `#todo-list` 안의 **`li` 개수**를 전체로, 각 행의 **체크박스**로 완료 수를 세고, **진행 중 = 전체 − 완료**로 계산합니다. HTML에 적힌 초기 숫자는 표시용이며, **페이지 로드 시 `script.js`가 DOM을 읽어 덮어씁니다.** 체크 변경·추가·삭제 시마다 갱신됩니다.
- **통계 — 진행 중**: 라벨 **「진행 중」**(`stats-panel` 세 번째 행의 `dt`)은 **`font-weight: 800`** 등으로 굵게 표시합니다. **수치**(`#stat-active`)는 기존처럼 **굵게·붉은색**(`--stat-progress`: 라이트 `#b71c1c`, 다크 계열 `#ff5252`).
- **목록**: 샘플 2건(완료 1, 미완료 1) 포함. **완료 체크** 시 체크박스는 **녹색**(`--checkbox-done`: 라이트 `#2e7d32`, 다크 계열 `#66bb6a`)으로 채워지고, 체크 마크는 흰색입니다. 미완료·호버 링 등은 기존 파란 **컨트롤 활성** 톤을 유지합니다. 취소선은 CSS.

## 동작 (`script.js`)

| 기능 | 설명 |
| ---- | ---- |
| 통계 | `collectStats` → `#todo-list li` 및 `input.todo-item__check` 기준 |
| 추가 | 빈 문자열 제외 후 `li` 생성, `textContent`만 사용 |
| 삭제 | 이벤트 위임으로 해당 행 제거 |
| 테마 | `html[data-theme]` + `localStorage` |

## 반응형

| 구간(대략) | 요약 |
| ----------- | ---- |
| ~599px | 단일 열, 최대 너비 약 420px |
| 600px~ | 너비·패딩 확대 |
| 900px~ | 한 열, 최대 ~640px |
| 1024px~ | 2열(왼쪽 sticky: 제목·입력·통계·테마 / 오른쪽 목록) |
| 1440px~ | 최대 ~1200px |
| 넓고 낮은 창 | sticky 완화 |

## 파일

| 파일 | 역할 |
| ---- | ---- |
| `index.html` | UI 마크업, `composer-form`, `todo-list`, 통계 id |
| `style.css` | 디자인 토큰, 테마, 반응형, 통계(진행 중 라벨·수치), 완료 체크 녹색(`--checkbox-done`) |
| `script.js` | 통계·할 일·테마 로직 |
| `README.md` | 본 문서 |

## 실행

1. `index.html`을 브라우저로 연거나, **Live Server** 등으로 같은 폴더에서 서빙합니다.
2. `index.html`, `style.css`, `script.js`는 **한 디렉터리**에 두어야 합니다.

## Git / GitHub

로컬에서 커밋한 뒤 GitHub에 올리려면 원격을 추가하고 푸시합니다.

```bash
cd myTodo-app
git init   # 이미 저장소면 생략
git add .
git commit -m "Initial commit: MyToDo 할 일 앱"
git branch -M main
git remote add origin https://github.com/<사용자>/<저장소>.git
git push -u origin main
```

## 다음 단계(선택)

`localStorage`로 목록 유지, 항목 편집, 필터, 단축키 등.
