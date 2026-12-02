---
title: "JavaScript 없이 자동 리사이즈되는 폼과 칼럼 — Baseline 2026의 field-sizing·sibling-count()·@scope 실전 가이드"
date: "2026-12-02"
keywords: ["Baseline 2026", "field-sizing", "sibling-count", "CSS 네스팅", "Web Platform", "프론트엔드"]
lang: "ko"
description: "Baseline 2026에 새로 들어온 field-sizing, sibling-count(), @scope를 실제 코드로 적용해 보는 가이드. 지금까지 JavaScript로 짜던 자동 리사이즈 textarea, 동적 칼럼, 스타일 스코프를 CSS 한 줄로 대체하는 방법과 주의사항을 정리한다."
---

# JavaScript 없이 자동 리사이즈되는 폼과 칼럼 — Baseline 2026의 field-sizing·sibling-count()·@scope 실전 가이드

프론트엔드 코드베이스를 들여다보면 의외로 많은 양의 JavaScript가 "레이아웃 잡는 일"을 하고 있습니다. textarea에 텍스트가 늘어나면 높이를 다시 계산해서 늘려주는 auto-resize 스크립트, 자식 개수에 따라 `flex: 1` 비율을 JS로 나눠주는 코드, 서드파티 위젯 CSS가 새는 것을 막으려고 클래스명에 접두사를 붙이는 작업까지. 이 중 상당수가 2026년 기준 CSS만으로 끝낼 수 있게 되었습니다.

이 글에서는 **2026년에 Baseline Newly available이 된 기능** 중에서 특히 "JS로 흉내 내던 것을 대체하는" 3가지 — `field-sizing`, `sibling-count()`, `@scope` — 를 실제 코드와 함께 다룹니다. 모든 기능은 web.dev와 MDN 양쪽에서 Baseline 상태를 교차 확인했고, 문법은 MDN 공식 명세 기준으로 작성했습니다.

## Baseline이 정확히 뭔가: "지금 써도 되는가"의 판정 기준

먼저 용어부터 정리하겠습니다. Web Platform Baseline은 어떤 웹 기능이 주요 브라우저(Chrome, Edge, Firefox, Safari의 핵심 브라우저 세트)에서 안정적으로 쓸 수 있는지를 알려주는 척도입니다.

- **Newly available**: 핵심 브라우저 전부에서 최신 버전 기준으로 동작하기 시작한 시점. 이제 막 "써도 된다" 판정을 받은 상태입니다.
- **Widely available**: 핵심 브라우저 전부에서 **30개월 이상** 지원된 상태. 폴리필 없이 써도 되는 "안전 구역"입니다.

이 글의 주인공들은 전부 **2026년에 Newly available**이 된 기능입니다. 즉 "최신 브라우저에서는 확실히 동작하지만, 2023~2024년형 기기나 브라우저에서는 깨질 수 있다"는 트레이드오프를 안고 있습니다. 회사 내부 도구나 관리자 화면처럼 브라우저를 통제할 수 있는 환경이라면 바로 도입할 수 있고, 불특정 다수 대상 서비스라면 점진적 강화 전략이 필요합니다. 이 판단 기준은 글 마지막의 주의사항 섹션에서 다시 다룹니다.

## 1. field-sizing: content — auto-resize 스크립트의 퇴장

지금까지 "내용에 맞춰 커지는 textarea"를 만들려면 대략 이런 코드를 썼습니다.

```javascript
// 전통적인 auto-resize 패턴
const textarea = document.querySelector('textarea');
textarea.addEventListener('input', () => {
  textarea.style.height = 'auto';
  textarea.style.height = textarea.scrollHeight + 'px';
});
```

리플로우를 매 입력마다 유발하고, 초기 로드 시 한 번 강제 실행해야 하고, `placeholder`만 있는 상태와 내용이 있는 상태의 크기 차이도 직접 처리해야 했습니다. 2026년 6월 `field-sizing`이 Baseline Newly available이 되면서 이 전부가 CSS 한 줄로 대체됩니다.

```css
textarea,
input[type="text"],
input[type="email"] {
  field-sizing: content;
  min-width: 12rem;
  max-width: 100%;
}
```

값은 두 가지뿐입니다. `content`는 요소가 내용에 맞춰 줄어들고 늘어나도록, `fixed`(기본값)는 전통적인 고정 크기로 동작합니다. `field-sizing: content`를 적용하면 텍스트 계열 `<input>`(email, number, password, search, tel, text, url), `<textarea>`, `<select>`, file input이 내용에 맞춰 크기가 변합니다. textarea는 가로 폭이 제한되면 세로로 늘어나고, 세로 제한에 도달하면 스크롤바가 나타납니다.

**도입 전 반드시 알아야 할 주의사항**이 몇 가지 있습니다. MDN 문서에 명시된 내용입니다.

