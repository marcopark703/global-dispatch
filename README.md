# THE GLOBAL DISPATCH · 글로벌 디스패치

매일 아침 글로벌 시장과 화제를 **쉽게 풀어 주는 오늘의 글로벌 이슈**와 **오늘의 영단어 · 어원 확장**으로 묶어 보관하는 아카이브입니다.

- 주소: https://dispatch.novabossa.co.kr/
- 지면: `index.html` (한 장짜리 정적 페이지, 빌드 없음)
- 각 호: `issues/YYYY-MM-DD.json`
- 목차: `issues/index.json` (최신 호가 맨 위)
- 그림: `assets/` (그날의 컷 이미지)

## 새 호를 넣는 법

1. `issues/YYYY-MM-DD.json` 파일을 아래 형식으로 만듭니다.
2. 그림을 `assets/YYYY-MM-DD-lead.jpg` 처럼 넣습니다(이름은 자유). 원본 PNG는 1.6MB가 넘어가니 폭 760~1100px JPEG(품질 86)로 줄여 넣으면 한 호가 1MB 안쪽으로 들어옵니다.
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
  "tagline": "오늘의 글로벌 이슈",
  "lead": {
    "kicker": "리드",
    "title": "제목 (말하듯이)",
    "image": "assets/2026-12-19-lead.jpg",
    "alt": "그림 설명(스크린리더용)",
    "caption": "그림 캡션",
    "body": ["1단락", "2단락"],
    "asOf": "2026-12-19 07:45 KST 기준",
    "sourceLabel": "AP 통신",
    "sourceUrl": "https://apnews.com/article/...",
    "sourceLinks": [{ "label": "Reddit r/news", "url": "https://www.reddit.com/r/news/" }]
  },
  "stories": [
    { "kicker": "폴리마켓 · 판돈 동향", "title": "제목", "image": "assets/2026-12-19-market.jpg",
      "alt": "", "caption": "", "body": ["..."],
      "asOf": "2026-12-19 07:45 KST 기준", "sourceLabel": "Polymarket · 마켓 이름",
      "sourceUrl": "https://polymarket.com/event/..." },
    { "kicker": "글로벌 극장가", "title": "제목", "body": ["..."],
      "asOf": "2026-12-19 07:45 KST 기준", "sourceLabel": "Reddit r/news",
      "sourceUrl": "https://www.reddit.com/r/news/" }
  ],
  "vocab": {
    "kicker": "Daily Vocab",
    "title": "오늘의 영단어 · 어원 확장 — 기사 연계 2 + 슬랭 1",
    "note": "오늘 기사에서 뽑은 단어 둘과 친구끼리 쓰는 슬랭 하나. 어원과 확장 단어로 묶어 익혀요.",
    "words": [
      { "en": "Ceasefire", "enPron": "/ˈsiːs.faɪr/", "ko": "휴전",
        "tip": "cease(멈추다) + fire(사격) → 사격을 멈추다",
        "family": [
          { "word": "ceaseless", "ko": "끊임없는" },
          { "word": "deceased", "ko": "고인" },
          { "word": "cease-and-desist", "ko": "중단 경고장" }
        ] }
    ],
    "foot": "내일 아침에 또 세 개."
  }
}
```

## 지면 규칙

- **기사 수**: 리드 1 + 서브 2~4 (한 호 최대 5기사). 서브가 2·4개면 2×2 두 단, 3개면 마지막 한 기사가 폭 전체(그림 왼쪽 · 글 오른쪽)로 눕습니다. 홀수/짝수는 지면이 알아서 잡습니다.
- **그림이 없는 기사**: `image`를 빼면 큰따옴표로 시작하는 에디토리얼 텍스트 카드로 그려집니다. 그림을 못 구한 날에도 지면이 깨지지 않습니다.
- **영상 삽화**: 리드(또는 기사)에 `"video": "assets/2026-12-18-lead.mp4"`와 `"poster": "assets/2026-12-18-lead-poster.jpg"`를 넣으면 정지 그림 대신 소리 없는 자동 재생·반복(`autoplay loop muted playsinline`) `<video>`로 그려집니다. `image`는 영상이 안 될 때의 폴백이고, `poster`가 없으면 `image`가 포스터로 쓰입니다. 16:9(1280×720) H.264 MP4를 `ffmpeg -c copy -movflags +faststart`로 감싸 넣습니다(모바일에서 첫 프레임이 빨리 뜨도록). 움직임 줄이기(`prefers-reduced-motion`) 설정이면 정지 포스터만 보여 줍니다.
- **문체**: 유튜브 쇼츠에서 경제·국제 뉴스를 풀어 주듯 친근한 해요체. `쉽게 말해서 이런 거예요`, `이게 왜 웃기냐면요` 같은 말로 어려운 용어를 바로 비유로 풀어 줍니다.
- **출처 · 기준 시각**: 리드와 각 기사에는 `asOf`(예: `2026-12-18 07:45 KST 기준`), `sourceLabel`, `sourceUrl`을 넣습니다. 있으면 본문 아래에 `출처 [링크] · 기준 시각` 메타 바가 그려지고, 추가 출처는 `sourceLinks: [{ label, url }]`로 붙입니다. 실제로 확인한 URL만 적습니다.
- **데일리 단어**: `vocab`이 있는 호는 아카이브 위에 3열 밴드가 붙습니다. 카드 한 장은 ① 영어 단어 + 얇은 미국식 IPA 발음기호(`enPron`, `nowrap`이라 통째로 줄바꿈) → ② 한국어 뜻(딥 레드) → ③ 기사와 이어진 어원·구성 풀이(`tip`) → ④ 같은 단어·어근에서 파생된 확장 단어 2~3개(`family`: `{ "word": "…", "ko": "…" }`) 순서로, 모든 카드가 같은 줄 구조로 정렬됩니다. **기사 연계 단어 2개 + 캐주얼 슬랭 1개**로 고르고, `tip`에서 어느 기사와 이어지는지 짚어 줍니다. 독일어(`de`)는 넣지 않습니다. `vocab`이 없으면 그 밴드는 나오지 않습니다.
- **호 이동**: 제호 아래 `호수` 드롭다운과 `← 지난 호 / 다음 호 →`는 **지금 보고 있는 시리즈 안에서만** 오간다. 주소 끝에 `#2026-12-18` 처럼 붙이면 그 호로 바로 열립니다.
- **SUNDAY SOUL 분리**: 토요일 별책부록 `SUNDAY SOUL`은 2026-12-21 별도 저장소 `marcopark703/sunday-soul`(`https://soul.novabossa.co.kr/`)로 분리했다. 예전 `#2026-12-19-soul`처럼 `#...-soul` 해시로 들어온 링크는 `index.html` 머리말 스크립트가 새 주소로 그대로 넘긴다. 하단 아카이브에는 `SUNDAY SOUL →` 외부 링크 한 줄만 둔다.
- **글꼴**: 전부 `Pretendard Variable`(CDN). 굵기·크기 대비로 위계를 만듭니다(제호 900·250, 리드 제목 800, 소제목 700, 본문 400).
- 리드 본문은 861px 이상에서 두 단으로 갈라지고, 서브 기사는 두 단 그리드, 720px 이하에서 모두 한 단으로 접힙니다.

## GitHub Pages

`main` 브랜치 루트(`/`)를 그대로 올립니다. 저장소 Settings → Pages → Source: `Deploy from a branch`, Branch: `main` / `(root)`.
