# www.luciora.kr

Luciora 웹사이트. 정적 HTML/CSS만 쓰고 GitHub Pages로 배포합니다. 빌드 단계, 스크립트, 쿠키, 외부 글꼴이 없습니다.

| 경로 | 내용 |
|---|---|
| `index.html` / `en/index.html` | 홈 (한국어 / English) |
| `privacy/` / `en/privacy/` | 개인정보 처리방침 (Microsoft Store 등록용 URL) |
| `assets/css/site.css` | 스타일 (라이트/다크 자동) |
| `assets/img/` | 로고, 스크린샷(WebP), Deneb 벤치마크 차트(SVG) |
| `CNAME` | 사용자 도메인 `www.luciora.kr` |

로컬 미리보기:

```powershell
python -m http.server 8080
```

`http://localhost:8080/`을 엽니다. `file://`로 열면 다크 모드와 일부 링크가 다르게 보일 수 있습니다.

글을 고칠 때는 한국어와 영어 페이지를 같이 고칩니다.
