# DUOBACK React

> **이 프로젝트는 [DUOBACK Fit](https://github.com/lyh6763/duoback-fit)으로 리뉴얼되었습니다.**
> 기획부터 다시 설계해 Next.js 16 · TypeScript로 새로 만들었습니다 — 체형 기반 의자 추천(Fit Finder), 비교, 매장 안내.
> 배포: https://duoback-fit.vercel.app
>
> 아래는 리뉴얼 이전 버전(React SPA 쇼핑몰)의 기록입니다.

듀오백 브랜드 쇼핑몰을 React SPA로 재구성한 포트폴리오 프로젝트입니다. 기존 정적 페이지의 브랜드 톤과 상품 탐색 흐름을 유지하면서, 라우팅, 상품 필터링, 검색 모달, 장바구니 상태 관리를 React 컴포넌트 중심으로 분리했습니다.

이 저장소는 공식 판매·고객지원 사이트가 아닌 독립 포트폴리오입니다. 가격과 사양은 2026-10-14 듀오백 공식몰의 기본 판매가와 치수 도면에서 옮긴 스냅숏이고, 사양표 항목마다 원문 링크를 달았습니다. 공식 자료에서 찾지 못한 값은 `—`로 표시하며, 제품 사진은 참고 이미지입니다. 실제 결제·주문 전송·A/S 접수는 제공하지 않습니다. 주문 내용 확인은 장바구니를 보존하는 체험이고, A/S 입력 내용은 전송하거나 저장하지 않습니다. 검증되지 않은 리뷰 통계·인증·판매 순위·연혁·매장 연락처는 공개 화면에서 제거했습니다.

## 개요

- 프로젝트 유형: React 기반 이커머스 UI 리디자인
- 역할: UI 퍼블리싱, 컴포넌트 구조 설계, 상품/장바구니 인터랙션 구현
- 주요 화면: 홈, 제품 목록, 제품 상세, 모델 비교, 장바구니, 선택 가이드(브랜드), 구매 전 확인(고객지원)
- 주요 목표: 브랜드 첫인상 강화, 제품 탐색 흐름 개선, 상태 기반 쇼핑 인터랙션 구현

## 주요 기능

- `react-router-dom` 기반 페이지 라우팅(`HashRouter`)
- 예산·조건 탐색: 카테고리와 예산 상한(직접 입력 또는 15·20·35·50만원 이하)으로 후보를 좁히고, 등록순·가격순 정렬과 그리드/리스트 보기를 고른다. 조건은 URL 쿼리에 남아 공유·뒤로 가기에도 유지된다.
- 모델 비교(최대 3개): 목록과 상세에서 담고 하단 트레이로 확인한 뒤, `/compare`에서 가격·좌판 높이·팔걸이 등을 나란히 보거나 차이 나는 항목만 본다. 비교 목록은 현재 탭의 `sessionStorage`에 저장된다.
- 제품 상세: 각도별 참고 이미지 갤러리, 참고 이미지 색상·수량 선택, 방향키·Home/End로 이동하는 탭, 출처 링크가 달린 사양표
- `localStorage` 기반 장바구니 저장, 수량/삭제/합계 계산, 결제 없이 주문 내용만 확인하는 체험
- 제품명/키워드 기반 검색 모달(포커스 가두기, `Escape`로 닫으면 원래 버튼으로 포커스 복귀)
- 모바일 메뉴(포커스 가두기, `Escape`로 닫기)와 반응형 레이아웃
- 공통 구매 전 확인 안내, FAQ 아코디언, A/S 입력 체험, 매장 방문 체크리스트

## 기술 스택

- React 19
- Vite 8
- React Router 7
- CSS Modules 없이 페이지/기능별 CSS 분리, 캐스케이드 계층(`@layer`)으로 우선순위 정리
- ESLint

## 폴더 구조

```text
src/
  components/        공통, 홈, 상품, 상세, 장바구니, 비교 트레이 컴포넌트
  context/           장바구니·비교 Context
  data/              카테고리, 상품(공식몰 스냅숏), 구매 전 확인 안내 데이터
  pages/             라우트 단위 페이지
  styles/            전역, 페이지별, 반응형 스타일
  utils/             가격 포맷, 에셋 경로, 탐색·비교, 장바구니 값 정규화
tests/               node:test 기반 데이터·탐색 테스트
scripts/build.mjs    비ASCII 경로 빌드 우회 스크립트
docs/                점검·개선 기록, 가격 출처 스냅숏
```

## CSS 계층

`src/main.jsx`가 맨 먼저 불러오는 `src/styles/reset.css` 맨 위에서 계층 순서 `@layer reset, tokens, base, components, utilities`를 정합니다(2026-11-30). 뒤 계층은 선택자 우선순위와 상관없이 앞 계층을 이깁니다.

| 계층 | 들어 있는 것 |
| --- | --- |
| reset | `reset.css` 전체(브라우저 기본값 초기화, 움직임 줄이기) |
| tokens | `common.css`의 `:root` 디자인 토큰 |
| base | `common.css`의 `body`·`html`·`h1`~`h4`·`p` 기본값 |
| components | `common.css`의 나머지와 다른 스타일 파일 10개 전체. `main.jsx`가 불러오는 순서대로 겹칩니다 |
| utilities | `common.css`의 보조 클래스(`.is-hidden`·`.is-visible`·`.text-*`·`.visually-hidden`) |

- 선언은 그대로 두고 위치와 들여쓰기만 바꿨습니다. 넣기 전에 우선순위가 뒤집힐 수 있는 규칙이 없는지 확인했습니다: 우선순위 0인 선택자, `reset.css`의 `button:focus { outline: none }`보다 약한 포커스 규칙, `:root` 밖의 토큰 재정의, 다른 계층에 흩어진 같은 이름의 `@keyframes`.
- 빌드 결과(`dist/assets/*.css`)에서는 압축 도구가 같은 이름의 계층 블록을 하나로 합치고, 계층이 처음 나오는 순서가 선언과 같아 순서 선언 줄을 뺍니다. 우선순위는 같습니다.
- `src/App.css`·`src/index.css`는 어디서도 불러오지 않는 파일이라 계층에 넣지 않았습니다.
- `@layer`를 모르는 브라우저(Chrome 99·Firefox 97·Safari 15.4 이전)에서는 계층 안 스타일이 적용되지 않아 HTML 기본 모양으로 보입니다.

## 실행 방법

```bash
npm install
npm run dev
```

프로덕션 빌드:

```bash
npm run build
npm run preview
```

정적 검증과 테스트:

```bash
npm run lint
npm test
```

## 검증 메모

2026-11-30, `refactor/css-layers`에서 CSS 계층을 넣은 뒤 확인한 결과:

- `npm run lint`: 경고 0, `npm test`: 14개 통과, `npm run build`: 통과(JS 번들 내용은 전후 같음)
- 바꾸기 전·후 빌드를 띄워 같은 스크립트로 비교했습니다. 기준을 두 번 찍어 재현성을 먼저 확인했고, 외부 글꼴(Google Fonts)은 전후 모두 막았습니다.
  - 8개 화면(홈·제품·상세·비교·선택 가이드·구매 전 확인·빈/채운 장바구니) × 1920·1440·768·375px 전체 캡처와 상태 화면(본문 바로가기·가로 메뉴·모바일 메뉴·버튼·검색·카드 hover·사양 탭) 55장
  - 1440·375px의 모든 요소와 `::before`·`::after` 계산값 21건(페이지 16, 상태 5)
  - Tab 포커스 순서와 포커스된 요소의 계산값 16건
- 계산값과 Tab 포커스는 모두 같았습니다. 캡처는 52/55장이 같았고, 나머지 3장은 바꾸기 전 판끼리도 흔들리는 장면이었습니다. 검색창 1장은 기준 두 벌끼리도 같은 입력칸 줄이 달랐고, 카드 hover 2장은 전환을 끄고 전후 빌드에서 세 번씩 다시 찍어 모두 같았습니다. 콘솔 오류·실패한 자산 요청은 없었습니다.

2026-11-10, `fix/trust-cleanup` 보존 후 `fix/keyboard-overflow`에서 확인한 결과:

- `npm run lint`: 경고 0
- `npm test`: 14개 통과(제품 데이터·가격 스냅숏 대조, 예산 탐색, 비교 목록, 장바구니 값 정규화)
- `npm run build:direct`: ASCII 임시 경로의 소스 사본에서 프로덕션 빌드 통과
- 1920·1440·768·375px의 28개 화면에서 가로 넘침·콘솔 오류·실패한 자산 요청 없음. 검색·모바일 메뉴·상세 탭·비교 트레이를 키보드로 확인
- 본문 바로가기가 현재 라우트·필터를 유지하고 본문으로 포커스를 옮기도록 수정. 상세 그리드의 최소 너비를 풀어 375px 화면의 문서 너비 380px 문제 해결
- GitHub Actions(`deploy.yml`)는 `main` 푸시 때 `npm install`과 `npm run build`만 실행합니다. 린트와 테스트는 로컬에서 돌립니다.

## 배포

- Live: https://lyh6763.github.io/duoback-react/
- Repository: https://github.com/lyh6763/duoback-react
- `main` 브랜치에 push하면 GitHub Actions가 `dist`를 GitHub Pages로 배포합니다.

## 참고 메모

- `docs/hero-section-revision-plan.md`는 히어로 섹션 개선 방향을 정리한 작업 메모입니다. (해당 개선안은 현재 구현 완료)
- `docs/ai-impression-audit.md`는 2026-10-14 수정 전 기준 점검, `docs/improvement-phase-one.md`는 그 뒤 1차 개선 기록입니다. `docs/product-verification.sources.json`은 공식몰 가격 스냅숏으로, `npm test`가 상품 가격을 이 파일과 대조합니다.
- `public/images/products`의 스튜디오 사진을 참고 이미지로 사용합니다. 공식 판매 색상·형태는 상세 페이지의 원문 링크에서 확인합니다.
- 홈 ‘사진으로 살펴보고, 사양으로 좁혀보세요’ 영역의 `public/images/home-workspace*.webp`는 OpenAI ImageGen으로 만든 공간 연출 이미지입니다. 720w와 1200w로 제공합니다.
- 정적 배포와 GitHub Pages 경로 대응을 위해 Vite `base`와 라우터 설정을 배포 친화적으로 조정했습니다.
- `npm run build`는 `scripts/build.mjs`를 거칩니다. 프로젝트 경로에 비ASCII 문자(예: `포트폴리오`)가 포함된 Windows 환경에서 Vite/Rollup이 실패하는 문제를 피하려고, 빌드 시 ASCII 임시 폴더로 소스를 복사한 뒤 `dist`만 회수합니다. 경로가 ASCII인 환경(CI 포함)에서는 우회 없이 `vite build`를 그대로 실행하며, `npm run build:direct`로 우회 로직 없이 빌드할 수도 있습니다.
