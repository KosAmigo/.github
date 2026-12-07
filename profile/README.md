<div align="center">

# pAIr

**AI 활용 역량 진단 플랫폼**

정답 코드만 보는 시험이 아니라, AI에게 무엇을 맡기고 어떻게 확인하고 어디서 직접 판단했는지를 잽니다.

<a href="https://kosamigo.duckdns.org"><img src="https://img.shields.io/badge/지금_체험하기-kosamigo.duckdns.org-7C3AED?style=for-the-badge&logo=googlechrome&logoColor=white" alt="체험하기"></a>
<a href="https://kosamigo.github.io/.github/"><img src="https://img.shields.io/badge/서버_없이_둘러보기-화면_흐름-0EA5E9?style=for-the-badge&logo=githubpages&logoColor=white" alt="화면 흐름 미리보기"></a>
<a href="https://kosamigo.github.io/.github/api/"><img src="https://img.shields.io/badge/API_명세-Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black" alt="API 명세"></a>
<a href="https://github.com/KosAmigo/pAIr-docs"><img src="https://img.shields.io/badge/문서-pAIr--docs-24292F?style=for-the-badge&logo=readthedocs&logoColor=white" alt="문서"></a>

<img src="https://raw.githubusercontent.com/KosAmigo/pAIr-docs/main/%EC%84%A4%EA%B3%84/%ED%99%94%EB%A9%B4%EC%84%A4%EA%B3%84%EC%84%9C/img/01-home.jpg" width="820" alt="pAIr 홈 화면">

</div>

## 체험해 보기

