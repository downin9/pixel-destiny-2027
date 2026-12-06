# 2027: PIXEL DESTINY

2027 신년 운명 시뮬레이션 픽셀 웹게임. 1분 안에 7개의 선택을 하고, 스탯 네 개(재물·행운·인연·혼돈)에 따라
**14가지 2027 운명** 중 하나를 받습니다. 결과는 트레이딩 카드 PNG로 저장하거나 X에 공유할 수 있습니다.

- 빌드 도구 없음. `index.html` + `assets/`(픽셀 폰트)만 있으면 그대로 배포됩니다.
- 외부 CDN·트래커·외부 폰트 요청 없음(폰트 로컬 포함).

## 파일

| 파일 | 설명 |
|---|---|
| `index.html` | 게임 전체(마크업·CSS·JS·픽셀 아트·사운드·카드 렌더러) |
| `assets/pressstart2p.ttf` | 영문 제목용 픽셀 폰트 (Press Start 2P, OFL) |
| `assets/vt323.ttf` | 영문 본문용 픽셀 폰트 (VT323, OFL) |
| `assets/galmuri11.woff2`, `galmuri11-bold.woff2` | 한글 픽셀 폰트 (Galmuri11, OFL) |
| `screenshot-1-start.png` … | 시작·플레이·엔딩·보스·시크릿 카드 화면 |
| `card-sample-1080x1350.png` | 저장 카드 결과물 예시(피드용) |
| `card-sample-1080x1920.png` | 저장 카드 결과물 예시(스토리용) |
| `gumroad-pack/` | 유료 팩($2.99) 소스·산출물 — PDF 연감, 월페이퍼 6종, 상품 이미지, 판매 문구 |

## 로컬 실행

```bash
cd projects/2027-destiny-sim
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000 접속
```

`index.html`을 파일로 직접 열어도 동작하지만, 폰트·다운로드 동작 확인은 로컬 서버를 권장합니다.

## 배포

정적 사이트이므로 폴더째 올리면 됩니다.

- **GitHub Pages**: 저장소에 푸시하고 Settings → Pages → Branch `main` / root
- **Cloudflare Pages**: 프로젝트 → Upload assets → 폴더 업로드
- **Netlify**: app.netlify.com/drop 에 폴더 드래그

배포 후 `location.href`가 공유 URL로 자동 사용되므로 코드 수정 없이 바로 공유됩니다.

## 운명 엔진 (v1.0에서 바뀐 부분)

`computeEnding()`은 이제 **가장 높은 스탯이 운명을 결정**합니다(동점은 CHAOS → LOVE → LUCK → WEALTH 순).

1. 네 스탯이 모두 6 이하 → `npc` (아무 데도 기울지 않은 해)
2. 재물·행운·인연이 모두 6 이상이고 혼돈 5 이상 → `multiverse`
3. 그 외에는 최고 스탯이 결정
   - 혼돈: 8 이상 `cursedchat`, 재물 3 이하 `cursedwifi`, 그 밖 `sidequest`
   - 인연: 행운 8 이상 `soulmate`, 아니면 `cryptid`
   - 행운: 인연 8 이상 `soulmate`, 아니면 `luckiest`
   - 재물: 행운 7 이상 `whale`, 아니면 `empire`

이 규칙으로 2,187가지 경로를 전부 시뮬레이션하면 **14개 엔딩이 모두 도달 가능**합니다(기존 v0.9에서는 4개가
도달 불가능했습니다). 엔딩별 검증된 루트와 확률표는 `gumroad-pack/`의 연감에 정리돼 있습니다.

## 히든 엔딩 · 히든 보스 · 백룸

- **보스 루트**: 7개 선택을 정확히 `B C B C A B C`로 고르면 엔딩 화면 대신 **THE ARCHIVIST**(기록 보관자)가
  등장하고, 세 개의 파일 중 하나를 고르게 됩니다.
  - A → `oracle` (THE ORACLE OF 2027)
  - B → `doppel` (THE 2027 DOPPELGÄNGER)
  - C → `loop` (THE PERFECT LOOP)
- **백룸**: 팩 코드 `PIXEL2027`로 해금되는 네 번째 히든 엔딩 `lastplayer`(THE LAST PLAYER).
  - URL: `index.html?code=PIXEL2027`
  - 또는 엔딩 화면 → `UNLOCK FULL 2027 PACK` → 패널 하단 코드 입력 → `APPLY`
  - 해금되면 엔딩 화면에 `◆ BACK ROOM` 버튼이 생깁니다. 해금 상태는 localStorage(`pd2027.unlock`)에 남습니다.

## 유료 팩 연결 (Gumroad)

엔딩의 `UNLOCK FULL 2027 PACK · $2.99` 버튼은 지금 구성 안내 + 코드 입력 패널을 띄웁니다. Gumroad 상품을
발행한 뒤 `index.html`에서 아래 한 줄만 채우면 CTA가 실제 결제 페이지로 연결됩니다.

```js
// index.html, "pack modal" 섹션
const GUMROAD_URL = '';   // 예: 'https://catvtap.gumroad.com/l/pixel-destiny-2027'
```

## 내용 수정 지점

스크립트 상단(주석 `game data`)에 데이터가 모여 있습니다.

- `ROUNDS` — 7개 라운드의 제목·상황·선택지 3개·스탯 증감(`delta`)·반응 대사
- `ENDINGS` — 14개 엔딩의 등급(`SSR`/`SR`/`R`/`CURSED`/`SECRET`/`ULTRA`)·칭호·예언·엠블럼
- `BOSS_ROUTE` / `BOSS_FILES` / `PACK_CODE` — 히든 루트와 백룸 키
- `LUCKY_ITEMS` / `LUCKY_NUMBERS` / `MONTHS` — 행운 아이템·숫자·달 풀
- `computeEnding()` — 스탯 → 엔딩 판정 규칙
- `RARITY` — 등급별 카드 색상

모든 문구는 `{ en: '...', kr: '...' }` 형태라 영/한을 함께 고치면 됩니다.

## QA 훅

`index.html?dev=1&ending=<id>` 로 열면 특정 엔딩 카드를 바로 미리볼 수 있습니다.
예: `?dev=1&ending=multiverse`. (`oracle`, `doppel`, `loop`, `lastplayer` 포함 14종)

## 확인된 동작 (v1.0)

- 10개 기본 엔딩 루트 + 보스 루트를 실제 브라우저에서 재생, 전부 기대 엔딩과 일치
- 보스 3개 파일 응답, 백룸 잠금/해금/카드 렌더, SECRET 카드 PNG 다운로드
- EN/KR 즉시 전환(보스 화면 포함), 360·390·1280 폭에서 가로 오버플로 0
- HTTP 환경 콘솔 에러·페이지 에러·실패 요청 0건
- 효과음: Web Audio API 칩튠(시작·선택·스탯·엔딩), 우측 상단 SFX 토글, 설정 유지
