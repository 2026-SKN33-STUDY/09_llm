# LangChain 학습 순서와 시험 직전 체크리스트

## 권장 실행 순서

1. `01_langchain_overview/01_langchain_overview.ipynb`
   - LangChain의 역할, 핵심 구성 요소, 패키지 구조를 확인한다.
2. `02_langchain_component/01_model_io.ipynb`
   - `ChatOpenAI`, 메시지, 프롬프트, parser, LCEL(`|`)을 직접 실행한다.
3. `01_langchain_overview/02_langsmith.ipynb`
   - 실행 추적(trace)과 평가(evaluation)가 무엇인지 확인한다.

## 3분 핵심 체크

- LangChain은 LLM 자체가 아니라 모델·프롬프트·도구·출력 처리를 연결하는 프레임워크다.
- Chat model의 입력/출력은 보통 `Message` / `AIMessage`다.
- `SystemMessage`는 규칙, `HumanMessage`는 사용자 입력, `AIMessage`는 모델 응답이다.
- `PromptTemplate`은 문자열 프롬프트, `ChatPromptTemplate`은 역할이 있는 메시지 프롬프트를 만든다.
- `invoke()`는 한 건, `batch()`는 독립 입력 여러 건, `stream()`은 생성 중 조각을 받는다.
- `prompt | model | parser`는 LCEL 체인이다. 앞 단계 출력이 다음 단계 입력이 된다.
- `StrOutputParser`는 텍스트만, `JsonOutputParser`는 JSON 문자열을 Python 자료형으로 바꾼다.
- `with_structured_output(PydanticModel)`은 schema에 맞는 검증된 객체가 필요할 때 쓴다.
- LangSmith의 project는 작업 공간, trace는 한 요청의 전체 흐름, run은 그 안의 개별 단계다.
- 관찰성(observability)은 "어디서 왜 실패했나", 평가는 "어느 버전이 더 좋은가"에 답한다.

## 시험에서 자주 헷갈리는 구분

| 구분 | 핵심 |
| --- | --- |
| LangChain vs LLM | LangChain은 연결/추상화 도구, LLM은 답을 생성하는 모델 |
| `batch()` vs provider Batch API | LangChain `batch()`는 클라이언트 측 병렬 호출이며, 공급자 비동기 Batch API와 다름 |
| parser vs structured output | parser는 생성된 문자열을 해석, structured output은 schema에 맞는 반환을 요청·검증 |
| trace vs evaluation | trace는 한 실행의 기록, evaluation은 여러 실행/버전의 품질 비교 |

## 최소 암기 코드

```python
chain = prompt | model | parser
result = chain.invoke({"question": "LangChain이 뭐야?"})
```

각 노트북을 위 순서대로 실행하고, `01_model_io.ipynb`의 고객 문의 분류와 회의록 정리 예제를 마지막으로 풀면 충분하다.
