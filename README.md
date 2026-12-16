# doumdol.github.io

도움의 돌(Stone of Help) — 말씀 아트 · 전자책 · 말씀카드 랜딩 페이지.

- 공개 주소: https://doumdol.github.io/
- 루트 `index.html` 하나와 `assets/` 이미지로 이루어진 정적 페이지입니다. 빌드 과정은 없습니다.
- GitHub Pages: `main` 브랜치 루트(`/`)를 소스로 사용합니다.

## 고칠 때

| 무엇을 | 어디를 |
| --- | --- |
| 판매처·채널 링크 | `index.html` 안의 `href` |
| 다섯 권 표지 이미지 | `assets/cover-01.jpg` ~ `cover-05.jpg` (교체 시 같은 파일명) |
| 플립북 체험판 | `flipbook/index.html` (공개 주소 `/flipbook/`) · 쪽 이미지 `flipbook/pages/page-01.webp` ~ `page-11.webp` |

## 플립북 체험판

- `flipbook/index.html` 하나로 동작하는 정적 페이지입니다. 외부 라이브러리 없이 CSS 3D 책장 넘김으로 넘깁니다.
- PC(가로 860px 초과)에서는 양면 스프레드, 모바일에서는 한 면씩 넘겨 보며, 마지막 쪽은 전체 5권 판매처 안내입니다.
- 쪽 이미지는 「보고 생각하며」 1권 복음의 표지(1쪽)와 본문 2~11쪽을 1280×1920 WebP(품질 88)로 담았습니다.
- 원본: `work/flipbook-5/src/보고생각하며_01권_복음/files/page/` (1.png, 2~11.jpg)
