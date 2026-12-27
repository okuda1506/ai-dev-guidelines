# ai-dev-guidelines

[English](README.md) | [日本語](README.ja.md) | [한국어](README.ko.md)

AI를 활용한 소프트웨어 개발에서 반복적으로 사용하는 디자인 철학과 구현 원칙을 정리한 가이드라인 모음이다.

프로젝트나 AI 도구가 바뀌어도 동일한 디자인 방향을 적용할 수 있도록 Markdown으로 관리한다. 매번 같은 지시를 입력하는 번거로움을 줄이고 구현 품질과 일관성을 유지하는 것이 목적이다.

이 저장소는 우선 개인 개발에 사용하기 위해 만들었다. 현재는 Codex를 사용하고 있어 설명이나 예시에 Codex가 등장할 수 있다. Claude Code 등 다른 AI 에이전트를 사용하는 경우에는 사용 중인 에이전트의 이름과 사양에 맞춰 적절히 바꿔 적용하면 된다.

## 가이드라인

| 파일 | 내용 |
| --- | --- |
| [Apple UI 디자인 가이드라인](guidelines/apple-ui-design/README.ko.md) | Apple Human Interface Guidelines를 참고한 독자적인 UI 디자인 지침. Liquid Glass 스타일의 질감, 타이포그래피, 레이아웃, 모션 등을 다룬다. |
| [Material Design 3 UI 디자인 가이드라인](guidelines/material-design-3/README.ko.md) | Google의 Material Design 3를 참고한 독자적인 설계 지침. 적응형 레이아웃, 색상, 글꼴, 컴포넌트, 상호작용 등을 다룬다. |
| [AI 티가 나는 UI를 줄이기 위한 디자인 가이드라인](guidelines/anti-ai-ui-design/README.ko.md) | AI 생성 UI에서 자주 보이는 과도한 장식과 불필요한 문구, 조작성 문제를 방지하기 위한 10가지 원칙. |

## 사용 방법

구현 내용에 맞는 가이드라인을 선택해 AI에 읽히고 작업을 요청한다. 이 저장소를 클론하여 로컬 파일을 지정하거나 AI가 접근할 수 있다면 GitHub의 파일 링크를 지정하면 된다.

목표로 하는 디자인에 맞게 Apple 또는 Material Design 3 가이드라인을 선택한다. AI 티가 나는 UI를 줄이기 위한 가이드라인은 어느 쪽과도 함께 사용할 수 있다. 서로 충돌하는 디자인 언어는 원칙적으로 혼용하지 않는다.

### 프롬프트 예시

```text
아래 가이드라인을 읽고 내용에 따라 UI를 구현해 주세요.

- guidelines/apple-ui-design/README.ko.md
- guidelines/anti-ai-ui-design/README.ko.md

기존 비즈니스 요구사항과 프로젝트 고유의 설계 방침을 유지해 주세요.
참고 자료는 필요한 경우에만 관련 부분을 확인해 주세요.
```

반복적으로 이용하는 경우에는 프로젝트의 `AGENTS.md` 또는 이에 해당하는 파일에 참조 경로와 적용 조건을 적어 두는 방법도 있다. AI가 대상 파일을 읽을 수 있도록 설정한다.

### Skills로 활용하기

Codex나 Claude Code처럼 Skills를 지원하는 AI 도구에서 반복 이용할 때는 가이드라인을 Skill로 만드는 방법도 있다.

`SKILL.md`에 목적, 적용 조건, 실행 절차를 작성하고 필요한 가이드라인을 참조 자료로 연결한다. UI 구현이나 디자인 리뷰 등 작업에 맞는 Skill을 호출하면 매번 같은 지시를 입력하는 수고를 줄일 수 있다. 상세 자료를 필요한 경우에만 읽게 구성하면 컨텍스트 사용량도 줄이기 쉽다.

## 라이선스

이 저장소의 독자적인 문서는 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ko)으로 제공한다. 출처를 명시하고 라이선스 조건을 준수하여 이용 및 수정할 수 있다. 자세한 내용은 [LICENSE](LICENSE)를 참고한다.

외부 참고 자료, 상표, 제3자 소재에는 각각의 권리와 이용 조건이 적용된다. 이 저장소는 Apple과 Google의 공식 가이드라인이 아니며 두 회사와의 제휴나 공인을 의미하지 않는다.
