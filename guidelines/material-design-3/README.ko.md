# Material Design 3 UI 디자인 가이드라인

[English](README.md) | [日本語](README.ja.md) | [한국어](README.ko.md) · [Repository](../../README.md)

## 디자인 방향

UI를 구현할 때 Google의 Material Design 3(M3)를 기본 디자인 언어로 삼는다. 카드나 둥근 모서리를 사용하는 데 그치지 않고, **Google 앱처럼 명확한 정보 계층, 조화로운 톤의 표면, 화면 크기에 맞는 레이아웃, 조작에 반응하는 UI**를 실제 화면에 반영한다.

- 제품의 브랜드, 용도, 비즈니스 요구사항을 유지하면서 색상 역할, 타이포그래피, 형태, 상호작용 상태를 일관되게 적용한다.
- M3를 선택한 화면에는 Apple의 Liquid Glass 스타일을 혼용하지 않는다. 투명한 유리 효과나 큰 그림자보다 표면의 색과 형태로 계층을 표현한다.
- 관리 도구에서는 가독성과 정보 밀도를, 일반 사용자용 화면에서는 여백과 강조를 우선한다. Material 3 Expressive의 강한 형태와 모션은 중요한 순간에 적절히 사용한다.
- 기존 디자인 시스템과 컴포넌트를 활용한다. 특정 UI 라이브러리를 반드시 도입할 필요는 없다.

## 1. 레이아웃과 적응형 디자인

페이지를 문맥과 조작을 위한 App bar, 주요 화면 이동을 위한 Navigation, 콘텐츠를 위한 Pane으로 구성한다. 기기 이름이 아니라 사용 가능한 창의 너비와 높이를 기준으로 레이아웃을 선택한다.

### Canonical layouts

콘텐츠와 조작의 관계에 맞춰 다음 세 가지 패턴을 선택한다.

| 레이아웃 | 적합한 용도 | 좁은 화면 | 넓은 화면 |
| --- | --- | --- | --- |
| Feed | 상품, 글, 작품 등을 둘러보고 비교 | 한 열 또는 적절한 그리드 | 콘텐츠에 맞게 열 수를 늘림 |
| List-detail | 메일, 주문, 과제 등의 목록에서 항목을 선택해 상세 확인 | 목록과 상세를 각각 표시 | 목록과 선택한 상세를 나란히 표시 |
| Supporting pane | 편집, 지도, 분석 등 주요 화면에 보조 정보나 도구가 필요 | 보조 영역을 접고 시트나 전환으로 열기 | 주요 영역을 넓게 확보하고 보조 영역을 옆에 배치 |

- 상세 콘텐츠는 자체로 의미가 있지만 보조 콘텐츠는 주 영역의 작업을 돕는다. 이 차이를 기준으로 패턴을 선택한다.
- 좁은 화면에 PC용 2열 화면을 억지로 축소하지 않고, 넓은 화면이라고 불필요한 분할을 추가하지 않는다.
- 선택한 항목, 스크롤 위치, 입력 중인 내용을 가능한 한 유지한다. 상세에서 돌아갈 때 기존 목록 상태를 복원한다.
- 일시적인 작업에는 시트나 다이얼로그를 사용할 수 있지만 모달을 여러 겹 쌓지 않는다.

### 브레이크포인트와 내비게이션

M3의 Window size class를 참고한 웹용 초기값이다. CSS px는 Android의 dp와 물리적 크기가 동일하지 않다.

| 너비 | 기본 구성 |
| --- | --- |
| Compact: 600px 미만 | 하나의 Pane. 주요 목적지가 소수라면 하단 Navigation bar, 그 외에는 메뉴 |
| Medium: 600~839px | Navigation rail을 고려. 가독성 있는 너비를 확보하고 필요할 때만 여러 Pane 사용 |
| Expanded: 840~1199px | Rail 또는 사이드 메뉴. 필요에 따라 2개 Pane |
| Large: 1200~1599px / Extra-large: 1600px 이상 | 넓은 Rail이나 Drawer, 여러 Pane, 콘텐츠 최대 너비 활용 |

- 창 너비가 변해도 주요 내비게이션의 의미, 순서, 선택 상태를 유지한다. 탭은 한 페이지 내의 관련 화면을 구분하는 데 사용하고 주요 내비게이션과 혼동하지 않는다.
- 선택 상태는 톤이 있는 배경, 아이콘 채우기, 글자 등을 조합해 표시한다. 고정 내비게이션이 콘텐츠나 키보드 포커스를 가리지 않도록 한다.
- 4px 또는 8px 단위를 기본으로 하며, 외부 여백 16~24px, 넓은 화면 24~32px, Pane 사이 16~24px에서 조정한다. 사용 가능한 높이, 글자 확대, 긴 일본어와 한국어에도 대응한다.
- 웹 Feed에서는 카드의 적절한 최소 너비를 확보하고 열 수를 변경한다. 단순히 공간을 채우기 위한 늘리기나 불필요한 가로 스크롤을 피한다.

