# Vibe Archive

바이브 코딩·AI 활용 트렌드, 인사이트 글, 인터랙션 레퍼런스 아카이브.

- 사이트: GitHub Pages (`index.html` 한 장)
- 데이터: Supabase `va_items` 테이블 (공개 읽기 전용, RLS)
- 자료 추가는 Supabase에 행을 넣으면 바로 반영되므로 다시 배포할 필요 없음

## va_items 필드
| 필드 | 설명 |
|---|---|
| kind | `trend` / `insight` / `interaction` |
| title, url, source, summary | 제목, 링크(https), 출처, 요약 |
| tags | 텍스트 배열 |
| published | 원문 날짜 (없으면 추가한 날짜로 표시) |
