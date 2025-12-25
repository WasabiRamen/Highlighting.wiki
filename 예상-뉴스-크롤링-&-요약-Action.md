News API Service / News Orchestrator Service / News Crawler Service는 전부 API 서버 기반이고 FastAPI 프레임워크를 사용하고있음.

News Summation Service는 AI 서빙 API이고, BentoML 기반임.

1. News Orchestrator Service -> Get ( 모든 관심 종목 조회 ) -> News API Service
2. News Orchestrator Service -> RabbitMQ (News 크롤링 요청) -> News Crawler Service (역활 수행) 
3. News Crawler Service -> RabbitMQ (News AI 요약 요청) -> News Orchestrator Service
4. News Orchestrator Service -> RabbitMQ (News 원문 요약 요청) -> News Summation Service
5. News Summation Service -> RabbitMQ (News 요청본 벡터 DB 저장 및 반영 요청) -> News Orchestrator Service

이로써 관심종목을 등록한 유저들은 요약된 뉴스를 볼 수 있음.