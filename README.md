<div align="center">

![dmu_sound Banner](https://capsule-render.vercel.app/api?type=waving&color=0:89CFF0,100:FFB6C1&height=300&section=header&text=dmu_sound&fontSize=70&fontColor=FFFFFF)

# 🎧 dmu_sound

### 음악·흥얼거림을 인식해 YouTube 영상과 Spotify 트랙을 추천하는 웹 서비스 (팀 프로젝트)

![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![ACRCloud](https://img.shields.io/badge/ACRCloud-000000?style=for-the-badge)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)

</div>

---

## 📖 목차

- [1. 프로젝트 심층 소개 (Overview)](#-1-프로젝트-심층-소개-overview)
- [2. 사용 기술 및 라이브러리 (Tech Stack & Dependencies)](#-2-사용-기술-및-라이브러리-tech-stack--dependencies)
- [3. 핵심 기능 및 상세 로직 (Key Features & Logic)](#️-3-핵심-기능-및-상세-로직-key-features--logic)
- [4. 프로젝트 구조 및 파일 설명 (Directory Structure)](#-4-프로젝트-구조-및-파일-설명-directory-structure)
- [5. 팀 구성 (Team)](#-5-팀-구성-team)

---

## 🔍 1. 프로젝트 심층 소개 (Overview)

### 1-1. 프로젝트 개요

사용자의 주변 음악이나 흥얼거림을 인식하여, 해당 음악 정보를 기반으로 YouTube 영상 및 Spotify 트랙을 제공하는 웹 애플리케이션입니다.
![프로젝트 개요](./images/1.png)

### 1-2. 경쟁분석

![경쟁분석](./images/2.png)

### 1-3. 프로젝트 목표

![프로젝트 목표](./images/3.png)

### 1-4. 시스템 구성도

![시스템 구성도](./images/5.png)

### 1-5. ERD

![ERD 다이어그램](./images/6.png)

### 1-6. 전체 아키텍처

![dmu_sound 전체 아키텍처](./images/7.png)

---

## 🧰 2. 사용 기술 및 라이브러리 (Tech Stack & Dependencies)

Frontend:
<img src="https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black"/>
<img src="https://img.shields.io/badge/HTML-E34F26?style=flat&logo=html5&logoColor=white"/>
<img src="https://img.shields.io/badge/CSS-1572B6?style=flat&logo=css3&logoColor=white"/>
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black"/>

Backend:
<img src="https://img.shields.io/badge/SpringBoot-6DB33F?style=flat&logo=springboot&logoColor=white"/>
<img src="https://img.shields.io/badge/Swagger-85EA2D?style=flat&logo=swagger&logoColor=black"/>
<img src="https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white"/>
<img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white"/>

API:
<img src="https://img.shields.io/badge/ACRCloud-000000?style=flat&logo=&logoColor=white"/>
<img src="https://img.shields.io/badge/YouTube-FF0000?style=flat&logo=youtube&logoColor=white"/>
<img src="https://img.shields.io/badge/Spotify-1DB954?style=flat&logo=spotify&logoColor=white"/>

Database:
<img src="https://img.shields.io/badge/Supabase-3ECF8E?style=flat&logo=supabase&logoColor=white"/>

디자인:
<img src="https://img.shields.io/badge/Figma-F24E1E?style=flat&logo=figma&logoColor=white"/>

협업 툴:
<img src="https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white"/>
<img src="https://img.shields.io/badge/Notion-000000?style=flat&logo=notion&logoColor=white"/>

---

## ⚙️ 3. 핵심 기능 및 상세 로직 (Key Features & Logic)

- 🎙️ **음악 인식**: ACRCloud API를 활용하여 주변 음악 및 사용자 흥얼거림 인식
- 🔍 **관련영상 추천**: 음악의 뮤직비디오 및 커버곡 영상 추천
- 🎵 **추천 트랙**: 사용자들의 이용 데이터에 기반한 맞춤형 추천 트랙 기능 제공
- 📄 **플레이리스트**: 플레이리스트 사용자화를 통한 개인 경험 향상

---

## 📁 4. 프로젝트 구조 및 파일 설명 (Directory Structure)

```
dmu_sound/
├── app/
├── backend/                # 💻 백엔드 (Spring Boot)
│   └── src/
│       ├── main/
│       │   ├── java/
│       │   │   └── dmusound/
│       │   │       ├── client/           # 외부 API 호출 (Spotify, ACRCloud 등)
│       │   │       ├── config/           # CORS, Swagger 등 환경 설정
│       │   │       ├── controller/       # REST API 컨트롤러
│       │   │       ├── dto/              # 데이터 전송 객체 정의 (Request, Response)
│       │   │       ├── properties/       # application.yml 및 환경 변수 관리
│       │   │       ├── service/          # 비즈니스 로직 처리 계층
│       │   │       └── DmusoundApplication.java  # 애플리케이션 진입점
│       └── test/                         # 단위 테스트 코드
├── frontend/              # 🎨 프론트엔드 (React)
│   ├── public/            # 정적 파일 및 HTML 템플릿
│   ├── src/
│   │   ├── components/    # 재사용 가능한 UI 컴포넌트
│   │   ├── contexts/      # 전역 상태 관리 (Context API)
│   │   ├── pages/         # 라우팅되는 주요 화면 구성
│   │   ├── styles/        # CSS 및 스타일링 파일
│   │   ├── utils/         # 공통 유틸 함수 모음
│   │   ├── App.jsx        # 전체 라우팅/레이아웃 구성
│   │   └── index.js       # React 애플리케이션 진입점
│   ├── package.json       # 프로젝트 설정 및 의존성 관리
│   └── package-lock.json  # 의존성 버전 고정
├── images/                # 시스템 구성도, ERD 등 이미지 리소스
│   ├── system_diagram.png
│   ├── erd_diagram_1.png
│   └── erd_diagram_2.png
├── .gitignore             # Git에서 제외할 파일 설정
├── .gitmodules            # 서브모듈 설정 (있는 경우)
├── pom.xml                # Maven 설정 파일
└── README.md              # 프로젝트 설명서
```

---

## 👥 5. 팀 구성 (Team)

| **이름** | **역할** |
|:--------:|:--------:|
| 권현우 | 앱 기능, 백엔드, DB담당 |
| 황주석 | 프론트엔드(React), UI 설계, 발표 준비 |
| 신동욱 | 백엔드(Spring) |
| 정지훈 | 프론트엔드(React) |
| 김경환 | 프로젝트 기획, DB 초기 설계, 회의 진행 및 역할 분배, 기능 병합 |

---

<div align="center">

<sub>Made by <a href="https://github.com/HwangJuseok">황주석 (HwangJuseok)</a> · <a href="https://github.com/HwangJuseok?tab=repositories">다른 프로젝트 보기</a></sub>

</div>