1. **`size`, `rows`, `cols` 속성이 무시됩니다.** `field-sizing: content`가 기본 선호 크기를 덮어쓰기 때문입니다. 레거시 마크업에서 이 속성들로 크기를 잡아왔다면 동작이 바뀝니다.
2. **고정 `width`/`height`를 함께 쓰지 마세요.** `field-sizing: content`를 무력화하고 크기를 다시 고정시킵니다. 대신 `min-width`/`max-width`/`max-height`로 범위를 잡는 것이 권장 패턴입니다.
3. **`maxlength`에 도달하면 성장이 멈춥니다.** 캐릭터 제한이 있는 폼에서는 자연스러운 동작이지만, 제한 없는 필드에서는 `max-width`를 반드시 설정해야 무한정 늘어나는 사고를 막을 수 있습니다.
4. **min-width를 지정하지 않으면 커서 폭만큼만 렌더링됩니다.** 빈 input이 지나치게 좁아 보이므로 최소 폭을 함께 지정하는 것이 실용적입니다.

코드 리뷰 관점에서 보면 이 기능의 진짜 가치는 줄어드는 코드가 아니라 **사라지는 상태 동기화 버그**입니다. JS가 DOM 상태와 스타일을 수동으로 동기화하던 지점이 사라지면, "붙여넣기 하면 크기가 안 맞는 버그", "초기 렌더 시 한 프레임 튀는 버그" 같은 것들이 구조적으로 발생할 수 없어집니다.

## 2. sibling-count() — 자식 수를 아는 CSS

"자식이 3개면 3등분, 5개면 5등분" 같은 레이아웃은 지금까지 JS나 서버 템플릿에서 클래스를 계산해서 처리해왔습니다. 2026년 8월 Baseline Newly available이 된 `sibling-count()`는 이 정보를 CSS 안에서 계산합니다.

```css
ul {
  list-style: none;
  display: flex;
  padding: 0;
}

li {
  width: calc(100% / sibling-count());
}
```

`sibling-count()`는 같은 부모를 공유하는 형제 DOM 요소의 총 개수(자기 자신 포함)를 `<integer>`로 반환합니다. MDN의 예제 그대로인 위 코드에서 항목이 5개면 각 `li`는 `calc(100% / 5)` 폭을 갖게 되고, 항목이 늘어나면 자동으로 비율이 재계산됩니다. 서버에서 렌더링하는 리스트에 항목 수가 유동적인 경우, 템플릿에 조건 분기나 클래스 주입 없이 CSS만으로 균등 분할이 유지됩니다.

핵심 차이점 하나를 짚자면, 비슷한 일을 하던 `counter()`는 `<string>`을 반환해서 생성 콘텐츠(`content` 속성) 표시용이고, `sibling-count()`는 `<integer>`를 반환해서 `calc()` 안에서 계산에 직접 쓸 수 있습니다. 또한 명세상 짝인 `sibling-index()`도 있으니, "내가 몇 번째 자식인가"가 필요한 레이아웃(예: 첫 줄에만 두꺼운 구분선 그리기)도 조합할 수 있습니다.

실전 응용으로 써먹을 만한 패턴을 하나 더 소개합니다. `calc()`의 나눗셈은 "길이 ÷ 형제 수" 형태로도 쓸 수 있습니다.

```css
.tag-list {
  display: flex;
}

.tag {
  /* 형제가 많아질수록 개별 태그 폭이 줄어드는 태그 클라우드 */
  max-width: calc(100% / sibling-count());
}
```

태그 클라우드처럼 "많으면 작게, 적으면 크게"가 필요한 UI를 JS 계산 없이 선언할 수 있습니다.

## 3. @scope — 특정 DOM 하위 트리에만 적용되는 스타일

세 번째는 2026년 3월 Baseline Newly available이 된 `@scope` 앳룰입니다. 문제 상황은 프론트엔드 개발자라면 누구나 아는 것입니다. 서드파티 위젯이나 사용자 생성 콘텐츠 영역에 스타일이 새어 들어가거나, 반대로 전역 스타일이 위젯 내부를 오염시키는 문제죠. 지금까지는 BEM 네이밍 규칙 같은 약속이나 CSS Modules 같은 빌드 타임 도구로 우회해왔습니다.

`@scope`는 이 경계를 런타임 CSS 레벨에서 만듭니다.

```css
/* .widget 내부에만 적용되고, .footer 안의 .widget은 제외 */
@scope (.widget) to (.footer) {
  h3 {
    font-size: 1.25rem;
  }

  a {
    color: rebeccapurple;
  }
}
```

