# MyProfile – Personal Portfolio

개인 학습 과정과 프로젝트 경험, 기술적 관심 분야를 기록하고 소개하기 위한 정적 포트폴리오 웹사이트입니다.

**Website:** https://ayeonjang.github.io/MyProfile/
**Repository:** https://github.com/ayeonjang/MyProfile

---

## 1. Overview

MyProfile은 컴퓨터 인공지능 분야의 학습 과정과 프로젝트 경험을 체계적으로 정리하기 위해 제작한 개인 포트폴리오입니다.

단순한 자기소개 페이지를 넘어 인공지능, Physical AI, Robotics 등의 관심 분야와 학습 기록을 지속적으로 추가하고, 직접 개발한 프로젝트를 소개할 수 있도록 구성했습니다.

주요 목표는 다음과 같습니다.

- 개인 소개 및 학업·관심 분야 공유
- 학습 과정과 기술 게시글 기록
- 대표 프로젝트 및 구현 경험 소개
- 카테고리, 태그, 시리즈를 통한 콘텐츠 관리
- GitHub 기반 소스 코드 관리 및 자동 배포

## 2. Tech Stack

| Technology | Purpose |
|---|---|
| Hugo | Static Site Generator |
| Hugo Narrow | Website Theme |
| Markdown | Content Management |
| YAML | Site Configuration |
| Git / GitHub | Version Control |
| GitHub Pages | Website Hosting |
| GitHub Actions | Build & Deployment Automation |

## 3. Main Features

### Home
- 프로필 및 간단한 자기소개
- 최근 게시글 표시
- Featured Projects 소개

### About
- 학업 및 관심 분야 소개
- Artificial Intelligence, Physical AI, Robotics 관련 학습 목표

### Posts
- 기술 및 학습 기록 작성
- Markdown 기반 콘텐츠 관리
- Categories, Tags, Series를 통한 분류

### Featured Projects
- 대표 프로젝트 카드 및 상세 페이지
- 프로젝트별 설명과 사용 기술 정리
- 프로젝트 GitHub 저장소 연결

### Additional Pages
- Archives
- Categories
- Tags
- Series
- Timeline
- Resume

## 4. Featured Projects

### Nonogram CSP Solver
Python을 활용하여 Nonogram 퍼즐을 해결하는 프로젝트입니다. CSP 모델링과 Backtracking, Revise, AC-3 알고리즘을 다룹니다.

### Robot Experiment Manager
로봇 실험 정보를 관리하기 위해 개발한 웹 애플리케이션입니다.

- React와 Vite 기반 프론트엔드
- Firebase Authentication 인증
- Cloud Firestore 데이터 저장
- Node.js 및 Express 백엔드
- Firebase Admin SDK 기반 ID Token 검증

**Repository:** https://github.com/ayeonjang/robot-experiment-manager

## 5. Project Structure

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

## 6. Content Management

웹사이트 콘텐츠는 `site/content/` 디렉터리에서 Markdown 파일로 관리합니다.

새로운 프로젝트를 추가하려면 `site/content/projects/` 아래에 프로젝트 디렉터리를 만들고 `index.md`를 작성합니다.

예시:

```text
site/content/projects/
└── my-project/
    └── index.md
```

프로젝트의 Front Matter에서 `featured: true`로 설정하면 홈 화면의 Featured Projects 영역에 표시할 수 있습니다.

```yaml
---
title: "My Project"
date: 2026-12-23T10:00:00+09:00
draft: false
description: "Project description"
summary: "A short project summary."
featured: true
tags:
  - Python
  - Artificial Intelligence
---
```

프로젝트의 상세 설명은 Markdown 본문에 작성합니다.

## 7. Deployment

본 웹사이트는 GitHub Pages를 통해 배포하며, GitHub Actions 워크플로를 이용해 빌드와 배포를 자동화합니다.

주요 배포 흐름:

1. `main` 브랜치에 변경 사항 Push
2. GitHub Actions 워크플로 실행
3. 빌드 환경 및 의존성 준비
4. Hugo를 이용한 정적 사이트 빌드
5. 빌드 결과물 업로드
6. GitHub Pages 배포

콘텐츠를 수정한 후 다음과 같이 GitHub에 반영할 수 있습니다.

```bash
git status
git add site/content/
git commit -m "Update portfolio content"
git push origin main
```

## 8. Learning Outcomes

이 프로젝트를 통해 다음과 같은 내용을 학습하고 경험했습니다.

- Hugo 기반 정적 웹사이트의 구조와 동작 방식
- Markdown 및 YAML을 활용한 콘텐츠와 설정 관리
- 테마와 콘텐츠를 분리하는 프로젝트 구조 설계
- Git과 GitHub를 이용한 버전 관리
- GitHub Actions를 활용한 자동 빌드 및 배포
- 확장 가능한 개인 포트폴리오 콘텐츠 구조 설계

## 9. Future Improvements

- 프로젝트별 구현 화면 및 결과 이미지 추가
- 프로젝트의 문제 정의, 설계, 구현 과정 상세 기록
- 학습 게시글과 프로젝트 간 연결 강화
- 모바일 및 다양한 화면 크기에서의 가독성 개선
- 새로운 AI 및 Robotics 프로젝트 지속적으로 추가

---

## Links

- **Portfolio Website:** https://ayeonjang.github.io/MyProfile/
- **GitHub Repository:** https://github.com/ayeonjang/MyProfile
- **Robot Experiment Manager:** https://github.com/ayeonjang/robot-experiment-manager
