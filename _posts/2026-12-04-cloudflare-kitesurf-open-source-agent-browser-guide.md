---
title: "Cloudflare Kitesurf 오픈소스 공개 — Chromium 없이 AI 에이전트용 브라우저를 Docker로 띄워 Playwright 붙이는 법"
date: "2026-12-04"
keywords: ["Kitesurf", "Cloudflare Workers", "AI 에이전트", "headless browser", "Chrome DevTools Protocol", "Puppeteer", "Playwright"]
lang: "ko"
description: "2026년 11월 12일 Apache 2.0으로 공개된 Cloudflare Kitesurf의 아키텍처, Docker·Playwright 실전 연동, Chromium 대비 3~7배 절약 벤치마크, 그리고 쓰지 말아야 할 경우까지 정리한다."
---

# Cloudflare Kitesurf 오픈소스 공개 — Chromium 없이 AI 에이전트용 브라우저를 Docker로 띄워 Playwright 붙이는 법

AI 에이전트에 브라우저를 물리는 일은 이제 흔한 요구사항이 됐다. 문제는 도구다. 대부분의 파이프라인이 결국 "headless Chromium + Puppeteer"에 수렴하는데, Chromium은 애초에 사람이 쓰는 브라우저다. 탭, 테마, 확장 프로그램, 60fps 스크롤 — 에이전트에게 아무 쓸모 없는 것들에 메모리와 CPU를 쓴다. 에이전트가 진짜 필요로 하는 건 토큰 수, 컨텍스트 윈도우, 확장성, 비용이다.

Cloudflare는 2026년 8월 6일 이 문제에 대한 자기들의 답을 내놨다. Chromium 대신 Cloudflare Workers 위에서 아예 새로 짠 브라우저 엔진 **Kitesurf**다. 그리고 11월 12일, "오픈소스로 공개하겠다"던 8월의 약속이 실제로 이행됐다. GitHub에 Apache 2.0 라이선스로 풀렸고, 공개 세 주 만에 스타 2,700개를 넘겼다. 이 글에서는 Kitesurf가 어떻게 돼먹은 구조인지, Docker로 5분 안에 띄워 Playwright를 붙이는 법, 숫자로 확인되는 벤치마크, 그리고 어디에 쓰면 안 되는지까지 정리한다.

## Kitesurf는 무엇이고 어떻게 생겼나

Kitesurf는 "Chrome도 컨테이너도 없이" HTML을 파싱하고 CSS를 적용하고 페이지의 자바스크립트를 실행하고 스크린샷을 렌더링하는 실험 단계의 브라우저 엔진이다. 전부 Cloudflare Workers 위에서 돌아간다. 클라이언트 호환성의 핵심은 **CDP(Chrome DevTools Protocol)**다. Kitesurf가 CDP를 말하기 때문에, 수정 없이 Puppeteer, Playwright, chrome-remote-interface, 심지어 실제 Chrome DevTools 프론트엔드까지 그대로 연결된다.

구성 요소는 세 축으로 나뉜다.

- **Engine**: 유일하게 공개된(public-facing) 컴포넌트. CDP WebSocket과 REST API를 처리하고 세션 상태를 보관한다.
- **PageScript**: 페이지마다 Dynamic Workers로 떨어지는 격리된(isolate) 실행 환경. HTML 파싱과 자바스크립트 실행을 담당한다.
- **PageRenderer**: 프레임을 래스터라이즈하는 무상태(stateless) 렌더러. Engine이 RPC로 `renderFrame()`을 호출해 PNG를 받는다. 상태가 없으니 실패하면 죽이고 다시 띄우면 그만이다.

