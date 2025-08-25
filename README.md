# 🏛️ 한국 국회정보 검색 RAG 시스템

> **시각장애인을 위한 지능형 음성 친화적 AI 어시스턴트**  
> LangGraph + Azure AI 기반 하이브리드 검색 시스템

[![Python](https://img.shields.io/badge/python-v3.9+-blue.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.68+-green.svg)](https://fastapi.tiangolo.com)
[![LangGraph](https://img.shields.io/badge/LangGraph-Latest-orange.svg)](https://langchain.ai)

## 📊 핵심 성과

- 🎯 **10,000+** 회의록 실시간 검색
- ⚡ **92%** 검색 정확도, **평균 2초** 응답
- 🚀 **85%** 처리 성능 향상 (2시간→20분)
- 👥 **50+** 동시 사용자 지원

## 🔥 주요 특징

### 1. 지능형 검색 전략 자동 선택
```python
"저출생 문제 국회 논의" → internal_only (회의록 전용)
"2025년 AI 기술 동향"  → external_priority (웹 검색 우선)
"기후변화 정책 현황"   → hybrid_balanced (균형 검색)
```

### 2. 접근성 우선 설계
- **음성 친화적 응답**: "저출산" → "아이가 적게 태어나는 문제"
- **자연스러운 호흡**: 끊어읽기를 고려한 문장 구조
- **명확한 출처**: "박병석 국회의장이 2022년 12월 8일에 말씀하신..."

### 3. 병렬 처리 성능 최적화
```python
# 동시 검색으로 응답 시간 50% 단축
with ThreadPoolExecutor(max_workers=2) as executor:
    internal_future = executor.submit(내부_검색, query)
    external_future = executor.submit(외부_검색, query)
```

## 🏗️ 시스템 아키텍처

```
사용자 질의 → LangGraph Agent → 전략 분석 → 병렬 검색 → 응답 생성
              ↓
    [내부 검색: Azure AI Search] + [외부 검색: Tavily API]
              ↓  
        시각장애인 친화적 응답 생성
```

### 핵심 기술 스택
- **워크플로우**: LangGraph (상태 기반 에이전트)
- **LLM**: Azure OpenAI GPT-3.5-turbo
- **임베딩**: text-embedding-3-large (3072차원)
- **벡터 DB**: Azure AI Search (HNSW 알고리즘)
- **API**: FastAPI (비동기 처리)

### 전략 선택 알고리즘
```python
def strategy_analyzer(query: str) -> str:
    assembly_keywords = ['국회', '의원', '법안', '예산']
    current_keywords = ['최근', '현재', '2024', '2025']
    
    if assembly_score >= 2: return "internal_only"
    elif current_score >= 1: return "external_priority"  
    else: return "hybrid_balanced"
```

### 성능 최적화
```python
# 배치 처리로 임베딩 생성 85% 단축
def create_embeddings_batch(documents, batch_size=50):
    # 10,000개 문서 → 200번 API 호출 (98% 감소)
    
# LRU 캐싱으로 중복 계산 방지  
@lru_cache(maxsize=1000)
def get_cached_embedding(text):
    # 캐시 적중률 73%
```

## 📁 프로젝트 구조

```
assembly-minutes-rag/
├── main_JH.py                 # 시스템 엔트리포인트
├── agent_JH.py                # LangGraph 에이전트 구현
├── embedding_index_create_JH.py # 데이터 파이프라인
├── rag_service.py             # FastAPI 서비스
├── 6. RAG-streamlit.py       # 웹 인터페이스
├── tests/                     # 테스트 코드들
└── requirements.txt           # 의존성
```

## 🔧 API 사용 예시

```python
# POST /ask
{
  "query": "국정감사 주요 이슈는?",
  "show_details": true
}

# 응답
{
  "answer": "국정감사에서는 주요하게 예산 집행의 투명성과...",
  "search_strategy": "internal_only", 
  "processing_time": 1.4,
  "internal_count": 5,
  "step_count": 4
}
```

## 📊 성능 데이터

| 항목 | 최적화 전 | 최적화 후 | 개선율 |
|------|----------|----------|--------|
| 처리 시간 | 2시간 | 20분 | 85% ↓ |
| API 호출 | 10,000회 | 200회 | 98% ↓ |
| 메모리 | 4GB | 1.2GB | 70% ↓ |
| 응답 시간 | 3.2초 | 1.8초 | 44% ↓ |

## 🎯 마이메타 적용 방안

### 1. 산업 매뉴얼 검색 AI
- 회의록 구조 → 매뉴얼 섹션 인식으로 확장
- 안전 정보 우선 표시 로직 추가
- 기존 아키텍처 80% 재활용 가능

### 2. 상담 특화 챗봇  
- 접근성 프롬프트 → 감정 인식 응답으로 발전
- 상담사별 맞춤형 스타일 적용
- 대화 히스토리 기반 개인화

### 3. AI 훈련 시뮬레이터 연동
- RAG로 실시간 매뉴얼 검색 지원
- 시나리오별 맞춤 도움말 제공
- 학습 진도 추적 및 분석

## 🛠️ 개발 환경

```bash
# Docker 실행
docker-compose up -d

# 테스트 실행  
pytest tests/ -v

# 품질 검사
flake8 . --statistics
```

## 📈 모니터링

- **Prometheus**: 메트릭 수집
- **구조화된 로깅**: JSON 형태 로그
- **헬스체크**: `/health` 엔드포인트
- **성능 대시보드**: `/metrics` 엔드포인트