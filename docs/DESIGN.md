# DESIGN.md — 모카포트 원페이지 홈페이지 디자인 가이드

## 1. 디자인 목적

이 문서는 동네 카페 **「모카포트」**의 원페이지 홈페이지를 앞서 만든 디자인 시안과 최대한 동일하게 구현하기 위한 디자인 명세서입니다.  
전체 방향은 **심플하고 모던한 프리미엄 카페 브랜드 웹사이트**입니다.

온라인 주문, 장바구니, 결제, 회원가입, 로그인 기능은 포함하지 않습니다.  
이번 홈페이지의 목적은 **카페 소개, 메뉴 소개, 영업시간/위치 안내, 인스타그램 연결**입니다.

---

## 2. 사용 이미지 에셋

아래 이미지를 반드시 사용합니다.

| 용도 | 파일명 | 설명 |
|---|---|---|
| 히어로 대표 이미지 | `히어로섹션_이미지(1).jpeg` | 카페 내부 전경. 첫 화면 전체 배경/대표 이미지로 사용 |
| 커피 메뉴 1 | `아메리카노(1).jpeg` | 아메리카노 메뉴 카드 이미지 |
| 커피 메뉴 2 | `카페라떼(1).jpeg` | 카페라떼 메뉴 카드 이미지 |
| 디저트 메뉴 1 | `스콘(1).jpeg` | 블루베리 스콘 메뉴 카드 이미지 |
| 디저트 메뉴 2 | `딸기케익.jpeg` | 딸기 생크림 케이크 메뉴 카드 이미지 |
| 위치 안내 | `지도(1).jpg` | 위치/지도 섹션의 지도 이미지 |

이미지는 모두 밝고 깨끗한 흰 배경 톤이므로, 전체 사이트도 **화이트 / 크림 / 브라운 계열**로 통일합니다.

---

## 3. 전체 디자인 톤

### 키워드

- **Simple**
- **Modern**
- **Premium**
- **Warm**
- **Calm**
- **Neighborhood Cafe**
- **Editorial Layout**

### 시각적 분위기

넓은 여백, 낮은 채도의 따뜻한 색, 부드러운 그림자, 정갈한 카드 레이아웃을 사용합니다.  
화려한 장식보다는 **사진, 여백, 타이포그래피**로 고급스러운 느낌을 만듭니다.

---

## 4. 컬러 시스템

```css
:root {
  --color-bg: #FFFFFF;
  --color-bg-soft: #F8F6F2;
  --color-surface: #FFFFFF;
  --color-surface-warm: #FBF8F3;

  --color-primary: #4A3324;
  --color-primary-dark: #2E2118;
  --color-text: #2B211B;
  --color-text-muted: #7A6D63;
  --color-border: #E8E1D8;

  --color-button: #5A3B28;
  --color-button-hover: #3F2A1F;

  --shadow-card: 0 10px 24px rgba(42, 32, 24, 0.08);
  --shadow-section: 0 14px 40px rgba(42, 32, 24, 0.06);
}
```

### 컬러 사용 원칙

- 배경은 기본적으로 **흰색**
- 섹션 구분은 연한 크림색 또는 여백으로 처리
- 중요한 텍스트와 버튼은 **짙은 브라운**
- 보조 설명 텍스트는 회색이 섞인 브라운
- 카드와 지도 박스는 흰색 바탕에 아주 약한 그림자 사용

---

## 5. 타이포그래피

### 추천 폰트

```css
font-family:
  "Pretendard",
  "Noto Sans KR",
  system-ui,
  -apple-system,
  BlinkMacSystemFont,
  sans-serif;
```

카페 이름 `모카포트`는 더 감성적인 느낌을 위해 세리프 계열을 일부 사용할 수 있습니다.

```css
.hero-title,
.brand-logo {
  font-family:
    "Noto Serif KR",
    "Nanum Myeongjo",
    serif;
}
```

### 기본 글자 크기

| 요소 | 크기 | 굵기 | 설명 |
|---|---:|---:|---|
| 로고 | 22px | 600 | 상단 좌측 |
| 내비게이션 | 15px | 500 | 상단 우측 |
| 히어로 제목 | 88px | 600 | 첫 화면의 가장 큰 텍스트 |
| 히어로 설명 | 24px | 400 | 제목 아래 브랜드 문장 |
| 섹션 제목 | 34px | 600 | 메뉴, 이용안내 등 |
| 섹션 설명 | 16px | 400 | 제목 아래 보조 문장 |
| 카드 제목 | 18px | 600 | 메뉴명 |
| 카드 설명 | 14px | 400 | 메뉴 설명 |
| 가격 | 17px | 600 | 메뉴 가격 |
| 본문 기본 | 16px | 400 | 일반 텍스트 |