여기에 들어가는 부품들이 흥미롭다. HTML 파싱·DOM·레이아웃·페인팅에 **Blitz**(Rust로 짠 모듈형 렌더링 엔진), CSS 캐스케이드에 Firefox의 고성능 파서 **Stylo**, `eval` 처리를 위해 Rust로 작성된 **Boa** JS 엔진, 텍스트·2D 그래픽에 Linebender 라이브러리, PDF 출력에 Krilla를 쓴다. Rust 코어는 WebAssembly로 컴파일된다. 즉 "Rust 브라우저 엔진을 WASM으로 구워서 V8 isolate 위에서 돌리는" 구조다.

보안 설계도 눈여겨볼 만하다. **SandboxOutbound**라는 단일 워커만 네트워크에 직접 접근할 수 있고, 나머지 컴포넌트는 전부 Dynamic Workers의 격리 경계에 막혀 있다. SandboxOutbound가 CORS를 강제하고, 브라우저 형태의 헤더를 주입하고, 페이지별로 쿠키 jar를 분리한다. 에이전트가 임의의 출처에서 임의의 코드를 실행한다는 전제로 설계된 것이다. Cloudflare 자신의 표현을 빌리면 "모든 페이지 로드가 신뢰할 수 없는 입력(untrusted input)이고 모든 세션이 새로 시작된다"는 가정이다.

## 5분 실전: Docker로 띄우고 Playwright 붙이기

