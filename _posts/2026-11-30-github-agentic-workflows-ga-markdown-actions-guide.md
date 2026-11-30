---
title: "GitHub Agentic Workflows GA 실전 가이드 — 마크다운 한 장으로 CI 삐걱거릴 때 에이전트를 부르는 법"
date: "2026-11-30"
keywords: ["GitHub Agentic Workflows", "gh-aw", "GitHub Actions", "코딩 에이전트", "safe-outputs", "AI Credits"]
lang: "ko"
description: "2026년 10월 28일 정식 출시(GA)된 GitHub Agentic Workflows를 마크다운 워크플로 작성부터 safe-outputs 보안 구조, AI Credits 비용 계산까지 실전 예제와 함께 정리한다."
---

# GitHub Agentic Workflows GA 실전 가이드 — 마크다운 한 장으로 CI 삐걱거릴 때 에이전트를 부르는 법

GitHub Actions 워크플로우를 YAML로 짜다 보면 늘 부딪히는 벽이 하나 있습니다. 빌드·테스트·배포 같은 결정론적(deterministic) 작업은 YAML이 완벽한 도구지만, "이슈를 읽고 버그인지 기능 요청인지 판단해서 라벨을 붙여라", "CI 로그를 읽고 어떤 커밋에서 깨졌는지 찾아라" 같은 작업은 스크립트로 표현하기 어렵습니다. 결국 사람이 그 일을 가져가거나, if문 수십 개가 얹힌 유지보수 불가능한 YAML이 태어납니다.

GitHub는 2026년 10월 28일, 이 지점을 정면으로 공략하는 **GitHub Agentic Workflows**를 정식 출시(GA)했습니다. GitHub Next의 오픈소스 프로젝트로, 2025년 8월 연구 데모로 시작해 2026년 6월 퍼블릭 프리뷰를 거쳐 지금은 GitHub Free, Team, Enterprise 플랜에서 누구나 쓸 수 있습니다. 핵심 발상은 하나입니다 — **자동화의 소스코드를 YAML 대신 자연어 마크다운으로 쓰고, 컴파일해서 일반 GitHub Actions로 실행한다.**

이 글에서는 이 도구가 무엇인지, 어떻게 첫 워크플로를 만드는지, 그리고 팀에 도입하기 전 반드시 알아야 할 보안 구조와 비용 구조까지 정리합니다. 모든 사실은 GitHub 공식 Changelog와 문서, 그리고 InfoQ·GCN 등 독립 매체 보도로 교차 확인했습니다.

## 1단계: 왜 YAML이 아니라 마크다운인가

Agentic Workflows의 워크플로 파일은 두 부분으로 구성됩니다.

- **YAML frontmatter**: 트리거, 권한, 도구, safe-outputs, AI 엔진을 선언
- **마크다운 본문**: AI 에이전트가 수행할 작업을 자연어로 서술

즉 "무엇을"은 자연어로 쓰되, "어디서 누가 어떤 권한으로"는 여전히 선언적으로 통제합니다. 컴파일은 `gh aw compile` 명령이 수행하며, 마크다운 소스를 `.github/workflows/`에 넣고 같은 위치에 `.lock.yml` 파일을 생성합니다. 이 `.lock.yml`이 표준 GitHub Actions 워크플로우라서 **기존 러너 그룹, 정책 제약, 감사 로그가 그대로 재사용**됩니다. 새로운 인프라를 배우는 게 아니라 기존 Actions 위에 한 층 얹는 겁니다.

GitHub가 명시하는 경계도 중요합니다. 공식 블로그는 Agentic Workflows가 기존 CI/CD를 "대체하지 않고 보강한다"고 못박습니다. 빌드·테스트·릴리스 파이프라인은 그대로 YAML로 두고, 판단이 필요한 자잘한 리포지토리 잡일만 에이전트에 넘기라는 설계입니다. 대표 사용처는 이슈 트리아지, CI 실패 분석, 문서 갱신, 테스트 작성, 리포지토리 상태 리포트입니다.

## 2단계: 설치하고 첫 워크플로 돌리기

설치는 GitHub CLI 확장 하나로 끝납니다(GitHub CLI 2.0.0 이상 필요).

```bash
# CLI 확장 설치
gh extension install github/gh-aw

# 인증 스코프 포함 로그인
gh auth login --scopes repo,workflow

# 에이전트 작성용 스킬/인스트럭션 초기화
gh aw init
```

