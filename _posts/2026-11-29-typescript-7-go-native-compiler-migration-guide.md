---
title: "CI 타입 체크 7.5분을 1.25분으로 — TypeScript 7.0 Go 네이티브 컴파일러 실전 마이그레이션 가이드"
date: "2026-11-29"
keywords: ["TypeScript 7.0", "Go 네이티브 컴파일러", "tsgo", "typescript-eslint", "병렬 타입 체크", "프론트엔드 빌드"]
lang: "ko"
description: "TypeScript 7.0은 TypeScript를 Go로 포팅해 전체 빌드에서 8~12배 속도를 낸다. 벤치마크 숫자, 병렬화 플래그, 사이드바이사이드 설치, tsconfig 기본값 변경 목록까지 실전 마이그레이션 절차를 정리했다."
---

# CI 타입 체크 7.5분을 1.25분으로 — TypeScript 7.0 Go 네이티브 컴파일러 실전 마이그레이션 가이드

TypeScript 7.0은 2026년 7월 8일 정식 출시된, 컴파일러 전체를 Go로 다시 쓴 릴리스다. 문법이나 타입 시스템의 대격변이 아니라 "도구 자체가 10배 빨라지는" 릴리스라서, 갈아탈지 말지는 성능 수치와 마이그레이션 비용의 단순 비교로 결정할 수 있다. 마이크로소프트 공식 블로그는 전체 빌드 기준 **8배~12배** 속도 향상을 보고했고, InfoQ와 The Register가 같은 수치를 독립적으로 확인했다.

이 글은 세 가지를 다룬다. ① 실제 어디서 얼마나 빨라지는가, ② 왜 러스트가 아니라 Go였나, ③ 오늘 당장 갈아타려면 무엇을 고쳐야 하나. 특히 세 번째는 공식 문서에 흩어져 있는 내용을 하나의 체크리스트로 모은 것이 목적이다.

## 1. 무엇이 얼마나 빨라지나 — 벤치마크와 실제 회사 사례

마이크로소프트가 공개한 대형 오픈소스 코드베이스 기준 빌드 시간이다(The Register가 코드베이스 규모와 함께 재확인).

| 코드베이스 | 규모 | TypeScript 6 | TypeScript 7 | 향상 |
|---|---|---|---|---|
| VS Code | 약 230만 줄 | 125.7초 | 10.6초 | 11.9배 |
| Sentry | 약 190만 줄 | 139.8초 | 15.7초 | 8.9배 |
| Bluesky | 약 63만 줄 | 24.3초 | 2.8초 | 8.7배 |
| Playwright | 약 53만 줄 | 12.8초 | 1.47초 | 8.7배 |
| tldraw | — | 11.2초 | 1.46초 | 7.7배 |

CLI뿐 아니라 에디터 경험도 바뀐다. VS Code 코드베이스에서 에러 하나가 있는 파일을 열어 첫 에러가 뜨기까지 17.5초가 걸리던 것이 1.3초 미만으로 줄었다. 새 언어 서버는 LSP 기반으로 다시 만들어졌고, 마이크로소프트 발표에 따르면 언어 서버 커맨드 실패가 80% 이상, 서버 크래시가 60% 이상 감소했다.

실제 회사들의 보고는 숫자보다 더 구체적이다. 전부 마이크로소프트 발표 인용이지만 방향은 일관된다.

- **Slack**: CI 타입 체크 시간 7.5분 → 1.25분, 머지 큐 대기 시간 40% 감소. 이전에는 언어 서버 로드 때문에 로컬에서 풀 타입 체크가 사실상 불가능해 CI에 의존했는데, 로컬 체크가 다시 가능해졌다.
- **Vanta**: 가장 큰 프로젝트에서 최대 9배 빌드 향상.
- **Canva**: 에디터에서 첫 에러 표시까지 58초 → 4.8초.
- **마이크로소프트 News Services 팀**: CI 빌드 대기 시간 월 400시간 절감.

