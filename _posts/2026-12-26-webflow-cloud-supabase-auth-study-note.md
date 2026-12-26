---
title: "Webflow Cloud + Supabase Auth 공부 정리 | 인증 기반 쌓기"
description: "Webflow Cloud에 Supabase Auth를 붙이는 과정을 공부하면서, getClaims vs getSession 차이와 Edge 런타임 제약을 정리해봤다."
date: 2026-12-26 10:00:00 +0900
categories: [Design]
tags: [webflow, supabase, auth, nextjs, edge-runtime]
image:
  path: /assets/img/thumbnail/webflow.png
  alt: "Webflow Cloud + Supabase Auth 공부 정리 | 인증 기반 쌓기"
---

Webflow 블로그에 Webflow Cloud 관련 튜토리얼 묶음이 올라왔다. 그 중에 Supabase Auth로 로그인을 붙이는 가이드를 읽어봤다. Webflow가 디자인 도구에서 서버사이드 로직을 돌릴 수 있는 플랫폼으로 범위를 넓히고 있다는 건 알고 있었는데, 이번 글은 인증 흐름 전체를 꽤 구체적으로 담고 있었다.

특히 `getClaims()`와 `getSession()`의 차이에서 한번 멈췄다. 이름만 보면 비슷해 보이는데, 왜 서버에서는 하나만 써야 하는지가 처음엔 잘 안 잡혔다.

## 1️⃣ Webflow Cloud에서 Supabase Auth 붙이기

Webflow Cloud는 Webflow 안에서 Next.js 앱을 돌릴 수 있는 환경이다. 이전엔 디자인 도구였던 Webflow에 서버사이드 코드가 올라가는 구조가 된 거다.

이번 가이드는 그 위에 이메일·비밀번호 로그인을 붙이는 방법을 다룬다. 흐름은 크게 세 부분으로 나뉜다. 브라우저용과 서버용 Supabase 클라이언트를 따로 만들고, `middleware.ts`에서 토큰 갱신을 처리하고, Route Handler로 로그인·가입·로그아웃 요청을 받는다.

API 쪽에서 바뀐 것도 눈에 들어왔다. 쿠키 처리 메서드가 `get`/`set`/`remove` 각각에서 `getAll`/`setAll`로 바뀌었고, API 키 형식도 `eyJ`로 시작하는 레거시 형식이 2027년 초에 지원이 끊긴다고 한다. 새 프로젝트라면 `sb_publishable_` 형식으로 시작하는 키를 써야 하는 것 같다.

## 2️⃣ 내가 든 생각

가장 흥미로웠던 건 `getSession()` 대신 `getClaims()`를 써야 하는 이유였다. `getSession()`은 서버에서 호출해도 쿠키에 저장된 세션 데이터를 그대로 신뢰한다. 서버 측에서 토큰 재검증을 거치지 않아서 보안상 문제가 될 수 있다고 한다. `getClaims()`는 토큰을 서버에서 직접 검증한다. 같은 "세션 확인"처럼 보여도 신뢰 모델이 다른 거다.

👉🏻 공개 API 키가 브라우저에 노출돼도 괜찮다는 부분도 같은 맥락이었다. 실제 접근 제어는 Supabase의 RLS(Row-Level Security)가 담당한다. `auth.uid()`를 기반으로 "자기 데이터만 볼 수 있다"는 규칙이 데이터베이스 레벨에 있으니, 키가 노출돼도 타인 데이터를 꺼낼 수 없는 구조다.

> 💡 **여기서 드는 질문:**
> 미들웨어에서도 `getClaims()`를 쓰고, 보호 페이지에서도 다시 호출하는 이중 체크가 중복처럼 느껴졌다. 문서를 읽어보니 미들웨어는 쿠키 갱신이 목적이고, 페이지 쪽은 실제로 접근을 막는 역할이라 목적이 달랐다.

Webflow Cloud가 Edge 런타임만 지원한다는 제약도 처음 알았다. Node.js 런타임 기반 세션 갱신 방식은 쓸 수 없고, 세션 처리가 `middleware.ts`에서만 돌아야 한다. 환경 제약이 구현 방식에 직접 영향을 준다는 게 공부하면서 흥미로웠던 부분이었다.

## 3️⃣ 디자이너 입장에서 본 부분

로그인 폼을 Webflow Designer에서 직접 만들고, action을 `/api/auth/login`으로 지정하면 Route Handler와 연결이 된다는 구조가 디자인-개발 사이를 조금 메워주는 것 같았다. 페이지 텍스트나 레이아웃은 배포 없이 수정할 수 있다는 점도 실제 작업 흐름에서 의미 있어 보였다.

다만 가이드 자체가 "인증 기반을 쌓는 첫 단계"에 가까운 내용이었다. 실제 멤버십 기반 서비스를 만들려면 여기서 더 쌓아야 할 게 많겠다는 생각이 들었다.

## ⭐️ 마지막으로, 공부하고 나서 남은 것

정리해보니, 인증 구현에서 중요한 건 어떤 함수를 쓰는지보다 "어느 레이어가 무엇을 신뢰하느냐"를 나눠서 생각하는 데 있는 것 같다. 미들웨어는 쿠키 갱신, 페이지는 접근 차단, 데이터베이스는 데이터 접근 제어 — 처음엔 과하게 나눈 게 아닌가 싶었는데, 각각 다른 이유로 거기 있다는 게 조금씩 느껴졌다.

---

> 참고 원문: [How to add email and password sign-in to a Webflow Cloud app with Supabase Auth](https://www.webflow.com/blog/supabase-auth-webflow-cloud)
