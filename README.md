# 👋 안녕하세요, 백엔드 개발자를 준비하는 백다솔입니다.

Java와 Spring Boot를 중심으로 웹 백엔드 개발을 학습하고 있습니다.  
기능을 구현하는 데서 그치지 않고, 코드의 동작 원리와 데이터 흐름을 이해하며 성장하는 것을 목표로 합니다.

산업디자인 전공과 제품디자이너 실무 경험을 통해 익힌 문제 분석 및 협업 경험을 개발 업무에도 연결하고자 합니다.

---

## 🛠️ Tech Stack

| 분야 | 기술 |
| :--- | :--- |
| Backend | ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![MyBatis](https://img.shields.io/badge/MyBatis-000000?style=flat-square&logoColor=white) |
| Database | ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Oracle](https://img.shields.io/badge/Oracle-F80000?style=flat-square&logo=oracle&logoColor=white) ![H2](https://img.shields.io/badge/H2-1A6EAD?style=flat-square&logoColor=white) |
| Frontend | ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) |
| Tools | ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) |

---

## 🚀 Projects

| 프로젝트 | 간단한 설명 |
| :--- | :--- |
| [![동네빌림](https://img.shields.io/badge/🏘️_동네빌림-바로가기-transparent?style=flat&labelColor=transparent)](#share-platform) | 지역 물품 대여 |
| [![MATCH HUB](https://img.shields.io/badge/MATCH_HUB-바로가기-transparent?style=flat&labelColor=transparent)](#match-hub) | 대회 신청 관리 |

---

<a id="share-platform"></a>
### 🏘️ 동네빌림
**지역 기반 물품 공유·대여 플랫폼**

> 4인 팀 프로젝트

**개발 환경**  
Java · Spring Boot · Spring Data JPA · MySQL · Thymeleaf

지역 주민들이 사용하지 않는 물품을 이웃과 공유하고 대여할 수 있도록 만든 웹 플랫폼입니다.

**주요 기능**
- 회원가입 및 로그인
- 물품 등록 및 관리
- 대여 신청 및 승인·거절
- 대여 상태 관리 및 리뷰

**담당 역할 | 대여 관리**
- 대여 신청 및 수정·취소
- 대여자·소유자별 대여 내역 조회
- 대여 승인·거절 및 상태 관리
- 대여 기간 중복 검증 및 권한 확인

**주요 구현 내용**
- Controller와 Service를 분리하여 대여 관련 요청 처리와 비즈니스 로직 구성
- DTO를 활용해 대여 신청 데이터와 대여자·소유자별 응답 데이터 전달
- 대여 상태에 따른 신청 및 처리 조건 검증
- 대여 기간 중복 여부와 신청 가능 기간을 확인하여 일정 충돌 방지
- 신청자와 물품 소유자를 확인해 사용자 권한에 따른 기능 접근 제어


**관련 링크**
- [팀 전체 저장소](https://github.com/CBY000724/share-platform/tree/develop)
- [동네빌림 개인 저장소](https://github.com/DIDI-422/DONGNE-BILLIM)
- [담당 기능 상세 Notion](https://app.notion.com/p/DONGNE-BILLIM-43ff2aca4cb1804e8f61cc86753f3082?source=copy_link)

---

<a id="match-hub"></a>
### 🥋 MATCH HUB
**대회 참가자 정보 관리 웹 서비스**

> 개인 프로젝트

**개발 환경**  
Python · Django · MySQL

대회 참가자의 신청 정보를 등록하고 조회·수정·삭제할 수 있도록 구현한 CRUD 중심의 웹 서비스입니다.

**주요 기능**
- 참가자 정보 등록 및 신청 접수
- 개인 확인 코드 자동 생성
- 참가자 목록 및 신청 정보 검색
- 참가 신청 정보 수정 및 삭제

**주요 구현 내용**
- Django View를 활용한 요청 처리
- MySQL 데이터베이스 연동
- SQL 기반 CRUD 구현
- 개인 확인 코드를 활용한 참가자 식별

**관련 링크**
- [MATCH HUB 저장소](https://github.com/DIDI-422/MATCH-HUB)

---

## 📚 Currently Learning

- Java & Spring Boot
- Spring MVC, MyBatis, JPA
- 관계형 데이터베이스 및 SQL
- Docker와 AWS 기초
- Git을 활용한 협업 및 버전 관리

---

## 🎯 Goal

기본기를 꾸준히 다지고, 맡은 기능을 스스로 설명하고 개선할 수 있는 백엔드 개발자로 성장하겠습니다.