이 지점에서 짚을 점이 하나 있다. 빨라지는 것은 **개발/체크 시간이지 배포 코드의 런타임이 아니다**. 컴파일러가 Go로 바뀌었을 뿐, 출력물은 여전히 JavaScript다. "Go로 포팅됐다"는 문구를 성능 광고로 오독하지 말아야 한다.

## 2. 왜 Rust가 아니라 Go였나 — 흥미로운 역행

2026년 프론트엔드 도구 체인은 Rust 재작성 붐이다. Vite 8의 롤업 대체체인 Rolldown, 코드 체커 Oxc, 심지어 Cloudflare는 TypeScript 컴파일러 자체를 Rust로 포팅한 `tsrs`를 내놨다. 그 와중에 TypeScript 본진은 Go를 골랐다. The Register가 "마이크로소프트 프로젝트가 Go를 고른 건 다소 충격"이라고 평했을 만큼 이례적인 선택이다.

팀이 공개한 이유는 기술적으로 정확하다.

1. **원본과의 구조적 유사성** — 개발 팀 리드 Ryan Cavanaugh의 설명에 따르면 Go는 문법적으로 JavaScript와 가장 비슷해서, 사람과 기계가 두 코드베이스(유지보수가 몇 년은 더 필요한 기존 JS 구현과 신규 Go 구현)를 나란히 다루기 쉽다. 포팅은 "기존 코드의 구조와 논리를 최대한 충실하게 옮기는" 작업이었고, 결과 일관성이 그렇게 확보됐다.
2. **GC 비용을 사실상 회피** — 대부분의 컴파일 구간에서 Go의 가비지 컬렉터를 꺼버릴 수 있어, GC '빚' 없이 코드베이스 복잡도를 크게 줄인다.
3. **구문 트리 순회** — 컴파일러의 핵심 작업인 그래프/AST 순회에 Go가 유리하다.
4. **플랫폼 전면 네이티브 지원** — Anders Hejlsberg의 표현대로 "모든 플랫폼에서 풀 네이티브 코드를 얻을 수 있는 가장 낮은 수준의 언어".

Hejlsberg가 밝힌 10배의 출처도 명확하다. 절반은 네이티브 코드 실행에서, 나머지 절반은 공유 메모리 동시성에서 나온다. 즉 단순 "컴파일된 언어라 빠르다"가 아니라 **병렬화 설계가 속도의 절반**이라는 뜻이고, 그래서 다음 절의 병렬화 플래그가 실전에서 중요하다.

한 가지 대조도 흥미롭다. Cloudflare의 `tsrs`는 Rust로 TypeScript 컴파일러를 다시 쓰는 시도인데, TypeScript 7.0이 정식 출시된 지금 공식 Go 구현과 생태계의 신뢰를 두고 경쟁하는 구도가 됐다. 공식 구현의 우위는 "구조와 논리를 유지해 6.0과 결과를 맞췄다"는 호환성 전략에서 나온다.

## 3. 병렬화를 직접 조율하는 법 — --checkers, --builders, --singleThreaded

TypeScript 7.0은 파싱·타입 체크·출력을 병렬로 수행한다. 타입 체크는 파일 간 의존성이 복잡해서 함부로 나눌 수 없는데, 7.0의 해법은 "고정된 수의 타입 체커 워커가 항상 동일하게 파일을 분할"하는 것이다. 같은 입력이면 결과도 같아야 하기 때문이다.

세 가지 플래그가 핵심이다.

```bash
# 타입 체커 워커 수 (기본값 4)
npx tsc --checkers 8

# --build 모드에서 동시에 돌릴 프로젝트 참조 빌더 수
npx tsc --build --checkers 4 --builders 4

# 병렬화 전면 비활성화 (디버깅, 저사양 CI, 성능 비교)
npx tsc --singleThreaded
```

주의점 세 가지:

