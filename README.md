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
| 플립북 체험판 | `flipbook/` 폴더에 체험판 HTML을 넣고 `#sample` 영역의 링크·문구 수정 |

## 플립북 체험판 올리는 방법

1. 체험판 파일을 이 저장소의 `flipbook/index.html` 로 올립니다.
2. `index.html` 의 `<!-- 내일 체험판을 올릴 자리 -->` 아래 `.sample-box` 안내 문구를 체험판 링크로 바꿉니다.

   ```html
   <a class="btn btn-primary" href="./flipbook/">체험판 열기</a>
   ```
