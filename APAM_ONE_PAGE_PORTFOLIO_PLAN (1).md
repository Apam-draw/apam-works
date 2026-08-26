# APAM Works — One Page Portfolio / Tool Hub

## 1. 프로젝트 목적

개발자 포트폴리오처럼 경력, 기술 스택, 자기소개를 길게 보여주는 사이트가 아니라  
**사용자가 내가 만든 작업물과 프로그램을 빠르게 보고 바로 이동할 수 있는 한 페이지 허브 사이트**를 만든다.

사이트의 핵심 흐름은 아래와 같다.

```text
사이트 진입
→ ART / STREAM / MUSIC 카테고리 확인
→ 원하는 작업물 확인
→ OPEN 또는 GITHUB 클릭
```

불필요한 설명, 화려한 애니메이션, 큰 이미지, 카드형 UI는 최대한 사용하지 않는다.

전체적으로 **텍스트 중심의 매우 단순한 개인 작업물 인덱스**처럼 보이게 한다.

---

## 2. 핵심 원칙

- 페이지는 **단 한 페이지**
- 별도 상세 페이지 없음
- 자기소개 섹션 없음
- 경력 섹션 없음
- 기술 스택 섹션 없음
- 연락처 중심의 포트폴리오 구조 사용하지 않음
- 이미지 사용 최소화
- 그라데이션 사용하지 않음
- 강한 그림자 사용하지 않음
- 과도한 둥근 카드 UI 사용하지 않음
- 작품마다 긴 설명을 넣지 않음
- 각 프로그램 설명은 기본적으로 1줄
- 프로그램에는 가능하면 `OPEN`과 `GITHUB` 링크를 제공
- ART는 외부 작품 페이지 또는 갤러리 링크로 이동 가능

사이트 자체가 설명문이라기보다  
**내 작업물 목록 + 실행 링크 모음**처럼 느껴져야 한다.

---

# 3. 페이지 구조

전체 구조는 아래 정도로 단순하게 구성한다.

```text
APAM.

ART    STREAM    MUSIC


STREAM

Donation Timer
후원으로 시간을 연장하는 방송용 타이머.
OPEN ↗    GITHUB ↗


Forbidden Word
후원으로 금칙어를 추가하고 감지하는 방송용 게임.
OPEN ↗    GITHUB ↗


MUSIC

Song Player
신청곡을 받고 곡을 찾아 가사와 함께 재생하는 방송용 플레이어.
OPEN ↗    GITHUB ↗


ART

Illustration
그림 작업물 모음.
VIEW ↗
```

---

# 4. 헤더

상단에는 최소한의 정보만 둔다.

예시:

```text
APAM.

ART    STREAM    MUSIC
```

## 요구사항

- 사이트 이름은 `APAM.`
- 왼쪽 정렬 권장
- 로고 이미지 필요 없음
- 텍스트 로고만 사용
- 네비게이션은 같은 페이지 내부 앵커 이동
- 메뉴:
  - ART
  - STREAM
  - MUSIC

예시 링크:

```html
<a href="#art">ART</a>
<a href="#stream">STREAM</a>
<a href="#music">MUSIC</a>
```

스크롤 이동은 `scroll-behavior: smooth` 정도만 허용한다.

화려한 메뉴 애니메이션은 넣지 않는다.

---

# 5. STREAM 섹션

섹션 ID:

```text
#stream
```

제목:

```text
STREAM
```

현재 우선 노출 프로그램:

---

## 5.1 Donation Timer

표시명:

```text
Donation Timer
```

설명:

```text
후원으로 시간을 연장하는 방송용 타이머.
```

링크:

```text
OPEN ↗
GITHUB ↗
```

OPEN은 실제 서비스 URL로 연결한다.

GITHUB는 해당 프로젝트 저장소로 연결한다.

URL은 우선 placeholder 데이터로 관리해도 된다.

---

## 5.2 Forbidden Word

표시명:

```text
Forbidden Word
```

설명:

```text
후원으로 금칙어를 추가하고 감지하는 방송용 게임.
```

링크:

```text
OPEN ↗
GITHUB ↗
```

---

# 6. MUSIC 섹션

섹션 ID:

```text
#music
```

제목:

```text
MUSIC
```

---

## 6.1 Song Player

기존 Song Request와 Lyrics Finder를 분리하지 않는다.

하나의 프로그램으로 표시한다.

표시명:

```text
Song Player
```

설명:

```text
신청곡을 받고 곡을 찾아 가사와 함께 재생하는 방송용 플레이어.
```

주요 기능 개념:

```text
신청곡 관리
곡명 탐색
가사 검색
가사 동기화
방송용 재생
```

단, 위 기능 목록은 기본 랜딩 화면에는 노출하지 않는다.