공식 문서의 예제 — "매일 리포지토리 상태를 이슈로 남기는" 워크플로를 보면 구조가 바로 잡힙니다.

```markdown
---
on: daily
permissions:
  contents: read
  issues: read
  pull-requests: read
  copilot-requests: write
network: defaults
tools:
  github:
    toolsets: [default]
safe-outputs:
  create-issue: 
---

# Daily Repo Status Report

Review recent activity in the repository, including issues, pull
requests, discussions, and code changes. Create a GitHub issue
summarizing what changed in the last 24 hours (merged pull requests,
closed issues, and new discussions), any blockers or open questions
mentioned in comments, progress toward visible goals, and recommended
next steps for maintainers. Keep the summary concise.
```

이 파일을 `.github/workflows/daily-report.md`로 저장하고 컴파일하면 됩니다.

```bash
gh aw compile   # .lock.yml 생성
git add .github/workflows/daily-report.md .github/workflows/daily-report.lock.yml
git commit -m "Add daily status report agentic workflow"
git push
```

실행은 Actions 탭에서 수동 트리거하거나 터미널에서 `gh aw run`으로 띄울 수 있습니다. 워크플로 자체를 코딩 에이전트에게 시키는 흐름도 지원됩니다 — 리포지토리 루트에서 `gh aw init` 후 `/agentic-workflows create a pr reviewer that ensures the changes are tested` 같은 프롬프트를 Claude Code, Codex, Copilot CLI에 주면 에이전트가 마크다운 소스와 `.lock.yml`을 만들어 커밋을 제안합니다.

**엔진은 워크플로마다 골라 담는다.** 기본 엔진은 GitHub Copilot이지만 frontmatter의 `engine:`으로 바꿀 수 있고, 지원 목록은 Copilot CLI, Claude Code, OpenAI Codex, Google Gemini, Pi(실험적)입니다. 인증은 엔진별 리포지토리 시크릿으로 처리합니다.

| 엔진 | `engine:` 값 | 필요한 시크릿 |
|------|------|------|
| Claude Code | `claude` | `ANTHROPIC_API_KEY` |
| OpenAI Codex | `codex` | `OPENAI_API_KEY` |
| Google Gemini | `gemini` | `GEMINI_API_KEY` |
| Copilot CLI (기본) | `copilot` | 개인 리포는 `COPILOT_GITHUB_TOKEN`, 조직 리포는 불필요 |

조직 소유 리포지토리에서 Copilot을 쓸 때는 퍼스널 토큰 없이 `GITHUB_TOKEN`에 `copilot-requests: write` 권한만 주면 됩니다. 자기 인프라에서 돌리고 싶다면 GA 버전에 추가된 ARC(Actions Runner Controller)와 Docker-in-Docker 지원으로 셀프호스티드 러너에서도 구동됩니다. 단 샌드박스가 컨테이너 잡에 의존하기 때문에 문서 기준 리눅스 러너가 필요합니다.

## 3단계: "에이전트가 내 리포에 쓴다"고? — 5겹 안전망 이해하기

에이전트가 리포지토리에 임의 커밋을 밀어 넣는다면 도입 자체가 불가능합니다. Agentic Workflows의 설계 무게중심은 정확히 여기에 있습니다.

1. **기본 읽기 전용**: 에이전트 잡은 권한이 없으면 리포지토리에 읽기만 가능합니다.
2. **safe-outputs**: 쓰기 작업(이슈 생성, 코멘트, PR 오픈)은 frontmatter에 명시적으로 선언된 통로로만 허용됩니다. 선언 안 한 쓰기는 구조적으로 불가능합니다.
3. **시크릿 격리**: API 키 같은 민감 정보는 에이전트 런타임 바깥의 다운스트림 잡에 두고, 에이전트는 그 결과만 소비합니다. 에이전트 프롬프트 인젝션에 키가 노출될 경로를 끊는 구조입니다.
4. **Agent Workflow Firewall**: 에이전트는 격리된 컨테이너(선택에 따라 Cloud Hypervisor나 NVX 마이크로VM) 안에서 실행되고, 크로스 리포지토리 워크플로에서는 enclave로 다른 프라이빗 리포의 학습을 차단합니다(2026년 11월 업데이트).
5. **위협 탐지 잡**: 에이전트가 제안한 변경은 별도의 threat detection 잡이 스캔한 뒤, 또 별도의 쓰기 권한을 가진 잡이 적용합니다. 제안하는 주체와 적용하는 주체가 다른 잡으로 분리돼 있습니다.

