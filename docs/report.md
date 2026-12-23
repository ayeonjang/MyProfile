# MyProfile 개인 포트폴리오 개발 과정 보고서

> **프로젝트 저장소:** [ayeonjang/MyProfile](https://github.com/ayeonjang/MyProfile)  
> **배포 사이트:** [https://ayeonjang.github.io/MyProfile/](https://ayeonjang.github.io/MyProfile/)  
> **개발 형태:** 정적 개인 포트폴리오 웹사이트  
> **주요 기술:** Hugo, Hugo Narrow Theme, Markdown, YAML, GitHub Pages, GitHub Actions

---

## 1. 프로젝트 개요

MyProfile은 학습 과정과 프로젝트 경험, 기술적 관심 분야를 정리하고 외부에 소개하기 위해 제작한 개인 포트폴리오 웹사이트이다. 단순한 자기소개 페이지에 그치지 않고, 학습 기록과 프로젝트 결과물을 지속적으로 추가할 수 있도록 콘텐츠 중심의 구조로 구성하였다.

웹사이트의 주요 목적은 다음과 같다.

- 개인 소개와 학업 및 관심 분야를 한곳에서 전달한다.
- 인공지능, Physical AI, Robotics 등 관심 분야의 학습 과정을 기록한다.
- 직접 수행한 프로젝트를 Featured Projects 영역에서 소개한다.
- 게시글, 카테고리, 태그, 타임라인 등을 통해 콘텐츠를 체계적으로 관리한다.
- GitHub 저장소를 통해 소스 코드를 관리하고 GitHub Pages로 웹사이트를 공개한다.

## 2. 개발 환경 및 기술 스택

| 구분 | 사용 기술 | 활용 목적 |
|---|---|---|
| 정적 사이트 생성기 | Hugo | Markdown 콘텐츠를 HTML 웹사이트로 생성 |
| 웹사이트 테마 | Hugo Narrow | 반응형 레이아웃과 페이지 디자인 구성 |
| 콘텐츠 작성 | Markdown | 소개, 게시글, 프로젝트 설명 작성 |
| 사이트 설정 | YAML | 사이트 정보, 메뉴, 화면 구성 설정 |
| 버전 관리 | Git / GitHub | 소스 코드 변경 이력 관리 |
| 배포 | GitHub Pages | 정적 웹사이트 공개 |
| 자동화 | GitHub Actions | 코드 변경 시 빌드 및 배포 자동화 |

Hugo는 콘텐츠 파일을 정적 웹페이지로 생성하는 도구이며, Hugo Narrow는 웹사이트의 레이아웃과 시각적 구성에 사용하였다. 실제 사이트의 콘텐츠와 설정은 테마 코드와 분리된 `site/` 디렉터리에 배치하였다.

## 3. 기획 및 정보 구조 설계

### 3.1 포트폴리오 구성

방문자가 개인 정보와 프로젝트 경험을 쉽게 확인할 수 있도록 다음과 같이 콘텐츠를 구분하였다.

| 영역 | 주요 내용 |
|---|---|
| Home | 이름, 소속, 간단한 소개, 관심 분야 |
| Recent Posts | 최근 작성한 학습 및 기술 게시글 |
| Featured Projects | 대표 프로젝트 소개 |
| Posts | 전체 게시글 |
| Archives | 날짜별 게시글 탐색 |
| Categories / Tags / Series | 주제 및 학습 시리즈별 콘텐츠 분류 |
| Timeline | 학업 및 활동 이력 |
| About | 자기소개, 관심 분야, 학습 목표 |
| Resume | 이력 및 역량 정보 |

홈 화면은 방문자가 사이트의 핵심 정보를 빠르게 파악할 수 있도록 작성자 소개, 최근 게시글, 대표 프로젝트 순서로 구성하였다. 이 순서는 사이트 설정의 `home.contentOrder`에서 관리한다.

### 3.2 관심 분야 반영

About 페이지에는 컴퓨터인공지능학부에서의 학습 배경과 Physical AI 및 Robotics에 대한 관심을 정리하였다. 특히 인공지능이 실제 물리적 환경을 인식하고 판단하며 행동으로 연결되는 분야에 관심이 있다는 점을 중심으로 소개하였다.

또한 Artificial Intelligence, Programming, Robotics, Physical AI를 학습 목표로 구분하여 현재의 관심 분야와 앞으로 발전시키고자 하는 역량을 전달하도록 구성하였다.

## 4. 실제 구현 과정

### 4.1 Hugo 프로젝트 구조 파악

먼저 Hugo 사이트의 콘텐츠, 설정, 테마 파일이 어떤 역할을 하는지 구분하였다. 사이트의 주요 콘텐츠는 `site/content/`에, 설정은 `site/config/_default/`에 저장한다.

주요 디렉터리 구조는 다음과 같다.

```text
MyProfile/
├── .github/
│   └── workflows/
│       └── hugo-pages.yml
├── site/
│   ├── config/
│   │   └── _default/
│   │       ├── hugo.yaml
│   │       ├── params.yaml
│   │       ├── menus.yaml
│   │       └── languages.yaml
│   ├── content/
│   │   ├── _index.md
│   │   ├── about/
│   │   ├── posts/
│   │   ├── projects/
│   │   ├── timeline/
│   │   ├── archives/
│   │   ├── categories/
│   │   ├── tags/
│   │   └── series/
│   └── pages.json
├── themes/
└── README.md
```

이 구조를 통해 사이트의 콘텐츠를 수정할 때 테마의 공통 레이아웃을 불필요하게 변경하지 않고, 해당 콘텐츠 파일과 설정 파일을 중심으로 관리할 수 있도록 하였다.

### 4.2 메인 화면 및 프로필 구성

메인 페이지의 콘텐츠 파일인 `site/content/_index.md`에 이름, 소속, 소개 문구, 프로필 이미지 경로, GitHub 및 이메일 정보를 작성하였다.

프로필 정보는 콘텐츠의 Front Matter에 정의하고, 홈 화면의 작성자 소개 영역에서 활용하도록 구성하였다.

메인 화면에 표시되는 주요 섹션의 순서는 `site/config/_default/params.yaml`의 `home.contentOrder`에서 지정한다.

```yaml
home:
  recentPostsCount: 3
  contentOrder:
    - author-section
    - recent-posts
    - featured-projects
```

이 설정으로 홈 화면에서 프로필 소개, 최근 게시글, 대표 프로젝트가 차례대로 나타나도록 구성하였다. 최근 게시글 표시 개수도 같은 설정에서 관리한다.

### 4.3 About 페이지 작성

`site/content/about/_index.md`에 자기소개와 관심 분야, 학습 목표를 작성하였다.

내용은 다음과 같은 주제로 나누었다.

- 전북대학교 컴퓨터인공지능학부 재학 및 학습 배경
- Physical AI & Robotics에 대한 관심
- 인공지능 및 프로그래밍 학습 목표
- 로봇의 환경 인식, 제어, 자율 행동에 대한 관심
- 연락처 및 GitHub 링크

소개 내용을 별도의 페이지로 분리하여 메인 화면을 간결하게 유지하면서도, 방문자가 필요할 때 상세한 정보를 확인할 수 있도록 하였다.

### 4.4 게시글 및 학습 기록 관리

학습 기록은 `site/content/posts/` 아래에 Markdown 파일로 작성한다. 게시글마다 제목, 날짜, 설명, 태그 등의 메타데이터를 Front Matter에 작성하고 본문에 학습 내용을 정리한다.

또한 여러 게시글을 하나의 학습 흐름으로 묶을 수 있도록 Series를 활용하였다. 현재 저장소에는 Foundations, AI Vision, Robotics, Physical AI와 관련된 학습 계획 및 기록이 포함되어 있다.

Categories, Tags, Series를 이용하면 콘텐츠가 늘어나더라도 주제별로 찾아볼 수 있다.

### 4.5 Featured Projects 구성

프로젝트 소개는 `site/content/projects/` 아래에 프로젝트별 디렉터리를 만들고, 각 디렉터리에 `index.md`를 작성하는 방식으로 관리한다.

현재 저장소에서 확인되는 Nonogram CSP Solver의 Front Matter 예시는 다음과 같다.

```yaml
---
title: "Nonogram CSP Solver"
date: 2026-06-21T10:00:00+09:00
draft: false
slug: nonogram-csp-solver
description: "CSP modeling and search algorithm optimization for Nonogram puzzles"
summary: "A Python-based Nonogram solver implementing Backtracking, Revise, and AC-3 algorithms."
featured: true
tags:
  - Python
  - Artificial Intelligence
  - CSP
  - Backtracking
  - AC-3
  - PyQt
---
```

`featured: true` 속성을 이용해 대표 프로젝트로 표시할 프로젝트를 구분한다. 프로젝트 본문에는 개요, 담당 및 구현 내용, 실험 결과, 배운 점, 사용 기술 등을 Markdown으로 작성한다.

이 방식의 장점은 프로젝트를 추가할 때마다 별도의 페이지 레이아웃을 새로 만들 필요가 없다는 점이다. 프로젝트별 콘텐츠 파일을 추가하고 필요한 메타데이터를 작성하면 기존 프로젝트 목록 및 상세 페이지 구조를 재사용할 수 있다.

### 4.6 메뉴 및 사이트 설정

`site/config/_default/menus.yaml`에서 Posts, Archives, Categories, Tags, Series, Projects, Timeline, About, Resume 등의 메뉴를 정의하였다.

`site/config/_default/hugo.yaml`에서는 사이트 제목, 기본 언어, URL 경로, 페이지네이션, 분류 체계, Markdown 렌더링 및 출력 형식을 설정한다.

이처럼 메뉴와 콘텐츠, 공통 사이트 설정을 분리하여 관리함으로써 메뉴 순서나 사이트 동작을 변경할 때 관련 설정을 쉽게 찾을 수 있도록 하였다.

## 5. GitHub Pages 배포 구성

웹사이트는 GitHub 저장소를 기반으로 관리하며, GitHub Pages를 통해 공개한다. 저장소에는 `.github/workflows/hugo-pages.yml` 배포 워크플로가 포함되어 있다.

확인한 워크플로의 주요 과정은 다음과 같다.

1. `main` 브랜치에 변경 사항이 Push되거나 수동 실행이 요청되면 워크플로가 시작된다.
2. GitHub Actions 실행 환경에서 저장소 코드를 가져온다.
3. Python, Node.js, Go 및 Hugo 등의 빌드 환경을 준비한다.
4. 사이트 빌드에 필요한 의존성을 준비한다.
5. Hugo를 이용해 정적 사이트를 빌드한다.
6. 빌드 결과물을 GitHub Pages 아티팩트로 업로드한다.
7. 배포 작업에서 아티팩트를 GitHub Pages에 게시한다.

따라서 콘텐츠를 수정한 뒤 GitHub의 `main` 브랜치에 Push하면 자동 배포 흐름을 통해 웹사이트에 변경 사항을 반영할 수 있도록 구성되어 있다.

일반적인 변경 작업은 다음과 같은 Git 명령으로 진행한다.

```bash
git status
git add site/content/
git commit -m "Update portfolio content"
git push origin main
```

## 6. 프로젝트 확장: Robot Experiment Manager 추가

포트폴리오를 지속적으로 발전시키기 위해 직접 개발한 Robot Experiment Manager 프로젝트를 Featured Projects에 추가하는 작업을 진행하였다.

이 프로젝트는 로봇 실험의 정보를 관리하고 진행 상태 및 결과를 기록하기 위해 개발한 웹 애플리케이션이다. 별도의 프로젝트 저장소에서 관리하며, 개인 포트폴리오에서는 프로젝트의 개요와 사용 기술, 주요 구현 내용을 소개하는 방식으로 연결한다.

추가할 콘텐츠 파일은 다음 경로를 사용한다.

```text
site/content/projects/robot-experiment-manager/index.md
```

기존 Nonogram CSP Solver와 같은 프로젝트 콘텐츠 구조를 따르도록 하여 카드 디자인과 프로젝트 상세 페이지의 일관성을 유지한다. 프로젝트 설명에는 실제 구현한 기능과 기술만 기재하고, 구현하지 않은 기능을 완료된 것처럼 표현하지 않는 것을 원칙으로 한다.

프로젝트 저장소:
[https://github.com/ayeonjang/robot-experiment-manager](https://github.com/ayeonjang/robot-experiment-manager)

## 7. 개발 과정에서 고려한 사항

### 7.1 콘텐츠와 디자인의 분리

프로필, 게시글, 프로젝트 설명을 Markdown 콘텐츠로 관리하고, 공통 레이아웃과 디자인은 Hugo Narrow 테마에서 담당하도록 구분하였다. 이를 통해 콘텐츠를 추가하거나 수정할 때 디자인 코드를 반복해서 수정하는 일을 줄일 수 있다.

### 7.2 일관된 프로젝트 소개 방식

프로젝트별 콘텐츠를 동일한 디렉터리 및 Front Matter 구조로 관리한다. 프로젝트가 추가되더라도 기존 목록과 상세 페이지의 표현 방식을 유지할 수 있다.

### 7.3 유지보수와 확장성

게시글, 프로젝트, 타임라인, 소개 페이지를 서로 다른 콘텐츠 영역으로 관리한다. 새로운 학습 기록이나 프로젝트가 생겼을 때 해당 영역에 파일을 추가하는 방식으로 확장할 수 있다.

### 7.4 배포 자동화

GitHub Actions를 통해 빌드와 배포 과정을 자동화하여 콘텐츠 변경 후 수동으로 빌드 결과물을 업로드하는 작업을 줄였다.

## 8. 개발 결과 및 배운 점

MyProfile을 구성하면서 정적 사이트 생성기를 활용한 웹사이트의 구조와 콘텐츠 관리 방식을 이해할 수 있었다.

주요 학습 내용은 다음과 같다.

- Hugo의 콘텐츠 디렉터리와 Front Matter를 활용한 페이지 관리
- YAML 설정 파일을 통한 메뉴 및 홈 화면 구성
- Markdown 기반의 게시글 및 프로젝트 문서 작성
- 테마와 사이트 콘텐츠를 분리하는 구조의 이해
- Git을 이용한 변경 이력 관리
- GitHub Actions를 활용한 빌드 및 GitHub Pages 자동 배포
- 포트폴리오 콘텐츠를 지속적으로 추가할 수 있는 구조 설계

특히 개인 포트폴리오는 한 번 제작하고 끝나는 결과물이 아니라, 새로운 학습과 프로젝트 경험을 꾸준히 기록하면서 성장시키는 공간이라는 점을 배웠다.

앞으로는 Physical AI, Robotics, 인공지능 및 웹 개발 관련 학습과 프로젝트를 지속적으로 추가하고, 각 프로젝트의 구현 과정과 결과를 구체적으로 기록할 계획이다.

## 9. 향후 개선 계획

- 프로젝트별 구현 화면 및 결과 이미지 추가
- 프로젝트 상세 설명에 문제 정의, 설계, 구현, 결과 및 배운 점을 구체적으로 정리
- 학습 게시글과 프로젝트 간의 관련 링크 추가
- 기술 스택 및 프로젝트 분류 체계 개선
- 모바일 및 다양한 화면 크기에서 콘텐츠 가독성 점검
- 배포 후 링크, 이미지 경로, 페이지 표시 상태 확인

---

## 부록. 주요 저장소 및 참고 경로

- **개인 포트폴리오 저장소:** https://github.com/ayeonjang/MyProfile
- **개인 포트폴리오 웹사이트:** https://ayeonjang.github.io/MyProfile/
- **Robot Experiment Manager 저장소:** https://github.com/ayeonjang/robot-experiment-manager
- **홈 화면 콘텐츠:** `site/content/_index.md`
- **자기소개 콘텐츠:** `site/content/about/_index.md`
- **프로젝트 콘텐츠:** `site/content/projects/`
- **사이트 설정:** `site/config/_default/`
- **GitHub Pages 워크플로:** `.github/workflows/hugo-pages.yml`

> **작성 기준:** 이 보고서는 제공된 MyProfile 저장소 ZIP의 디렉터리 구조, 설정 파일, 콘텐츠 파일, Git 커밋 기록 및 GitHub Pages 워크플로를 바탕으로 작성하였다. 저장소에서 직접 확인되지 않는 세부 작업 순서나 테스트 결과는 완료 사실로 단정하지 않았다. 실제 배포 성공 여부와 최신 원격 저장소 상태는 별도로 확인해야 한다.
