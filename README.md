# 오늘의 할 일 — 웹앱 (Vercel 배포용)

정적 HTML 한 장으로 동작하는 완성된 웹앱입니다. 빌드 과정이 필요 없습니다.

## Vercel에 올리는 방법 (택 1)

**방법 A — 드래그 앤 드롭 (가장 쉬움)**
1. https://vercel.com/new 접속 후 로그인
2. "Deploy" 화면에서 이 폴더(`webapp`)를 통째로 드래그해서 업로드
   (또는 "Browse" 버튼으로 `index.html`이 든 폴더 선택)
3. 별도 설정 없이 "Deploy" 클릭 → 몇 초 후 URL 발급

**방법 B — 코드 복사·붙여넣기**
1. Vercel에서 새 프로젝트 생성 (빈 프로젝트/템플릿 아무거나)
2. `index.html` 파일을 만들고 이 폴더의 `index.html` 내용을 그대로 복사해서 붙여넣기
3. Deploy

**방법 C — GitHub 연동**
1. 이 폴더를 GitHub 저장소에 올리기
2. Vercel에서 "Import Git Repository"로 해당 저장소 선택 → Deploy
   (Framework Preset: "Other" 선택, Build Command 비워두기)

## 참고
- `index.html` 하나에 모든 코드가 들어있는 오프라인 자립형 파일입니다.
- Netlify, GitHub Pages, Cloudflare Pages 등 다른 정적 호스팅에도 동일하게 사용 가능합니다.
