---
title: "GitHub Code Scanning 커스텀 쿼리 공부 정리"
description: "GitHub Code Scanning에 CodeQL 커스텀 쿼리를 추가하는 방법을 공부했다."
date: 2026-12-20 00:00:00 +0900
categories: [DevTools]
tags: [github, codeql, security, dev-tools, code-scanning]
image:
  path: /assets/img/thumbnail/github.png
  alt: "GitHub Code Scanning 커스텀 쿼리 공부 정리"
---

GitHub 블로그에서 Code Scanning에 커스텀 CodeQL 쿼리를 추가하는 방법을 소개하는 글을 읽었다. 평소에 GitHub Actions로 린트 정도는 돌려봤는데, 코드 자체를 데이터베이스로 변환해서 쿼리한다는 개념이 낯설었다. 직접 쿼리를 작성해서 취약점 패턴을 잡을 수 있다는 부분이 흥미로워서 정리해봤다.

Code Scanning은 GitHub Actions 위에서 돌아가는 정적 분석 도구다. 기본적으로는 GitHub이 미리 만들어둔 쿼리 스위트가 자동으로 돌아가는데, 거기서 잡히지 않는 조직 고유의 패턴이 있을 때 커스텀 쿼리를 추가하는 방식인 것 같다.

## 1️⃣ 이게 뭐냐?

CodeQL은 코드를 데이터처럼 쿼리하는 분석 언어다. 소스코드를 데이터베이스로 변환한 뒤, SQL 비슷한 문법으로 "이런 패턴이 코드 안에 있나?" 하고 질문하는 방식에 가깝다. Code Scanning은 그 CodeQL 쿼리를 GitHub Actions에서 자동으로 돌려주는 구조다.

설정 방식은 크게 세 가지다. 기본 설정(default setup)은 GitHub이 언어를 감지해서 적당한 쿼리 스위트를 알아서 고른다. 고급 설정(advanced setup)은 워크플로 파일을 직접 작성해서 쿼리와 분석 범위를 세밀하게 조정할 수 있다. 외부 CI 시스템에서 CodeQL CLI를 직접 실행하는 방식도 있다.

커스텀 쿼리를 만들려면 `codeql pack init`으로 쿼리 팩을 초기화하고, `qlpack.yml`에 언어별 의존성을 추가한 뒤, `.ql` 확장자로 쿼리를 작성하면 된다. VS Code에 CodeQL 확장을 설치하면 로컬에서 쿼리를 테스트할 수 있다. 글에서는 Copilot한테 라이브러리의 위협 모델을 설명했더니 쿼리 초안이 나왔다는 사례도 소개됐다. 아직 Copilot이 쿼리를 완벽하게 짜주는 단계는 아닌 것 같지만, 시작점으로는 쓸 만한 모양이다.

👉🏻 결국 CodeQL은 "코드에 이런 패턴이 있으면 알려줘"라는 질문을 코드로 표현하는 도구에 가까운 것 같다.

## 2️⃣ 내가 든 생각

처음에는 보안 쪽 얘기라서 나한테 먼 주제인 줄 알았다. 근데 읽다 보니 구조 자체가 꽤 흥미로웠다. 코드를 데이터베이스로 변환한다는 개념 자체가 생각보다 직관적이라는 인상이었다.

디자이너 입장에서 보면 이런 쿼리 커스텀이 "이 컴포넌트가 접근성 규칙을 어기고 있으면 알려줘" 같은 형태로도 확장될 수 있지 않을까 싶었다. 아직 그런 사례를 찾아본 건 아닌데, 구조적으로는 가능할 것 같아서 궁금해졌다.

> 💡 **여기서 드는 질문?**
> JS/TS 코드베이스에서 접근성 패턴 위반 같은 걸 CodeQL로 잡을 수 있을까? 아니면 그건 ESLint 플러그인이 더 적합한 영역일까?

경로 필터링(`paths-ignore`)이나 특정 쿼리 ID 제외(`query-filters`) 옵션이 있다는 것도 흥미로웠다. `dist/`나 `build/` 폴더 같은 빌드 결과물은 분석에서 빼는 게 기본인 것 같았는데, 이런 세밀한 조정이 가능하다는 게 생각보다 성숙한 도구라는 인상이었다. 워크플로 파일에 액션 버전을 커밋 SHA로 고정하라는 권장도 눈에 띄었다. 공급망 보안 얘기를 개발 도구 글에서도 보게 될 줄은 몰랐다.

## ⭐️ 마지막으로, 개발 도구를 공부하면서

CodeQL 공부를 하다 보니 이게 결국 "어디까지 자동으로 잡을 수 있나"라는 질문에 계속 부딪히게 되는 도구인 것 같다. 커스텀 쿼리가 강력한 만큼, 어떤 패턴을 찾을지 사람이 먼저 정의해야 한다는 전제가 깔려 있다. 공부 끝에 남은 건 "쿼리를 잘 쓰려면 먼저 뭘 찾으려는지를 알아야 한다"는 한 줄이었다.

---

> 참고 원문: [Adding custom CodeQL queries to Code Scanning](https://blog.github.com/security/adding-custom-codeql-queries-to-code-scanning/)
