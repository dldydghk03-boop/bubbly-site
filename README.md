# bubbly-site

방울 플래너(Bubbly)와 메디악의 공개 페이지입니다. 서버도, 추적도 없습니다 — GitHub Pages가 이 폴더의 정적 파일을 그대로 내보냅니다(`.nojekyll`).

공개 주소: https://dldydghk03-boop.github.io/bubbly-site/

| 파일 | 무엇 |
| --- | --- |
| `index.html` | 두 앱의 안내·지원·방침으로 가는 첫 페이지 |
| `support.html` | 방울 플래너 고객지원 (한국어 · English · 日本語) |
| `privacy.html` · `privacy-en.html` · `privacy-ja.html` | 방울 플래너 개인정보처리방침 |
| `b.html` · `b-en.html` · `b-ja.html` | 받은 방울 열기 (말별 페이지는 `bubble-planner`의 `node tools/make-receive-pages.js`가 만든다) |
| `og-bubble-*.png` | 받은 방울 링크 미리보기 그림 |
| `mediarc/` | 메디악 지원·개인정보 처리방침 (한국어 · English · 日本語) |

## 어디서 오는가

- 방울 플래너 쪽 파일은 `bubble-planner` 저장소의 `site/` 폴더가 원본입니다. `app/privacy*.html`·`site/privacy*.html`은 `npm run policy:sync`가 `app/src/config.js`의 `PRIVACY_POLICY`(운영자·이메일·시행일)로 여섯 쪽을 함께 채우니, 손으로 고치지 말고 그 명령을 돌린 뒤 `site/`를 이 저장소로 복사합니다.
- `mediarc/` 파일은 `mediarc-ios` 저장소의 `스토어/웹/`이 원본입니다. 빈 칸은 `zsh 스토어/웹/채우기.sh "운영자 이름" YYYY-MM-DD`로 채운 뒤 복사합니다.

## 앱스토어 커넥트에 넣는 주소

- 방울 플래너 개인정보처리방침: `https://dldydghk03-boop.github.io/bubbly-site/privacy.html`
- 방울 플래너 지원: `https://dldydghk03-boop.github.io/bubbly-site/support.html`
- 메디악 개인정보처리방침: `https://dldydghk03-boop.github.io/bubbly-site/mediarc/privacy.html`
- 메디악 지원: `https://dldydghk03-boop.github.io/bubbly-site/mediarc/support.html`

Settings → Pages: Branch `main` / 폴더 `/ (root)`. `main`에 푸시하면 1분 안에 반영됩니다.
