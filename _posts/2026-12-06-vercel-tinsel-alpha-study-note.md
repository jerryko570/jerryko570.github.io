---
title: "Vercel Tinsel Alpha 공부 정리 | 모델도 역할 분담을 하는구나"
description: "Vercel이 코딩 에이전트용 소형 모델 Tinsel Alpha를 공개했다. 멀티모델 구성이라는 개념이 흥미로웠다."
date: 2026-12-06 10:00:00 +0900
categories: [Frontend]
tags: [vercel, ai-gateway, tinsel, coding-agent, ai]
image:
  path: /assets/img/thumbnail/vercel.png
  alt: "Vercel Tinsel Alpha 공부 정리 | 모델도 역할 분담을 하는구나"
---

Vercel 블로그에서 Tinsel Alpha 소식을 봤다. AI Gateway에 모델이 하나 추가됐다는 발표였는데, 이번에는 외부 모델을 가져다 붙인 게 아니었다. Vercel이 직접 만든 모델이라는 거다.

처음엔 왜 호스팅 플랫폼이 모델을 직접 만드는 건지 좀 의아했다. 발표를 읽어보니 목적이 꽤 좁고 명확했다. 코딩 에이전트 워크플로우 전용 소형 모델. 범용으로 뭐든 처리하는 게 아니라, 반복적인 코딩 작업에 특화된 모델이라고 한다.

## 1️⃣ 이게 뭐냐?

Tinsel Alpha는 Vercel AI Gateway에서 `stealth/tinsel-alpha`로 호출하는 소형 모델이다. 집중 편집, tool call, 검증 같은 반복 작업에 최적화됐다고 한다. 코딩 외에 문서 요약이나 정보 추출도 지원한다고 한다.

발표에서 권장하는 사용 패턴이 흥미로웠다. 단독으로 쓰는 게 아니라 멀티모델 구성으로 쓰라고 되어 있었다. 계획을 세우고 복잡한 판단을 하는 건 큰 추론 모델이 맡고, Tinsel Alpha는 그 아래에서 구체적인 편집과 tool call, 체크를 처리하는 식이다. 하나가 전부 하는 게 아니라 역할을 나눠서 조합하는 구성이다.

현재는 스텔스 프리뷰라 AI Gateway에서 무료로 쓸 수 있다. Claude Code, Codex, Cursor 같은 코딩 에이전트에서 `vercel ai-gateway setup`을 실행하고 `stealth/tinsel-alpha`를 선택하면 연동된다. 단, Zero Data Retention은 지원하지 않는다고 한다. AI Gateway가 기본적으로 ZDR을 지원하는데 이 모델만 예외라는 점이 눈에 띄었다.

## 2️⃣ 내가 든 생각

"계획은 큰 모델, 반복 실행은 작은 모델"로 나누는 방식이 처음엔 조금 낯설었다. 에이전트에 모델 하나를 붙여서 처음부터 끝까지 처리하는 그림을 막연히 생각하고 있었던 것 같다.

비용이나 속도 측면에서는 이해가 됐다. 비싼 추론 모델을 단순 반복에 계속 돌리는 건 낭비일 테고, Tinsel Alpha는 그 아래 단계에서 빠르고 가볍게 처리하는 역할인 셈이다.

👉🏻 근데 디자이너 입장에서는 "책임의 경계"가 계속 걸렸다. 작은 모델이 tool call을 맡는다는 건 에이전트가 외부 시스템에 실제로 뭔가를 하는 순간에도 Tinsel이 판단한다는 뜻이다. 단순 편집이야 괜찮겠지만, 맥락이 쌓이고 판단이 복잡해지는 지점에서 어떻게 되는지가 궁금했다.

> 💡 **여기서 드는 질문?**
> 큰 모델이 세운 계획을 Tinsel이 받아서 처리할 때, 그 "핸드오프"가 얼마나 자연스럽게 작동하는 건지. 그 경계를 사용자가 직접 설계해야 하는 건지, 에이전트가 알아서 나누는 건지.

## ⭐️ 마지막으로

이런 류의 도구를 볼 때 자꾸 같은 질문을 하게 되는 것 같다 — 역할을 나눈다는 게 모델 얘기인지, 설계 얘기인지.

공부 끝에 남은 건 "도구보다 조합"이라는 한 줄이다. Tinsel Alpha가 뭘 할 수 있는가보다, 어떻게 붙여서 쓰는가가 더 중요한 모델인 것 같다.

---

> 참고 원문: [Tinsel Alpha is now available in stealth for free on AI Gateway](https://vercel.com/changelog/tinsel-alpha-is-now-available-in-stealth-for-free-on-ai-gateway)
