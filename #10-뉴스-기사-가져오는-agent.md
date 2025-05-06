## 개요
- [issue ticket](https://github.com/xi-jjun/langchain-graph-lab/issues/10)


## 요구사항
- input : 사용자 질문
- output : 뉴스 기사 제목, 링크, 기사작성일

## Logic Flow
v1 flow

![image](https://github.com/user-attachments/assets/47f61569-8039-45f7-aca5-ba990dfb20b3)

## State 정의
- [issue ticket](https://github.com/xi-jjun/langchain-graph-lab/issues/12)

상태는 아래와 같이 정의한다.
| `state` key | data type        | desc |
|------------------------|---------------|------|
| `input`                | `str`         | 사용자가 입력한 질문 또는 키워드 |
| `raw_articles`         | `List[Dict]`  | 뉴스 API에서 받아온 원본 기사 목록 |
| `articles`             | `List[Dict]`  | 중복 제거된 기사 목록 |
| `output`               | `str`         | 최종 포맷팅된 결과 문자열 (제목/링크/작성일) |

### 1. `raw_article`, `article` 정의
| key | data type        | desc |
|------------------------|---------------|------|
| `title`                | `str`         | 사용자가 입력한 질문 또는 키워드 |
| `url`         | `List[Dict]`  | 뉴스 API에서 받아온 원본 기사 목록 |
| `created_dt`             | `datetime`  | 중복 제거된 기사 목록 |



