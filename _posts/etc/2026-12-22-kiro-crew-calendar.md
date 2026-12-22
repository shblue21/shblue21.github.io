---
title: "Kiro Crew 캘린더를 만들고, 공식 카탈로그에 두 번 등록한 이야기"
date: 2026-12-22T16:00:00+09:00
last_modified_at: 2026-12-22T16:00:00+09:00
categories:
  - etc
tags:
  - Kiro
  - Kiro Crew
  - MCP
  - Swift
  - 오픈소스
toc: true
lang: ko
published: true
description: "Crew Calendar의 일정 등록 설계부터 macOS 실행 파일 문제로 공식 카탈로그에서 빠진 뒤 설치 방식을 바꿔 재등록한 과정까지 정리했습니다."
excerpt: "첫 머지까지 거의 두 달이 걸렸다. 되돌리는 데는 43분이 채 안 걸렸다."
---

2026년 10월 22일에 열어 둔 [Crew Calendar 등록 PR](https://github.com/kirodotdev/KiroCrewApps/pull/58)이 12월 15일 새벽 4시 36분(한국 시간)에 머지됐다. 같은 날 새벽 5시 18분에는 [그 변경을 되돌리는 PR](https://github.com/kirodotdev/KiroCrewApps/pull/156)도 머지됐다.

첫 머지까지 거의 두 달이 걸렸다. 되돌리는 데는 43분이 채 안 걸렸다.

두 PR 사이에 [리뷰어가 남긴 댓글](https://github.com/kirodotdev/KiroCrewApps/pull/58#issuecomment-7712471226)을 보면 이유가 나온다. Apple 캘린더와 연동하려고 앱에 넣어 둔 macOS 실행 파일을 카탈로그 쪽에서 아직 아무도 검토하지 못했다는 얘기였다.

그 파일은 캘린더의 여러 기능 중 딱 한 곳에서 쓰였다. Crew에서 대화하다 일정을 잡고, 나중에 그 대화로 돌아가는 데는 필요조차 없었다. 그런데 배포할 때는 누구나 그 파일을 함께 받도록 내가 패키지를 만들어 놓았다.

## 금요일에 월요일 대화를 다시 찾으려면

월요일에 Crew에서 배포 계획을 한참 논의했다고 해 보자. 마지막에 이렇게 부탁한다.

> 이번 금요일 오후 2시부터 3시까지 배포 리뷰를 Crew Calendar에 등록해 줘.

금요일 두 시에 캘린더를 열면 ‘배포 리뷰’라는 일정이 보인다. 이제 뭘 검토하기로 했더라? 월요일에 나눈 대화 중 어느 쪽에 체크리스트가 있었는지부터 찾아야 한다.

[Crew Calendar](https://github.com/shblue21/kiro-calendar)에서는 일정을 열고 **Return to conversation**을 누르면 그 일정을 잡은 대화로 돌아간다. 채팅에서 캘린더로 가는 길을 만들면서, 반대 방향으로 가는 버튼도 하나 넣었다.

![Crew Calendar에서 일정을 열었을 때 보이는 상세 화면](https://raw.githubusercontent.com/shblue21/kiro-calendar/v0.1.4/ui/assets/store/screenshot-event.png)

[9월 27일 첫 커밋](https://github.com/shblue21/kiro-calendar/commit/15dfd3fffde0650ef05edc05e58d6de6a55142b8)은 캘린더 화면을 미리 볼 수 있는 정도였다. [10월 3일](https://github.com/shblue21/kiro-calendar/commit/5392a2dad6acd1ffe59f6a1872f2189c27b40aa1)에는 대화에서 나온 일정 초안을 저장하고, 원하는 대화에 한해 일정 제안을 켤 수 있게 했다.

이때부터 ‘금요일 오후 두 시’라는 말이 나왔을 때 앱이 어디까지 해도 되는지가 중요해졌다.

## “금요일 두 시 어때?”와 “금요일 두 시로 잡아 줘”

두 문장에서 뽑아낼 수 있는 날짜와 시간은 같다. 첫 번째 말까지 캘린더에 넣어 버리면 시간 후보를 세 개쯤 이야기한 날엔 회의도 세 개가 생긴다.

Crew가 캘린더를 호출할 때 쓰는 [MCP 도구](https://github.com/shblue21/kiro-calendar/blob/v0.1.4/backend/mcp_server.py)는 세 개다. 각각 언제 호출할지를 도구 설명에 적었다.

| 대화에서 할 일 | 도구 |
| --- | --- |
| “일단 초안으로 남겨 줘” | `create_schedule_draft`로 대화에 연결된 초안을 저장한다. |
| 새 일정을 등록할 준비를 하거나 기존 초안의 최신 내용을 확인한다 | `get_schedule_context`로 요청 ID나 초안의 현재 버전을 가져온다. |
| 제목과 시간, 저장할 곳이 정해졌고 사용자가 등록을 요청했다 | `register_schedule`로 Crew Calendar에 일정을 등록한다. |

단순히 시간을 제안했을 때는 등록 도구를 호출하지 않도록 했다. 반대로 처음 예시처럼 한 문장 안에 필요한 정보와 등록 요청이 다 들어 있으면 “정말 등록할까요?”를 한 번 더 묻지 않아도 된다.

도구 설명만으로 해결하기 어려운 경우도 있다. 일정은 저장됐는데 응답이 도착하지 않았다면 어떻게 할까? 사용자 입장에서는 일정이 생겼는지 알 수 없고, 호출하는 쪽에서는 같은 요청을 다시 보낼 수 있다.

재시도할 때는 처음 받은 `requestId`와 인자를 그대로 보낸다. 같은 요청을 다시 보내도 일정이 두 번 만들어지지 않는다. 같은 ID로 내용을 바꿔 보내면 서버가 충돌로 처리한다. 초안을 확정할 때는 `draftId`와 조회 당시의 `revision`도 보낸다. 그 사이에 사용자가 캘린더 화면에서 시간을 바꿨을 수도 있기 때문이다.

원래 대화로 돌아가는 데 필요한 정보는 Crew가 호출할 때 넘겨준다. [서버 코드](https://github.com/shblue21/kiro-calendar/blob/v0.1.4/backend/conversation_schedule.py)를 보면 초안을 조회할 때도 초안에 저장된 `sessionKey`와 지금 호출한 대화의 키가 일치하는지 확인한다.

여기까지는 Mac에 Apple 캘린더가 없어도 된다.

## 앱 저장소와 카탈로그 저장소

개발한 앱을 올린 곳은 [내 저장소](https://github.com/shblue21/kiro-calendar)다. 공식 카탈로그에 등록하려고 PR을 연 곳은 [KiroCrewApps](https://github.com/kirodotdev/KiroCrewApps)다. 두 저장소 사이의 연결은 의외로 짧다. [첫 PR이 머지될 때의 변경분](https://github.com/kirodotdev/KiroCrewApps/pull/58/files)에서 일부만 옮기면 이렇다.

```json
{
  "name": "crew-calendar",
  "source": {
    "type": "git",
    "url": "https://github.com/shblue21/kiro-calendar.git",
    "ref": "v0.1.2"
  }
}
```

여기서 눈여겨볼 부분은 `ref`다. 내 저장소의 `main`에 수정 사항을 올려도 카탈로그가 가리키는 버전은 여전히 `v0.1.2`다. 리뷰어가 내려받아 확인하는 파일도 그 태그에 들어 있는 파일이다.

처음부터 v0.1.2로 신청한 건 아니었다. 포크에서 연 PR이라 워크플로가 승인 대기 상태였고, 기다리는 동안 다른 앱들이 같은 `catalog/official-registry.json`에 추가되면서 충돌도 났다. 11월 말에 [충돌을 풀고 로컬 테스트 522개가 통과했다고 댓글을 남겼는데](https://github.com/kirodotdev/KiroCrewApps/pull/58#issuecomment-7267004234), 12월에 리뷰어가 확인할 때는 또 충돌이 나 있었다.

[12월 12일 리뷰](https://github.com/kirodotdev/KiroCrewApps/pull/58#pullrequestreview-6306563042)가 꽤 자세하다. 리뷰어는 최신 `main`에 내 앱의 등록 항목만 다시 적용해서 테스트를 돌렸다. 당시 태그인 v0.1.1을 내려받아 `app.json`이 참조하는 경로 일곱 개를 확인하고, 별도 홈 디렉터리에서 Crew 클라이언트로 파일 설치까지 해 봤다. 설치 훅은 실행하지 않았고, macOS 실행 파일도 열어 보거나 실행하지 않았다고 따로 적었다.

나는 다시 리베이스하고, 앱이 요구하는 최소 Crew 버전을 `0.11.0`으로 명시했다. MCP 서버도 앱 기준 상대 경로인 `backend/mcp_server.py`로 실행하도록 바꿨다. 이 변경을 담은 v0.1.2로 등록 항목을 갱신했다.

[리뷰어가 다시 확인한 결과](https://github.com/kirodotdev/KiroCrewApps/pull/58#issuecomment-7711583684) 카탈로그 테스트 665개가 통과했고, PR이 머지됐다.

43분도 지나지 않아 등록을 되돌리는 PR이 머지됐다. 새벽 5시 20분에는 [실제 카탈로그에서도 앱이 빠졌다](https://github.com/kirodotdev/KiroCrewApps/pull/58#issuecomment-7712729951).

## 테스트 665개가 확인해 주지 않는 것

665개는 카탈로그 저장소의 테스트였다. 그 숫자를 보고 내가 별도로 컴파일해서 넣은 실행 파일이 어떤 소스에서 어떤 명령으로 만들어졌는지 알 수는 없다. 리뷰어는 이미 첫 리뷰에 그 파일을 검사하지 않았다고 적어 두었다.

문제가 된 파일은 Swift로 만든 작은 프로그램이다. 여기서는 편의상 헬퍼라고 부르겠다. macOS의 EventKit을 통해 Apple 캘린더를 읽거나 일정을 저장하는 일을 맡는다. Crew 채팅에서 등록한 일정은 Crew Calendar 안에만 남고, Apple 캘린더에 저장하려면 Mac에서 별도로 확인을 거친다.

[재등록을 위해 받은 질문](https://github.com/kirodotdev/KiroCrewApps/pull/58#issuecomment-7712471226)은 두 가지였다.

- 설치할 때 사용자 Mac에서 소스를 컴파일할 수 있는가?
- 미리 빌드한 파일을 꼭 넣어야 한다면 어떤 소스와 도구로 빌드했는지, 서명과 공증은 어떻게 했는지 설명할 수 있는가?

나는 첫 번째 방법을 택했다. 여기서 한 가지를 더 결정해야 했다. **Apple 캘린더를 쓸 생각도 없는 사람에게 Swift 개발 도구부터 설치하라고 해야 할까?**

## Swift가 없으면 어디까지 건너뛸까

v0.1.3에서 미리 빌드한 실행 파일을 뺐다. [릴리스의 native 디렉터리](https://github.com/shblue21/kiro-calendar/tree/v0.1.3/native)에는 Swift 소스와 `Info.plist`, 빌드 스크립트를 넣었다. [app.json](https://github.com/shblue21/kiro-calendar/blob/v0.1.3/app.json)에서 설치할 때 실행할 명령은 한 줄이다.

```json
"onInstall": "/bin/bash native/build.sh"
```

[빌드 스크립트](https://github.com/shblue21/kiro-calendar/blob/v0.1.3/native/build.sh)에서 이 결정을 가장 잘 보여 주는 부분은 맨 위의 두 함수다.

```bash
fail() { echo "Crew Calendar: $*" >&2; exit 1; }
skip() { echo "Crew Calendar: $*. Skipping the Apple Calendar build."; exit 0; }
```

`skip`은 메시지를 남기고 **종료 코드 0**으로 끝난다. macOS 버전이 14 미만이거나 Swift 컴파일러나 필요한 SDK를 찾지 못하면 `skip`을 호출한다. Apple 캘린더 연동만 건너뛰고, Crew 안에서 일정을 등록하거나 초안을 저장하는 기능은 그대로 쓸 수 있다.

그렇다고 빌드 도중 생긴 오류까지 전부 성공으로 처리하지는 않았다. 예를 들어 교체하려는 위치에 이미 다른 앱의 번들이 있으면 `fail`로 중단한다. 컴파일과 서명 검증도 통과해야 한다. 업데이트할 때는 임시 디렉터리에서 새 파일을 만들고 검증을 마친 뒤에야 기존 파일을 교체한다.

Linux에서는 스크립트 첫머리에서 운영체제를 확인하고 바로 `exit 0`으로 끝낸다. 헬퍼 빌드를 건너뛰고 앱 설치는 계속된다.

Windows는 사정이 달랐다. 당시 네이티브 Windows 환경에서는 Crew가 이 설치 훅을 지원하지 않았다. 그래서 v0.1.2까지 지원 목록에 있던 Windows를 빼고 v0.1.3부터는 macOS와 Linux만 명시했다.

## 두 번째 PR에서는 설치 훅이 실제로 실행되는지 봤다

재등록을 준비하면서 공개한 태그를 HTTPS로 새로 받아 패키지에 들어간 파일부터 확인했다. Apple Silicon Mac에서 Kiro Crew Nightly 프로필을 따로 만들어 카탈로그를 통한 설치를 시험했다. 설치 훅이 실행되고, 그 자리에서 만들어진 헬퍼가 `codesign --verify --strict`를 통과하는 것까지 확인했다.

이 결과와 [빌드·서명 문서](https://github.com/shblue21/kiro-calendar/blob/b2b43f044dc11018df6df0cc17a4fecd742eb172/MACOS_HELPER.md)를 [재등록 PR #162](https://github.com/kirodotdev/KiroCrewApps/pull/162)에 같이 적었다. 12월 16일 오후 6시 50분에 열었고 7시 8분에 머지됐다. 두 번째는 19분이 채 걸리지 않았다.

며칠 뒤에는 일정이 많은 주를 넘길 때의 속도와 이벤트 편집, Apple 캘린더 저장 상태 표시를 손봐서 v0.1.4를 냈다. [내가 카탈로그에 올린 세 번째 PR](https://github.com/kirodotdev/KiroCrewApps/pull/171/files)의 변경은 정말 한 줄이었다.

```diff
-        "ref": "v0.1.3"
+        "ref": "v0.1.4"
```

Mac에 설치한 Kiro Crew 0.16.1에서 Crew Calendar의 로컬 빌드로 신규 설치와 업데이트를 모두 테스트했다. v0.1.3에서 v0.1.4로 올린 뒤에도 기존 일정과 초안, 설정이 그대로 남아 있었다. [테스트 결과를 적은 PR](https://github.com/kirodotdev/KiroCrewApps/pull/171)은 12월 21일에 머지됐다.

처음 PR을 열 때의 나에게 하나만 권할 수 있다면, 작업하던 폴더는 잠시 닫아 두고 카탈로그의 `source.ref`에 적은 태그를 빈 디렉터리에 받아 보라는 거다. 내 Mac에서는 그 실행 파일을 언제, 어떻게 만들었는지 내가 안다. 처음 내려받는 사람에게는 그저 실행 파일 하나가 보인다.

---

[Crew Calendar 소스](https://github.com/shblue21/kiro-calendar) · [설치와 사용 방법](https://github.com/shblue21/kiro-calendar/blob/main/USER_GUIDE.md) · [공식 카탈로그 등록 이력 #58](https://github.com/kirodotdev/KiroCrewApps/pull/58) → [#156](https://github.com/kirodotdev/KiroCrewApps/pull/156) → [#162](https://github.com/kirodotdev/KiroCrewApps/pull/162) → [#171](https://github.com/kirodotdev/KiroCrewApps/pull/171)
