---
title: "Vercel AI Gateway Batch Processing 공부 정리 | 비동기 LLM 호출이 달라지는 부분"
description: "Vercel AI Gateway에 배치 처리 베타가 추가됐다. 비동기로 LLM을 호출하는 방식이 어떻게 달라지는지 정리해봤다."
date: 2026-12-23 10:00:00 +0900
categories: [Frontend]
tags: [vercel, ai-gateway, batch-processing, llm, ai-sdk]
image:
  path: /assets/img/thumbnail/vercel.png
  alt: "Vercel AI Gateway Batch Processing 공부 정리 | 비동기 LLM 호출이 달라지는 부분"
---

Vercel 공식 블로그에서 AI Gateway batch processing 베타 출시 발표가 있었다. 평가, 분류, 대량 추출 같은 비동기 LLM 작업을 묶어서 처리하는 기능이다. 처음에 제목만 봤을 때는 "AI SDK에 배치 기능 하나 추가한 거 아냐?"라고 가볍게 넘겼는데, 조금 읽어보니 포인트가 좀 달랐다.

기존에는 Anthropic Message Batches나 OpenAI Batch API를 각각 직접 호출해야 했다. AI Gateway를 중간에 두면 `baseURL` 하나만 바꿔도 여러 제공사의 배치 API를 같은 방식으로 쓸 수 있다는 거다. 여러 LLM 제공사를 번갈아 쓰거나 비교하는 상황이라면 꽤 편해질 것 같다는 인상이었다.

## 1️⃣ 이게 뭐냐?

AI Gateway의 배치 처리는 여러 LLM 요청을 묶어 비동기로 보내는 방식이다. 처리는 24시간 안에 완료되고, 각 제공사의 배치 할인가가 그대로 적용된다. 실시간 응답이 필요 없는 작업 — 대량 텍스트 분류나 데이터 추출 — 에 적합한 것 같다.

기술적으로 세 가지 접근 방법이 있다. AI SDK를 쓰면 `startBatch`로 배치를 시작하고, `getBatchResults`로 결과를 가져온다. webhook을 연결하면 완료 알림도 받을 수 있다. 기존에 Anthropic이나 OpenAI Batch API 코드가 있다면 `baseURL`만 게이트웨이 주소로 바꾸면 된다고 한다. 코드 변경을 최소화하는 접근이 꽤 현실적이었다.

한 가지 특이한 부분이 있는데, Vercel이 프롬프트와 응답을 직접 저장하지 않는다는 점이다. 제공사의 native batch API로 바로 스트리밍하는 구조에 가깝다. 결과 순서가 보장되지 않아서 `id`나 `custom_id`로 직접 매칭해야 한다는 것, Zero Data Retention 설정이 켜져 있으면 제출 자체가 실패한다는 것도 기억해 둘 만한 내용이었다.

## 2️⃣ 내가 든 생각

가장 흥미로웠던 건 Vercel Workflows와의 연동 패턴이었다. `createWebhook`으로 받은 URL을 `webhookUrl`로 넘기고, 콜백을 `verifyGatewayWebhook`으로 검증하는 흐름이다. 폴링 루프 없이 완료 알림을 받는 패턴이 꽤 깔끔했다. 비동기 작업은 "언제 끝날지 모르는 작업"을 어떻게 다루느냐가 항상 복잡한 문제였는데, 이 흐름이 그걸 좀 단순화해주는 것 같았다.

👉🏻 여기서 가장 궁금해진 건 "어떤 작업이 배치로 가고, 어떤 작업이 실시간으로 가야 할까"였다. 단순히 비용 차이 문제만은 아닌 것 같다. 사용자 흐름 안에 있는 작업이냐, 사용자가 기다리지 않는 백그라운드 작업이냐에 따라 아예 다른 선택인 거다.

디자이너 입장에서 보면, 이건 결국 "이 기능이 사용자한테 언제 보이느냐"의 문제와 맞닿아 있었다. 실시간 응답이 필요한 UX라면 배치가 아예 선택지가 되지 않고, 비동기여도 되는 UX라면 비용을 아끼면서 더 큰 묶음으로 처리할 수 있다는 흐름이 이어졌다. 그 판단 경계를 어디서 그을지가 사실 더 중요한 고민인 것 같다.

> 💡 **여기서 드는 질문?**
> 24시간이라는 처리 시간 한계가 UX 설계에 어떤 영향을 줄까? 사용자한테 "결과가 준비되면 알려드릴게요" 패턴이 더 자연스러운 도메인은 어디일까?

## ⭐️ 마지막으로, 프론트엔드를 공부하면서 느낀 것

공부 끝에 남은 건 "언제 비동기가 옳은 선택인가"라는 질문 하나였다. 배치 처리 자체보다, 그 판단 기준이 어디서 오는지가 더 궁금해진 것 같다.

---

> 참고 원문: [Batch processing now available in beta on AI Gateway](https://vercel.com/changelog/batch-processing-now-available-on-ai-gateway)
