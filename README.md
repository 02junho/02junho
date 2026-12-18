### 안녕하세요, AI와 백엔드를 잇는 신입 개발자 신준호입니다

연구 아이디어를 실제로 돌아가는 서비스 구조로 만드는 일을 좋아합니다.  
숫자 계산은 검증된 코드에 맡기고, AI는 말을 해석하고 근거를 설명하는 데 쓰는 구조를 지향합니다.

- 신한 커리어넥스트 금융 AI 에이전트 경진대회 최우수상(1위), 개인 MVP
- KCC 2026 제1저자 논문 (진행도 인식 RAG, 정확도 +22.6%p)
- AI·SW 산학연계 해외연수 1등 (8팀 중), 캡스톤 작품우수상 2회

<br/>

## Education & Certificates

- 한성대학교 컴퓨터공학부 모바일소프트웨어·웹공학트랙 (2021.03 – 2027.02 졸업 예정)
- 투자자산운용사 · 정보처리기사 · SQLD · ADsP · TOPCIT 수준 3

<br/>

## Experience & Activities

| 기간 | 활동 |
| --- | --- |
| 2026.09 – 11 | 신한 커리어넥스트 금융 AI 에이전트 과정 (472시간) · 수료, 최우수상, 개인 MVP |
| 2026.09 – 11 | 한성대 기업문제해결형 산학공동연구프로젝트 |
| 2026.09 – | PicTree · 모두의 창업과 학교 창업 지원 프로그램으로 7인 팀 확장 |
| 2026.03 – 08 | UMC 10기 Node.js |
| 2026.01 – | 한성대 [IRIS 연구실](https://hansung.science/) 학부연구생 (RAG 기반 생성형 AI) |

<br/>

## Projects

### [SOLution](https://github.com/02junho/SOLution)
개인 카페 사장님의 매입과 근무표 결정을 돕는 AI 에이전트  
2026.10 – 11 · 5인 팀 팀장 · 구매 최적화·평가, 공통 뼈대·배포

- 예산·배송 횟수·최소 주문금액·보관 한도를 모두 지키면서 총액이 가장 적은 조합을 찾는 구매 최적화(MILP, PuLP) 구현, 조건을 못 지키면 바꿀 값 제안
- 코드와 따로 구한 정답(손계산, 코드를 보지 않은 팀원이 계산한 정답, 가능한 조합을 모두 따져 본 정답)으로 결과를 자동 검산, 48건 모두 일치하고 CI에서 매번 실행
- Spring Boot–FastAPI 도구 호출 규칙, 같은 요청이 동시에 와도 한 번만 저장되는 요청 키 잠금, dev 병합 시 EC2 자동 배포
- 말로 시작하는 시니어 사장님용 쉬운 화면을 기본 화면으로 구현
- 신한 커리어넥스트 금융 AI 에이전트 경진대회 최우수상(1위), 개인 MVP

### [PicTree](https://github.com/PicTree-UMC/PicTree-Backend)
여행 기록 웹 서비스, UMC 10기 팀 프로젝트를 모두의 창업과 학교 창업 지원 프로그램으로 이어 확장 중  
2026.03 – · Backend

- NestJS·Prisma·MySQL로 지도·동선 API 15개 설계·구현, 동선 저장 구조를 GPS 좌표에서 장소 참조로 바꾸는 마이그레이션
- AWS(EC2·RDS·S3)와 Docker, GitHub Actions로 배포·운영, RDS 비용 약 95% 절감(월 $396 → $21)
- 확장 이후 [새 저장소](https://github.com/PictureTree/PicTree-Backend)에서 장소 기록·동선·리워드·다이어리 주문 도메인 담당

### [PA-RAG](https://github.com/02junho/pa-rag-kcc2026)
작품 진행도에 맞춰 스포일러를 판별하는 RAG 연구  
2026 · 연구 (단독 설계·구현)

- FAISS 검색과 LLM(Claude Haiku 4.5, Gemini 2.5 Flash)을 결합한 진행도 인식 RAG 설계
- Baseline 대비 정확도 최대 +22.6%p, 회차별 줄거리 데이터 173개 직접 수집
- KCC 2026 제1저자 논문 게재 ([DBpia](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12929919))

### [돈궁합](https://github.com/02junho/afpk_dongunghap)
재무설계사가 세운 계획과 부부의 지금 목표가 맞는지 따로 묻고, 달라진 곳만 설계사에게 알려 주는 PWA  
2026.10 – 11 · AFPK 영 플래너 챌린지 · 4인 팀 중 앱 단독 개발

- 재무설계 계획 값과 부부의 답을 비교하는 판별기: 숫자와 보기는 규칙으로, 말로 적은 답만 LLM(Claude)으로 비교
- 정답 세트로 채점해 처음 보는 사례 10건 중 8건 정답
- 부부 화면에서 상대 답이 보이지 않도록 Supabase 행 단위 권한(RLS)으로 차단

### [Prompt-U](https://github.com/JiwonKim-kr/HS_2026_Capstone_NuN)
취향을 학습해 초안을 완성형 프롬프트로 다듬어 주는 서비스  
2026 캡스톤 · 3인 팀장 · 기획·일정, AI 연동·API 서버·프론트엔드

- 분류는 Claude Haiku(temperature 0), 생성은 Sonnet(0.8)으로 나눈 프롬프트 후보 3종 생성
- AI 응답 형식을 스키마로 검증해 형식 오류와 AI 오류를 나눠 처리
- 캡스톤 작품우수상 (36팀 중 4등)

### [눈길](https://github.com/lnejy/Nun-Gil)
웹캠 시선 추적으로 집중도를 측정하는 학습 보조 서비스  
2026 캡스톤 · 4인 팀장 · 집중도 알고리즘·프론트엔드·AI 연동

- 시선 이탈 감지와 집중도 점수 알고리즘 설계 (정상 응시 50 + 경고 횟수 30 + 경고 반응 시간 20)
- 30초 자동 저장, 탭 전환 즉시 저장, 강제 종료 처리로 학습 기록 저장을 세 겹으로 구현
- 캡스톤 작품우수상 (38팀 중 2등)

### [안전 캐치](https://github.com/fa0509-kor/seongbuk-safety-gap-map)
주민의 시설물 결함 사진을 AI로 분류해 담당 부서로 잇는 도시안전 서비스  
2026.10 – 11 · 성북구 대학연합 해커톤 · 6인 팀장(PM)·개발

- FastAPI·React 골격, Vercel·Supabase 배포, Claude API 사진 분류와 담당 부서 자동 배정
- 분류 모델 4종 비교 학습 후 정확도 한계(58.9%)를 확인하고 서비스에는 Claude API를 쓰는 구조로 결정

<br/>

## Tech Stack

| 분야 | 기술 |
| --- | --- |
| Backend | ![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white) ![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) |
| AI | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=claude&logoColor=white) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=flat-square) |
| Frontend | ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=111111) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) |
| DB · Infra | ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) |

<br/>

## About Me & Contact

- GitHub: [@02junho](https://github.com/02junho)
- Email: junho020122@naver.com
- Blog: [junho02.tistory.com](https://junho02.tistory.com)
