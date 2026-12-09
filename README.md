# www.luciora.kr

Luciora 웹사이트. 정적 HTML/CSS만 쓰고 GitHub Pages로 배포합니다. 빌드 단계, 스크립트, 쿠키, 외부 글꼴이 없습니다.

| 경로 | 내용 |
|---|---|
| `index.html` / `en/index.html` | 홈 (한국어 / English) |
| `privacy/` / `en/privacy/` | 개인정보 처리방침 (Microsoft Store 등록용 URL) |
| `assets/css/site.css` | 스타일 (라이트/다크 자동) |
| `assets/img/` | 로고, 스크린샷(WebP), Deneb 벤치마크 차트(SVG) |
| `CNAME` | 사용자 도메인 `www.luciora.kr` |

## 브랜드

| 파일 | 내용 |
|---|---|
| `assets/img/luciora-emblem.svg` | 여신 엠블럼. `Luciora_OutCrop.png`를 벡터화(원판을 정원으로 보정) |
| `assets/img/luciora-wordmark.svg` | 글자 로고. `LucioraLetter.png`를 벡터화, 별은 골드 |
| `assets/img/luciora-mark.svg` | 파비콘. 엠블럼 손 위의 별만 크게 |
| `assets/img/luciora-splash-640.webp`, `-1024.webp` | 히어로 배경. `Splash.jpg` 전체를 WebP로, 화면에서 원형으로 페이드 |
| `assets/img/vyra-icon.svg`, `lmdb-archiver-icon.svg` | 앱 아이콘. 각 저장소의 `resources/app.svg` 그대로 |
| `assets/img/deneb-carina-*.webp` | Deneb 13억 화소 벤치마크 샘플. NASA, STScI, Caltech/IPAC 이미지(STScI 2026-211a)의 전체 축소본과 원본 100% 부분 |

세 SVG는 SVG 안의 `prefers-color-scheme`으로 다크 모드 색을 바꿉니다.
원본 PNG/JPG는 같은 폴더에 둡니다.

색은 `Splash.jpg`에서 가져왔습니다. 라이트는 양피지 `#faf6ec` 바탕에 엄버 `#2a1a0e` 글자,
다크는 에스프레소 `#140c06` 바탕에 크림 `#f1e7d0` 글자입니다.
골드 `#e8b84e`는 버튼·막대 같은 채움에만 쓰고, 라이트 모드의 링크와 작은 강조 글자는
대비 4.5:1 이상인 브론즈 `#87581a`를 씁니다.

Deneb 벤치마크 차트(`bench-jpeg-*.svg`)는 이 팔레트로 색을 바꿔 두었습니다.
Deneb 저장소에서 차트를 다시 만들면 파란색이 돌아오므로 색을 다시 바꿔야 합니다.

로컬 미리보기:

```powershell
python -m http.server 8080
```

`http://localhost:8080/`을 엽니다. `file://`로 열면 다크 모드와 일부 링크가 다르게 보일 수 있습니다.

글을 고칠 때는 한국어와 영어 페이지를 같이 고칩니다.
