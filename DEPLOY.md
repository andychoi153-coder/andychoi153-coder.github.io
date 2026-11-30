# 배포 가이드 (GitHub Pages)

## 1. 저장소 만들기
1. GitHub에서 **New repository**
2. 저장소 이름을 정확히 `andychoi153-coder.github.io`로 (andychoi153-coder = 본인 GitHub 아이디)
3. Public으로 생성 (무료 계정은 Public이어야 Pages 사용 가능)

> 다른 이름(예: `blog`)으로 만들면 주소가 `https://andychoi153-coder.github.io/blog/`가 되고, `_config.yml`의 `baseurl`을 `"/blog"`로 바꿔야 합니다.

## 2. 설정 값 바꾸기
`_config.yml`과 `about.md`에서 `andychoi153-coder`을 본인 아이디로, 블로그 제목·소개를 원하는 내용으로 바꿉니다. (`TODO` 주석이 붙은 곳)

## 3. 올리기
```bash
cd blog-skeleton
git init -b main
git add .
git commit -m "블로그 시작"
git remote add origin https://github.com/andychoi153-coder/andychoi153-coder.github.io.git
git push -u origin main
```

## 4. Pages 켜기
저장소 **Settings → Pages → Build and deployment**
- Source: **Deploy from a branch**
- Branch: **main** / **/(root)** → Save

1~2분 뒤 `https://andychoi153-coder.github.io`에서 확인합니다. 진행 상황은 저장소의 **Actions** 탭에서 볼 수 있습니다.

## 5. (선택) 내 컴퓨터에서 미리 보기
Ruby 3.x가 필요합니다.
```bash
bundle install
bundle exec jekyll serve
```
브라우저에서 http://localhost:4000 을 엽니다. 글을 저장하면 자동으로 다시 빌드됩니다.

## 나중에 할 수 있는 것
- 댓글: giscus (GitHub Discussions 기반)
- 방문 통계: Google Analytics 또는 GoatCounter
- 개인 도메인: Settings → Pages → Custom domain
