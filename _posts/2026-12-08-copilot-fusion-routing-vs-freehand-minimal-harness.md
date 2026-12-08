---
title: "Copilot Fusion은 라우터를 얹고, Freehand는 하네스를 벗겼다 — 에이전트 코딩의 지능이 갈라지는 두 방향"
date: "2026-12-08"
keywords: ["Copilot Fusion", "Freehand", "에이전트 코딩", "multi-model routing", "agent harness", "Terminal-Bench", "Bitter Lesson"]
lang: "ko"
description: "2026년 12월 같은 주에 공개된 GitHub Copilot Fusion과 Microsoft Freehand를 벤치마크 수치와 설계 구조로 비교하고, Fusion의 캐스케이드 심판 패턴을 직접 구현하는 실전 가이드."
---

# Copilot Fusion은 라우터를 얹고, Freehand는 하네스를 벗겼다

2026년 12월 첫째 주, 에이전트 코딩 도구 시장에서 방향이 정반대인 두 발표가 나란히 나왔다.

12월 7일 GitHub은 [Copilot Fusion을 정식 공개](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/)했다. 핵심은 **매 턴마다** 어떤 모델을, 어떤 워크플로우로, 얼마나 깊게 추론할지 결정하는 라우터를 Copilot 위에 얹는 것이다. 하네스에 지능을 "더하는" 접근이다.

