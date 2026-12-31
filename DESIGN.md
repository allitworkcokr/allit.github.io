---
name: 올아이티
description: 제조 현장의 MES·ERP를 차분하고 또렷하게 소개하는 회사 사이트
colors:
  primary: "#142925"
  evergreen-action: "#193831"
  evergreen-action-hover: "#275248"
  link-green: "#1c6656"
  link-green-hover: "#076a59"
  brand-navy: "#043a5e"
  menu-navy: "#203751"
  menu-tint: "#edf3f9"
  arrow-tint: "#eef3f8"
  slate-heading: "#1b2c3d"
  slate-text: "#526170"
  sky: "#a1c6ea"
  report-blue: "#416ca8"
  growth-coral: "#ff6a4d"
  report-tint: "#eef4f9"
  paper: "#f9faf7"
  sage: "#eaf0eb"
  surface: "#ffffff"
  body-green: "#465a50"
  body-muted: "#50605c"
  on-dark: "#dfebe5"
  card-line: "#d7dfe4"
  breadcrumb-line: "#d7dfd9"
  section-line: "#aebeb7"
  focus-blue: "#5087b1"
  focus-green: "#007565"
  footer-ink: "#04080f"
typography:
  display:
    fontFamily: "'Segoe UI Variable', 'Apple SD Gothic Neo', 'Malgun Gothic', sans-serif"
    fontSize: "66px"
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: "-0.065em"
  headline:
    fontFamily: "'Segoe UI Variable', 'Apple SD Gothic Neo', 'Malgun Gothic', sans-serif"
    fontSize: "42px"
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: "-0.055em"
  title:
    fontFamily: "'Segoe UI Variable', 'Apple SD Gothic Neo', 'Malgun Gothic', sans-serif"
    fontSize: "26px"
    fontWeight: 700
    lineHeight: 1.35
    letterSpacing: "-0.045em"
  lead:
    fontFamily: "'Segoe UI Variable', 'Apple SD Gothic Neo', 'Malgun Gothic', sans-serif"
    fontSize: "20px"
    fontWeight: 400
    lineHeight: 1.75
  body:
    fontFamily: "'Segoe UI Variable', 'Apple SD Gothic Neo', 'Malgun Gothic', sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.75
  card-body:
    fontFamily: "'Segoe UI Variable', 'Apple SD Gothic Neo', 'Malgun Gothic', sans-serif"
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.7
  label:
    fontFamily: "'Segoe UI', 'Apple SD Gothic Neo', 'Malgun Gothic', sans-serif"
    fontSize: "15px"
    fontWeight: 600
    letterSpacing: "-0.025em"
rounded:
  control: "8px"
  card: "14px"
  pill: "50px"
  circle: "16px"
spacing:
  inline: "8px"
  card-gap: "16px"
  heading-gap: "24px"
  column-gap: "32px"
  card-padding: "clamp(18px, 1.7vw, 26px)"
  section: "clamp(44px, 5vw, 80px)"
components:
  button-on-dark:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.evergreen-action}"
    rounded: "{rounded.control}"
    padding: "10px 20px"
    height: "46px"
  button-on-dark-hover:
    backgroundColor: "#e6eee9"
  button-contact:
    backgroundColor: "{colors.evergreen-action}"
    textColor: "{colors.surface}"
    rounded: "{rounded.control}"
    padding: "10px 20px"
    height: "46px"
  button-contact-hover:
    backgroundColor: "{colors.evergreen-action-hover}"
  button-hero-secondary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.surface}"
    rounded: "{rounded.control}"
    padding: "10px 22px"
    height: "50px"
  button-hero-secondary-hover:
    backgroundColor: "{colors.evergreen-action-hover}"
  button-header-call:
    backgroundColor: "{colors.evergreen-action}"
    textColor: "{colors.surface}"
    rounded: "{rounded.control}"
    padding: "0 18px"
    height: "44px"
  button-header-call-hover:
    backgroundColor: "{colors.evergreen-action-hover}"
  button-report:
    backgroundColor: "{colors.report-blue}"
    textColor: "{colors.surface}"
    rounded: "{rounded.pill}"
    padding: "15px 30px"
  chip-filter:
    backgroundColor: "{colors.surface}"
    textColor: "#264239"
    rounded: "{rounded.control}"
    padding: "7px 15px"
    height: "44px"
  chip-filter-selected:
    backgroundColor: "{colors.evergreen-action}"
    textColor: "{colors.surface}"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.slate-heading}"
    rounded: "{rounded.card}"
    padding: "{spacing.card-padding}"
  nav-link:
    backgroundColor: "{colors.surface}"
    textColor: "#354557"
    typography: "{typography.label}"
    rounded: "{rounded.control}"
    padding: "0 14px"
    height: "44px"
  nav-link-active:
    backgroundColor: "{colors.menu-tint}"
    textColor: "{colors.menu-navy}"
  arrow-badge:
    backgroundColor: "{colors.arrow-tint}"
    textColor: "#355570"
    rounded: "{rounded.circle}"
    size: "32px"
  arrow-badge-hover:
    backgroundColor: "{colors.menu-navy}"
    textColor: "{colors.surface}"
  footer:
    backgroundColor: "{colors.footer-ink}"
    textColor: "#bdc3c7"
