# 로케트 배터리 차종 검색 — A+밧데리전문점 가게 사이트 백업

- **저장소**: https://github.com/ihatef9-cmyk/aplusbattery-site (비공개/Private)
- **백업 출처**: https://aplusbattery.netlify.app/
- **백업 일시**: 2026-12-09 (KST)
- **백업 대상**: Netlify에 배포되어 실제로 서비스되던 **배포 빌드 사본**(원본 작성 소스 아님 — 아래 설명 참고)

## 파일

| 파일 | 설명 |
| --- | --- |
| `index.html` | 사이트 전체. HTML·CSS·JS와 내장 차종 데이터 599건이 한 파일에 들어 있는 단일 파일 앱입니다. |
| `favicon.ico` | 브라우저가 기본으로 요청하는 아이콘(16px·32px 포함, 15,086바이트). |
| `data/sheet-snapshot-2026-12-09.csv` | 사이트가 실행 중에 불러오는 구글 시트 데이터의 백업 시점 스냅샷(헤더 1행 + 데이터 602건, 참고용). 배포 파일은 아닙니다. |

사이트가 참조하는 별도 CSS·JS·이미지 파일은 없습니다(모두 `index.html` 안에 인라인). 백업 시점에 확인한 결과 다음 경로는 모두 404(파일 없음)였습니다: `manifest.json`, `manifest.webmanifest`, `site.webmanifest`, `robots.txt`, `sitemap.xml`, `404.html`, `500.html`, `sw.js`, `favicon.svg`, `apple-touch-icon.png`, `apple-touch-icon-precomposed.png`, `browserconfig.xml`, `assets/`, `static/`, `images/`, `img/`, `js/`, `css/`. 최상위 `/`와 `/index.html`은 같은 내용을 돌려주었습니다.

## 배포 빌드 사본이라는 점

- `index.html`은 Netlify가 서빙하던 내용 그대로입니다. Netlify가 자동으로 넣은 안내 주석과 `/.netlify/scripts/hud` 스크립트가 파일 끝에 포함되어 있습니다. 다시 배포할 때 이 스크립트는 지워도 되고(Netlify가 새로 삽입합니다), 그대로 두어도 동작에는 지장이 없습니다.
- 원본 작성본(에디터에서 만든 파일)은 이 백업에 없습니다. 단일 HTML 페이지라 배포본과 내용이 사실상 같지만, 작성 원본과 100% 동일하다고 단정할 수는 없습니다.
- 백업 시점에 새 배포는 멈춰 있었습니다(2026-12-05 Netlify 무료 크레딧 소진). 이 저장소는 그때 마지막으로 서비스되던 배포본입니다.

## 데이터가 오는 곳

사이트는 열릴 때 다음 구글 시트 CSV를 읽어 최신 차종 데이터로 갱신합니다.

```
https://docs.google.com/spreadsheets/d/e/2PACX-1vTtTouOL4D4I7oKG0zEHGLiEKDCH-wpsMaMVgjK8GGp9Qmg8XcSpf_5IN7YRn5tOGfDSWIoYrpf-6TT/pub?gid=1763158219&single=true&output=csv
```

우선순위는 ① 구글 시트 최신 → ② 브라우저 `localStorage`에 저장된 시트 데이터 → ③ `index.html` 내장 599건입니다. 따라서 시트가 막히거나 지워져도 내장 데이터로 검색은 됩니다.

## 그대로 다시 배포하려면

1. Netlify에 이 저장소를 연결하거나 폴더를 그대로 업로드합니다(publish directory = 저장소 루트, 빌드 명령 없음, 정적 사이트).
2. GitHub Pages로도 바로 띄울 수 있습니다(저장소 Settings → Pages → branch `main` / root). 단 비공개 저장소의 Pages 공개 여부는 GitHub 요금제에 따릅니다.

## 백업 시점 기록

- 응답: `HTTP/2 200`, `server: Netlify`, `etag: "6ffd7fb37d285807b62b8ca09ac54896-ssl"`, 응답 시각 2026-12-09 03:42 UTC
- `sha256(index.html)` = `fa5e8bfd64149fd14b3461bfb578dc55f8579490b2c7b4280afa8983739a0899`
- `sha256(favicon.ico)` = `fe59cf8ac9690f0fb7e83812d794831aeb46f21967a2831d853db7cfccbd6b38`
- 내장 데이터: 599건 / 구글 시트 스냅샷: 데이터 602건(사용=N 행 없음)
- 업로드 검증: GitHub의 blob 해시와 로컬 파일이 모두 일치(`index.html` `2463dce`, `favicon.ico` `5463e27`, 시트 CSV `270366d`). GitHub에서 내려받은 `index.html`의 sha256은 원본과 같은 `fa5e8bfd…899`입니다.
