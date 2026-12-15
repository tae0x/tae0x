## Projects

**수수료 감사 AI Agent** | SKALA 최종 프로젝트, 6인 팀, BE와 AI/Data 담당 | 2026.11 ~ 2026.12<br>
`Spring Boot` `JPA` `FastAPI` `LangGraph` `PostgreSQL`
- 정책 파일과 지급 자료를 받아 정책을 요약하고 전월 대비 변경을 찾습니다.
- 지급 건마다 정책 규칙으로 다시 계산해 정합률과 불일치 후보를 원본 위치와 함께 보여 줍니다.
- Spring Boot 백엔드와 FastAPI AI 서버 사이의 API, PostgreSQL 데이터 구조를 설계하고 구현했습니다.
- 팀 비공개 저장소라 코드는 공개하지 않습니다.

**자율운항 보트** | 동국대학교 학석사 연계 프로젝트, 시뮬레이터는 개인, 실제 보트 조립은 3인 팀 | 2025.07 ~ 2025.12<br>
`Unity` `C#` `OpenCV` `ROS`
- Unity, C#으로 자율운항 보트 시뮬레이터를 만들었습니다.
- 웨이포인트 구간은 A*로, 랜덤 장애물 구간은 LiDAR와 APF로 주행합니다.
- LiDAR는 전방 75도를 광선 90개로 훑는 Raycast로 구현했습니다.
- 3인 팀으로 KABOAT 2025 대회 참가를 위한 실제 보트 제작에도 참여했습니다.

**낚시성 정보 탐지 도구 (Click-bait Seeker)** | 동국대학교 공개SW프로젝트, 4인 팀, FE와 BE 담당 | 2024.09 ~ 2024.12<br>
`Chrome Extension` `Spring Boot` `PyTorch` `MongoDB` `Selenium`
- 링크에 마우스를 올리면 뉴스 기사나 게시글이 낚시성일 확률을 보여 주는 크롬 확장 프로그램입니다.
- 자모 분리 FastText 임베딩과 Transformer 모델로 제목과 본문을 함께 읽어 확률을 계산합니다(테스트 F1 92.36%).
- attention으로 판단 근거 문장을 강조하고, 확률이 50%를 넘으면 OpenAI로 해설을 붙입니다.
- Chrome 웹 스토어에 배포했습니다.

## Open Source

**[opencv/opencv_contrib #4143](https://github.com/opencv/opencv_contrib/pull/4143)** | Julia 바인딩 빌드 오류 수정, 2인 | 2026.06 ~ 2026.09 병합<br>
`C++` `CMake` `Python` `Docker`
- 최신 OpenCV에서 Julia 바인딩이 빌드되지 않는 문제를 [이슈 #4142](https://github.com/opencv/opencv_contrib/issues/4142)로 올렸습니다.
- 직전 커밋과 비교해, RotatedRect가 바인딩 대상이 되면서 손으로 매핑한 코드와 자동 생성 코드가 겹친 것이 원인임을 찾았습니다.
- 손으로 매핑한 타입은 생성기가 다시 만들지 않게 하고, 다른 언어 바인딩과 같은 전처리 정의를 생성기에 넘기도록 고쳤습니다.
- 팀원이 최신 Julia, CxxWrap 호환 처리를 맡았고, 메인테이너 리뷰를 반영해 4.x 브랜치에 병합됐습니다.

## Skills

- Languages: Java, Python, SQL
- Backend: Spring Boot, JPA, FastAPI
- AI: LangChain, LangGraph, RAG
- Data, Infra: PostgreSQL, Docker, Kubernetes

## Education

- 동국대학교 컴퓨터공학과 (현 컴퓨터·AI학부) | 2024.03 ~ 2027.02 졸업 예정
- SKALA(SK AX AI Leader Academy) 4기 AI 풀스택 과정, 862시간 | 이수 | 2026.07 ~ 2026.12
- 우아한테크코스 8기 백엔드 프리코스 | 1차 합격 | 2025.10 ~ 2025.11
- 동국대학교 스마트오션모빌리티 학석사 연계 예비 프로그램 | 참여 | 2025.07 ~ 2025.12

## Certifications

- 리눅스마스터 2급 | 2026.12
- AICE Associate | 2026.10
- 정보처리기사 | 2026.09
- ADsP (데이터 분석 준전문가) | 2026.08
- SQLD (SQL 개발자) | 2026.03