그보다 엿새 앞선 12월 1일, 마이크로소프트 리서치 아시아(MSRA)는 [Freehand](https://github.com/microsoft/FreeHand)를 오픈소스로 공개했다([arXiv 2612.02442](https://arxiv.org/abs/2612.02442)). 약 200단어짜리 런타임 설명과 bash 도구 하나만 남기고 하네스의 프리셋을 전부 걷어내는, 지능을 "덜어내는" 접근이다.

흥미로운 지점은 둘 다 독립 벤치마크에서 최상위 성적을 냈다는 사실이다. 서로 반대 방향으로 걸어갔는데 도착지가 같다. 이 글에서 두 설계를 수치와 구조로 비교하고, 핵심 패턴 하나(캐스케이드 심판)를 직접 구현해 본다.

## 1. Copilot Fusion: 턴마다 '계획'을 고르는 에이전트

Fusion이 푸는 문제부터가 비용 문제다. 시간이 걸리는 코딩 태스크 하나는 수백 번의 모델 호출로 이루어진다. 그중 대부분은 루틴(파일 읽기, 테스트 실행, import 고치기)이고, 성패를 결정하는 소수의 턴만 존재한다. 전부 최강 모델로 보내면 루틴에 돈을 낭비하고, 전부 효율형으로 보내면 어려운 턴에서 실패한다. 이 둘을 구분하는 비용이 절약액보다 커지면 본전이 안 나온다.

Fusion의 해법은 매 턴의 요구사항을 점수화하고 결정 테이블을 순회해 **계획(plan)**을 고르는 것이다. 계획이란 "워크플로우 패턴 + 역할별 모델 + 추론 강도"의 조합이며, 기본 패턴은 세 가지다.

- **Single** — 한 모델이 턴을 처리한다. 대부분의 턴은 여기서 끝난다.
- **Cascade** — 효율형 모델이 초안을 쓰면 읽기 전용 심판(judge) 모델이 1~5점으로 채점한다. 3점 이상이면 통과, 미만이면 더 강한 모델이 수리한다.
- **Critique** — 한 모델이 초안을 쓰고, 다른 모델 패밀리의 비평가 최대 3개가 검토한 뒤 원본 모델이 수정한다.

사용자는 노력 등급(Standard/High/Max)만 고른다. Max는 150개 이상의 계획을 허용하고, Standard는 소수의 효율적 계획만 쓴다. Fusion은 연구 프리뷰였던 Project HydraFusion에서 출발해 이번에 모든 Copilot 플랜에서 정식 제공(GA)되었다.

수치는 독립 검증됐다. [Artificial Analysis Coding Agent Index v2.1](https://artificialanalysis.ai/agents/coding-agents?routers=true)(2026년 12월 4일 기준, 17개 에이전트 대상)에서 Fusion Max는 1위(점수 60)를 기록했고, 태스크당 평균 API 비용은 $4.13으로 [Claude Code의 $12.61 대비 약 1/3](https://www.unite.ai/githubs-copilot-fusion-max-leads-coding-agent-index-at-lower-cost/)이었다. [Terminal-Bench 4.1 공식 리더보드](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/)에서는 71.2% 해결률로 Claude Code(Claude Opus 5.5 max 또는 Fable 5.2 max)보다 5.4%p 앞섰고, 전체 평가 비용도 $2.0k 대 $4.7k~$16.5k로 낮았다. GitHub이 공개한 내부 실험에서는 Fusion Max의 캐시 히트율이 95%, 루트 모델 변경률이 52%에서 37%로 줄었다.

한 가지 오독 주의. 과금은 Fusion이 실제로 사용한 각 모델의 표준 요율로 매겨진다. "라우터가 알아서 싸게 쓴다"가 아니라 "비쌀 가치가 있는 턴에만 비싼 모델을 쓴다"는 뜻이다. 절약은 모델 단가가 아니라 턴 배분에서 나온다.

## 2. Freehand: '쓴맛 교훈'이 에이전트 하네스에 도래했다

Freehand 논문의 제목이 뜻을 그대로 말한다 — "The Bitter Lesson Comes to Agent Harnesses". Sutton의 쓴맛 교훈(Bitter Lesson), 즉 "인간이 쌓아 넣은 지식은 초기엔 도움되지만 결국 범용 방법에 추월된다"는 명제가 이제 에이전트 하네스에 적용됐다는 주장이다.

팀의 진단에 따르면 주류 하네스(Codex CLI, Claude Code, Gemini CLI, OpenCode, Pi, DeepSeek Harness)는 **모델이 태스크를 보기도 전에** 세 가지를 미리 결정해 버린다. 전략(수천 단어짜리 시스템 프롬프트에 박아 넣은 워크플로우), 실행(20~30개 프리셋 도구와 고정 타임아웃), 기억(모델이 손대지 못하는 대화 이력과 임계점 기반 강제 압축). 약한 모델에게 이 프리셋은 목발이지만, 프론티어 모델에게는 감옥이라는 것.

Freehand의 설계는 대조적으로 4가지뿐이다.

1. **약 200단어의 순수 기술 프롬프트** — 규칙 없이 루프와 도구의 사용법만 기술한다. 모델이 보는 정적 프리픽스는 약 0.35K 토큰이다.
2. **bash 도구 하나** — 타임아웃도 모델이 직접 지정한다(기본 120초, 1~86,400초 범위). 파서나 배치 스크립트가 필요하면 모델이 그 자리에서 짠다.
3. **transcript.json** — 매 턴 뒤 전체 대화를 네이티브 API 메시지 형식으로 기록하고, 모델이 bash로 이 파일을 직접 편집해 컨텍스트를 스스로 관리한다. 이미지 블록도 넣을 수 있어 별도 시각 도구가 필요 없다.
4. **매 턴 뒤 한 줄 미터기** — 컨텍스트 크기, 토큰(캐시 비율 포함), 누적 비용, 경과 시간을 보여줘 모델이 정리 시점을 스스로 판단하게 한다.

결과는 강경하다. 5개 벤치마크(Terminal-Bench 4, Terminal-Bench Science, Agents' Last Exam, OSWorld 2.1, AutomationBench) × 3개 프론티어 모델(GPT-6-astra, Claude Opus 5.5, Gemini 4 Carbon)의 11개 세팅 전부에서 최고 점수이자 최저 비용이었다. 1사(first-party) 하네스 대비 평균 +5.1점, 비용 49% 절감. 동일 머신·동일 엔드포인트 재실험에서는 타 하네스가 17~62% 더 느렸다. 구체적으로 Terminal-Bench 4에서 Claude Opus 5.5를 태우면 Freehand 61.9%·태스크당 $3.38 대 Claude Code 54.9%·$4.91이다.

단, 조건이 붙는다. 중하위 모델에서는 1사 하네스가 다시 이긴다 — Terminal-Bench 4에서 Claude Sonnet 5.5는 Claude Code 41.6% 대 Freehand 34.9%. 미리 알려진 규칙이 약한 모델의 실수를 막아 주기 때문이다. Freehand는 어디까지나 프론티어 모델 전용 설계다.

## 3. 공통 분모: 결정을 태스크 이전이 아니라 태스크 안에서

두 프로젝트의 방향은 반대지만 진단은 동일하다. **태스크를 보기 전에 내려진 고정 결정이 낭비와 성능 손실의 원천**이라는 것. Fusion은 그 결정권을 턴 단위 라우터에, Freehand는 모델 자신에게 위임했다. Fusion의 95% 캐시 히트율 관리와 Freehand의 자기 컨텍스트 정리(transcript.json)가 각자의 방식으로 같은 낭비 — 반복 결제되는 정적 프롬프트와 쓸데없이 긴 이력 — 를 공격한다는 점도 병행해서 볼 만하다.

당장 팀에 적용할 교훈은 이렇게 정리된다.

- 긴 시스템 프롬프트와 30개 프리셋 도구가 "견고함"이 아니라 프론티어 모델에 대한 세금일 수 있다.
- 모델 선택을 세션 시작 시 한 번 하는 게 아니라 턴마다 하면 비용 구조가 달라진다.
- 컨텍스트 압축을 임계점 폭탄으로 할 것이 아니라 모델이 스스로 정리하게 둘 수 있다.

## 4. 실전: Fusion의 캐스케이드 심판을 직접 구현하기

Fusion 자체는 Copilot 플랜 안의 상품이지만, Cascade 패턴 자체는 상품이 아니라 구조다. 효율형 모델의 초안을 읽기 전용 심판이 1~5점 채점하고, 3점 미만일 때만 강한 모델이 개입하는 구조는 API 키만 있으면 30줄로 재현할 수 있다.

```python
import anthropic

client = anthropic.Anthropic()
DRAFT  = "claude-sonnet-5-5"   # 효율형: 초안 담당
STRONG = "claude-opus-5-5"     # 강형: 저점수 초안 수리 담당
# 모델 ID는 시점에 따라 다르니 공식 문서의 최신 값을 확인할 것

def call(model, system, user):
    return client.messages.create(
        model=model, max_tokens=2048, system=system,
        messages=[{"role": "user", "content": user}],
    ).content[0].text

def solve(task: str) -> str:
    draft = call(DRAFT, "코딩 태스크 해결 에이전트. 최종 결과만 출력하라.", task)

    verdict = call(DRAFT,
        "읽기 전용 심판. 초안이 태스크를 해결했는지 "
        "1~5점과 한 줄 근거만 출력하라. 수정하지 마라.",
        f"[태스크]\n{task}\n\n[초안]\n{draft}")

    score = next((int(c) for c in verdict if c.isdigit()), 0)
    if score >= 3:
        return draft
    return call(STRONG,
        "수리 에이전트. 심판 점수가 낮은 초안을 바로잡아 최종 결과만 출력하라.",
        f"[태스크]\n{task}\n\n[초안]\n{draft}\n\n[심판 판정]\n{verdict}")

print(solve("def mean(nums)가 빈 리스트를 처리하지 못한다. 고쳐라."))
```

실제 서비스에 넣을 때 손볼 곳 두 가지. 첫째, 위 코드는 심판 응답에서 첫 숫자를 긁어 오는 편법을 쓰는데, 운영에서는 구조화 출력(스키마 강제)으로 점수를 파싱해야 한다. 둘째, 심판을 "읽기 전용"으로 유지해야 캐스케이드의 비용 우위가 성립한다 — 심판이 초안을 다시 쓰기 시작하면 두 모델 값을 다 지불하는 셈이 된다. 판정 로그를 남겨 두면 어떤 종류의 태스크가 3점 미만으로 떨어지는지 분포가 쌓이고, 그 분포가 곧 여러분 팀만의 라우팅 테이블이 된다.

## 5. Freehand 직접 돌려보기 — 안전 수칙과 함께

Freehand는 MIT 라이선스, Python 3.10+이면 설치된다. 2026년 12월 6일 기준 GitHub 스타 3,541개, PyPI 패키지는 `freehand-ai`다.

```bash
pip install freehand-ai        # 또는 uv tool install freehand-ai
freehand                       # 터미널 인터페이스 (스트리밍, 세션/재개, 턴 단위 undo)
freehand web                   # 브라우저 인터페이스 (파일·Git·터미널 통합 워크벤치)
freehand -p "이 리포의 테스트를 돌리고 실패 원인을 정리해줘"   # 헤드리스 실행
```

공급자는 OpenAI, Anthropic, OpenAI 호환 게이트웨이를 기본 지원하고 OpenRouter·Gemini·DeepSeek·Kimi·Qwen·Z.ai·MiniMax·xAI·Groq·Mistral 프리셋이 딸려 있다. `freehand check`로 엔드포인트를 검증할 수 있다.

가장 중요한 것은 안전이다. **Freehand에는 샌드박스도, 실행 승인 프롬프트도 없다.** 모델의 bash 명령은 여러분의 사용자 권한으로 그대로 실행된다. 공식 저장소도 신뢰할 수 없는 코드에는 컨테이너나 가상머신 안에서 돌리라고 안내하며(docs/container.md), `pre_bash` 훅으로 위험한 명령을 거부하는 식의 방어선은 직접 구성해야 한다. 다른 도구에서 "기본으로 켜져 있던 것"이 여기서는 여러분의 몫이다 — 이것이 미니멀 하네스의 실제 가격표다.

## 6. 무엇을 골라야 하나

- **Copilot Fusion** — 이미 Copilot을 쓰는 조직에서, 대형 리팩터링·마이그레이션 같은 긴 태스크의 비용을 잡고 싶을 때. 설정 변경 없이 모델 피커에서 고르기만 하면 되고, 성적의 근거가 독립 지표라 협상 근거로 쓸 수 있다.
- **Freehand** — 프론티어 모델 API 키가 있고 하네스 내부를 통제·학습하고 싶을 때. MIT 라이선스라 자기 파이프라인에 합성할 수 있고, transcript.json 설계는 에이전트 시스템 설계 참고자료로서 자체 가치가 있다. 단 중하위 모델로 돌리면 손해다.
- **둘 다 아님** — 편집 위주의 짧은 태스크가 대부분이라면, 단일 모델 도구로 충분하다. 라우팅의 이득은 턴 수가 많아질 때 커진다.

## 결론

- 2026년 12월, Copilot Fusion(라우팅 추가)과 Freehand(프리셋 제거)가 정반대 설계로 같은 결론에 도달했다: 태스크 전에 고정된 결정을 줄여라.
- Fusion Max는 Artificial Analysis Coding Agent Index v2.1에서 17개 에이전트 중 1위(점수 60), 태스크당 $4.13로 Claude Code($12.61) 대비 약 1/3 비용이었다(2026-12-04 기준).
- Freehand는 5개 벤치마크 × 3개 프론티어 모델의 11개 세팅 전부에서 최고 점수·최저 비용을 기록했지만, 중하위 모델에서는 1사 하네스에 진다 — 모델 강도에 따라 갈리는 설계다.
- Cascade의 핵심(초안 → 읽기 전용 심판 점수 → 조건부 수리)은 30줄짜리 코드로 재현 가능하다. 구조화 출력과 심판 로그 누적만 보완하면 팀 자체 라우터의 씨앗이 된다.
- Freehand는 샌드박스·승인 프롬프트가 없다는 점을 반드시 컨테이너로 보완해야 한다.

당장 해볼 첫 단계는 이것이다 — 여러분의 에이전트 파이프라인에서 가장 빈번한 호출 하나를 골라 Cascade 구조로 바꾸고, 심판 점수 분포를 2주간 쌓아 보라. 어떤 턴이 3점 미만으로 떨어지는지 보는 순간, 여러분은 자기 팀의 Fusion을 설계할 데이터를 갖게 된다.