메인에서는 아래 정도만 표시한다.

```text
Song Player

신청곡을 받고 곡을 찾아 가사와 함께 재생하는 방송용 플레이어.

OPEN ↗    GITHUB ↗
```

---

# 7. ART 섹션

섹션 ID:

```text
#art
```

제목:

```text
ART
```

기본 항목:

```text
Illustration
그림 작업물 모음.
VIEW ↗
```

ART는 프로그램과 달리 GitHub 링크가 필수는 아니다.

필요한 경우 아래처럼 구성한다.

```text
Illustration
그림 작업물 모음.
VIEW ↗
```

VIEW는 별도 작품 사이트, X, Pixiv, 포트폴리오 페이지 등으로 연결할 수 있다.

---

# 8. 작업물 UI 구조

카드처럼 보이는 박스를 만들지 않는다.

각 작업물은 하나의 텍스트 블록으로 표현한다.

예시:

```text
Donation Timer
후원으로 시간을 연장하는 방송용 타이머.

OPEN ↗    GITHUB ↗
────────────────────────────────
```

각 항목 사이에는 여백 또는 얇은 선만 사용한다.

권장 구조:

```html
<article class="project">
  <h3>Donation Timer</h3>

  <p>
    후원으로 시간을 연장하는 방송용 타이머.
  </p>

  <div class="project-links">
    <a href="#">OPEN ↗</a>
    <a href="#">GITHUB ↗</a>
  </div>
</article>
```

---

# 9. 작업물 추가 방식

별도의 관리자 페이지나 데이터베이스는 만들지 않는다.

작업물을 추가할 때는  
**기존 작업물 블록을 소스에서 그대로 복사한 뒤 내용만 수정하는 방식**으로 구성한다.

즉, 개발자가 코드 파일을 열고 아래 블록을 복사해서 새 항목을 만든다.

React/JSX 예시:

```tsx
<article className="project">
  <h3>Donation Timer</h3>

  <p>
    후원으로 시간을 연장하는 방송용 타이머.
  </p>

  <div className="project-links">
    <a
      href="https://example.com"
      target="_blank"
      rel="noopener noreferrer"
    >
      OPEN ↗
    </a>

    <a
      href="https://github.com/example/project"
      target="_blank"
      rel="noopener noreferrer"
    >
      GITHUB ↗
    </a>
  </div>
</article>
```

새 프로그램을 추가할 때는 위 블록 전체를 복사하고 아래 항목만 수정한다.

```text
프로그램 이름
설명
OPEN URL
GITHUB URL
```

예:

```tsx
<article className="project">
  <h3>New Tool</h3>

  <p>
    새로운 프로그램에 대한 한 줄 설명.
  </p>

  <div className="project-links">
    <a
      href="https://example.com/new-tool"
      target="_blank"
      rel="noopener noreferrer"
    >
      OPEN ↗
    </a>

    <a
      href="https://github.com/example/new-tool"
      target="_blank"
      rel="noopener noreferrer"
    >
      GITHUB ↗
    </a>
  </div>
</article>
```

ART처럼 GitHub가 필요 없는 항목은 링크 하나만 둔다.

```tsx
<article className="project">
  <h3>Illustration</h3>

  <p>
    그림 작업물 모음.
  </p>

  <div className="project-links">
    <a
      href="https://example.com/art"
      target="_blank"
      rel="noopener noreferrer"
    >
      VIEW ↗
    </a>
  </div>
</article>
```

---

## 9.1 카테고리 섹션 복사 방식

카테고리 자체를 새로 추가하고 싶을 때도  
기존 섹션 전체를 복사해서 수정할 수 있도록 한다.

예시:

```tsx
<section id="stream" className="work-section">
  <h2 className="section-title">STREAM</h2>

  <article className="project">
    <h3>Donation Timer</h3>
    <p>후원으로 시간을 연장하는 방송용 타이머.</p>

    <div className="project-links">
      <a href="#" target="_blank" rel="noopener noreferrer">
        OPEN ↗
      </a>
      <a href="#" target="_blank" rel="noopener noreferrer">
        GITHUB ↗
      </a>
    </div>
  </article>
</section>
```

새 카테고리가 필요하면 위 블록을 복사한 뒤:

```text
section id
섹션 제목
내부 작업물
```

만 수정한다.

예:

```tsx
<section id="game" className="work-section">
  <h2 className="section-title">GAME</h2>

  ...
</section>
```

그리고 헤더에 아래 링크 한 줄만 추가한다.

```tsx
<a href="#game">GAME</a>
```

---

## 9.2 중요한 구현 원칙

Codex는 작업물 렌더링을 과도하게 추상화하지 않는다.

아래 구조는 사용하지 않는 것을 권장한다.

