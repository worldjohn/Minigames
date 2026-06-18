# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트 개요

빌드 도구·외부 의존성·프레임워크 없이 순수 HTML, CSS, JavaScript로 구현된 5가지 브라우저 미니 게임 모음.

## 실행 방법

`.html` 파일을 브라우저에서 직접 열면 됩니다. 서버 불필요.

- **허브**: `index.html` — 게임 선택 홈페이지
- **게임**: `minesweeper.html`, `snake.html`, `2048.html`, `memory.html`, `breakout.html`

빌드·린트·테스트 명령 없음.

## 아키텍처

모든 게임은 **단일 HTML 파일**로 완결됩니다 (HTML + `<style>` + `<script>`). 상태는 파일 최상위 변수에 저장하며, 모듈·import·외부 스크립트 없음.

### 네비게이션 패턴

각 게임 페이지는 `.top-bar` 내 `<a href="index.html">← 홈</a>` 버튼을 포함합니다. 허브(`index.html`)는 각 게임을 `<a href="[game].html">` 카드로 연결합니다.

### 디자인 시스템 (`index.html` · `minesweeper.html`)

`:root`에 정의된 CSS 커스텀 프로퍼티:
```css
--primary: #1a1a2e   /* 페이지 배경 */
--surface: #16213e   /* 카드·패널 배경 */
--accent:  #e94560   /* 주요 강조색 (빨강-핑크) */
--gold:    #f5a623   /* 보조 강조색 (골드) */
--text:    #eaeaea
--muted:   #8892a4
```
개별 게임 페이지는 고유 테마색 사용 (뱀: 녹색, 2048: 베이지, 짝 맞추기: 보라, 벽돌 깨기: 청록).

### 게임별 핵심 구현

**`minesweeper.html` — 지뢰 찾기**
- 보드는 `board[][]` 평면 배열, 각 셀은 `{mine, revealed, flagged, question, adj}` 객체.
- 지뢰는 첫 클릭 시 `placeMines(safeR, safeC)`에서 배치 — 첫 클릭 좌표 기준 3×3 영역은 안전 보장.
- 빈 칸 연쇄 오픈은 재귀 `revealFlood(r, c)`.
- 난이도는 `DIFFICULTIES` 객체에서 `easy / medium / hard` 세 가지 프리셋으로 관리.

**`snake.html` — 뱀 게임**
- `requestAnimationFrame` 대신 `setInterval` 루프 사용. 5점마다 인터벌을 단축해 속도 증가.
- `dir`(현재 방향)과 `nextDir`(다음 틱 방향)을 분리해 같은 틱 내 180° 반전 방지.
- 캔버스 400×400, 20×20 격자, 셀 크기 20px.

**`2048.html` — 2048**
- 그리드는 4×4 중첩 배열. 4방향 이동 모두 `slideRow()`(왼쪽 슬라이드) 하나로 처리 — `transpose()`와 배열 `reverse()`를 조합해 방향별 병합 로직 중복 없음.
- 최고점은 `localStorage` 키 `2048_best`에 저장.

**`memory.html` — 짝 맞추기**
- 4×4 격자, 이모지 8쌍. `.card-inner`에 CSS 3D `rotateY(180deg)`로 플립 애니메이션 구현.
- `locked` 플래그로 두 장이 열린 상태에서 세 번째 클릭 차단.
- 타이머는 게임 시작 후 첫 번째 카드 뒤집기 시점에 시작.

**`breakout.html` — 벽돌 깨기**
- `requestAnimationFrame` 루프. 스페이스바로 `paused` 플래그 토글해 일시정지.
- 패들 충돌 시 공의 속도 크기(`Math.hypot`)를 유지한 채 `Math.sin/cos`로 반사각(±60°) 계산.
- 벽돌 충돌 방향은 상하·좌우 겹침 중 최솟값으로 판별.

## UI 언어

모든 사용자 표시 텍스트는 **한국어**. 새 UI 문자열도 한국어로 작성.