---

# Design System: 올아이티

## Overview

**Creative North Star: "정돈된 현장 사무실"**

기계가 돌아가는 공장 옆, 서류와 화면이 제자리에 놓인 사무실 같은 인상이다. 실제 설비 사진과 프로그램 화면이 증거를 맡고, 화면의 나머지는 읽기 쉽게 물러난다. 짙은 녹색 도입부로 주제를 말한 뒤, 따뜻한 흰 바탕과 옅은 세이지 면이 번갈아 내용을 나눈다.

신뢰감과 안정성은 장식이 아니라 일관된 선, 넉넉한 줄 간격, 또렷한 한글 제목에서 나온다. 카드는 얇은 테두리로만 구분하고, 그림자와 움직임은 마우스를 올렸을 때 짧게 반응하는 정도에 그친다.

솔루션·회사소개·프로젝트·뉴스·채용 페이지가 기준이다. 2026 연간 리포트는 네이비를 쓰는 별도 특집이다. `menu1.html`, `menu2.html`, `menu4.html`과 `gravure-screen-*.html`에는 이전 스타일(가운데 정렬 히어로, 파란 그러데이션, 떠 있는 카드)이 남아 있으므로 새 작업의 본보기로 쓰지 않는다.

**Key Characteristics:**
- 짙은 녹색 도입부와 실제 현장 사진의 대비
- 따뜻한 흰색과 세이지가 번갈아 나오는 넓은 면
- 자간을 좁힌 크고 굵은 한글 제목
- 그림자 대신 1px 선으로 구분하는 카드와 목록
- 왼쪽 정렬, 넓은 화면을 쓰는 1392px 틀

## Colors

짙은 상록과 옅은 세이지가 바탕을 이루고, 로고의 네이비 계열이 메뉴와 카드 글자에서 이어진다.

