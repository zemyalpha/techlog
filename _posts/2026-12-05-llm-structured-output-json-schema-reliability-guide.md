---
title: "프롬프트에 'JSON으로 답해줘'라고 쓰는 순간 파이프라인은 이미 무너졌다 — LLM 구조화 출력 3단계 신뢰성 계층 실전 가이드"
date: "2026-12-05"
keywords: ["구조화 출력", "structured outputs", "JSON Schema", "Pydantic", "constrained decoding", "LLM 파이프라인", "Instructor"]
lang: "ko"
description: "프롬프트 기반 JSON 추출이 프로덕션에서 실패하는 이유를 arXiv 실증 연구 데이터로 분석하고, OpenAI·Anthropic·Gemini 네이티브 구조화 출력 API와 Pydantic 재시도 패턴을 코드로 정리한다."
---

# 프롬프트에 'JSON으로 답해줘'라고 쓰는 순간 파이프라인은 이미 무너졌다

LLM을 데모에서 소프트웨어로 바꾸는 순간 반드시 부딪히는 문제가 하나 있다. 모델의 출력을 코드가 신뢰할 수 있는가,이다. 챗봇이 유창한 문장을 뱉는 것은 쉽다. 그러나 출력이 데이터베이스에 쓰이고, 다운스트림 API를 호출하고, UI 컴포넌트를 채우는 시스템에서는 자유 서술이 아니라 **검증된 구조**가 계약(contract)이어야 한다.

개발자들이 가장 먼저 시도하는 방법은 프롬프트에 "다음 JSON 형식으로만 답해줘"라고 적는 것이다. 이 방법은 프로토타입에서는 잘 동작하는 것처럼 보이지만, 트래픽이 쌓이면서 조용히 실패하기 시작한다. 모델이 JSON을 마크다운 코드 펜스(```json ... ```)로 감싸거나, 필드 타입을 문자열과 숫자 사이에서 오락가락하거나, 스키마에 없는 값을 enum 자리에 넣는다. 사람 눈에는 "거의 맞는" 답처럼 보이지만 코드 입장에서는 전부 실패다.

이 글은 2026년 현재 검증된 데이터와 공식 API 문서를 기반으로, 구조화 출력을 신뢰성 수준별로 3단계로 나누고 각 단계의 실전 코드와 실패 대응 전략을 정리한다.

## 왜 프롬프트만의 JSON은 실패하는가: 실증 데이터

"프롬프트로 JSON을 요청하면 가끔 실패한다"는 건 개발자들의 경험담에 그치지 않고, 최근 실증 연구로 뒷받침되었다. 2026년 10월 Amit Verma가 arXiv에 발표한 논문 "Why Does Structured Output Fail? An Empirical Study of Prompt-Enforced Pydantic Schemas Across Nine LLMs"(arXiv:2610.33949)는 프롬프트에 Pydantic 스키마를 명시하고 애플리케이션 쪽에서 검증·재시도하는, 즉 대부분의 팀이 실제로 쓰는 패턴을 정밀 분석했다.

연구의 핵심 수치를 옮기면 이렇다.

- **3,997회의 생성 시도**를 OpenAI와 Anthropic의 9가지 모델/API 구성에 걸쳐 실행했다(HotpotQA, FinanceBench 질문 사용).
- 가장 흔한 실패 유형은 **마크다운 펜스로 감싼 JSON**이었다. 펜스 실패 681건 중 펜스를 제거한 뒤에도 **48.0%만 검증을 통과**했고, 나머지는 펜스 안에 숨어 있던 필드 길이 위반 같은 추가 문제를 감추고 있었다.
- 이 논문의 통찰은 "전체 유효률(validity rate) 하나만 보면 안 된다"는 것이다. 비슷한 성공률의 두 구성이라도 실패의 **구성 성분**이 다르면, 유효한 개선인지 실패를 다른 실패로 치환한 것인지 구분할 수 없다.

여기서 바로 실무적 함의가 나온다. 펜스 제거 같은 사후 처리로 눈에 보이는 실패를 없애도, 절반가량은 이미 다른 위반을 품고 있다. 즉 **재시도와 검증을 설계에 넣는 일은 선택이 아니라 기본값**이라는 것.

## 3단계 신뢰성 계층: 프롬프트 → 도구 호출 → 네이티브 스키마 강제

구조화 출력 방식은 신뢰성 수준에 따라 3단계로 나눌 수 있다.

