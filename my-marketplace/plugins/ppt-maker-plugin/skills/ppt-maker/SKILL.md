---
name: web-presentation
description: >
  순수 HTML · CSS · JavaScript만으로 풀스크린 웹 프레젠테이션을 만드는 스킬.
  외부 라이브러리 없이 단일 HTML 파일 하나로 완결되는 슬라이드 덱을 생성한다.
  방향키(← →) 슬라이드 이동, F키 전체화면, 슬라이드 번호 표시가 기본 포함된다.
  Space·PageDown 다음 슬라이드, Home/End 첫·마지막 슬라이드, 터치 스와이프도 지원한다.
  사용자가 "슬라이드 만들어줘", "발표자료", "웹 프레젠테이션", "HTML 슬라이드",
  "Reveal.js 없이", "바닐라 슬라이드" 등을 언급하면 반드시 이 스킬을 사용한다.
  콘텐츠(주제, 섹션 목록 등)만 받아도 디자인·구조·JS 로직까지 완성된 HTML을 바로 생성한다.
---

# Web Presentation Skill

## 목표

사용자가 제공한 주제와 내용으로 **단일 HTML 파일** 형태의 완성된 웹 프레젠테이션을 만든다.
파일 하나만 브라우저에서 열면 즉시 동작해야 한다. npm, 빌드 도구, CDN 의존 라이브러리 없음.

---

## 필수 기능 체크리스트

생성하는 모든 프레젠테이션은 아래 기능을 **빠짐없이** 포함해야 한다.

| 기능 | 구현 방법 |
|------|-----------|
| 방향키(← →) 슬라이드 이동 | `keydown` 이벤트, `ArrowLeft` / `ArrowRight` |
| Space · PageDown 다음 | `keydown` 이벤트 |
| F키 전체화면 토글 | `document.documentElement.requestFullscreen()` |
| 슬라이드 번호 표시 | 우하단 고정 `#counter` (`현재 / 전체` 형식) |
| 하단 프로그레스 바 | `#progress-fill` width 퍼센트 갱신 |
| 슬라이드 전환 애니메이션 | CSS transition + `translate3d` (GPU 가속) |
| 터치 스와이프 | `touchstart` / `touchend`, 50px 임계값 |
| 키 힌트 | 최초 로드 시 표시, 첫 키 입력 시 숨김 |
| 반응형 타이포그래피 | `clamp()` 사용 |
| 모션 감소 대응 | `@media (prefers-reduced-motion: reduce)` |

---

## HTML 골격

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>프레젠테이션 제목</title>
  <!-- 폰트: 한글 포함 시 Noto Sans KR, 코드 블록 있으면 JetBrains Mono 추가 -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@400;700&family=Inter:wght@400;500;700&display=swap" rel="stylesheet">
  <style>/* CSS */</style>
</head>
<body>
<div id="app">
  <section class="slide slide-1 is-active"> ... </section>
  <section class="slide slide-2"> ... </section>
  <!-- 슬라이드 추가 -->
</div>

<!-- 항상 이 세 요소를 포함 -->
<div id="progress-bar"><div id="progress-fill"></div></div>
<div id="counter">1 / N</div>
<div id="key-hint">
  <kbd>←</kbd><kbd>→</kbd> 이동 &nbsp;|&nbsp;
  <kbd>F</kbd> 전체화면 &nbsp;|&nbsp;
  <kbd>Space</kbd> 다음
</div>

<script>/* JS */</script>
</body>
</html>
```

---

## CSS 핵심 패턴

아래 CSS를 항상 기반으로 사용하고, 사용자 요청 테마에 맞게 색상·폰트만 수정한다.

```css
*, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }
html { -webkit-font-smoothing: antialiased; }

body {
  height: 100vh;
  height: 100dvh;       /* 모바일 주소창 처리 */
  overflow: hidden;
  background: #0E0C08;
  font-family: 'Noto Sans KR', 'Inter', sans-serif;
  color: #F0E8D8;
}

#app { position: relative; width: 100%; height: 100%; }

/* 슬라이드: 절대 위치로 쌓기 */
.slide {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  pointer-events: none;
  will-change: transform, opacity;
  transition: opacity 0.4s ease, transform 0.4s ease;
}
.slide.is-active {
  opacity: 1;
  pointer-events: auto;
  z-index: 2;
}

