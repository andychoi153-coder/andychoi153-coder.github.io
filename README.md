# daebok의 기술·경제 블로그 (Jekyll 뼈대)

## 왜 Jekyll인가
- **GitHub Pages가 Jekyll을 기본 지원**합니다. 저장소에 마크다운만 올리면 GitHub가 알아서 빌드·배포하므로 GitHub Actions 설정이 필요 없습니다.
- 글은 `_posts/`에 마크다운 파일 하나씩 쓰면 끝이라 글쓰기에 집중하기 좋습니다.
- Hugo는 빌드가 더 빠르고 테마가 화려하지만, GitHub Pages에 올리려면 Actions 워크플로를 따로 만들어야 합니다. 글이 수백 편으로 늘거나 디자인 욕심이 생기면 그때 옮겨도 늦지 않습니다.

## 구조
| 경로 | 역할 |
|---|---|
| `_config.yml` | 블로그 이름, 주소, 메뉴, 플러그인 설정 |
| `_posts/` | 글 (`YYYY-MM-DD-영문-제목.md`) |
| `_templates/post-template.md` | 새 글 템플릿 (빌드에서 제외됨) |
| `categories/tech.md`, `economy.md` | `/tech/`, `/economy/` 카테고리 목록 페이지 |
| `tags.md` | `/tags/` 전체 태그 모음 |
| `about.md` | `/about/` 소개 페이지 |
| `_layouts/category.html` | 카테고리 페이지 레이아웃 |

테마는 GitHub Pages 기본 테마인 **minima**이고, RSS(`/feed.xml`), 사이트맵, SEO 메타태그 플러그인이 켜져 있습니다.

## 새 글 쓰기
1. `_templates/post-template.md`를 `_posts/2026-12-01-my-topic.md`처럼 복사
2. 앞부분의 `title`, `date`, `categories`(tech 또는 economy), `tags` 수정
3. 커밋·푸시하면 1~2분 뒤 사이트에 반영

카테고리를 늘리려면 `categories/`에 파일을 하나 더 만들고 `_config.yml`의 `header_pages`에 추가하세요.

배포 방법은 [DEPLOY.md](DEPLOY.md)를 보세요.
