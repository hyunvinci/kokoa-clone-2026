# Kokoa Clone 2026 Update

HTML & CSS got so much fun!

노마드코더(Nomad Coders)의 **[코코아톡 클론코딩](https://nomadcoders.co/kokoa-clone)** 강의를 들으며 순수 **HTML5 + CSS3**로 만든 카카오톡 스타일 메신저 UI입니다.

## 📚 강의 소개

| | |
| --- | --- |
| 강의명 | 코코아톡 클론코딩 |
| 강사 | 니꼬 (Nicolas), 노마드코더 |
| 난이도 | 초급 |
| 분량 | 13시간 이상, 동영상 95개 |
| 기술 스택 | HTML, CSS, Flexbox, Animations, Git & GitHub |

### 커리큘럼

1. **Introduction**: 웹사이트를 이루는 것, HTML·CSS·JavaScript란 무엇인가
2. **Learning HTML**: 태그, 속성, 시맨틱·논시맨틱 태그, ID와 Class
3. **Learning CSS**: 선택자, 박스 모델, inline / block / inline-block
4. **Advanced CSS**: position, Flexbox, 가상 선택자(pseudo selector), transition, animation, 미디어 쿼리
5. **Git and GitHub**: 버전 관리와 GitHub 저장소에 올리기
6. **Cloning Time**: 앱의 각 화면 만들기
7. **Publishing Our Website**: GitHub Pages로 배포하기

## 🗂 프로젝트 구조

```
kokoa-clone-2026/
├── index.html          # 로그인(웰컴) 화면
├── friends.html        # 친구 목록
├── chats.html          # 채팅 목록
├── find.html           # 찾기(검색) 화면
├── more.html           # 더보기 화면
├── settings.html       # 설정 화면
├── css/
│   ├── styles.css      # 진입점: 아래 파일을 모두 import
│   ├── reset.css       # CSS 리셋
│   ├── variables.css   # CSS 변수 (색상, 간격, 테두리)
│   ├── components/     # 여러 화면에서 재사용하는 UI 조각
│   │   ├── status-bar.css
│   │   ├── nav-bar.css
│   │   ├── screen-header.css
│   │   ├── alt-screen-header.css
│   │   ├── user-component.css
│   │   ├── badge.css
│   │   └── icon-row.css
│   └── screens/        # 한 화면에서만 쓰는 스타일
│       ├── login.css
│       ├── friends.css
│       ├── find.css
│       ├── more.css
│       └── settings.css
└── screenshots/        # 클론할 화면의 참고 스크린샷
```

## 🎨 CSS 구조

- **진입 파일 하나**: 모든 HTML 페이지는 `css/styles.css` 하나만 연결하고, 이 파일이 리셋·변수·컴포넌트·화면별 CSS를 `@import`합니다.
- **컴포넌트와 화면 분리**: 여러 페이지에서 공유하는 스타일은 `components/`에, 한 페이지 전용 스타일은 `screens/`에 둡니다.
- **BEM 스타일 클래스명**: `block__element` 형식, 예) `.status-bar__column`, `.nav__link`, `.welcome-header__title`
- **CSS 변수** (`variables.css`):
  - `--yellow: #fae100` (카카오 노란색)
  - `--horizontal-space: 25px` (화면 좌우 여백)
  - `--main-border: 1px solid rgba(0,0,0,0.3)`
- **폰트**: Google Fonts의 *Open Sans* (본문), *MuseoModerno*
- **아이콘**: [Font Awesome](https://fontawesome.com/) (`fas`, `far`, `fa-solid` 클래스)

## 🧠 연습한 핵심 개념

- 시맨틱 HTML (`header`, `main`, `nav`, `form` 등)
- 박스 모델: `margin`, `padding`, `border`
- 디스플레이 타입: `block`, `inline`, `inline-block`
- Flexbox 레이아웃 (`display: flex`, `justify-content`, `align-items`)
- 포지셔닝 (`relative`, `absolute`, `fixed`)
- 가상 선택자 (`:hover`, `:first-child`, `:last-child` 등)
- Transition, Transform, `@keyframes` 애니메이션
- 미디어 쿼리
- Git & GitHub 작업 흐름

## 🚀 로컬에서 실행하기

빌드 과정은 없습니다. 브라우저에서 `index.html`을 열거나 폴더를 서버로 띄우면 됩니다.

```bash
npx serve .
# 또는
python3 -m http.server
```

## 🔗 링크

- 강의: https://nomadcoders.co/kokoa-clone