## 2. 색상과 디자인 토큰

비슷한 톤으로 표면을 구성하고 조작의 중요도에 따라 강조색을 사용한다. 모든 요소에 브랜드 색상을 사용하지 않는다.

| 색상 역할 | 용도 |
| --- | --- |
| Primary / On Primary | 가장 중요한 조작 및 그 위의 글자와 아이콘 |
| Secondary / Tertiary | 보조 선택, 구분, 제한적인 강조 |
| Primary Container 등 / 대응하는 On 색상 | 부드럽게 강조하는 표면과 그 위의 글자·아이콘 |
| Surface / On Surface | 배경과 일반 글자 |
| Surface Container (Low~Highest 등) | 내비게이션, 카드 등의 표면 구분 |
| Outline / Outline Variant | 조작 요소의 경계 또는 은은한 구분선 |
| Error / On Error 등 | 입력 오류와 비정상 상태 |

- 채우기 색과 전경 색을 역할에 맞게 조합한다. 라이트·다크 모드에서도 토큰의 의미는 유지하고 값만 조정한다.
- 브랜드 기준색에서 조화로운 톤을 구성한다. 지원 환경에서는 Dynamic Color를 선택할 수 있으나 고정 테마를 제공하고 브랜드 및 의미 색상을 유지한다. Google의 브랜드 팔레트를 그대로 복제할 필요는 없다.
- `--color-primary`, `--color-on-primary`, `--color-surface`처럼 의미 있는 토큰을 공유하고 개별 컴포넌트에 색상 값을 반복해서 직접 지정하지 않는다.

## 3. 타이포그래피와 아이콘

**Roboto 또는 Roboto Flex를 기본으로 하되 브랜드 글꼴과 각 언어에 맞는 글꼴을 조합한다.** 웹에서는 다음 글꼴 스택을 예시로 사용한다. 글꼴 라이선스를 확인하고 대체 글꼴을 제공한다.

```css
font-family: Roboto, "Noto Sans KR", "Noto Sans JP", system-ui, sans-serif;
```

- Display, Headline, Title, Body, Label을 글의 역할에 따라 구분한다. 모든 제목을 크게 굵게 만들지 말고 크기와 굵기로 계층을 나타낸다.
- 웹용 초기 크기는 Display 36~48px, Headline 24~32px, Title 18~22px, Body 14~16px, Label 12~14px를 권장한다. 상대 단위도 활용하고 본문 행간은 약 1.5에서 조정한다.
- 수치 비교에는 너비가 일정한 숫자, 코드와 로그에는 고정폭 글꼴을 활용한다. 라벨은 짧고 자연스럽고 구체적으로 작성한다.
- Material Symbols 등 의미가 분명한 아이콘을 선택하고 굵기, 크기, 스타일을 맞춘다. 24px 정도에서 시작해 선택 상태는 채우기 등으로 구분한다. 아이콘의 시각적 크기와 조작 영역을 별도로 설계한다.

## 4. Shape와 Elevation

- 역할에 따라 소수의 형태 토큰을 사용한다. 웹용 초기값은 입력 필드 4~8px, 카드 12~16px, 시트와 다이얼로그 24~28px, 일반적인 캡슐형 버튼에는 충분한 둥근 모서리를 적용한다. 모든 요소를 캡슐형으로 만들지 않는다.
- 기본 표면은 불투명한 중립 계열 Surface 색상으로 구성한다. 인접 표면에 작은 톤 차이를 주어 앞뒤 관계를 표현한다.
- 그림자는 플로팅 조작, 메뉴, 의미 있는 겹침에 한정한다. Elevated, Filled, Outlined 카드를 구분해 사용하고 테두리나 그림자만을 위해 카드를 중첩하지 않는다.
- 모달 다이얼로그 뒤에는 Scrim을 적용해 주의를 집중시킨다. 강한 그라데이션, 진한 그림자, 인위적인 입체 효과를 정보 계층의 대신으로 사용하지 않는다.

## 5. 컴포넌트 설계

- 주요 조작에는 Filled button, 보조에는 용도에 맞게 Tonal / Outlined / Text button을 사용한다. FAB(Floating Action Button)는 명확하고 자주 사용하는 주요 조작이 있을 때만 사용한다.
- 버튼과 필드의 높이, 라벨과 입력란 사이 간격, 행 정렬을 맞춘다. 입력 라벨을 계속 식별할 수 있게 하고 placeholder로 대체하지 않는다. 입력 오류는 해당 필드 근처에 이유와 수정 방법을 표시한다.
- 비교할 목록 요소는 동일한 위치에 정렬한다. 행이 상세 화면으로 연결된다면 행 전체를 조작 가능하게 한다. Checkbox, Radio, Switch는 의미에 맞게 사용한다.
- Chip은 필터나 선택 조건 표시 등 실제 용도가 있는 경우에만 사용한다. 배지는 대응이 필요한 수치나 상태를 우선하고 무분별하게 늘리지 않는다.
- 일시적인 결과는 Snackbar로 알린다. 중요한 실패나 필수 확인 항목은 사라지는 알림에만 의존하지 않는다. 위험한 작업의 확인에는 Dialog를 사용하고 긴 편집은 전용 화면을 우선한다.
- 처리 과정에 맞는 Progress indicator나 Skeleton을 사용하며 최종 콘텐츠와 동일한 영역을 확보한다. 빈 화면과 오류 상태에는 다음에 할 수 있는 조작을 알린다.