**레벨 1 — 프롬프트 엔지니어링.** 프롬프트에 형식을 설명한다. 별도 API 기능이 필요 없고 모든 프로바이더에서 동작해서 프로토타입에 적합하다. 단, 성공률은 스키마 복잡도와 모델에 따라 들쭉날쭉하며 위 연구가 보여주듯 실패가 조용히 누적된다. 출력이 다른 시스템으로 흘러가는 순간 이 단계는 버려야 한다.

**레벨 2 — 함수 호출/도구 사용.** JSON 스키마로 함수 시그니처를 정의하고 모델이 인자를 생성하게 한다. 일반적인 API 앱과 에이전트 대부분은 이 단계에서 충분하다.

**레벨 3 — 네이티브 구조화 출력.** OpenAI는 2024년 8월 6일 Structured Outputs를 API에 도입하면서 `response_format`의 `json_schema` 옵션과 `strict: true`를 제공하기 시작했다. 이 발표에서 OpenAI는 복잡한 JSON 스키마 준수 평가에서 `gpt-4o-2024-08-06` + Structured Outputs가 100%를 기록한 반면 이전 세대의 `gpt-4-0613`은 40% 미만이었다고 밝혔고, 이 방식이 **constrained decoding**(토큰 생성 자체를 스키마에 맞게 제한하는 기법)에 기반한다고 설명했다. "모델이 스키마를 위반하지 않으려고 노력하는" 것이 아니라 **위반할 수 없는 구조**라는 점이 핵심이다.

Anthropic도 Claude Messages API에 네이티브 구조화 출력을 갖췄다. 공식 문서에 따르면 `output_config.format`에 JSON 스키마를 전달하는 방식과, 도구 정의에 `strict: true`를 지정하는 strict tool use 두 가지를 독립적으로 또는 함께 쓸 수 있고, 둘 다 constrained decoding으로 보장한다. Google Gemini는 `responseSchema`와 `responseMimeType: "application/json"`으로 같은 역할을 한다.

프롬프트가 "부탁"이라면 레벨 3은 "제약"이다. 데이터 파이프라인, 금융·의료 데이터 추출, 구조화 출력 기반으로 라우팅되는 에이전트라면 레벨 3만이 방어 가능한 선택이다.

## 실전 코드: 프로바이더별 네이티브 구조화 출력

### OpenAI — strict json_schema

```python
from openai import OpenAI

client = OpenAI()

response = client.chat.completions.create(
    model="gpt-4o-2024-08-06",
    messages=[
        {"role": "user", "content": "다음 이메일에서 핵심 정보를 추출해줘: ..."}
    ],
    response_format={
        "type": "json_schema",
        "json_schema": {
            "name": "contact_info",
            "strict": True,
            "schema": {
                "type": "object",
                "properties": {
                    "name": {"type": "string"},
                    "email": {"type": "string"},
                    "plan_interest": {"type": "string"},
                    "demo_requested": {"type": "boolean"}
                },
                "required": ["name", "email", "plan_interest", "demo_requested"],
                "additionalProperties": False
            }
        }
    }
)
```

`strict: true`를 쓸 때는 `required`에 모든 필드를 나열하고 `additionalProperties: false`를 지정해야 한다. 스키마가 생성 경로 자체를 제한하므로 응답이 파싱에 실패하는 일이 원천 차단된다.

### Anthropic — Pydantic을 그대로 전달하는 messages.parse

Claude 공식 문서에서 권장하는 방식은 Pydantic 모델을 통째로 넘기는 것이다.

```python
from anthropic import Anthropic
from pydantic import BaseModel

class ContactInfo(BaseModel):
    name: str
    email: str
    plan_interest: str
    demo_requested: bool

client = Anthropic()

response = client.messages.parse(
    model="claude-opus-5-5",
    max_tokens=1024,
    messages=[
        {"role": "user", "content": "다음 이메일에서 핵심 정보를 추출해줘: ..."}
    ],
    output_format=ContactInfo,
)

print(response.parsed_output)  # 검증된 ContactInfo 인스턴스
```

`client.messages.parse()`가 스키마를 `output_config.format`으로 변환해 전송하고, 응답을 파싱해 타입 객체로 돌려준다. 도구 호출 경로를 쓰고 있다면 도구 정의의 `strict: true`만으로도 도구 이름과 인자에 같은 보장을 적용할 수 있다.

### Instructor — 프로바이더 중립적인 검증 + 재시도

하나의 코드로 여러 프로바이더를 지원해야 한다면 Instructor(567-labs/instructor, 작성 시점 GitHub 약 1.4만 스타)가 사실상 표준이다. Pydantic 검증 실패 시 검증 에러를 모델에 되돌려주며 자동 재시도한다.