- **`--checkers 8`**로 올리면 VS Code 코드베이스가 7.51초(16.7배)까지 줄지만, 메모리 사용량이 늘고, 드물게 워커 수에 따라 결과 순서가 달라지는 order-dependent 케이스가 나타날 수 있다. 팀 전체와 CI에서 같은 값을 고정하는 게 안전하다.
- **`--builders`는 `--checkers`와 곱으로 작동**한다. `--checkers 4 --builders 4`는 최대 16개 타입 체커가 동시에 도는 셈이라 과할 수 있다.
- CI 러너처럼 코어·메모리가 적은 환경에서는 `--checkers 1`로 낮춰 중복 작업을 없애는 게 이득일 수 있다.

공식 벤치마크 표의 기본값은 `--checkers 4`이므로 "내 프로젝트에서 8배가 안 나온다"고 실망하기 전에 먼저 코어 수에 맞춰 조율해보자.

## 4. 오늘 갈아타는 법 — 설치, 사이드바이사이드, tsconfig 체크리스트

### 4-1. 기본 설치

```bash
npm install -D typescript
```

이제 `typescript` 패키지의 `tsc`가 Go 네이티브 구현이다. VS Code는 TypeScript 7 전용 확장을 설치하면 자동으로 기본 언어 서버가 되고, "Disable/Enable TypeScript 7 Language Server" 커맨드로 언제든 되돌릴 수 있다. Visual Studio는 워크스페이스 기반으로 자동 활성화된다. 기존 프리뷰 경로인 `@typescript/native-preview`(주 850만 다운로드를 기록)의 나이틀리는 `typescript@next` 태그로 통합됐다.

### 4-2. API가 없다 — 사이드바이사이드가 필수인 이유

TypeScript 7.0은 **프로그래매틱 API를 제공하지 않는다**. 새 API는 7.1에 예정돼 있다. `typescript-eslint`처럼 컴파일러를 라이브러리로 import하는 도구들은 아직 6.0에 묶여 있어서, 공식 호환 패키지 `@typescript/typescript6`(실행 파일 `tsc6`)을 npm 앨리어스로 조합하라.

```json
{
  "devDependencies": {
    "@typescript/native": "npm:typescript@^7.0.2",
    "typescript": "npm:@typescript/typescript6@^6.0.2"
  }
}
```

이렇게 하면 `npx tsc`는 7.0으로, `typescript` 모듈을 import하는 도구는 6.0 API로 돌아간다.

### 4-3. tsconfig 기본값 변경 — 마이그레이션의 실제 볼륨

7.0은 6.0의 타입 체크·CLI 동작과 호환을 목표로 하지만, 6.0에서 바뀐 기본값을 그대로 물려받고 **6.0에서 폐기 예정(deprecated)이던 플래그를 하드 에러로 전환**했다. 마이그레이션 작업의 대부분이 여기다.

바뀐 기본값:

- `strict` 기본 `true`
- `module` 기본 `esnext`
- `target`은 esnext 직전의 안정 ECMAScript 버전
- `noUncheckedSideEffectImports` 기본 `true`
- `libReplacement` 기본 `false`
- `stableTypeOrdering` 기본 `true` (끌 수 없음)
- `rootDir` 기본 `./` — tsconfig가 `src` 밖에 있으면 `"rootDir": "./src"` 명시 필요
- `types` 기본 `[]` — 기존 동작을 원하면 `["*"]`로 복원, 또는 필요한 것만 `"types": ["node", "jest"]`로 명시

하드 에러가 된 것들(더는 무시되지 않고 실패한다):

- `target: es5`, `downlevelIteration`
- `moduleResolution: node`/`node10`/`classic` (권장: `nodenext` 또는 `bundler`)
- `module: amd`, `umd`, `systemjs`, `none`
- `baseUrl` (paths를 프로젝트 루트 기준 상대경로로 수정)
- `esModuleInterop`/`allowSyntheticDefaultImports`의 `false` 설정
- `alwaysStrict`의 `false` 설정
- 네임스페이스 선언의 `module` 키워드
- import의 `asserts` 키워드 → `with`로 교체

