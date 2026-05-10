#  JobFinder — Board Service (커뮤니티 게시판)

> JobFinder 플랫폼의 커뮤니티 게시판 서비스입니다.  
> 전체 프로젝트 소개는 → **[Main Service README](https://github.com/solee7966-eng/Jobfinder-main-public)** 를 참고하세요.

[![Java](https://img.shields.io/badge/Java-17-007396?style=flat-square&logo=java)](https://www.java.com)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.x-6DB33F?style=flat-square&logo=springboot)](https://spring.io/projects/spring-boot)
[![Oracle](https://img.shields.io/badge/Oracle-DB-F80000?style=flat-square&logo=oracle)](https://www.oracle.com)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker)](https://www.docker.com)

**포트** | `8002` &nbsp;·&nbsp; **역할** | 구직자·기업 간 커뮤니티 게시판 기능 제공

---

##  이 서비스의 역할

JobFinder 전체 아키텍처에서 Board Service는 커뮤니티 도메인을 독립적으로 담당합니다.  
Main Service(회원·공고·결제)와 분리함으로써 게시판 트래픽이 핵심 채용 기능에 영향을 주지 않도록 설계했습니다.

```
Client (Browser)
    │
    ▼
API Gateway (8000)
    │
    ├──▶ Main Service (8001)   ← 회원, 공고, 지원자, 결제
    └──▶ Board Service (8002)  ← 커뮤니티 게시판 ⬅️ 현재 레포

Discovery Service (8761)       ← Eureka 서비스 레지스트리
```

---

##  주요 기능

- **게시글 관리**: 자유게시판·공지사항 카테고리 구분, 게시글 작성·수정·삭제
- **댓글 기능**: 게시글별 댓글 작성 및 조회
- **검색**: 제목·내용 기반 게시글 검색
- **페이지네이션**: 게시글 목록 페이징 처리

---

##  기술 스택

| 분류 | 기술 |
|------|------|
| **Backend** | Java, Spring Boot, MyBatis |
| **Frontend** | HTML5, CSS3, JavaScript |
| **Database** | Oracle |
| **인프라** | AWS EC2, Docker, Docker Compose |
| **CI/CD** | Jenkins |

---

##  실행 방법

>  Board Service 실행 전 **Discovery Service(8761)** 와 **API Gateway(8000)** 가 먼저 실행되어 있어야 합니다.

```bash
# 레포지토리 클론
git clone https://github.com/solee7966-eng/Jobfinder-board-public.git
cd Jobfinder-board-public

# 환경변수 설정 (application.yml)
# DB 접속 정보, Eureka 서버 주소 설정 필요

# 빌드 및 실행
./gradlew build
java -jar build/libs/*.jar

# Docker로 실행하는 경우
docker-compose up --build
```

---

##  관련 레포지토리

| 레포 | 포트 | 역할 |
|------|------|------|
| [Jobfinder-main-public](https://github.com/solee7966-eng/Jobfinder-main-public) | 8001 | 메인 서비스 (회원·공고·결제) — **전체 소개 여기** |
| [Jobfinder-board-public](https://github.com/solee7966-eng/Jobfinder-board-public) | 8002 | ⬅️ 현재 레포 (커뮤니티 게시판) |
| [Jobfinder-gateway-public](https://github.com/solee7966-eng/Jobfinder-gateway-public) | 8000 | API Gateway |
| [Jobfinder-discovery-public](https://github.com/solee7966-eng/Jobfinder-discovery-public) | 8761 | Eureka Discovery 서비스 |