```python
import instructor
from openai import OpenAI
from pydantic import BaseModel, Field

class Lead(BaseModel):
    name: str
    email: str = Field(pattern=r"^[\w.+-]+@[\w-]+\.[\w.]+$")
    urgency: int = Field(ge=1, le=5)

client = instructor.from_openai(OpenAI())

lead = client.chat.completions.create(
    model="gpt-4o-2024-08-06",
    messages=[{"role": "user", "content": "..."}],
    response_model=Lead,
    max_retries=3,
)
```

로컬 모델을 쓴다면 dottxt-ai의 Outlines(약 1.6만 스타)가 정규식과 JSON 스키마를 오토마톤으로 컴파일해 생성을 문법적으로 제한하는 길을 제공한다.

## 네이티브 기능을 써도 검증·재시도는 살려둬야 한다

여기서 흔한 착각이 하나 있다. "레벨 3을 쓰니까 검증은 이제 필요 없다"가 그것이다. 앞서 인용한 연구의 논지가 정확히 이 지점을 겨눈다. 스키마 강제는 **구문적 준수**를 보장하지만, 애플리케이션이 요구하는 **의미적 제약**(이메일 형식, 필드 길이, 비즈니스 규칙)까지는 커버하지 못한다. 다른 프로바이더를 섞거나 폴백·복구 단계가 있는 워크플로우라면 더더욱 애플리케이션 쪽 검증이 필요하다.

프로덕션에서 통하는 패턴은 3겹이다.

1. **가장 강한 네이티브 기능으로 구조를 요청한다.**
2. **애플리케이션 스키마로 결과를 검증한다** — Pydantic처럼 타입이 있는 모델로.
3. **검증 실패 시 재시도하되, 실패 원본을 로그로 남긴다.**

재시도 설계에서 실증 연구가 주는 교훈을 적용해보자.

- **펜스 제거만으로 끝내지 마라.** 펜스 실패의 절반 이상은 펜스 안에 다른 위반을 숨기고 있다. 펜스를 벗긴 뒤 반드시 전체 검증을 다시 돌려라.
- **필드 길이 제약을 스키마에 명시하라.** 연구에서 펜스를 제거한 뒤 드러난 최다 위반이 필드 길이 위반이었다. Pydantic이라면 `Field(max_length=...)`를, JSON Schema라면 `maxLength`를 쓰면 재시도 전에 잡힌다.
- **유효률 하나만 모니터링하지 마라.** 실패를 유형별로 분류해서(펜스/타입/길이/enum 등) 구성 변화를 봐야, 개선이 진짜인지 실패의 치환인지 알 수 있다.
- **재시도 피드백에 검증 에러를 실어 보내라.** 빈 재시도보다 "email 필드가 패턴을 위반했다"는 구체적 에러를 줄 때 회복율이 올라간다. (연구 저자는 이 관행의 효과를 데이터로 검증하지 않고 제안으로 남겨뒀다는 점은 유의하자.)

## 결론: 당장 시도할 첫 단계

- 구조화 출력의 신뢰성은 3단계 계층이며, 출력이 코드로 흐르는 순간 프롬프트 기반(레벨 1)은 버린다.
- OpenAI `strict json_schema`, Anthropic `messages.parse`/strict tool use, Gemini `responseSchema`가 레벨 3의 표준 입구다. 둘 다 constrained decoding 기반이다.
- 네이티브 기능은 구문을 보장할 뿐이다. Pydantic 검증 + 유형별 실패 로깅 + 에러를 실은 재시도는 프로덕션에서 여전히 필수다.
- 마크다운 펜스는 가장 흔한 실패이자, 펜스를 벗겨도 절반은 다른 위반을 숨기고 있다는 점을 기억하라.
- 첫 단계는 간단하다. 지금 프롬프트로 JSON을 뽑아 쓰고 있다면, 오늘 그 호출 하나를 OpenAI `strict: true` 또는 Anthropic `client.messages.parse()`로 바꾸고 재시도 루프를 붙여보라. 실패 로그의 부피가 말해줄 것이다.

**참고 자료**
- OpenAI, "Introducing Structured Outputs in the API" (2024-08-06) — https://openai.com/index/introducing-structured-outputs-in-the-api/
- Anthropic, "Structured outputs" 공식 문서 — https://platform.claude.com/docs/en/build-with-claude/structured-outputs
- Google AI Studio, "Structured outputs" — https://aistudio.google.com/docs/structured-output
- Amit Verma, "Why Does Structured Output Fail? An Empirical Study of Prompt-Enforced Pydantic Schemas Across Nine LLMs", arXiv:2610.33949 (2026-10) — https://arxiv.org/abs/2610.33949
- Instructor — https://github.com/567-labs/instructor
- Outlines — https://github.com/dottxt-ai/outlines