---

## 6. 레이아웃 기본값

```css
body {
  margin: 0;
  background: var(--color-bg);
  color: var(--color-text);
  font-family: "Pretendard", "Noto Sans KR", sans-serif;
}

.section {
  padding: 88px 0;
}

.container {
  width: min(100% - 96px, 1200px);
  margin: 0 auto;
}
```

### 콘텐츠 폭

| 영역 | max-width |
|---|---:|
| 일반 콘텐츠 | 1200px |
| 메뉴 카드 그리드 | 1200px |
| 이용안내/지도 박스 | 1200px |
| 인스타그램 섹션 | 1200px |
| 푸터 | 1200px |
| 히어로 이미지 영역 | 100% full width |

히어로 섹션은 대표 이미지가 화면 전체 폭을 채우는 구조입니다.  
단, 히어로 내부 텍스트와 상단 내비게이션은 `container` 기준으로 정렬합니다.

---

## 7. 페이지 구조

```txt
Home One Page
├─ Header
├─ Hero Section
├─ Menu Section
├─ Hours & Location Section
├─ Instagram Section
└─ Footer
```

---

## 8. Header

### 구성

- 좌측: 로고 텍스트 `모카포트`
- 우측: 내비게이션
  - `메뉴`
  - `이용안내`
  - `인스타그램`

### 스타일

```css
.header {
  position: absolute;
  top: 0;
  left: 0;
  z-index: 10;
  width: 100%;
  height: 80px;
}

.header-inner {
  width: min(100% - 96px, 1200px);
  height: 80px;
  margin: 0 auto;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.brand-logo {
  font-size: 22px;
  font-weight: 600;
  color: var(--color-primary-dark);
}

.nav {
  display: flex;
  gap: 44px;
}

.nav a {
  font-size: 15px;
  font-weight: 500;
  color: var(--color-primary-dark);
  text-decoration: none;
}
```

### 구현 포인트

상단 헤더는 히어로 이미지 위에 자연스럽게 얹힌 형태입니다.  
배경 박스 없이 투명하게 두고, 텍스트는 짙은 브라운으로 표시합니다.

---

## 9. Hero Section

### 내용

- 큰 제목: `모카포트`
- 설명 문구: `동네에서 가장 편안한 한 잔과 디저트`
- 버튼: `메뉴 보기`
- 보조 링크: `오시는 길 →`
- 대표 이미지: `히어로섹션_이미지(1).jpeg`

### 레이아웃

히어로 섹션은 화면 상단을 크게 차지합니다.  
이미지는 전체 폭으로 배치하고, 왼쪽에 텍스트를 오버레이합니다.

```css
.hero {
  position: relative;
  min-height: 680px;
  overflow: hidden;
}

.hero-image {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.hero::before {
  content: "";
  position: absolute;
  inset: 0;
  background:
    linear-gradient(
      90deg,
      rgba(255,255,255,0.88) 0%,
      rgba(255,255,255,0.62) 34%,
      rgba(255,255,255,0.18) 70%,
      rgba(255,255,255,0.04) 100%
    );
  z-index: 1;
}

.hero-content {
  position: relative;
  z-index: 2;
  width: min(100% - 96px, 1200px);
  margin: 0 auto;
  padding-top: 180px;
}

.hero-title {
  margin: 0 0 24px;
  font-size: clamp(56px, 7vw, 96px);
  line-height: 1.05;
  letter-spacing: -0.04em;
  color: var(--color-primary-dark);
}

.hero-description {
  margin: 0 0 36px;
  font-size: 24px;
  line-height: 1.5;
  color: var(--color-primary);
}

.hero-actions {
  display: flex;
  align-items: center;
  gap: 28px;
}
```

### 버튼 스타일

```css
.btn-primary {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  height: 52px;
  padding: 0 32px;
  border-radius: 4px;
  background: var(--color-button);
  color: #FFFFFF;
  font-size: 16px;
  font-weight: 600;
  text-decoration: none;
}

.btn-primary:hover {
  background: var(--color-button-hover);
}

.text-link {
  color: var(--color-primary);
  font-size: 16px;
  font-weight: 500;
  text-decoration: none;
}
```

---

## 10. Menu Section

### 섹션 제목

```txt
정성으로 준비한 메뉴
좋은 재료로 만든 음료와 디저트를 즐겨보세요.
```

### 메뉴 아이템