## 6. 모션과 상호작용 상태

- Hover, Focus, Pressed, Selected, Disabled 상태를 구분한다. Material의 얇은 상태 색상 레이어나 절제된 Ripple로 반응을 나타낸다. 키보드 포커스는 별도로 명확하게 표시한다.
- 메뉴와 시트는 등장 위치와 일치하는 방향으로 열린다. 탭은 짧게 좌우로 전환하고 목록과 상세 사이에는 관련성이 드러나는 전환을 사용한다.
- 업무용 화면은 짧고 기능적인 Standard 계열 모션을 기본으로 하고, Expressive한 탄성이나 형태 변화는 중요한 상호작용에 한정한다. 웹용 초기값은 상태 변화 120~180ms, 메뉴 200~280ms, 화면 전환 250~350ms 정도로 한다. 애니메이션이 끝날 때까지 다음 조작을 기다리게 하지 않는다.
- `prefers-reduced-motion`을 존중하고 이동 및 형태 변화를 줄여도 콘텐츠와 기능을 유지한다. 계속 움직이는 장식은 피하고 필요한 경우 중지할 수단을 제공한다.

## 7. 접근성

- 웹은 WCAG 2.2 AA를 목표로 한다. 일반 텍스트 최소 4.5:1, 큰 텍스트 3:1, 필요한 비텍스트 UI 경계 및 상태 표시 3:1 등 실제 색상 조합의 대비를 확인한다.
- 터치 영역은 약 48×48 CSS px를 초기 목표로 한다. 정보 밀도가 높은 화면에서도 조작 요소를 구분할 수 있게 충분한 간격을 확보한다.
- 색상만으로 상태를 전달하지 않는다. 적절한 HTML 요소, 라벨, 선택 상태, 포커스 순서, 다이얼로그 포커스 관리를 통해 키보드와 보조 기술 사용을 지원한다.
- 글자 확대, 화면 확대, 가로 방향, 좁은 화면에서도 기능을 유지한다. 드래그나 제스처에만 의존하지 않는다.

## 참고 자료

> **AI 에이전트를 위한 참고 자료 정책**
> 이 문서를 기본 설계 지침으로 사용한다. 원칙적으로 아래 링크를 읽을 필요는 없다. 구현에 필요한 정보가 부족하거나 최신 공식 사양을 확인해야 하는 경우에만 관련 자료의 필요한 부분을 참조한다. 모든 링크를 한꺼번에 가져오거나 관련 페이지 전체를 탐색하지 않는다.

- [Material Design 3 — Canonical layout examples](https://m3.material.io/foundations/layout/canonical-examples/overview)
- [Material Design 3 — Scaffold](https://m3.material.io/m3/pages/scaffold)
- [Android Developers — Canonical layouts](https://developer.android.com/develop/adaptive-apps/guides/canonical-layouts)
- [Android Developers — Window size classes](https://developer.android.com/develop/adaptive-apps/guides/use-window-size-classes)
- [Android Developers — Adaptive navigation](https://developer.android.com/develop/adaptive-apps/guides/build-adaptive-navigation)
- [Material Design 3 — Grids & spacing](https://m3.material.io/foundations/layout/grids-spacing/density)
- [Material Design 3 — Color roles](https://m3.material.io/styles/color/the-color-system/)
- [Material Design 3 — Design tokens](https://m3.material.io/m3/pages/design-tokens)
- [Material Design 3 — Typography](https://m3.material.io/styles/typography/overview)
- [Material Design 3 — Fonts](https://m3.material.io/styles/typography/fonts)
- [Material Design 3 — Shape](https://m3.material.io/styles/shape/overview-principles)
- [Material Design 3 — Elevation](https://m3.material.io/styles/elevation/applying-elevation)
- [Material Design 3 — Components](https://m3.material.io/components/)
- [Material Design 3 — States](https://m3.material.io/m3/pages/interaction-states)
- [Material Design 3 — Motion](https://m3.material.io/styles/motion)
- [Material Design 3 — Transitions](https://m3.material.io/styles/motion/transitions)
- [Google Fonts — Material Symbols](https://developers.google.com/fonts/docs/material_symbols)
- [Material Design 3 — Accessibility](https://m3.material.io/foundations/designing/structure)
- [W3C — WCAG 2.2](https://www.w3.org/TR/WCAG22/)

이 문서는 Google의 Material Design 3를 웹 앱에 맞게 해석한 독자적인 디자인 지침이다. 수치, CSS, 적용 예시는 이 문서의 초기값이며 Google의 공식 지정값이 아니다. Google의 공식 지침이나 공인을 의미하지 않는다.
