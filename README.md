# 우와한가 (WooWahanga)

우리 땅에서 정성껏 기른 농축산물을 소개하는 브랜드 웹사이트입니다.

## 실행 방법

빌드 없이 정적 서버로 실행합니다. Node.js가 있다면 저장소 루트에서 `npx --yes http-server . -a 127.0.0.1 -p 8080 -c-1` 실행 후 http://127.0.0.1:8080/ 을 엽니다. 파일을 직접 열면 JSON 요청이 차단될 수 있습니다.

## 파일 구성

- `index.html` — 전체 페이지 구조와 한국어 콘텐츠
- `styles.css` — 반응형 디자인과 애니메이션
- `script.js` — 모바일 메뉴, 제품 카드, 홈 최신 글
- `products.json` — 제품 순서, 이미지, 가격, 구매 링크
- `story/posts.json` — 이야기 목록과 홈 최신 3편
- `assets/woowahanga-hero.png` — 생성형 AI로 제작한 브랜드 대표 이미지

이전 및 운영 절차는 [인수인계 문서](HANDOVER.md)를 참고하세요.