InfoQ가 짚은 한계도 기억해야 합니다 — 이 보호는 설정한 범위 안에서만 작동합니다. 워크플로 작성자가 직접 쓰기 권한을 넣거나 커스텀 잡을 추가하면 안전성은 그 설정에 달립니다. 쓰기 잡 앞에 GitHub Environment 보호 규칙으로 리뷰어 승인을 강제할 수 있다는 점은 실무에서 꼭 챙길 옵션입니다. gh-aw README도 "신중한 인간 감독 하에, 그래도 잘못될 수 있다"고 명시적으로 경고하고 있습니다.

## 4단계: 비용 — Actions 분 + AI Credits

비용은 두 겹입니다. 첫째는 말 그대로 GitHub Actions 분(minute) — 에이전트 잡도 그냥 Actions 잡이라 기존 요금제에 그대로 합산됩니다. 둘째는 추론 비용인데, GitHub는 이것을 **AI Credits(AIC)**로 통일해 계량합니다. 공식 문서 기준 **1 AIC = $0.01**입니다.

- 기본 Copilot 엔진: AIC 사용량이 Copilot 요금제의 AI 크레딧으로 매핑 (Copilot 라이선스 필요)
- Claude/Codex/Gemini 등 서드파티 엔진: 해당 프로바이더가 직접 과금

비용 추정 도구도 있습니다. `gh aw forecast`는 위협 탐지 크레딧과 월간 범위까지 포함해 AI 크레딧 지출을 예측하고(프리뷰에서 벗어나 GA됨), `gh aw logs`와 `gh aw audit RUN-ID`로 실행별 토큰 사용량과 추론 비용을 들여다볼 수 있습니다. 도입 전에 pilot 워크플로 하나를 1주일 돌리고 `gh aw forecast`로 월 환산치를 잡아보는 것이 정석입니다.

## 도입 전 체크리스트

- **버전 관리 주의**: gh-aw는 0.83.3 이상 0.85.4 미만 버전에 보안 취약점이 발견되어 해당 릴리스가 사전 조치로 회수(retired)된 이력이 있습니다. 설치 직후 `gh extension upgrade gh-aw`로 최신을 유지하세요.
- **용도 분리**: 결정론적 CI는 YAML 그대로. 에이전트는 트리아지·분석·문서 같은 "판단" 작업에만. 경계가 흐려지면 감사가 어려워집니다.
- **GitHub Changelog의 고객 사례(Accenture 팀의 생산성 수치)는 벤더가 제시한 단일 고객 진술로 독립 검증되지 않았습니다.** 자기 팀의 베이스라인을 직접 재세요.
- **먼저 읽기 전용으로 시작**: `safe-outputs`를 아예 비운 상태로 리포트만 뽑게 해보고, 가치가 확인되면 이슈 생성 → PR 제안 순으로 쓰기 권한을 한 단계씩 여는 게 리스크가 적은 순서입니다.
- **모델 라우팅 활용**: GA 버전의 모델 라우터는 작업 유형과 난이도에 따라 모델을 골라주므로, 단순 라벨링에 최상위 모델을 태우는 낭비를 줄일 수 있습니다.

## 결론

- GitHub Agentic Workflows는 2026년 10월 28일 GA — 마크다운에 자연어로 자동화를 쓰면 `gh aw compile`이 표준 Actions YAML로 컴파일한다.
- 기존 CI/CD를 대체하는 게 아니라, 판단이 필요한 리포지토리 잡일(트리아지, CI 실패 분석, 문서 갱신)만 에이전트에 넘긴다.
- 보안은 5겹 구조 — 기본 읽기 전용, safe-outputs, 시크릿 격리, 방화벽·샌드박스, 위협 탐지 잡. "제안하는 에이전트"와 "적용하는 잡"이 분리돼 있다.
- 비용은 Actions 분 + AI Credits(1 AIC = $0.01). `gh aw forecast`와 `gh aw audit`로 도입 전후 지출을 계량하라.
- 첫 단계 추천: 읽기 전용 데일리 리포트 워크플로 하나를 이 글의 예제 그대로 만들어 돌려보는 것. 15분이면 Actions 탭에 첫 에이전트 실행이 뜹니다.