```text
복잡한 CMS
관리자 페이지
Supabase
DB
JSON 편집 UI
동적 폼
자동 생성 관리자 도구
```

작업물 수가 많지 않으므로  
**코드를 직접 복사하고 수정하기 쉬운 구조가 우선**이다.

컴포넌트를 사용하더라도 코드를 봤을 때  
어디를 복사하고 어디를 수정해야 하는지 바로 알 수 있게 작성한다.

# 10. 스타일 방향

## 기본 스타일

전체적으로 아래 느낌을 유지한다.

```text
white background
black / dark gray text
thin gray divider
large whitespace
simple typography
```

---

## 배경

기본:

```css
background: #ffffff;
```

또는 아주 옅은 회색까지 허용:

```css
background: #fafafa;
```

---

## 글자

본문:

```css
color: #151515;
```

보조 설명:

```css
color: #666;
```

---

## 포인트 컬러

포인트 컬러는 하나만 사용한다.

예:

```css
--accent: #2457ff;
```

단, 너무 많은 요소에 사용하지 않는다.

추천 사용 위치:

- hover 링크
- 현재 활성화된 카테고리
- 작은 강조 요소

---

# 11. 레이아웃

PC에서는 너무 넓은 화면을 모두 사용하지 않는다.

권장:

```css
max-width: 900px;
margin: 0 auto;
padding: 40px 24px 100px;
```

더 좁게 잡아도 된다.

예:

```css
max-width: 760px;
```

텍스트가 화면 왼쪽에서 오른쪽 끝까지 펼쳐지지 않게 한다.

---

# 12. 프로젝트 이름

프로젝트 이름은 설명보다 확실히 크게 한다.

예:

```css
.project h3 {
  font-size: 28px;
  font-weight: 500;
}
```

너무 굵은 Bold를 남발하지 않는다.

---

# 13. 섹션 제목

예:

```text
STREAM
MUSIC
ART
```

큰 제목보다는 카테고리 라벨처럼 처리한다.

예:

```css
.section-title {
  font-size: 13px;
  letter-spacing: 0.14em;
  font-weight: 600;
}
```

---

# 14. 링크 스타일

버튼 모양으로 만들지 않는다.

아래처럼 텍스트 링크로 보이게 한다.

```text
OPEN ↗
GITHUB ↗
VIEW ↗
```

예:

```css
.project-links a {
  text-decoration: none;
  color: inherit;
}

.project-links a:hover {
  text-decoration: underline;
}
```

버튼 배경색, pill UI 등은 사용하지 않는다.

---

# 15. 구분선

작업물 사이에는 아주 얇은 선을 사용할 수 있다.

예:

```css
border-bottom: 1px solid #e7e7e7;
```

또는 충분한 여백이 있다면 선도 생략 가능하다.

---

# 16. 이미지

기본적으로 이미지 없는 사이트를 목표로 한다.

프로그램 캡처 이미지가 꼭 필요한 경우에만 선택적으로 추가한다.

이미지를 추가하더라도:

- 한 프로그램당 최대 1장
- 큰 히어로 이미지 금지
- 장식용 이미지 금지
- hover 확대 효과 필요 없음
- lazy loading 사용

이미지가 없어도 레이아웃이 완전히 유지되어야 한다.

---

# 17. 반응형

모바일에서도 별도 디자인을 만들지 않는다.

자연스럽게 세로로 내려오도록 한다.

예:

```css
@media (max-width: 640px) {
  main {
    padding: 28px 18px 72px;
  }

  .project h3 {
    font-size: 24px;
  }

  nav {
    gap: 16px;
  }
}
```

---

# 18. 인터랙션

허용:

```text
링크 hover
smooth scroll
작은 opacity 변화
underline
```

사용하지 않을 것:

```text
페이지 전환 애니메이션
스크롤 패럴랙스
3D 효과
과도한 fade-in
카드 hover lift
강한 shadow
복잡한 cursor effect
```

사이트가 프로그램보다 튀면 안 된다.

---

# 19. 기술 구성

사이트 규모가 작으므로 최대한 단순하게 구성한다.

권장안:

```text
Vite
React
TypeScript
CSS
```

또는 더 단순하게:

```text
HTML
CSS
JavaScript
```

이 사이트 자체에 서버 기능은 필요하지 않다.

아래 기능도 만들지 않는다.

```text
관리자 페이지
로그인
DB
CMS
Supabase
API 서버
```

콘텐츠 수정은 소스 코드를 직접 수정하는 방식으로 한다.

새 작업물은 기존 `<article className="project">` 블록을 복사하고  
이름, 설명, 링크만 변경해서 추가한다.

새 카테고리는 기존 `<section>` 블록을 복사하고  
`id`, 섹션 제목, 내부 작업물만 변경해서 추가한다.

---

# 20. React를 사용하는 경우