| 카테고리 | 메뉴명 | 설명 | 가격 | 이미지 |
|---|---|---|---:|---|
| 커피 | 아메리카노 | 깊고 깔끔한 풍미의 블렌드 커피 | 4,500원 | `아메리카노(1).jpeg` |
| 커피 | 카페라떼 | 부드러운 우유와 에스프레소의 조화 | 5,000원 | `카페라떼(1).jpeg` |
| 디저트 | 블루베리 스콘 | 촉촉한 스콘과 상큼한 블루베리 | 4,800원 | `스콘(1).jpeg` |
| 디저트 | 딸기 생크림 케이크 | 신선한 딸기와 부드러운 생크림 | 6,300원 | `딸기케익.jpeg` |

### 레이아웃

```css
.menu-section {
  padding: 88px 0 72px;
  background: #FFFFFF;
}

.section-header {
  text-align: center;
  margin-bottom: 44px;
}

.section-title {
  margin: 0 0 14px;
  font-size: 34px;
  line-height: 1.25;
  letter-spacing: -0.03em;
  color: var(--color-text);
}

.section-description {
  margin: 0;
  font-size: 16px;
  line-height: 1.7;
  color: var(--color-text-muted);
}

.menu-grid {
  width: min(100% - 96px, 1200px);
  margin: 0 auto;
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 24px;
}
```

### 메뉴 카드

```css
.menu-card {
  overflow: hidden;
  border-radius: 8px;
  background: var(--color-surface);
  box-shadow: var(--shadow-card);
  border: 1px solid rgba(232, 225, 216, 0.7);
}

.menu-card-image {
  width: 100%;
  aspect-ratio: 1 / 1;
  object-fit: cover;
  background: #F7F7F7;
}

.menu-card-body {
  padding: 26px 24px 24px;
}

.menu-card-title {
  margin: 0 0 10px;
  font-size: 18px;
  font-weight: 700;
  color: var(--color-text);
}

.menu-card-description {
  margin: 0 0 22px;
  font-size: 14px;
  line-height: 1.6;
  color: var(--color-text-muted);
}

.menu-card-price {
  margin: 0;
  font-size: 17px;
  font-weight: 700;
  color: var(--color-primary);
}
```

### 구현 포인트

- 카드 이미지는 정사각형 비율로 통일합니다.
- 카드 하단 텍스트 영역의 높이를 일정하게 맞춥니다.
- 카드 사이 간격은 24px로 유지합니다.
- 그림자는 강하지 않게, 프리미엄하고 조용한 느낌으로 처리합니다.

---

## 11. Hours & Location Section

### 내용

```txt
이용 안내
매일 10:00 - 21:00

주소
서울 마포구 동교로 23길 45
홍대입구역 1번 출구에서 도보 5분

네이버 지도에서 보기
```

### 이미지

- 지도 이미지: `지도(1).jpg`

### 레이아웃

```css
.info-section {
  padding: 72px 0;
  background: #FFFFFF;
}

.info-panel {
  width: min(100% - 96px, 1200px);
  margin: 0 auto;
  display: grid;
  grid-template-columns: 360px 1fr;
  gap: 64px;
  align-items: center;
  padding: 42px 48px;
  border: 1px solid var(--color-border);
  border-radius: 8px;
  background: #FFFFFF;
  box-shadow: var(--shadow-section);
}

.info-kicker {
  margin: 0 0 18px;
  font-size: 14px;
  font-weight: 600;
  color: var(--color-primary);
}

.info-hours {
  margin: 0 0 34px;
  font-size: 28px;
  font-weight: 500;
  letter-spacing: -0.03em;
  color: var(--color-text);
}

.info-divider {
  width: 100%;
  height: 1px;
  margin: 0 0 28px;
  background: var(--color-border);
}

.info-label {
  margin: 0 0 8px;
  font-size: 14px;
  font-weight: 600;
  color: var(--color-text-muted);
}

.info-address {
  margin: 0 0 8px;
  font-size: 20px;
  line-height: 1.55;
  color: var(--color-text);
}

.info-note {
  margin: 0 0 28px;
  font-size: 14px;
  color: var(--color-text-muted);
}

.btn-outline {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  height: 44px;
  padding: 0 24px;
  border: 1px solid var(--color-primary);
  border-radius: 4px;
  color: var(--color-primary);
  background: #FFFFFF;
  font-size: 15px;
  font-weight: 600;
  text-decoration: none;
}

.map-image {
  width: 100%;
  height: 260px;
  object-fit: cover;
  border-radius: 6px;
}
```

### 구현 포인트