/* 콘텐츠 폭 제한 */
.content {
  width: min(90vw, 680px);
  padding: 0 clamp(16px, 4vw, 36px);
  text-align: center;
}

/* 빌드 효과 아이템 */
.step {
  opacity: 0;
  transform: translateY(14px);
  transition: opacity 0.4s ease, transform 0.4s ease;
}
.step.show { opacity: 1; transform: translateY(0); }

/* 프로그레스 바 */
#progress-bar {
  position: fixed; bottom: 0; left: 0;
  width: 100%; height: 3px;
  background: rgba(255,255,255,0.1);
  z-index: 100;
}
#progress-fill {
  height: 100%;
  background: linear-gradient(90deg, #7c7cff, #a0a0ff);
  width: 0;
  transition: width 0.3s ease;
}

/* 슬라이드 번호 */
#counter {
  position: fixed;
  bottom: 14px; right: 18px;
  font-family: 'Inter', sans-serif;
  font-size: 0.78rem;
  color: rgba(255,255,255,0.35);
  z-index: 100;
  letter-spacing: 0.06em;
}

/* 키 힌트 */
#key-hint {
  position: fixed;
  bottom: 12px; left: 50%;
  transform: translateX(-50%);
  font-family: 'Inter', sans-serif;
  font-size: 0.72rem;
  color: rgba(255,255,255,0.2);
  z-index: 100;
  white-space: nowrap;
  transition: opacity 0.5s;
  pointer-events: none;
}
#key-hint.hide { opacity: 0; }
kbd {
  display: inline-block;
  padding: 1px 7px;
  border: 1px solid rgba(255,255,255,0.2);
  border-radius: 3px;
  font-size: 0.7rem;
}

