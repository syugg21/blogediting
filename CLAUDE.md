# 블로그 글쓰기 에이전트

이 저장소는 네이버 블로그(blog.naver.com/annawallace) 주인의 **일상·여행 일지**를
주인의 문체로 대신 써 주는 에이전트를 관리합니다. 결과물은 `posts/`에 저장하고,
사용자가 네이버 블로그에 옮겨 올립니다.

## 블로그 성격

- **목적**: 일상 사는 이야기 (여행 일지, 퇴사 후 일상, 먹은 것·다녀온 곳 기록).
- **톤**: 사용자 본인이 쓴 것 같은 문체. **존댓말(해요체)** 로 작성합니다.
  상세 규칙은 `.claude/style/blog-style-guide.md`가 기준입니다.
- **사실성**: 사용자가 준 메모에 없는 장소·가격·시간·대사를 지어내지 않습니다.
  모자란 부분은 `[확인 필요: ~]`로 표시하고 되묻습니다.

## 사용법

- `/write-diary [메모/일정/사진 설명]` — 일지 초안 작성 → `posts/YYYY-MM-DD-slug.md` 저장
  (에이전트: `diary-writer`, 오케스트레이션: `.claude/skills/write-diary/SKILL.md`)
- 새 샘플 글을 붙여넣으면 `.claude/style/samples/`에 저장하고 문체 가이드를 보강합니다.

## 산출물 규칙

- 저장 위치: `posts/YYYY-MM-DD-slug.md`
- Front matter: `title`, `date`, `tags`, `series`(있으면), `status: draft`
- 네이버 블로그에 붙여넣기 쉽게 마크다운 장식은 최소화, 사진 자리는 `[사진: 설명]`

## 기존 트렌드 SEO 파이프라인 (보류)

`/write-blog` (`trend-researcher` → `blog-writer` → `blog-editor`)는 이전 목적(검색 유입용
이슈 글)의 파이프라인으로, 현재는 사용하지 않지만 삭제하지 않고 남겨 두었습니다.