| 순서 | 할 일 |
| --- | --- |
| 1 | [kosamigo.duckdns.org](https://kosamigo.duckdns.org)에 들어가 가입합니다. 가입하면 체험용 크레딧 200을 받습니다 |
| 2 | **과제**에서 개발 과제(Java, Python, C++) 또는 비개발 과제를 고릅니다 |
| 3 | 브라우저 편집기에서 코드를 고치고 실행하면서, 오른쪽 AI 채팅에 질문해 과제를 풉니다 |
| 4 | 제출하면 AI 채점 모델 4표가 대화와 작업 기록을 근거로 6개 역량 점수를 매깁니다 |
| 5 | **리포트**에서 근거 대화 인용과 코칭을 보고, **복기**에서 원하는 시점부터 다시 풀어 봅니다 |

> 학습 프로젝트 서버라 운영 시간 밖에는 접속이 안 될 수 있습니다. 그때는 [화면 흐름 미리보기](https://kosamigo.github.io/.github/)에서 캡처로 둘러볼 수 있습니다. 결제는 토스 테스트 모드라 실제 돈이 나가지 않습니다.

<table>
<tr>
<td><img src="https://raw.githubusercontent.com/KosAmigo/pAIr-docs/main/%EC%84%A4%EA%B3%84/%ED%99%94%EB%A9%B4%EC%84%A4%EA%B3%84%EC%84%9C/img/05-exam.jpg" alt="응시 화면"></td>
<td><img src="https://raw.githubusercontent.com/KosAmigo/pAIr-docs/main/%EC%84%A4%EA%B3%84/%ED%99%94%EB%A9%B4%EC%84%A4%EA%B3%84%EC%84%9C/img/06-report.jpg" alt="리포트"></td>
</tr>
<tr>
<td align="center">응시 화면: 편집기, 실행, AI 채팅</td>
<td align="center">리포트: 6개 역량과 근거</td>
</tr>
<tr>
<td><img src="https://raw.githubusercontent.com/KosAmigo/pAIr-docs/main/%EC%84%A4%EA%B3%84/%ED%99%94%EB%A9%B4%EC%84%A4%EA%B3%84%EC%84%9C/img/09-review.jpg" alt="복기 트리"></td>
<td><img src="https://raw.githubusercontent.com/KosAmigo/pAIr-docs/main/%EC%84%A4%EA%B3%84/%ED%99%94%EB%A9%B4%EC%84%A4%EA%B3%84%EC%84%9C/img/18-console-session-detail.jpg" alt="기업 콘솔"></td>
</tr>
<tr>
<td align="center">복기 트리: 갈라 다시 풀고 비교</td>
<td align="center">기업 콘솔: 실전 시험 결과와 감독 기록</td>
</tr>
</table>

## 기술 스택

**Backend**

![Java](https://img.shields.io/badge/Java_21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_3.5-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring AI](https://img.shields.io/badge/Spring_AI-6DB33F?style=flat-square&logo=spring&logoColor=white)
![JPA](https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=flat-square&logo=spring&logoColor=white)
![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white)
![JUnit5](https://img.shields.io/badge/JUnit_5-25A162?style=flat-square&logo=junit5&logoColor=white)

**Frontend**

![React](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router_7-CA4245?style=flat-square&logo=reactrouter&logoColor=white)
![TanStack Query](https://img.shields.io/badge/TanStack_Query-FF4154?style=flat-square&logo=reactquery&logoColor=white)
![Zustand](https://img.shields.io/badge/Zustand-443E38?style=flat-square&logo=react&logoColor=white)
![CodeMirror](https://img.shields.io/badge/CodeMirror_6-D30707?style=flat-square&logo=codemirror&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square)

**AI**

![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square)
![pgvector](https://img.shields.io/badge/pgvector_RAG-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![ONNX Runtime](https://img.shields.io/badge/ONNX_Runtime_GPU-005CED?style=flat-square&logo=onnx&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square&logo=google&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

**Data**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Amazon S3](https://img.shields.io/badge/Amazon_S3-569A31?style=flat-square)

**Infra, DevOps**

![AWS EC2](https://img.shields.io/badge/AWS_EC2-FF9900?style=flat-square)
![Amazon RDS](https://img.shields.io/badge/Amazon_RDS-527FFF?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![nginx](https://img.shields.io/badge/nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![Caddy](https://img.shields.io/badge/Caddy-1F88C0?style=flat-square&logo=caddy&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![RunPod](https://img.shields.io/badge/RunPod_GPU-673AB7?style=flat-square&logo=nvidia&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)

## 시스템 구성

<img src="https://raw.githubusercontent.com/KosAmigo/pAIr-docs/main/%EC%84%A4%EA%B3%84/%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98/%EC%A0%84%EC%B2%B4_%EC%8B%9C%EC%8A%A4%ED%85%9C_%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98.png" width="100%" alt="전체 시스템 아키텍처">

## 저장소

| 저장소 | 내용 |
| --- | --- |
| [pAIr-front](https://github.com/KosAmigo/pAIr-front) | React 웹 화면(응시 IDE, 리포트, 복기, 기업 콘솔, 관리자) |
| [pAIr-back](https://github.com/KosAmigo/pAIr-back) | Spring Boot 백엔드, AI 채점, 코드 실행 샌드박스, 블루그린 배포 |
| [pAIr-vision](https://github.com/KosAmigo/pAIr-vision) | 실전 시험 카메라 감독용 GPU 추론 서버 |
| [pAIr-docs](https://github.com/KosAmigo/pAIr-docs) | 서비스 소개, 아키텍처, API, 화면설계서, 팀원별 기술 검증 |

## 팀

| 팀원 | 맡은 흐름 |
| --- | --- |
| [성진](https://github.com/PSJ-creator) | 플랫폼: 인증, 결제와 크레딧, 채점 큐, 블루그린 배포, 모니터링 |
| [문희](https://github.com/munhee777) | 응시: Docker 샌드박스, 편집기, AI 채팅 스트리밍, 복기 트리 |
| [정현](https://github.com/ahnjh97) | 채점과 과제 생성: LLM 채점 엔진, RAG, AI 과제 생성 파이프라인 |
| [상혁](https://github.com/zuzusnasna) | 실전 시험: 회차, 입장, 카메라 감독, GPU 추론 서버 |