### Primary
- **짙은 상록** (#142925): 첫 화면과 하위 페이지의 도입부 배경이자 본문 기본 글자색.
- **상록 버튼** (#193831): 헤더 전화 버튼, 상담 버튼, 선택된 필터, 확대 표시. 마우스를 올리면 #275248.
- **링크 녹색** (#1c6656): 본문 링크와 카드의 고객사명. 마우스를 올리면 #076a59.

### Secondary
- **올아이티 네이비** (#043a5e): 로고 색. 연간 리포트의 히어로, 제목, 강조 상자에 쓴다.
- **메뉴 네이비** (#203751): 현재 메뉴 글자와 마우스를 올린 카드의 화살표 배지. 바탕은 메뉴 하늘빛(#edf3f9).
- **하늘색** (#a1c6ea): 푸터 제목과 초점 테두리, 리포트의 어두운 면 위 보조 글자.
- **리포트 파랑** (#416ca8): 연간 리포트의 알약형 버튼에만 쓴다.

### Tertiary
- **성장 코랄** (#ff6a4d): 연간 리포트에서 성장 수치와 2027년 계획을 짚는 색.

### Neutral
- **따뜻한 종이색** (#f9faf7): 페이지 기본 바탕.
- **세이지** (#eaf0eb): 번갈아 나오는 섹션 바탕, 구성도 상자, 현재 바로가기 카드.
- **흰색** (#ffffff): 헤더와 카드.
- **리포트 바탕** (#eef4f9): 연간 리포트의 카드 바탕.
- **카드 제목** (#1b2c3d), **카드 설명** (#526170): 흰 카드 안의 글자.
- **본문 녹회색** (#465a50, #50605c): 종이색과 세이지 위의 설명 글. 어두운 도입부에서는 #dfebe5.
- **선** (#d7dfe4 카드, #d7dfd9 이동 경로, #aebeb7 섹션 목록): 면과 항목을 나눈다.
- **초점 파랑** (#5087b1): 하위 페이지 본문의 키보드 초점 테두리.
- **초점 녹색** (#007565): 헤더와 첫 화면의 키보드 초점 테두리.
- **푸터 먹색** (#04080f): 푸터 바탕.

### Named Rules
**The Evergreen Rule.** 일반 페이지의 도입부와 주요 버튼은 상록 계열로 통일한다. 네이비 히어로는 연간 리포트처럼 독립된 특집에만 쓴다.

**The Coral Means Growth Rule.** 코랄은 성장과 다음 계획을 나타낼 때만 쓴다. 버튼, 링크, 장식에는 쓰지 않는다.

## Typography

**Display Font:** Segoe UI Variable (한글은 Apple SD Gothic Neo, Malgun Gothic 순)
**Body Font:** 같은 글꼴 묶음
**Label Font:** Segoe UI (한글 대체 글꼴은 같음)

설치된 시스템 글꼴만 쓰고 웹폰트는 내려받지 않는다. Windows에서는 한글이 맑은 고딕으로 보인다. 큰 제목일수록 자간을 좁혀 한 덩어리로 읽히게 하고, 본문은 줄 간격을 넓혀 편하게 읽히게 한다. 연간 리포트만 공통 기본값인 맑은 고딕 우선 순서를 따른다.

### Hierarchy
머리말의 글자 크기 토큰은 넓은 화면에서의 최댓값이다. 실제 CSS에는 아래의 clamp 값을 쓴다.

- **Display** (700, clamp(36px, 4vw, 66px), 1.2, -0.065em): 페이지마다 하나인 도입부 제목. 첫 화면도 같다. 솔루션 페이지는 최대 70px, 업무별 페이지는 최대 62px까지다.
- **Headline** (700, clamp(27px, 2.5vw, 42px), 1.25, -0.055em): 섹션 제목. 첫 화면·회사소개·프로젝트는 최대 46px.
- **Title** (700, clamp(20px, 1.6vw, 26px), 1.35, -0.045em): 카드와 소식 제목. 맥락에 따라 최대 30px.
- **Lead** (400, clamp(16px, 1.25vw, 20px), 1.75): 도입부 설명. 한 줄은 29~41em을 넘기지 않는다.
- **Body** (400, 16px, 1.75~1.85): 본문. 긴 글은 37~54em에서 줄을 바꾼다.
- **Card body** (400, 15px, 1.65~1.7): 카드 설명.
- **Label** (600, 15px, -0.025em): 메뉴. 날짜와 보조 정보는 13px 또는 0.84~0.9rem.

### Named Rules
**The Whole Word Rule.** 한글은 단어 중간에서 끊지 않는다. 새 페이지의 최상위 영역에도 `word-break: keep-all`을 적용한다.

## Layout

내용은 화면 폭의 90%, 최대 1392px 안에 놓고 760px 이하에서는 88%를 쓴다. 헤더, 이동 경로, 푸터도 같은 폭을 따른다. 연간 리포트 본문만 최대 1080px이다.

섹션 위아래 여백은 clamp(44px, 5vw, 80px)을 기준으로 하고, 제목과 내용 사이는 22~28px, 카드 사이는 12~28px이다. 섹션은 제목과 설명을 왼쪽에, 목록을 오른쪽에 두는 1:2 안팎의 비대칭 구성을 자주 쓴다. 첫 화면과 솔루션 도입부는 글과 사진을 반씩 나누고 사진을 화면 끝까지 붙인다.

카드는 내용에 따라 2열 또는 3열이며, 프로젝트는 1280px 이상에서 4열이다. 큰 전환점은 760px로, 메뉴가 버튼으로 바뀌고 대부분의 구성이 한 열이 된다. 900·960px과 540·590·600px에서는 카드 목록의 열 수만 조정한다.

## Elevation & Depth

평면을 기본으로 한다. 깊이는 종이색, 세이지, 흰색의 바탕 차이와 1px 선으로 만든다. 평소에 카드에는 그림자가 없다.

### Shadow Vocabulary
- **카드 반응** (`box-shadow: 0 8px 24px #263b5012`): 솔루션 카드에 마우스를 올렸을 때만.
- **메뉴 펼침** (`box-shadow: 0 12px 30px #1b304518`): 데스크톱 하위 메뉴.
- **리포트 버튼** (`box-shadow: 0 4px 15px rgba(0,0,0,0.1)`): 연간 리포트의 알약형 버튼. 마우스를 올리면 `0 6px 20px rgba(0,0,0,0.15)`.

### Named Rules
**The Flat at Rest Rule.** 가만히 있는 카드에는 그림자를 주지 않는다. 그림자는 마우스 반응이나 화면 위에 펼쳐진 요소에만 쓴다.

## Shapes

카드는 완만한 모서리(14px), 버튼·필터·메뉴는 단정한 모서리(8px)를 쓴다. 화살표 배지는 원형(32px)이다. 알약형(50px)은 연간 리포트 버튼과 모바일 메뉴 버튼에 한정된다. 도입부와 섹션은 모서리를 깎지 않고 화면 폭 전체를 채운다.

카드 사진은 위쪽에 여백 없이 붙이고 카드 모서리에 맞춰 자른다. 가로로 긴 비율(2.1:1에서 3:1)을 써서 설비를 넓게 보여 준다. 목록은 상자 대신 위나 아래의 1px 선으로 나눈다.

## Components

### Buttons
말수가 적고 단단한 느낌이다. 행동을 동사로 적고, 이동 방향은 짧은 화살표로 알린다.
- **어두운 면 위 버튼:** 흰 바탕, 상록 글자, 8px 모서리, 높이 46px 이상, 10px 20px 여백. 첫 화면에서는 높이 50px, 10px 22px 여백이다. 마우스를 올리면 #e6eee9.
- **첫 화면 보조 버튼:** 투명 바탕, 흰 글자, 1px 선(#8ea69c), 높이 50px. 마우스를 올리면 흰 선과 #275248 바탕.
- **헤더 전화 버튼:** 상록 바탕, 흰 글자 15px, 높이 44px, 0 18px 여백. 마우스를 올리면 #275248. 960px 이하에서는 전화번호를 숨기고 "상담 문의"만 보인다.
- **상담 버튼:** 상록 바탕(#193831), 흰 글자, 높이 46px 이상, 10px 20px 여백. 첫 화면에서는 높이 50px. 마우스를 올리면 #275248.
- **리포트 버튼:** 리포트 파랑(#416ca8), 흰 글자, 50px 모서리, 15px 30px 여백. 마우스를 올리면 2px 떠오른다. 연간 리포트 전용이다.
- **초점:** 3px 테두리를 3px 띄운다. 하위 페이지 본문은 초점 파랑(#5087b1), 헤더와 첫 화면은 초점 녹색(#007565), 첫 화면 도입부는 흰색, 푸터는 하늘색(#a1c6ea)이다.
- **글 링크:** 링크 녹색, 굵기 650, 밑줄을 글자에서 4px 띄운다.

### Chips
뉴스 필터와 업종 이동 링크는 작은 버튼처럼 또렷하다.
- **기본:** 흰 바탕, 1px 녹회색 선(#c5d1ca), 8px 모서리, 높이 44px 이상.
- **선택됨:** 상록 바탕과 선, 흰 글자. `aria-pressed`로 상태를 함께 알린다.
- **마우스를 올렸을 때:** 선만 진해진다(#527166).

### Cards / Containers
사진과 제목이 먼저 보이는 얇은 자료 카드다.
- **모양:** 흰 바탕, 1px 선(#d7dfe4), 14px 모서리, 평소 그림자 없음.
- **안쪽 여백:** clamp(18px, 1.7vw, 26px).
- **링크 카드:** 제목 오른쪽에 원형 화살표 배지. 마우스를 올리면 선이 #95a9bb로 진해지고 배지가 메뉴 네이비로 바뀐다.
- **현재 항목:** 세이지 바탕과 #91ab9d 선.

### Navigation
흰 바탕의 80px 헤더가 화면 위에 고정된다.
- **메뉴:** 15px, 굵기 600, 높이 44px 이상, 8px 모서리.
- **마우스를 올렸을 때·펼침·현재 페이지:** 메뉴 하늘빛 바탕과 메뉴 네이비 글자.
- **하위 메뉴:** 흰 바탕, 1px 선, 12px 모서리, 메뉴 펼침 그림자.
- **전화 버튼:** 메뉴 오른쪽 끝에 상록색 "상담 문의" 버튼을 둔다.
- **760px 이하:** 헤더가 65px로 줄고, 전화 버튼 옆에 "메뉴" 글자가 있는 알약형 버튼으로 목록을 연다.
- **이동 경로:** 첫 화면을 뺀 페이지에서 도입부 바로 위에 0.875rem으로 둔다.

### 도입부
각 페이지의 주제를 바로 알린다. 짙은 상록 면에 흰 제목, 옅은 녹색 설명, 버튼 하나 또는 화면 내 이동 목록을 둔다. 솔루션 페이지는 오른쪽 절반을 현장 사진으로 채운다. 회사소개는 배경 사진 위에 상록을 겹치고, 뉴스는 밝은 민트색 사진과 짙은 녹색 글자를 쓴다.

### 첫 화면 도입부
움직이지 않는 도입부 하나로 회사가 하는 일을 말한다. 왼쪽 절반은 짙은 상록 바탕에 제목, 설명, 전화 상담 버튼, 솔루션 버튼, 연간 리포트 링크를 둔다. 오른쪽 절반은 인쇄기 사진을 화면 끝까지 채운다. 높이는 clamp(460px, 38vw, 600px)이며, 760px 이하에서는 글 아래에 2:1 사진을 놓는다.

### 선으로 나눈 목록
소식, 업종별 고객사, 화면 예시, 솔루션 설명에 반복되는 형식이다. 날짜나 항목명을 왼쪽에, 내용을 오른쪽에 두고 항목 사이는 1px 선과 17~18px 여백으로 나눈다. 링크 목록에는 끝에 화살표를 둔다.

### 화면 예시 카드
업무별 프로그램 화면을 설명과 2:3으로 나란히 둔다. 화면은 8px 모서리와 1px 선으로 감싸고, 오른쪽 아래의 "확대" 표시로 크게 볼 수 있음을 알린다. 누르면 짙은 녹색 막(rgb(15 32 29 / .93)) 위에 원본이 열린다.

### Footer
푸터 먹색 바탕에 하늘색 제목과 회색 링크를 둔다. 회사 설명, 서비스, 회사, 연락처의 네 묶음이며 모바일에서는 한 열이다. 768px 이하에서는 링크 높이를 44px 이상으로 하고 전화번호를 1.25rem으로 키운다.

## Do's and Don'ts

### Do:
- **Do** 새 일반 페이지를 짙은 상록 도입부(#142925), 종이색 본문(#f9faf7), 세이지 섹션(#eaf0eb) 순서로 구성한다.
- **Do** 실제 설비 사진과 실제 프로그램 화면을 크게 보여 준다.
- **Do** 카드에 1px 선(#d7dfe4)과 14px 모서리를 쓰고 평소에는 그림자를 뺀다.
- **Do** 버튼과 필터의 높이를 44px 이상으로 하고 3px 초점 테두리를 남긴다.
- **Do** 큰 제목의 자간을 -0.045em에서 -0.065em 사이로 좁히고 본문 자간은 그대로 둔다.
- **Do** 내용을 왼쪽으로 정렬하고 틀은 화면의 90%, 최대 1392px로 맞춘다.

### Don't:
- **Don't** 카드마다 같은 장식용 아이콘을 반복한다.
- **Don't** `menu*.html`이나 `gravure-screen-*.html`의 가운데 정렬 히어로와 파란 그러데이션(#04080f에서 #507dbc)을 새 페이지에 가져온다.
- **Don't** 코랄(#ff6a4d)을 버튼이나 일반 강조에 쓴다.
- **Don't** 리포트 파랑(#416ca8)을 일반 페이지의 버튼이나 본문 링크에 쓴다.
- **Don't** 일반 페이지의 버튼을 알약형으로 만든다. 8px 모서리를 쓴다.
- **Don't** 매출 그래프에 금액으로 읽힐 수 있는 숫자를 넣는다. 성장률만 표시한다.
