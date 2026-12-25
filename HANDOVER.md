# 우와한가(Oowahanga) 사무실 PC 인수인계

브랜드 영문명은 Oowahanga로 통일한다. 기존 도메인, GitHub 저장소, Vercel 프로젝트 ID와 이미지 경로는 실제 연결값을 사용한다.

## 먼저 확인할 사항

운영 주소는 https://woowahanga.vercel.app/ 이며 기존 Vercel 프로젝트 woowahanga를 유지한다. 이전 준비 기준 main은 56c719f이고 운영 화면과 다르다. transfer/office-pc에 운영본 f31257d의 영상, 연락처, 소고기 우선 카드와 기존 글 7편을 유지하고 7편을 더했다. 통합본을 main에 병합하면 운영 배포가 발생할 수 있다. 발행 승인 전에는 병합, 운영 배포, 도메인 변경을 하지 않는다.

## Windows에서 시작

1. Codex, Git, GitHub CLI, Node.js LTS 설치 후 같은 계정으로 로그인한다. 영상 재편집 시에만 FFmpeg가 필요하다. PowerShell에서 gh auth login 및 gh auth setup-git을 실행하고 gh auth status로 확인한다.
2. 빈 상위 폴더에서 아래 명령을 실행한다.

```powershell
git clone -b transfer/office-pc https://github.com/pjclass/woowahanga.git Run-Homepage
Set-Location Run-Homepage
git status -sb
git log -1 --oneline
gh pr list
npx --yes http-server . -a 127.0.0.1 -p 8080 -c-1
```

3. Codex에서 새 Run-Homepage 폴더를 연다. README의 로컬 주소에서 홈 영상과 소고기 → 고구마 → 사과, 최신 글 3개, 이야기 14개, 연락처와 모바일 메뉴를 확인한다. 서버 종료는 Ctrl+C. 원본 BBQ.mp4는 필요하면 별도 전달본에서 assets로 복사한다.
4. Vercel CLI가 필요하면 npx vercel login 후 npx vercel link로 기존 팀의 woowahanga 프로젝트를 선택한다. 새 프로젝트를 만들지 않는다. 환경 변수와 GitHub 관리 토큰은 각 PC에서 재인증한다. 인증 파일은 Git에 올리지 않는다.

## 통합 내역과 검토

- 기존 PR #1~8은 서로 다른 시점의 main을 기반으로 한다. 개별 병합하면 글 목록이 되돌아갈 수 있다. 통합본 검토 후 대체된 PR만 정리한다. 기존 작업 브랜치와 별도 작업 폴더는 보존했다.
- 추가 주제는 200g 분량, 배송 후 보관, 재냉동, 부위별 식감, 채끝살·아랫등심, 소갈비살, 양지국이다. 12월 2일 로컬 글을 복구했다. 동일 제목의 소갈비살은 PR #7의 12월 13일 판을 사용하고 12월 10일 초안은 별도 보관했다.
- 글감 30개 중 8개 완료, 22개 남음. 다음 주제는 치마양지다. 제품명과 가격은 products.json 및 products.html의 Product 정보를 함께 확인한다.
- 공개 전 관리자가 식품 보관·조리 지침과 출처, 200g 판매 구성, 기존 샘플 글 두 편의 실제 경험 여부 및 발행일을 검토한다. 데이터에 적힌 날짜를 유지했다. 추가 글의 실제 공개 시점과 다를 수 있다.
- 승인 시에만 통합 브랜치를 main에 반영하고 GitHub 연결과 Vercel 운영 브랜치를 확인한다. 운영 주소의 story/posts.json, sitemap.xml, feed.xml, llms.txt와 최신 글을 재검증한다.

## 예약 작업 전환

이전 당시 노트북의 두 작업은 로컬 ACTIVE다. 기기 간 자동 동기화를 전제로 하지 않는다. 전달본의 seo/automation.toml과 seo-2/automation.toml에서 각각 prompt 전체와 rrule을 참고한다. memory.md는 과거 이력이다. 기존 PC 경로·project_id·모델 설정을 덮어쓰지 않는다.

1. 기존 예약이 표시되는지 확인하고 전환 직전 노트북 예약을 일시정지한다. 삭제하지 않는다. 같은 예약이면 실행 PC와 프로젝트를 변경하고, 없으면 새 프로젝트에 동일 지침으로 등록한다. 두 기기에서 동시에 켜지 않는다.
2. 한국 시간 매일 08시 블로그 작성, 월요일 09시 SEO 13항목 점검. PC와 앱을 켜고 절전을 방지한다. 각 작업은 별도 작업 트리를 권장한다.
3. 두 작업 모두 원격 main을 기준으로 PR을 만들고 병합하지 않는다. main이 통합되기 전에는 새 PC에서 예약을 활성화하지 않는다. 기존 노트북도 구버전 기준 PR을 만들 수 있다. 이 기간에는 검토만 한다.
4. 두 작업 각각 쓰기·푸시·PR·배포 없이 시험해 글감 중복, 경로, 로그인, 검색 파일 검사를 확인한다. 이후 메인 PC에서만 활성화하고 첫 실행 보고와 PR을 확인한다. 실패 시 새 예약을 중지하고 기존 설정과 비교한다.

## SEO 점검 기록

| 항목 | 결과 |
|---|---|
| 1 제목·설명 | 통과 |
| 2 canonical | 통과 |
| 3 OG | 통과 |
| 4 제목 계층 | 통과, 동적 상세는 렌더링 후 검사 |
| 5 이미지 alt | 통과 |
| 6 JSON-LD와 제품 가격·이름 | 통과 |
| 7 사이트맵 | 통과, 공개 주소 19개 |
| 8 robots와 관리자 제외 | 통과 |
| 9 llms.txt | 통과 |
| 10 내부 경로·외부 링크 속성 | 통과 |
| 11 글 URL·작성자·날짜 | 통과 |
| 12 사실 근거 | 미완료, 샘플과 상품·식품 정보 검토 필요 |
| 13 모바일 375px | 통과, 21개 화면 가로 넘침 없음 |

글을 추가할 때 .agents/skills/runday-seo/SKILL.md와 story/brand.md를 먼저 읽고 story/ideas.md, posts.json, 정적 글 및 검색 파일을 함께 갱신한다. 관리자 페이지의 JSON 편집만으로 정적 HTML과 검색 파일이 완성되는지 별도 확인한다.