- 이용안내 박스는 흰색 배경에 얇은 테두리와 약한 그림자를 사용합니다.
- 왼쪽은 텍스트, 오른쪽은 지도 이미지입니다.
- 지도 이미지는 좌우로 긴 비율을 유지하되, 카드 안에서는 `height: 260px` 정도로 잘라 보여줍니다.

---

## 12. Instagram Section

### 내용

```txt
Instagram
@mokaport

모카포트의 일상과 소식을
인스타그램에서 만나보세요.

인스타그램 바로가기
```

### 썸네일 이미지

다음 이미지를 가로 썸네일로 사용합니다.

1. `히어로섹션_이미지(1).jpeg`
2. `카페라떼(1).jpeg`
3. `스콘(1).jpeg`
4. `딸기케익.jpeg`

### 레이아웃

```css
.instagram-section {
  padding: 72px 0 88px;
  background: #FFFFFF;
}

.instagram-panel {
  width: min(100% - 96px, 1200px);
  margin: 0 auto;
  display: grid;
  grid-template-columns: 280px 1fr;
  gap: 48px;
  align-items: center;
  padding: 40px;
  border-radius: 8px;
  background: var(--color-surface-warm);
}

.instagram-kicker {
  display: flex;
  align-items: center;
  gap: 8px;
  margin: 0 0 14px;
  font-size: 15px;
  color: var(--color-primary-dark);
}

.instagram-handle {
  margin: 0 0 28px;
  font-size: 32px;
  font-weight: 500;
  letter-spacing: -0.03em;
  color: var(--color-primary);
}

.instagram-description {
  margin: 0 0 28px;
  font-size: 16px;
  line-height: 1.75;
  color: var(--color-text-muted);
}

.instagram-gallery {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 14px;
}

.instagram-gallery img {
  width: 100%;
  aspect-ratio: 1 / 1;
  object-fit: cover;
  border-radius: 6px;
}
```

### 구현 포인트

- 인스타그램 섹션은 전체적으로 연한 크림 배경 박스를 사용합니다.
- 왼쪽에는 텍스트와 버튼, 오른쪽에는 4개의 이미지 썸네일을 배치합니다.
- 썸네일은 모두 정사각형으로 맞춥니다.

---

## 13. Footer

### 내용

```txt
모카포트
서울 마포구 동교로 23길 45
매일 10:00 - 21:00
© 2024 모카포트. All rights reserved.
```

### 스타일

```css
.footer {
  background: var(--color-bg-soft);
  border-top: 1px solid var(--color-border);
}

.footer-inner {
  width: min(100% - 96px, 1200px);
  height: 96px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 1fr auto auto auto;
  gap: 72px;
  align-items: center;
}

.footer-brand {
  font-family: "Noto Serif KR", serif;
  font-size: 22px;
  font-weight: 600;
  color: var(--color-primary-dark);
}

.footer-text {
  font-size: 14px;
  color: var(--color-text-muted);
}
```

---

## 14. 반응형 디자인

### Tablet

```css
@media (max-width: 1024px) {
  .container,
  .header-inner,
  .hero-content,
  .menu-grid,
  .info-panel,
  .instagram-panel,
  .footer-inner {
    width: min(100% - 48px, 100%);
  }

  .menu-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .info-panel {
    grid-template-columns: 1fr;
    gap: 36px;
  }

  .instagram-panel {
    grid-template-columns: 1fr;
  }
}
```

### Mobile

```css
@media (max-width: 640px) {
  .header {
    height: 64px;
  }

  .header-inner {
    height: 64px;
  }

  .nav {
    display: none;
  }

  .hero {
    min-height: 620px;
  }

  .hero-content {
    padding-top: 150px;
  }

  .hero-title {
    font-size: 56px;
  }

  .hero-description {
    font-size: 18px;
  }

  .hero-actions {
    flex-direction: column;
    align-items: flex-start;
    gap: 16px;
  }

  .section {
    padding: 64px 0;
  }

  .menu-grid {
    grid-template-columns: 1fr;
  }

  .info-panel,
  .instagram-panel {
    padding: 28px 24px;
  }

  .map-image {
    height: 220px;
  }

  .instagram-gallery {
    grid-template-columns: repeat(2, 1fr);
  }

  .footer-inner {
    height: auto;
    padding: 32px 0;
    grid-template-columns: 1fr;
    gap: 12px;
  }
}
```

---

## 15. 접근성 및 사용성

