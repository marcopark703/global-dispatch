# THE GLOBAL DISPATCH · 글로벌 디스패치

매일 아침 레딧·폴리마켓·글로벌 화제를 한 호의 신문 지면으로 묶어 보관하는 아카이브입니다.

- 지면: `index.html` (한 장짜리 정적 페이지, 빌드 없음)
- 각 호: `issues/YYYY-MM-DD.json`
- 목차: `issues/index.json` (최신 호가 맨 위)
- 그림: `assets/` (그날의 컷 이미지)

## 새 호를 넣는 법

1. `issues/YYYY-MM-DD.json` 파일을 아래 형식으로 만듭니다.
2. 그림을 `assets/YYYY-MM-DD-lead.png`, `...-market.png`, `...-culture.png` 로 넣습니다.
3. `issues/index.json`의 `issues` 배열 **맨 앞**에 그 호의 요약 한 줄을 추가합니다.
4. 커밋·푸시하면 1면이 자동으로 새 호로 바뀝니다.

```jsonc
// issues/2026-12-19.json
{
  "id": "2026-12-19",
  "issueNo": 2,
  "date": "2026-12-19",
  "dateKo": "2026년 12월 19일 토요일",
  "dateEn": "DEC 19, 2026",
  "volume": "VOL. 1 · NO. 2",
  "price": "$2.50 · DAILY EDITION",
  "tagline": "레딧 · 폴리마켓 · 오늘의 글로벌 화제",
  "lead": {
    "kicker": "리드 · 레딧 실시간 1위",
    "title": "제목",
    "image": "assets/2026-12-19-lead.png",
    "alt": "그림 설명(스크린리더용)",
    "caption": "그림 캡션",
    "body": ["1단락", "2단락"]
  },
  "stories": [
    { "kicker": "폴리마켓 · 판돈 동향", "title": "제목", "image": "assets/2026-12-19-market.png",
      "alt": "", "caption": "", "body": ["..."] },
    { "kicker": "글로벌 극장가", "title": "제목", "image": "assets/2026-12-19-culture.png",
      "alt": "", "caption": "", "body": ["..."] }
  ]
}
```

```jsonc
// issues/index.json — 새 호를 맨 앞에 추가
{
  "generated": "2026-12-19",
  "issues": [
    { "id": "2026-12-19", "issueNo": 2, "date": "2026-12-19",
      "dateKo": "2026년 12월 19일 토요일", "dateEn": "DEC 19, 2026",
      "label": "제2호 · 2026년 12월 19일 (토)", "lead": "1면 제목" },
    { "id": "2026-12-18", "issueNo": 1, ... }
  ]
}
```

## 지면 구성

- 제호 아래 `호수` 드롭다운과 `← 지난 호 / 다음 호 →`, 하단 날짜 칩으로 호를 오갑니다. 주소 끝에 `#2026-12-18` 처럼 호수를 붙이면 그 호로 바로 열립니다.
- 글꼴: 전부 `Pretendard Variable`(CDN) 하나로 통일. 제호 900·250 혼용, 기사 제목 800, 소제목 700, 메타 600, 본문 400으로 굵기와 크기 대비를 만들고 제목 자간 `-0.03em~-0.05em`, 본문 행간 1.7~1.75를 씁니다.
- 바탕 `#FAF7F0`, 이중 테두리, 720px 이하에서 1단으로 접힙니다.

## GitHub Pages

`main` 브랜치 루트(`/`)를 그대로 올립니다. 저장소 Settings → Pages → Source: `Deploy from a branch`, Branch: `main` / `(root)`.
