# 지금요리 웹판

냉장고 재료로 바로 찾는 레시피. 앱인토스판(nowcook-recipe)과 같은 화면을 브라우저에서 쓰는 판이에요. 서버 없이 GitHub Pages에서 돌아가요.

- 주소(예정): https://ideasoy79.github.io/nowcook-recipe/
- 저장소 이름: **nowcook** (다른 이름으로 만들면 아래 "주소가 바뀌면"을 꼭 고쳐요)
- 문의: nowcookrecipe@gmail.com
- 로그인·서버·방문 측정 없음. 고른 재료와 취향은 브라우저 저장공간에만 남아요.

## GitHub에 올리는 순서 (처음 한 번)
1. github.com 에 ideasoy79 계정으로 로그인해요.
2. 오른쪽 위 **+** → **New repository**.
   - Repository name: `nowcook`
   - **Public** 선택 (무료 GitHub Pages는 공개 저장소만 돼요)
   - "Add a README file"은 체크하지 않아요 → **Create repository**
3. 새 저장소 화면의 **uploading an existing file** 을 눌러요.
4. zip을 풀어 나온 `nowcook-web` 폴더를 열고, **그 안의 파일과 폴더 전부**(index.html, data, media, icons 등)를 한꺼번에 끌어다 놓아요. 폴더째(nowcook-web) 올리면 주소가 한 단계 깊어져서 안 열려요.
   - `.gitignore`는 숨김 파일이라 안 보일 수 있어요. 안 올라가도 앱은 그대로 돼요.
5. 아래 **Commit changes** 를 눌러요.
6. 저장소 **Settings → Pages** 에서 Source를 **Deploy from a branch**, Branch를 **main / (root)** 로 고르고 **Save**.
7. 1~2분 뒤 https://ideasoy79.github.io/nowcook-recipe/ 을 열어요. 같은 화면 위쪽에 **Enforce HTTPS** 가 보이면 켜요.

## 올린 뒤 확인 세 가지
1. 휴대폰(아이폰 Safari)에서 주소를 열어 재료 고르기, 요리 화면, 쇼츠 재생이 되는지 봐요.
2. 카카오톡 "나와의 채팅"에 주소를 붙여 로고 썸네일·제목이 뜨는지 봐요. 안 뜨면 몇 분 뒤 다시 붙여요.
3. https://ideasoy79.github.io/nowcook-recipe/없는화면 을 열어 "찾는 화면이 없어요" 화면이 뜨는지 봐요.

## 쿠팡 파트너스 (승인 뒤에만)
- 지금은 `data/aff.js` 가 `on:false` 라서 재료 옆 "쿠팡" 버튼은 수수료 없는 일반 검색 링크예요.
- 승인되면 쿠팡 파트너스 화면에서 만든 `https://link.coupang.com/...` 링크를 재료 이름에 붙이고 `on:true` 로 바꿔 `data/aff.js` 하나만 다시 올려요.
- 켜지면 요리 화면에 "이 앱의 쿠팡 링크는 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다." 문구가 자동으로 나와요. 지우면 안 돼요.
- Access Key·Secret Key 같은 비밀키는 어떤 파일에도 넣지 않아요. 공개 저장소는 누구나 읽어요.
- 앱인토스판에는 켜지 않았어요. 토스에 허용되는지 먼저 물어본 뒤에 정해요.

## 주소가 바뀌면 (저장소 이름을 nowcook 말고 다른 걸로 했을 때)
아래 자리의 `https://ideasoy79.github.io/nowcook-recipe/` 와 `/nowcook-recipe/` 를 새 주소로 바꿔요.
- index.html: og:url, og:image, canonical, 맨 위 JSON-LD의 url
- robots.txt, sitemap.xml
- 404.html: 아이콘 주소와 "지금요리로 가기" 링크

## 파일
- index.html 앱 본체 · data/ 레시피 398개와 쿠팡 설정 · media/ 앱 속 쇼츠 4편
- privacy.html 개인정보 처리 안내 · 404.html 없는 주소 안내 · robots.txt, sitemap.xml 검색 안내
- og.png 링크 미리보기 그림 · icons/, favicon.ico, manifest.webmanifest 아이콘과 홈 화면 추가

## 아직 확인 못 한 것
- 실제 아이폰·안드로이드 브라우저에서 열어 보기 (자동 점검만 통과)
- "지금요리" 이름·로고 상표 검색 (KIPRIS)
