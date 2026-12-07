# 📝 tech/ — 티스토리에서 새로 쓰는 기술 글

`migrated/` 와 같은 형식입니다 (워드프레스에서 옮긴 글이 아니라 새로 쓴 글이라 폴더만 나눴습니다).

```
tech/
  <날짜-slug>/post.md     티스토리 마크다운 모드에 그대로 붙여넣는 본문
  <날짜-slug>/meta.json   제목 · 카테고리 · 태그 · 요약 · 발행 예정일 · 티스토리 주소(발행 후 기입)
  images/                 커버·본문 사진 (jsDelivr 로 불러옴 — main 에 있어야 보입니다)
```

발행: `node tools/publish-tistory.mjs --state tistory-state.json --dir tech --only <폴더>` (집 윈도우 PC는 Chromium 압축 해제가 백신에 막혀 `--channel msedge` 를 붙임)
(손으로 할 때는 `migrated/README.md` 의 "손으로 발행할 때" 와 같습니다.)

| 글 | 카테고리 | 티스토리 주소 |
|---|---|---|
| [MCP Gateway & Registry 사용법](2026-12-01-mcp-gateway-registry/post.md) | 기술 > AI·에이전트 | https://jjoyling.tistory.com/262 |
| [Artificial Analysis 오픈웨이트 모델 비교](2026-12-07-artificial-analysis-open-weights/post.md) | 기술 > AI·에이전트 | (발행 전) |
