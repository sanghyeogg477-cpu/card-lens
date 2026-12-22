# 카드돋보기

신용카드한도대출과 카드깡, 신용카드 현금화 광고를 구별하는 소비자용 가이드입니다. 홈과 질문별 본문 6개가 있으며, 입력 정보 수집이나 별도 서버가 없습니다.

## 1. 내 컴퓨터에서 보기

ZIP을 모두 풀고 index.html을 Chrome이나 Edge로 엽니다. 내 상황 확인하기를 눌러 관련 글을 열거나 가이드 목록을 바로 이용할 수 있습니다. HTML 파일과 그림, 글꼴을 같은 폴더에 두세요. 설치와 빌드는 필요 없습니다.

## 2. GitHub에 올리기

1. GitHub에 로그인하고 New repository에서 개인 계정과 공개 범위 Public을 고릅니다.
2. 저장소 이름을 card-lens로 만들고 Create repository를 누릅니다. 기존 저장소를 수정할 때는 같은 저장소를 다시 사용합니다.
3. Add file → Upload files 또는 uploading an existing file에서 압축을 푼 파일들을 한꺼번에 올립니다. 저장소 최상단에 index.html이 보여야 합니다.
4. Commit changes로 저장합니다. Google 소유확인 파일은 현재 사이트를 유지하는 데 필요합니다. 다른 계정이나 주소에서 재사용할 때는 기존 소유확인 파일을 제외하고 해당 주소에 맞는 확인 방법을 사용하세요.

## 3. GitHub Pages 배포하기

Settings → Pages → Build and deployment에서 Deploy from a branch를 고르고 main → /(root) → Save를 누릅니다. Actions에 pages build and deployment가 성공하면 Visit site를 열어 봅니다.

- [홈](https://sanghyeogg477-cpu.github.io/card-lens/)
- [RSS](https://sanghyeogg477-cpu.github.io/card-lens/rss.xml)
- [이미지 주소를 포함한 사이트맵](https://sanghyeogg477-cpu.github.io/card-lens/sitemap.xml)

계정이나 저장소 이름을 바꾸면 모든 HTML의 canonical과 OG, JSON-LD, XML 파일에 쓰인 절대 주소를 새 공개 주소로 바꾸세요. 이미지와 내부 링크는 상대경로입니다.

## 4. 수정과 관리

- 단순 문구 수정은 해당 HTML에서 연필 버튼으로 편집하고 Commit changes로 저장합니다. 제목과 설명, 연결되는 홈 카드와 구조화 데이터, RSS 본문, 사이트맵 수정일을 함께 점검합니다.
- 디자인과 기능은 각 HTML 안의 style과 마지막 script에 들어 있습니다. 허용된 본문만 실행되므로 이 부분을 바꿀 때는 로컬 편집 원본의 ui.css와 ui.js를 수정하고 build.py로 해시까지 다시 만드세요. 배포할 때는 생성된 site 폴더의 내용만 올립니다. 일반 문구 수정에는 해시 변경이 필요 없습니다.
- 가상 사례는 실제 이용자 후기와 구분합니다. 금융 조건과 법률 조항은 페이지 하단에 연결한 공식 자료로 확인합니다.
- 전화와 문자는 사이트 문의용입니다. 개인 정보, 인증번호를 수집하거나 전송하는 양식을 두지 않습니다.
- 사용 글꼴은 Pretendard Variable입니다. OFL.txt에 라이선스가 있습니다.

## 점검 목록

### 로컬에서 확인
- [ ] 홈의 세 가지 상황 선택, 닫기, 주제 필터, 비교표, 자주 묻는 질문이 작동합니다.
- [ ] 하위 글 6개에 각각 제목, 목차, 질문, 근거, 관련 글이 보입니다.
- [ ] 자바스크립트를 꺼도 본문과 안내 글 링크를 사용할 수 있습니다.
- [ ] 모바일, PC 화면에서 가로 넘침이 없고 상단 고정 버튼이 보입니다.

### 배포 후 확인
- [ ] 비로그인 창에서 홈, 글, 이미지, RSS와 사이트맵이 열립니다.
- [ ] 실제 휴대폰의 전화·문자 앱에서 010-6338-7124로 연결되는지 확인합니다. 발신은 필요 없습니다.
- [ ] Google Search Console의 사이트맵 처리 상태와 페이지별 실제 색인 결과를 확인합니다.
