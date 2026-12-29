---
title: "MCP 인증 구조 공부 정리 | OAuth 2.1이 왜 거기서 나와"
description: "MCP 원격 서버 인증에 OAuth 2.1이 쓰인다는 게 처음엔 의아했다. 공부하면서 정리해보니 이유가 있었다."
date: 2026-12-29 15:41:39 +0900
categories: [DevTools]
tags: [mcp, oauth, authentication, ai-tools, dev-tools]
image:
  path: /assets/img/thumbnail/stack-overflow.png
  alt: "MCP 인증 구조 공부 정리 | OAuth 2.1이 왜 거기서 나와"
---

Stack Overflow 블로그에서 MCP(Model Context Protocol) 인증·권한 관련 글을 읽었다. MCP 서버를 직접 만들어볼 생각을 하다가, 보안 쪽은 어떻게 처리하는지 궁금해서 찾아보다 도달했다.

글 중간에 OAuth 2.1이 나오는 순간 멈칫했다. AI 도구 프로토콜을 공부하다가 OAuth 흐름이 나올 줄은 몰랐달까.

## 1️⃣ 이게 뭐냐?

MCP 서버에는 크게 두 종류가 있다. 로컬에서 stdio로 띄우는 방식과, 원격에서 HTTP로 연결하는 방식. 인증 얘기는 거의 원격 서버 쪽 이야기다.

로컬 stdio 서버는 별도 프로토콜 인증이 없다. 환경변수에 API 키를 넣어두면 그게 전부다. 반면 원격 HTTP 서버는 OAuth 2.1 기반으로 인증을 처리한다.

흐름은 대략 이렇다. 클라이언트가 서버에 요청을 보내면 401이 돌아온다. 그 응답 헤더에 "어디서 인증받아라"는 메타데이터 위치가 담겨있다. 거기서 authorization server를 탐색하고, PKCE 방식 인가 코드 흐름을 거쳐 Bearer 토큰을 받는다. 이후 요청엔 그 토큰을 헤더에 붙여 보내는 구조다.

클라이언트 등록 방식도 네 가지 정도다. 미리 등록해두는 방식, CIMD(클라이언트 ID 메타데이터 문서), Dynamic Client Registration, 사용자 직접 입력. 최신 스펙에서는 CIMD 쪽이 점점 주류로 올라오고 있는 것 같다.

👉🏻 scope 설계도 중요한 주제였다. `mcp:` 접두사로 MCP 전용 scope를 구분하고, 읽기·쓰기·삭제 순으로 영향도를 나눠야 한다는 내용이 나왔다. `admin` 같은 슈퍼 scope는 피하라고도 적혀있었다.

## 2️⃣ 내가 든 생각

처음엔 "AI 도구 프로토콜인데 왜 OAuth가?"라는 생각이 들었다. 조금 더 읽다 보니 납득이 됐다. MCP 서버가 단순히 AI에게 도구를 제공하는 게 아니라, 사용자 데이터나 권한을 대리해서 작업하는 구조라면 인증 체계가 당연히 필요하다.

step-up authorization이라는 개념이 특히 흥미로웠다. 처음 허용된 scope보다 더 넓은 권한이 필요해지면, 서버가 403과 함께 필요한 scope 목록을 반환하고 클라이언트가 재인가 후 다시 시도하는 방식이다. 한 번에 모든 권한을 요구하지 않고 필요한 순간에 요청하는 쪽이 사용자에게 덜 부담스럽다. 그 발상이 UX 설계랑 비슷하다는 생각이 들었다.

> 💡 **한 가지 궁금한 부분이 있었다.** MCP 서버가 다시 다른 백엔드를 호출할 때, 최초 사용자의 권한은 어떻게 전달될까? 그 부분은 스펙에서 거의 다루지 않는다고 한다. "조직별로 직접 설계해야 한다"고만 적혀있었다.

아직 완성되지 않은 부분이 많다는 게 오히려 솔직하게 느껴졌다. CIMD는 아직 IETF 초안이고, 기업 환경에서 필요한 흐름들도 제안 단계가 많다. 스펙이 현재진행형이라는 걸 체감했다.

## ⭐️ 마지막으로

공부 끝에 남은 건 "MCP 인증은 OAuth를 갖다 쓴 게 아니라, OAuth 위에 MCP용 레이어를 얹은 구조"라는 한 줄짜리 인상이다.

---

> 참고 원문: [Is that allowed? Authentication and authorization in Model Context Protocol](https://stackoverflow.blog/2026/12/28/is-that-allowed-authentication-and-authorization-in-model-context-protocol/)