- 모든 이미지는 `alt` 텍스트를 넣습니다.
- 버튼과 링크는 키보드 포커스 상태를 명확히 표시합니다.
- 텍스트와 배경의 대비를 충분히 확보합니다.
- 지도 버튼은 실제 서비스에서는 네이버 지도 또는 카카오맵 링크로 연결합니다.
- 인스타그램 버튼은 실제 서비스에서는 카페 인스타그램 URL로 연결합니다.

예시 alt 텍스트:

```html
<img src="히어로섹션_이미지(1).jpeg" alt="모카포트 카페 내부 전경" />
<img src="아메리카노(1).jpeg" alt="아메리카노" />
<img src="카페라떼(1).jpeg" alt="하트 라떼아트가 있는 카페라떼" />
<img src="스콘(1).jpeg" alt="블루베리 스콘" />
<img src="딸기케익.jpeg" alt="딸기 생크림 케이크" />
<img src="지도(1).jpg" alt="모카포트 위치 지도" />
```

---

## 16. 구현 시 주의할 점

1. **온라인 주문 UI를 넣지 않습니다.**
   - 장바구니, 주문하기, 결제하기, 수량 선택 UI 금지

2. **회원 기능을 넣지 않습니다.**
   - 로그인, 회원가입, 마이페이지, 프로필 메뉴 금지

3. **사진 중심의 프리미엄 느낌을 유지합니다.**
   - 아이콘이나 장식 요소를 과하게 추가하지 않습니다.

4. **전체 배경은 밝게 유지합니다.**
   - 검은색 배경이나 강한 색상 사용은 피합니다.

5. **여백을 충분히 둡니다.**
   - 섹션 간 간격은 72px 이상
   - 카드 간격은 24px 이상

6. **브라운 계열을 브랜드 컬러로 사용합니다.**
   - 버튼, 제목, 로고, 링크에 일관되게 적용합니다.

---

## 17. 전체 HTML 구조 예시

```html
<main>
  <header class="header">
    <div class="header-inner">
      <a class="brand-logo" href="/">모카포트</a>
      <nav class="nav">
        <a href="#menu">메뉴</a>
        <a href="#info">이용안내</a>
        <a href="#instagram">인스타그램</a>
      </nav>
    </div>
  </header>

  <section class="hero">
    <img class="hero-image" src="히어로섹션_이미지(1).jpeg" alt="모카포트 카페 내부 전경" />
    <div class="hero-content">
      <h1 class="hero-title">모카포트</h1>
      <p class="hero-description">동네에서 가장 편안한 한 잔과 디저트</p>
      <div class="hero-actions">
        <a class="btn-primary" href="#menu">메뉴 보기</a>
        <a class="text-link" href="#info">오시는 길 →</a>
      </div>
    </div>
  </section>

  <section id="menu" class="menu-section">
    <div class="section-header">
      <h2 class="section-title">정성으로 준비한 메뉴</h2>
      <p class="section-description">좋은 재료로 만든 음료와 디저트를 즐겨보세요.</p>
    </div>

    <div class="menu-grid">
      <!-- Menu cards -->
    </div>
  </section>

  <section id="info" class="info-section">
    <div class="info-panel">
      <div class="info-content">
        <!-- Hours and address -->
      </div>
      <img class="map-image" src="지도(1).jpg" alt="모카포트 위치 지도" />
    </div>
  </section>

  <section id="instagram" class="instagram-section">
    <div class="instagram-panel">
      <div class="instagram-content">
        <!-- Instagram text -->
      </div>
      <div class="instagram-gallery">
        <!-- Instagram thumbnails -->
      </div>
    </div>
  </section>
</main>

<footer class="footer">
  <div class="footer-inner">
    <strong class="footer-brand">모카포트</strong>
    <span class="footer-text">서울 마포구 동교로 23길 45</span>
    <span class="footer-text">매일 10:00 - 21:00</span>
    <span class="footer-text">© 2024 모카포트. All rights reserved.</span>
  </div>
</footer>
```

---

## 18. 최종 구현 목표

완성된 페이지는 다음 조건을 만족해야 합니다.

- 첫 화면에서 **모카포트라는 카페 브랜드가 즉시 인식**된다.
- 대표 이미지는 카페 내부 사진을 크게 사용한다.
- 메뉴는 커피 2종, 디저트 2종만 간결하게 보여준다.
- 영업시간과 위치 정보가 한눈에 들어온다.
- 지도 이미지는 실제 위치 안내처럼 보이도록 크게 배치한다.
- 인스타그램 섹션은 브랜드 분위기를 이어가는 갤러리처럼 보인다.
- 전체적으로 **밝고, 조용하고, 고급스러운 동네 카페 홈페이지**처럼 느껴진다.