추천 구조:

```text
src/
├─ App.tsx
├─ components/
│  └─ Header.tsx
├─ styles/
│  └─ global.css
└─ main.tsx
```

작업물 목록과 섹션은 가능하면 `App.tsx` 안에서 바로 확인할 수 있게 둔다.

예:

```tsx
function App() {
  return (
    <main>
      <Header />

      <section id="stream" className="work-section">
        <h2 className="section-title">STREAM</h2>

        <article className="project">
          ...
        </article>

        <article className="project">
          ...
        </article>
      </section>

      <section id="music" className="work-section">
        ...
      </section>

      <section id="art" className="work-section">
        ...
      </section>
    </main>
  );
}
```

목적은 아키텍처를 예쁘게 만드는 것이 아니라  
**파일을 열었을 때 바로 복사/수정할 위치를 찾을 수 있게 하는 것**이다.

컴포넌트를 지나치게 잘게 분리하지 않는다.

---

# 21. URL 처리

외부 링크는 새 탭으로 연다.

```html
target="_blank"
rel="noopener noreferrer"
```

OPEN / GITHUB / VIEW 모두 동일하게 적용한다.

---

# 22. 접근성

기본적인 부분만 지킨다.

- 시맨틱 HTML 사용
- `main`, `nav`, `section`, `article`
- 키보드 포커스 표시 유지
- 링크에 실제 텍스트 제공
- 색상만으로 의미를 전달하지 않음

---

# 23. SEO

페이지 제목:

```text
APAM Works
```

description 예시:

```text
Illustration, streaming tools and music tools by APAM.
```

Open Graph는 최소 구성만 한다.

---

# 24. 초기 콘텐츠

초기 버전에는 아래 항목만 넣는다.

```text
STREAM
- Donation Timer
- Forbidden Word

MUSIC
- Song Player

ART
- Illustration
```

---

# 25. 최종 화면 예시

```text
APAM.

ART      STREAM      MUSIC


────────────────────────────────

STREAM


Donation Timer

후원으로 시간을 연장하는 방송용 타이머.

OPEN ↗    GITHUB ↗


────────────────────────────────


Forbidden Word

후원으로 금칙어를 추가하고 감지하는 방송용 게임.

OPEN ↗    GITHUB ↗


────────────────────────────────

MUSIC


Song Player

신청곡을 받고 곡을 찾아
가사와 함께 재생하는 방송용 플레이어.

OPEN ↗    GITHUB ↗


────────────────────────────────

ART


Illustration

그림 작업물 모음.

VIEW ↗
```

---

# 26. 구현 시 중요한 사항

Codex는 구현 과정에서 새로운 섹션이나 기능을 임의로 추가하지 않는다.

특히 아래 항목은 추가하지 않는다.

```text
About Me
Profile
Career
Skills
Tech Stack
Contact Form
Blog
Timeline
Testimonials
Statistics
Project Detail Page
Admin Page
Login
Database
Footer SNS icon collection
```

필요한 것은 오직:

```text
Header
Category Navigation
Project List
External Links
```

이다.

---

# 27. 디자인 판단 우선순위

디자인 선택이 필요한 경우 다음 순서로 판단한다.

```text
1. 읽기 쉬운가
2. 원하는 프로그램을 빠르게 찾을 수 있는가
3. OPEN / GITHUB 링크를 바로 찾을 수 있는가
4. 작업물을 추가하기 쉬운가
5. 단순한가
```

예쁘게 꾸미는 것은 우선순위가 아니다.

---

# 28. 완료 조건

아래 조건을 모두 만족하면 1차 구현 완료로 본다.

- [ ] 단일 페이지로 동작
- [ ] `APAM.` 로고 텍스트 표시
- [ ] ART / STREAM / MUSIC 앵커 네비게이션
- [ ] STREAM에 Donation Timer 표시
- [ ] STREAM에 Forbidden Word 표시
- [ ] MUSIC에 Song Player 표시
- [ ] ART에 Illustration 표시
- [ ] 각 프로그램 설명은 짧게 표시
- [ ] 프로그램별 OPEN 링크 지원
- [ ] 프로그램별 GITHUB 링크 지원
- [ ] ART는 VIEW 링크 지원
- [ ] 기존 작업물 JSX/HTML 블록을 복사해서 새 작업물 추가 가능
- [ ] 기존 섹션 블록을 복사해서 새 카테고리 추가 가능
- [ ] 콘텐츠 수정을 위해 관리자 페이지나 DB가 필요하지 않음
- [ ] 모바일 대응
- [ ] 이미지 없이도 정상적으로 완성된 디자인
- [ ] 불필요한 애니메이션 없음
- [ ] 별도 상세 페이지 없음
- [ ] 자기소개 / 경력 / 기술 스택 섹션 없음