위 코드에서 `to (.footer)`는 **하한 경계(lower boundary)** 역할을 합니다. `.widget` 내부를 스코프로 삼되, 그 안에서 `.footer`가 시작되는 지점부터는 스코프가 적용되지 않습니다. 서드파티 위젯 내부에 우리 스타일이 새어 들어가는 것을 구조적으로 차단하는 것이죠. `@scope`를 JavaScript에서 다뤄야 한다면 CSSOM 인터페이스인 `CSSScopeRule`로 접근할 수 있습니다.

실전에서 가치가 큰 시나리오는 **마크다운 렌더러 출력 스타일링**입니다. 사용자 입력을 렌더링한 영역에는 타이포그래피 스타일을 적용하면서, 같은 페이지의 앱 UI에는 영향을 주지 않아야 하는 경우가 대표적입니다.

```css
@scope (.prose-body) {
  :scope {
    line-height: 1.7;
  }

  h2 { margin-top: 2rem; }
  pre { overflow-x: auto; }
}
```

`:scope`로 스코프 루트 자체를 지정할 수 있다는 점도 기억해두면 좋습니다. 이 패턴은 CSS Modules가 빌드 타임에 하던 격리를 런타임에 제공하므로, 빌드 파이프라인 없이 CDN에 올리는 프로젝트에서 특히 유용합니다.

## 곁가지: 같은 시기에 Widely available이 된 것들

2026년에는 기존 Newly available 기능들이 대거 Widely available(안전 구역) 진입했습니다. 2026년 6월 기준으로 `:has()` 의사 클래스, CSS 네스팅의 `&` 선택자, `URL.canParse()`가, 8월에는 Declarative Shadow DOM이 이 상태가 되었습니다. 이들은 폴리필 걱정 없이 바로 쓸 수 있다는 뜻입니다.

그중 `URL.canParse()`는 짧지만 자주 쓰게 되는 패턴이라 소개합니다.

```javascript
// 예외 처리 try...catch 대신
if (URL.canParse(userInput, location.href)) {
  const url = new URL(userInput, location.href);
  // 안전하게 사용
}
```

문자열이 유효한 URL인지 검사할 때 `new URL()` 생성자가 던지는 예외를 try...catch로 잡던 패턴을 boolean 반환으로 대체합니다. Web Workers에서도 사용할 수 있어서, 메인 스레드 밖에서 링크 검증을 처리하는 데도 쓸모가 있습니다.

## 도입 전 체크리스트

마지막으로 2026년형 기능을 실제 서비스에 넣기 전에 제가 확인하는 순서를 정리합니다.

1. **트래픽의 브라우저 분포를 먼저 본다.** Newly available 기능은 최신 브라우저에서만 동작합니다. 분석 도구에서 최근 3개월 점유율을 확인하고, 구형 비율이 높다면 아래 2번으로 갑니다.
2. **점진적 강화로 설계한다.** 이 글의 3가지 기능은 전부 "JS 폴백이 이미 있는 기능"이라는 공통점이 있습니다. `field-sizing`을 적용해도 auto-resize 스크립트를 지우지 말고 `@supports (field-sizing: content)` 가드 안에서 새 경로만 활성화하세요.
3. **폭 발산을 가드한다.** `field-sizing: content`에는 `max-width`, `sibling-count()` 나눗셈에는 0이 될 수 없다는 가정(빈 컨테이너) 확인을 각각 챙깁니다.
4. **알림을 구독한다.** Web Platform Status 대시보드에서 GitHub로 로그인하면 기능이 Baseline에 진입할 때 이메일, RSS, Slack 웹훅으로 알림을 받을 수 있습니다. 월간 단위로 정리된 web.dev의 Baseline monthly digest도 있으니, 팀 채널에 RSS를 걸어두면 "이 기능 이제 써도 되나요?"라는 회의 주제를 자동으로 해소해 줍니다.

## 결론

- `field-sizing: content`(2026년 6월~)로 textarea/input auto-resize JavaScript를 대체할 수 있다. 단, `size`/`rows`/`cols` 무시, 고정 width/height 충돌, min-width 필수라는 세 가지 주의점이 있다.
- `sibling-count()`(2026년 8월~)로 형제 수 기반 균등 분할·비율 계산을 CSS 안에서 할 수 있다. `counter()`와 달리 `<integer>`를 반환해 `calc()`와 조합된다.
- `@scope`(2026년 3월~)로 빌드 도구 없이 스타일 격리 경계를 만들 수 있다. 하한 경계(`to`)로 서드파티 위젯 오염도 차단한다.
- 이들은 전 Newly available이므로 최신 브라우저 대상이고, `@supports` 가드 + 기존 JS 폴백 유지가 안전한 도입 경로다.
- 당장 해볼 첫 단계: 가장 자주 고치는 폼 화면 하나에 `field-sizing: content`와 `min-width`/`max-width`를 넣고 기존 auto-resize 스크립트를 `@supports` 밖으로 빼보세요. 커밋 하나로 체감할 수 있는 가장 짧은 경로입니다.