오픈소스 공개의 실무적 의미는 "Cloudflare 계정 없이 내 컴퓨터에서 돌려볼 수 있다"는 것이다. 저장소는 [github.com/cloudflare/kitesurf](https://github.com/cloudflare/kitesurf)다.

가장 빠른 경로는 공식 Docker 이미지다. amd64와 arm64 둘 다 제공되며, Cloudflare 계정이 필요 없고 Node.js도 필요 없다.

```bash
docker run --rm -p 127.0.0.1:8787:8787 ghcr.io/cloudflare/kitesurf
```

엔진은 1초 안에 뜬다. 브라우저에서 `http://127.0.0.1:8787/health`가 응답하면 준비된 것이다. 루트 URL에는 랜딩 페이지가 뜨는데, 여기에 URL을 넣으면 Chrome DevTools 프론트엔드가 내장돼 있어 DOM·콘솔·네트워크를 직접 들여다볼 수 있다.

이제 Playwright를 연결한다. CDP 엔드포인트에 `connectOverCDP`로 붙이면 기존 코드가 그대로 동작한다.

```js
import { chromium } from "playwright";

const browser = await chromium.connectOverCDP(
  "ws://127.0.0.1:8787/devtools/browser"
);
const page = await browser.contexts()[0].newPage();
await page.goto("https://example.com/");
await page.screenshot({ path: "page.png" });
await browser.close();
```

Puppeteer도 마찬가지다.

```js
import puppeteer from "puppeteer-core";

const browser = await puppeteer.connect({
  browserWSEndpoint: "ws://127.0.0.1:8787/devtools/browser",
});
const page = await browser.newPage();
await page.goto("https://example.com/");
await page.screenshot({ path: "page.png" });
await browser.disconnect();
```

소스에서 직접 빌드하려면 사전 요구사항이 좀 있는 편이다. Bazelisk(bazel), Node.js 22 이상, 저장소가 고정한 pnpm 9.15.4, 그리고 Rust nightly(비주얼 크레이트 패치 수정 시만)가 필요하고 macOS에서는 GNU tar(`brew install gnu-tar`)를 추가로 설치해야 한다.

```bash
git clone https://github.com/cloudflare/kitesurf.git
cd kitesurf
pnpm install --frozen-lockfile
pnpm run dev
```

첫 빌드는 Rust 코어와 벤더링된 크레이트를 컴파일하느라 시간이 걸리고, 이후엔 Bazel 캐시로 빨라진다. `pnpm run dev`는 빌드 후 `wrangler dev`를 띄워 8787 포트에서 CDP 엔드포인트를 서빙한다. 포트가 이미 쓰이고 있다면 `KITESURF_PORT=8799 pnpm run dev`처럼 바꾸면 된다.

배포에는 각주가 붙는다. Cloudflare 위에서 페이지별 Dynamic Worker 격리를 쓰려면 **Workers Paid 플랜**이 필요하다. 그리고 README의 경고를 글자 그대로 받아들여야 한다. Kitesurf에는 인증 계층이 없으므로 **인증 없이 그냥 배포하면 안 된다**.

## 숫자로 확인하기: 어디서 이기고 어디서 지나

"가볍다"는 말은 마케팅 언어가 될 수 있으니 Cloudflare가 공개한 측정값을 그대로 보자. Browser Run 퀵액션 5회 실행의 중앙값, 14개 URL 코퍼스 기준으로 웜 풀(warm pool) 상태의 Chromium과 비교한 것이다.

| 지표 | Kitesurf | Chromium (warm pool) | 차이 |
|------|----------|----------------------|------|
| CPU: 스크린샷 | 380 ms | 1,173 ms | 3.1배 적음 |
| CPU: HTML 추출 | 229 ms | 877 ms | 3.8배 적음 |
| 메모리: 스크린샷 | 57.8 MiB | 271.0 MiB | 4.7배 적음 |
| 메모리: HTML 추출 | 39.4 MiB | 273.7 MiB | 7.0배 적음 |
| 실행 시간: 스크린샷 | 1,148 ms | 637 ms | 1.8배 느림 |
| 실행 시간: HTML 추출 | 820 ms | 472 ms | 1.7배 느림 |

읽는 법이 중요하다. Kitesurf는 메모리와 CPU — 즉 **비용을 결정하는 지표** — 에서 3~7배 이긴다. 반면 벽시계 시간(wall time)은 1.7~1.8배 느리다. 이미 페이지를 본 JIT와 코드 렌더러의 경쟁이니 당연한 결과이고, Cloudflare도 이 격차의 대부분이 래스터라이즈와 JPEG/PNG 인코딩에서 나온다고 인정한다. 요약하면 "빠르지는 않지만 싸다, 특히 동시에 많이 돌릴 때"다.

로컬 엔진의 메모리 거동도 실측돼 있다. 각 내비게이션이 새 페이지 격리를 띄우고 이전 격리를 정지시키는데, 정지된 격리가 GC 전까지 메모리에 남는다. V8 `--expose-gc` 플래그 없이 돌리면 약 300페이지 로드 후 V8 out-of-memory로 죽는다. 플래그를 켜면 5개 병렬 연결에서 총 940페이지를 로드하고도 메모리가 4GB 아래에 머물렀다. `pnpm run dev`는 이 플래그와 `--no-flush-liftoff-code`를 기본으로 설정한다. Docker 이미지 자체는 대기 상태에서 약 350MiB, 페이지 실행 후 약 550MiB를 쓴다.

표준 준수도 숫자로 볼 수 있다. Kitesurf는 Web Platform Tests(WPT)로 검증되는데, 8월 도입 당시 통과한 서브테스트는 21만 5천 개였고 최신 문서 기준 23만 5천 개를 넘었다. 에이전트에게 중요한 영역의 커버리지는 DOM 97%, HTML 96%, Selection 99%, SVG 97%, Encoding 99%, CORS 95%, XHR 95%다. 단, WPT는 W3C 표준 적합성을 잴 뿐 "실제 웹사이트를 렌더링할 수 있는가"를 보증하지는 않는다. TodoMVC(바닐라, React, Vue, Angular, Preact), 위키백과, Hacker News, Cloudflare 블로그와 대시보드 대부분은 올바르게 렌더링된다.

## 어디에 쓰고, 어디에 쓰지 말 것

Kitesurf의 적합 영역은 명확하다. 페이지를 렌더링해야 하지만 픽셀 퍼펙트한 Chromium까지는 바라지 않는 AI 에이전트, 그리고 스크린샷·HTML 추출·PDF 생성 같은 원샷 퀵액션, 버스트성 워크로드. "태스크가 살아있는 동안만 존재하는, 완전히 격리된 무상태 엔진"이라는 설계 목표 그대로다. Cloudflare의 Browser Run에서 쓰려면 CDP 엔드포인트나 퀵액션 URL에 `browser=kitesurf` 파라미터 하나만 붙이면 기존 클라이언트가 그대로 동작한다.

```bash
curl -X POST 'https://api.cloudflare.com/client/v4/accounts/<ACCOUNT_ID>/browser-run/screenshot?browser=kitesurf' \
  -H 'Authorization: Bearer <API_TOKEN>' \
  -H 'Content-Type: application/json' \
  -d '{ "url": "https://example.com" }' \
  --output "screenshot.png"
```

MCP 클라이언트라면 `chrome-devtools-mcp`에 Browser Run의 CDP 웹소켓 엔드포인트를 `--wsEndpoint`로 넘겨 연결할 수 있다. 에이전트가 스크린샷을 토큰 효율적으로 소비할 수 있게 렌더링 충실도를 계속 개선 중이라는 점도 이 방향과 맞닿아 있다.

반대로 다음에는 아직 맞지 않다. 동영상 재생, WebGL 렌더링, 실제 TLS 지문을 요구하는 봇 챌린지 협상, 상태를 유지하는 장기 인증 세션이 필요한 작업 — 이런 경우엔 Browser Run의 기본값인 Chromium을 쓰라고 Cloudflare 스스로가 문서에 명시한다.

보안과 윤리 관련 주의도 두 가지 짚는다. 첫째, 로컬에서 Kitesurf는 workerd에서 페이지 자바스크립트를 실행하는데 workerd는 강화된 샌드박스가 아니므로 **신뢰할 수 없는 사이트를 로컬에서 열지 마라**. Docker 이미지도 마찬가지다. 둘째, Kitesurf는 봇 탐지 우회 도구가 아니다. Cloudflare는 승인 없는 스크래핑에 명시적으로 반대하는 회사고, 오픈소스 공개 후 커뮤니티에서도 "봇 우회가 되는 게 아니라면 다른 엔진 대비 우위가 있나"라는 뼈있는 질문이 오갔다. 이 글을 쓰는 시점에 이런 우회 능력은 Kitesurf의 목표가 아니며, 오픈소스라 한계 내용을 직접 확인할 수는 있다.

## 결론

- Kitesurf는 2026년 8월 6일 도입돼 11월 12일 Apache 2.0으로 오픈소스 공개된, Workers 위에서 동작하는 에이전트용 브라우저 엔진이다. 실험 단계지만 코드를 읽고, 띄워보고, 고칠 수 있다.
- 아키텍처의 핵심은 페이지별 Dynamic Worker 격리, 네트워크 접근을 SandboxOutbound 하나로 제한하는 설계, 그리고 CDP 호환으로 기존 Puppeteer/Playwright 코드의 무수정 재사용이다.
- 실측 기준 Chromium보다 CPU·메모리는 3~7배 적게 쓰고, 실행 시간은 1.7~1.8배 느리다. "빠름"이 아니라 "저렴함과 확장성"이 판매점이다.
- 시작하기 가장 쉬운 경로는 `docker run ghcr.io/cloudflare/kitesurf` 후 `ws://127.0.0.1:8787/devtools/browser`에 `connectOverCDP`로 붙는 것이다. 계정도 Cloudflare 종속성도 없다.
- 인증 없이 배포하지 말 것, 로컬에서 신뢰할 수 없는 사이트를 열지 말 것, 봇 우회 목적이 아님을 기억할 것.

당장 해볼 일은 단순하다. Docker로 엔진을 띄우고, 지금 운영 중인 스크린샷/HTML 추출 파이프라인의 대상 URL 몇 개를 Kitesurf로 돌려보는 것이다. 렌더링이 견딜 만하면, 그 시점부터 CPU와 메모리 예산은 3배 이상 여유가 생긴다.
