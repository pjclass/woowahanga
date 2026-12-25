# 우와한가 Oowahanga · 사무실 PC 인수인계 V5

## 운영과 편집 기준

- 운영 주소 https://oowahanga.vercel.app/ · Vercel 프로젝트 oowahanga. 기존 주소는 vercel.json이 같은 경로로 308 이동시킨다. 실제 GitHub 저장소 pjclass/woowahanga와 기존 이미지 파일명은 변경하지 않는다.
- main의 a1d7366이 V5 제작 당시 운영 기준이다. 기존 공개 글 7편, 영상, 연락처, 스마트스토어 연결, 새 도메인과 관리자 아이콘을 포함한다.
- transfer/office-pc에는 위 운영본과 추가 검토 글 7편을 합쳐 14편이 있다. 200g 분량, 배송 후 보관, 재냉동, 부위별 식감, 채끝살·아랫등심, 소갈비살, 양지국이다. 중복 소갈비살 초안은 별도 보존했다.
- 새 작업은 매번 최신 origin/main에서 별도 브랜치로 시작한다. 검토본 전체를 main에 덮어쓰지 않는다. 기존 PR은 예전 기준일 수 있으므로 일괄 병합하지 않는다. 글감 30개 중 8개는 작성 완료로 표시했다. 다음 글감은 치마양지다. 미공개 글로 공개 본문에서 연결하지 않는다.
- 검토 글을 발행할 때는 상품 구성과 식품 정보 출처, 작성자, 실제 공개일을 확인한다. 승인한 글만 최신 main에 옮기고 정적 페이지, 글 목록, 이전·다음 링크, 사이트맵, RSS, llms.txt를 함께 갱신한다. 관리자에서 JSON만 수정하면 정적 파일과 불일치할 수 있다. main 변경은 운영 배포로 이어질 수 있다.

## 복원과 점검

1. Windows에서 Codex, Git, GitHub CLI, Node.js 22 이상을 준비한다. 기존 작업이 있으면 보존하고 GitHub 로그인과 원격 브랜치를 확인한다.
2. 새 폴더라면 아래 명령으로 두 브랜치를 가져온다. 기존 프로젝트가 있으면 같은 경로에 다시 복제하지 않는다.

```powershell
git clone -b transfer/office-pc https://github.com/pjclass/woowahanga.git Run-Homepage
git -C Run-Homepage branch -a
git -C Run-Homepage status -sb
```

3. 오프라인 복원은 첫 명령의 GitHub 주소를 ./office.bundle로 바꾼다. 복원 후 git -C Run-Homepage remote set-url origin https://github.com/pjclass/woowahanga.git 으로 되돌린다.
4. Run-Homepage에서 README에 따라 로컬 서버를 구동한다. 홈 최신 글 3편, 한우·고구마·사과 순서와 구매 링크, 이야기 목록, 연락처, PC와 375px 영상을 확인한다. 실제 구매나 관리자 저장은 하지 않는다.
5. Vercel CLI는 필요할 때만 기존 프로젝트 oowahanga에 연결한다. 새 프로젝트를 만들지 않는다. 계정 인증은 PC에서 별도로 한다. 사이트 폴더 밖의 자료는 배포하지 않는다.
6. 글 작성 전 .agents/skills/runday-seo/SKILL.md 및 story/brand.md를 읽는다. V5 폴더에서 node ./seo-2/audit.mjs ./Run-Homepage 로 보조 점검할 수 있다. 공개 글 수는 검사하는 브랜치에 따라 다르다.

## 예약

노트북의 기존 두 작업은 일시정지했다. 메인 PC에서는 한국 시간 매일 08시 블로그, 월요일 09시 SEO 점검을 각각 별도 고정 대화에 연결한다. 설정 파일을 그대로 복구하지 않는다. 중복 실행 없이 PR까지만 생성하고 별도 승인 없이 병합·배포하지 않는다.
