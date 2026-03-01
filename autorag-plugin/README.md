# AutoRAG Cowork Plugin

AutoRAG를 Claude Cowork에서 바로 사용할 수 있는 플러그인입니다.

RAG 파이프라인 최적화의 전체 흐름을 스킬로 제공합니다.

---

## 설치

Claude Cowork 플러그인 관리자에서 `autorag-plugin.zip` 을 업로드하세요.

---

## 스킬 목록

### 데이터 준비
| 스킬 | 설명 |
|------|------|
| `autorag:parse-documents` | 문서(PDF, CSV, HTML 등) 파싱 |
| `autorag:chunk-documents` | 파싱 결과를 패시지로 청킹 |
| `autorag:generate-qa-dataset` | 평가용 QA 데이터셋 생성 |

### 파이프라인 평가
| 스킬 | 설명 |
|------|------|
| `autorag:validate-config` | 평가 전 설정 파일 검증 |
| `autorag:evaluate-pipeline` | 전체 RAG 파이프라인 평가 실행 |
| `autorag:restart-evaluation` | 중단된 평가 재시작 |

### 결과 분석
| 스킬 | 설명 |
|------|------|
| `autorag:extract-best-config` | 최적 파이프라인 설정 추출 |
| `autorag:view-dashboard` | 평가 결과 대시보드 실행 |
| `autorag:inspect-trial-results` | 트라이얼 요약 및 메트릭 확인 |

### 배포
| 스킬 | 설명 |
|------|------|
| `autorag:start-api-server` | FastAPI REST 서버 실행 |
| `autorag:start-web-ui` | Streamlit 웹 UI 실행 |
| `autorag:run-query` | 파이프라인 단일 쿼리 실행 |

### 설정 지원
| 스킬 | 설명 |
|------|------|
| `autorag:generate-config-template` | YAML 설정 파일 템플릿 생성 |

---

## 사용 흐름

```
문서 파싱
  ↓  autorag:parse-documents
청킹
  ↓  autorag:chunk-documents
QA 데이터셋 생성
  ↓  autorag:generate-qa-dataset
설정 생성 → 검증
  ↓  autorag:generate-config-template → autorag:validate-config
파이프라인 평가
  ↓  autorag:evaluate-pipeline
결과 분석
  ↓  autorag:inspect-trial-results / autorag:view-dashboard
최적 설정 추출
  ↓  autorag:extract-best-config
배포
  ↓  autorag:start-api-server 또는 autorag:start-web-ui
```

---

## 요구사항

- Python 3.9+
- `pip install autorag`
- LLM API 키 (OpenAI 또는 Anthropic)