타입 수준의 조용한 변화도 하나 있다. 템플릿 리터럴 타입 추론이 UTF-16 코드 유닛이 아니라 **유니코드 코드 포인트**를 기준으로 바뀌었다.

```ts
type HeadTail<S> = S extends `${infer Head}${infer Tail}` ? [Head, Tail] : never;
type Result = HeadTail<"😀abc">;
// 7.0: ["😀", "abc"]
// 이전: ["\ud83d", "\ude00abc"]
```

이모지 하나가 쪼개지던 기존 동작이 `for...of` 순회 감각과 일치하도록 바뀐 것인데, UTF-16 코드 유닛을 의도적으로 모델링한 `Length` 같은 문자열 유틸리티 타입에는 브레이킹 체인지다.

### 4-4. JSDoc JavaScript 프로젝트는 동작이 달라진다

`.js` 파일의 타입 추론 규칙이 TypeScript 파일 분석과 일관되게 재작업됐다. `@enum`, `@class`, 후위 `!`, Closure 스타일 함수 시그니처(`function(string): void`) 등이 더는 특별 처리되지 않는다. JSDoc로 타입을 유지하던 레거시 JS 프로젝트라면 CHANGES.md를 먼저 확인하라.

## 5. 아직 갈아타면 안 되는 곳

가장 큰 제약은 앞서 본 API 부재의 파급이다.

- **Vue, MDX, Astro, Svelte**: Volar처럼 TypeScript를 자체 컴파일러에 임베드하는 도구가 안정 API가 필요한데 아직 없어서 6.0에 남아 있다.
- **Angular 템플릿 내부 체크**: 에디터 지원은 6.0이 필요. 다만 CLI에서 `tsc`로 프로젝트 전체 에러 검출만 7.0으로 돌리는 하이브리드가 가능하다.
- **`--watch`로 쓰던 복잡한 스크립트**: watch 모드는 Parcel의 `@parcel/watcher`를 Go로 포팅한 새 기반 위에 재작성돼서 안정성과 리소스 사용이 개선됐지만, 통째로 새 엔진이므로 이상 동작은 직접 확인하는 편이 낫다.

워크플로가 여기에 해당한다면 "VS Code에서 TypeScript 7 언어 서버 끄기" 한 번으로 6.0 경험으로 되돌릴 수 있다는 점이 위안이다.

## 결론: 갈아탈지 판단하는 3줄 요약

- **CI에서 `tsc` 풀 타입 체크가 수 분 단위인 순수 TS 프로젝트**: 지금 갈아타라. `--checkers`만 조율해도 체크 시간이 자릿수 하나 줄어든다. CI 인스턴스 크기를 줄이면 비용 절감으로 직결된다.
- **typescript-eslint, Vue, Astro 등 API 의존 도구 체인이 있는 프로젝트**: npm 앨리어스 사이드바이사이드로 `tsc`만 7.0으로 옮기고, 도구 체인은 7.1의 신규 API를 기다려라.
- **`es5` 타깃이나 `baseUrl`, `moduleResolution: node`에 묶인 레거시**: 마이그레이션 볼륨이 성능 이득보다 클 수 있다. 먼저 6.0으로 폐기 플래그를 정리한 뒤 7.0으로 두 단계에 걸쳐 옮기는 전략이 공식 권장이기도 하다.

당장 할 첫 단계는 간단하다. 저장소에서 `npx tsc --noEmit --checkers 8`을 한 번 돌려보고 시간을 재라. 그 숫자가 마이그레이션 공수를 감당할지 말지를 판단하는 데 필요한 전부다.

## 참고 자료

- Announcing TypeScript 7.0 — TypeScript 공식 블로그 (2026-07-08)
- Microsoft Releases TypeScript 7.0 with a Native Go Compiler — InfoQ (2026-08-03)
- Speedier type checks in TypeScript 7.0 as first stable Go release ships — The Register (2026-07-09)