@media (max-width: 600px) { .cards { grid-template-columns: 1fr; } }
@media (prefers-reduced-motion: reduce) {
  .slide, .step, #progress-fill { transition: none !important; }
}
```

---

## JavaScript 핵심 로직

아래 JS를 항상 포함한다. **전체화면(F키)** 로직이 핵심이다.

```js
(function () {
  'use strict';

  const slides   = Array.from(document.querySelectorAll('.slide'));
  const TOTAL    = slides.length;
  const DURATION = 400;
  const STAGGER  = 120;

  let cur = 0;
  let busy = false;
  let staggerTimers = [];

  /* ── 초기화 ── */
  function init() {
    const h = hashToIndex();
    if (h !== null) cur = h;
    slides.forEach((s, i) => s.classList.toggle('is-active', i === cur));
    showStaggered(cur, 80);
    setHash(cur);
    refreshUI();

    document.addEventListener('keydown', onKey);
    setupSwipe();
    window.addEventListener('hashchange', onHashChange);
  }

  /* ── 빌드 효과: 순차 등장 ── */
  function showStaggered(idx, delay) {
    staggerTimers.forEach(t => clearTimeout(t));
    staggerTimers = [];
    const items = Array.from(slides[idx].querySelectorAll('.step[data-step]'))
      .sort((a, b) => +a.dataset.step - +b.dataset.step);
    items.forEach((el, i) => {
      staggerTimers.push(setTimeout(() => el.classList.add('show'), (delay || 0) + i * STAGGER));
    });
  }

  function resetSteps(idx) {
    slides[idx].querySelectorAll('.step').forEach(el => el.classList.remove('show'));
  }

  /* ── 슬라이드 전환 ── */
  function goTo(idx, instant) {
    if (idx < 0 || idx >= TOTAL) return;
    if (busy && !instant) return;

    const prevIdx = cur;
    const prev = slides[prevIdx];
    const next = slides[idx];

    if (instant) {
      staggerTimers.forEach(t => clearTimeout(t));
      staggerTimers = [];
      slides.forEach((s, i) => {
        s.classList.toggle('is-active', i === idx);
        s.style.opacity = s.style.transform = '';
        if (i !== idx) resetSteps(i);
      });
      cur = idx;
      showStaggered(cur, 0);
      setHash(cur); refreshUI();
      return;
    }

    busy = true;
    staggerTimers.forEach(t => clearTimeout(t));
    staggerTimers = [];

    const dir = idx > cur ? 1 : -1;
    next.style.transition = 'none';
    next.style.transform  = `translate3d(${dir * 60}px, 0, 0)`;
    next.style.opacity    = '0';
    next.classList.add('is-active');

    void next.offsetHeight;
    next.style.transition = '';
    next.style.transform  = 'translate3d(0, 0, 0)';
    next.style.opacity    = '1';
    prev.style.transform  = `translate3d(${-dir * 60}px, 0, 0)`;
    prev.style.opacity    = '0';

    cur = idx;
    setHash(cur); refreshUI();

    let done = false;
    const finish = () => {
      if (done) return; done = true;
      prev.classList.remove('is-active');
      prev.style.cssText   = '';
      next.style.transform = '';
      next.style.opacity   = '';
      resetSteps(prevIdx);
      showStaggered(cur, 0);
      busy = false;
    };
    next.addEventListener('transitionend', function h(e) {
      if (e.propertyName === 'opacity') { next.removeEventListener('transitionend', h); finish(); }
    });
    setTimeout(finish, DURATION + 80);
  }

  /* ── 키보드: 방향키 + F 전체화면 ── */
  function onKey(e) {
    if (isEditing()) return;
    switch (e.key) {
      case 'ArrowRight': case 'PageDown':
        e.preventDefault(); goTo(cur + 1, false); break;
      case ' ':
        e.preventDefault(); goTo(cur + 1, false); break;
      case 'ArrowLeft': case 'PageUp':
        e.preventDefault(); goTo(cur - 1, false); break;
      case 'Home': e.preventDefault(); goTo(0,         true); break;
      case 'End':  e.preventDefault(); goTo(TOTAL - 1, true); break;
      case 'f': case 'F':
        e.preventDefault(); toggleFullscreen(); break;
    }
    document.getElementById('key-hint').classList.add('hide');
  }

  /* ── 전체화면 토글 ── */
  function toggleFullscreen() {
    if (!document.fullscreenElement) {
      document.documentElement.requestFullscreen().catch(() => {});
    } else {
      document.exitFullscreen().catch(() => {});
    }
  }

  function isEditing() {
    const t = document.activeElement?.tagName;
    return t === 'INPUT' || t === 'TEXTAREA';
  }

  /* ── 터치 스와이프 ── */
  function setupSwipe() {
    let sx = 0, sy = 0;
    document.addEventListener('touchstart', e => {
      sx = e.touches[0].clientX; sy = e.touches[0].clientY;
    }, { passive: true });
    document.addEventListener('touchend', e => {
      if (busy) return;
      const dx = sx - e.changedTouches[0].clientX;
      const dy = sy - e.changedTouches[0].clientY;
      if (Math.abs(dx) > Math.abs(dy) && Math.abs(dx) > 48) {
        dx > 0 ? goTo(cur + 1, false) : goTo(cur - 1, false);
        document.getElementById('key-hint').classList.add('hide');
      }
    }, { passive: true });
  }

  /* ── URL hash ── */
  function setHash(idx) {
    const h = `#slide-${idx + 1}`;
    if (location.hash !== h) history.pushState({ slide: idx }, '', h);
  }
  function hashToIndex() {
    const m = location.hash.match(/^#slide-(\d+)$/);
    if (!m) return null;
    const n = parseInt(m[1]) - 1;
    return n >= 0 && n < TOTAL ? n : null;
  }
  function onHashChange() {
    const n = hashToIndex();
    if (n !== null && n !== cur) goTo(n, false);
  }

  /* ── UI 갱신 ── */
  function refreshUI() {
    document.getElementById('progress-fill').style.width = `${((cur + 1) / TOTAL) * 100}%`;
    document.getElementById('counter').textContent = `${cur + 1} / ${TOTAL}`;
  }

  init();
})();
```

---

## 슬라이드 콘텐츠 패턴

각 슬라이드는 `data-step` 속성으로 빌드 효과를 제어한다. step 번호 순서대로 등장한다.

### 타이틀 슬라이드
```html
<section class="slide slide-1 is-active">
  <div class="content">
    <p  class="step label"  data-step="1">부제목 / 날짜</p>
    <h1 class="step title"  data-step="2">메인 제목</h1>
    <div class="step divider" data-step="3"></div>
    <p  class="step body"   data-step="4">설명 문장</p>
  </div>
</section>
```

### 목록 슬라이드
```html
<section class="slide slide-2">
  <div class="content">
    <p  class="step label"    data-step="1">섹션명</p>
    <h2 class="step subtitle" data-step="2">슬라이드 제목</h2>
    <ul class="list">
      <li class="step" data-step="3"><strong>항목 1</strong> — 설명</li>
      <li class="step" data-step="4"><strong>항목 2</strong> — 설명</li>
    </ul>
  </div>
</section>
```

### 카드 그리드 슬라이드
```html
<section class="slide slide-3">
  <div class="content">
    <p class="step label" data-step="1">섹션명</p>
    <h2 class="step subtitle" data-step="2">슬라이드 제목</h2>
    <div class="step cards" data-step="3">
      <div class="card">
        <div class="card-title">카드 제목</div>
        <div class="card-body">카드 내용</div>
      </div>
      <!-- 카드 반복 -->
    </div>
  </div>
</section>
```

### 코드 블록 슬라이드
```html
<section class="slide slide-4">
  <div class="content">
    <p class="step label" data-step="1">Code</p>
    <h2 class="step subtitle" data-step="2">슬라이드 제목</h2>
    <div class="step code-block" data-step="3">
      <code>코드 내용</code>
    </div>
  </div>
</section>
```

---

## 타이포그래피 클래스

| 클래스 | 용도 | `font-size` (clamp 권장) |
|--------|------|--------------------------|
| `.label` | 섹션명, 상단 작은 텍스트 | `clamp(0.85rem, 1.6vw, 2rem)` |
| `.title` | 메인 제목 (h1) | `clamp(2.3rem, 6vw, 5rem)` |
| `.subtitle` | 섹션 제목 (h2) | `clamp(1.3rem, 3vw, 1.8rem)` |
| `.body` | 본문 | `clamp(1.1rem, 2.2vw, 1.5rem)` |
| `.big` | 강조 아이콘/숫자 | `clamp(4rem, 13vw, 8rem)` |
| `.divider` | 구분선 (44px × 3px) | — |
| `.tags` / `.tag` | 태그 묶음 | `clamp(0.88rem, 1.6vw, 1rem)` |

---

## 슬라이드별 배경색 패턴

슬라이드마다 `.slide-N` 클래스로 구분한다. 아래는 다크 골드 테마 예시다.

```css
.slide-1 { background: linear-gradient(150deg, #100E0A 0%, #1C1A12 50%, #140E08 100%); }
.slide-2 { background: linear-gradient(150deg, #0A0C12 0%, #10161E 50%, #0C1018 100%); }
.slide-3 { background: linear-gradient(150deg, #120C08 0%, #1E1612 50%, #140E0A 100%); }
```

사용자가 밝은 테마를 요청하면 `body` background와 text color, 각 슬라이드 배경을 반전하여 적용한다.

---

## 결과물 기준

완성된 HTML 파일은:
1. 브라우저에서 바로 열면 동작 (서버 불필요)
2. 방향키(← →)로 슬라이드 이동
3. `F` 키로 전체화면 토글
4. 우하단에 `현재 / 전체` 형식 슬라이드 번호 표시
5. 하단 프로그레스 바
6. 빌드 효과 (data-step 순차 등장)
7. 터치 스와이프 지원
8. 단 하나의 HTML 파일로 완결

---

## 사용자 커스터마이징 가이드

출력 후 사용자가 요청할 수 있는 변형:

- **슬라이드 추가**: `<section class="slide slide-N">` + `.slide-N { background: ... }` CSS 추가
- **테마 변경**: `body` background + 각 슬라이드 배경 + accent 색상 변경
- **폰트 변경**: `<link>` href + `font-family` 교체
- **전환 속도**: `DURATION` 상수 및 CSS transition 시간 동기화

---

## 주의사항

- `isAnimating(busy)` 플래그 없이 연타하면 슬라이드 상태가 깨진다 — 반드시 포함
- `transitionend`만 믿지 말고 `setTimeout` fallback 항상 추가
- `left/top` 애니메이션 금지 — `transform` + `opacity`만 사용
- 전체화면 API는 사용자 제스처(클릭/키 입력) 내에서만 호출 가능
