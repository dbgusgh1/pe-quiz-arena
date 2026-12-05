# 교실 체육 퀴즈게임 아레나 — 작업 안내서 (Claude용)

중학교 체육교사(Mosess)가 만든 교실용 게임 모음입니다. 사용자는 코딩 전문가가 아니므로,
**한국어로, 쉬운 말로** 답하고 결과는 "무엇이 바뀌었는지"를 짧게 알려 주세요.

> **처음 오셨다면 [`HANDOFF.md`](HANDOFF.md)(현재 상태·남은 할 일·다른 계정에서 수정하는 규칙)를 먼저 읽으세요.** 작업을 마치면 거기 "남은 할 일"도 같이 갱신해 주세요.

## 1. 구조

| 파일 | 역할 | 어디서 실행되나 |
|---|---|---|
| `index.html` | 게임 화면·게임 24종(+원클릭 11종) 전부 (약 1만 줄, 약 760KB, 한 파일) | GitHub Pages (학생 폰/태블릿 브라우저) |
| `assets/` | 게임 그림 (v8). 그 게임을 시작할 때만 받음 — 아래 표 | GitHub Pages |
| `Code.gs` | 데이터 서버 (구글 시트 읽기·쓰기, 로그인, 순위, 레이드) | 구글 Apps Script 웹 앱 |

| 그림 폴더 | 내용 | 받는 때 |
|---|---|---|
| `assets/g/<게임id>.webp` | 게임 속 3D 이모지 묶음(Fluent Emoji 3D, 112px 칸 8열). 원클릭 `ob_*`은 `one.webp` | 그 게임 시작 때 (`SPR.load`) |
| `assets/volley/` | 배구 선수 a/r/l/s/m + 번호(0~8) | 경기 선수·다음 상대 (`volleyLoad`) |
| `assets/air/` | 비행기 player·sea·적 5종·boss1~8 | 시작 때 기본, 보스는 그 스테이지 (`airLoad`) |
| `assets/kart/` | 카트 차 c+색코드, 코스 배경 8장 | 차는 시작 때, 배경은 지금·다음 코스 (`kartLoad`) |
| `assets/land/` | 땅따먹기 a<단계>-<번호>, abug, poster1~8 | 지금·다음 단계 (`landLoadStage`) |
| `assets/td/` | 디펜스 t_<타워/몬스터>, venue1~8 | 타워·몬스터는 시작 때, 맵은 지금·다음 단계 (`venueLoad`) |

- 로비 아이콘(약 76개)은 그림 한 장 `assets/ui/icons.webp`(head에서 preload)에 들어 있음: `.fi[data-e="이모지"]`, JS에서는 `ico('이모지')`, 글자 속 이모지는 `icoText(html)`.
- 화면 ↔ 서버는 `fetch`로 통신합니다. 서버 주소는 `index.html` 맨 위 `CONFIG.apiUrl` **한 곳**에만 있고, **절대 바꾸지 마세요**(바꾸면 학생들이 접속 못 함).
- 서버 코드를 고치면 사용자가 Apps Script에서 **배포 관리 → 수정(연필) → 버전: 새 버전 → 배포**를 해야 반영됩니다. `index.html`·`assets/`만 고친 경우는 이 과정이 필요 없습니다. 작업이 끝나면 **어느 쪽을 했는지** 꼭 알려 주세요.
- 화면 제목 "교실 체육 퀴즈게임 아레나"는 의도된 이름입니다(원본 "체육·건강 퀴즈 배틀 아레나"로 되돌리지 마세요).

## 2. index.html 안에서 길 찾기 (파일이 크니 통째로 읽지 말고 검색하세요)

- 구역은 `* 숫자. 제목` 주석으로 나뉩니다: `grep -n "^ \*  [0-9]*\. " index.html`
- 게임 하나 = `regGame('id', { name, icon, kind, tag, desc, create(){ ... } })` 블록 하나. 위치: `grep -n "^regGame(" index.html`
- 공통 도구: `E`(엔진: start/stop/hud/btn), `Quiz.ask(n,{ctx,title})`(퀴즈), `finishGame({...})`(결과 저장), `ST()`(강화 스탯), `FX()`·`Banner()`·`T()`(효과·글자), `SFX.*`(효과음), `api(fn, ...args)`(서버 호출).
- v8 그림 도구: `SPR`(게임별 3D 그림 묶음), `emo(ch,s)`/`drawEmo(g,ch,x,y,s,rot)`(크기 단계 캐시 — 화면에 그릴 크기는 `s*1.35`), `ico()`/`icoText()`(DOM 아이콘).
- 디자인 범위: 로그인·로비는 `.stk` 안에서만 색이 바뀜. 창(`#modal`,`#quizModal`)은 늘 `.stk`. 게임 화면 버튼은 `#gameUI .btn`, 점수 띠는 `#hudT`.
- 구글 밖에서 열면 `Mock`(데모용 가짜 서버)이 돕니다. `CONFIG.apiUrl`을 비우면 데모 모드.

| id | 게임 | 종류 | id | 게임 | 종류 |
|---|---|---|---|---|---|
| shooter | ✈️ 1945 에어피트니스 | main | volley | 🏐 비타민 배구 | main |
| td | 🏰 건강 요새 지키기 | main | hroad | 🪖 헬시 로드 | main |
| kart | 🏎️ 헬스 그랑프리 | main | flap | 🎈 맑은 숨 비행 | main |
| archer | 🏹 운동용사 서바이벌 | main | road | 🚸 안전 등굣길 | main |
| raid | 👹 팀 레이드 | team | soap | 🧼 거품 용사 | main |
| platform | 🏃 헬시 점프 어드벤처 | main | land | 🗺️ 땅따먹기 | main |
| candy | 🍭 구슬 솜사탕 | main | tetris / mole / pong / hoop / timer / plinko | 미니 6종 | mini |
| omok / chess / yut / rhythm / pk | 오목·체스·윷놀이·리듬 챌린지·승부차기 | mini | | | |

## 3. 같이 맞춰야 하는 곳 (하나만 고치면 깨지는 것들)

1. **새 게임 추가** → ① `index.html`에 `regGame` 블록 ② `index.html`의 `Mock` 안 `games` 목록 ③ `Code.gs`의 `GAMES` 표(`id: ['이름','main|mini|team', 1판 최대 TP, 하루 최대 TP]`). 세 곳이 같아야 TP 저장이 됩니다.
2. **화면에서 새 서버 함수를 부를 때** → `Code.gs`의 `apiTable_()`에 한 줄 추가. 읽기만 하는 함수면 `API_GET_OK_`와 `index.html`의 `API_READ`에도 같은 이름을 추가. (`apiTable_`에 없는 함수는 밖에서 호출되지 않도록 막혀 있음 — 보안상 유지)
3. 게임 TP 값은 서버(`saveGame`)가 한 판 상한·시간·하루 상한으로 다시 검증합니다. 화면에서 숫자만 키워도 서버가 깎습니다. 이 검증은 약하게 만들지 마세요.
4. **게임에 새 이모지 그림을 쓰면** `assets/g/<게임id>.webp`와 `SPR.idx`(index.html 안 목록)에 없으므로 원래 이모지로 그려짐(오류는 아님). 3D로 바꾸려면 그림 묶음을 다시 만들어야 함.

## 4. 수정 후 검증 (매번)

```bash
# 1) 문법 검사 (index.html 의 <script> 를 뽑아서)
python3 - <<'EOF'
import re;h=open('index.html',encoding='utf-8').read()
open('/tmp/idx.js','w',encoding='utf-8').write('\n'.join(re.findall(r'<script>(.*?)</script>',h,flags=re.S)))
EOF
node --check /tmp/idx.js && cp Code.gs /tmp/Code.js && node --check /tmp/Code.js
# 2) 화면 로드 시험: apiUrl 을 비운 복사본을 저장소 폴더 안에 두고, 간단한 웹 서버로 열어야 assets/ 그림이 받아짐
#    (python3 -m http.server 로 띄운 뒤 playwright(chromium)로 열어 pageerror·404 가 없는지 확인)
# 3) 게임을 고쳤다면: 그 게임을 몇 천 프레임 돌려서 오류 없는지 + 느린 기기 흉내(CDP Emulation.setCPUThrottlingRate 6)로 한 장면 시간을 v8 표와 비교
```

## 5. 주의 (위험과 대응)

- 이 저장소는 **공개(public)** 입니다. 비밀번호·구글 시트 주소·개인정보(학생 이름 등)를 코드나 커밋에 넣지 마세요. `Code.gs`의 `teacher1234`/`1234`는 **초기값**일 뿐, 실제 값은 구글 시트 `설정` 탭에서 바꿔 쓰는 것이므로 그대로 쓰지 않도록 사용자에게 안내하세요.
- 사용자가 학생이 쓰는 도중에 수정을 요청할 수 있습니다. 큰 변경은 한 번에 하나씩, 기존 게임의 동작을 바꾸지 않는 방식(새 코드 추가)을 우선하세요.
- 사용자는 다른 Claude 계정에 다른 버전을 둘 수 있습니다. 파일을 새로 받으면 먼저 이 저장소와 **차이를 비교**한 뒤, 덮어쓰기 전에 무엇이 사라지는지 알려 주세요.
- 3D 이모지 그림은 Microsoft Fluent Emoji(MIT 라이선스). 라이선스 문구가 `index.html`의 v8 `<style>` 맨 위에 있으니 지우지 마세요.

## 6. 버전 기록

- **v7 (헬시 로드: 진화 10단계·퇴화·버그 수정)** — 화면(`index.html`)은 v7 + GitHub Pages 연결 방식. 서버(`Code.gs`)는 v7 + API 연결부(`doGet`/`doPost`/`apiTable_`).
- **v8.7** — 비행기(shooter): 스테이지마다 선물 비행기 2대(`spawnGift`) — 웨이브 30% 지점 파워(하늘색 테두리, ⚡ 확정), 60% 지점 폭탄(분홍 테두리, 💣 확정). 공격 안 하고 천천히 내려옴, 놓치면 사라짐.
- **v8.6** — 디펜스(td) 타워: 우유 공격 70→75, 요가 직접 공격(60, 2초마다)+주변 공속 +25%→+40%, 햇빛 범위 2.5칸·공격 40. (v8.5의 햇빛 4.4칸·44는 되돌림)
- **v8.4** — 비행기(shooter): 무기 단계당 화력 +10%→+13%(`wpow`, 20단계 2.9→3.47배), 무기 아이템(P) 드랍 2배(`killEnemy`, 처치당 행운0 기준 3.5%→7%).
- **v8.3** — 디펜스(td): 웨이브 6→8(`WAVES`), 퀴즈 골드 1.5배(웨이브 사이 `goldQuiz`의 `per`, 스테이지 사이 80→120).
- **v8.2** — 비행기(shooter): 보스 아닌 적 체력 -20%(`spawnEnemy`의 `sc`), 큰 비행선(big·split) 폭탄 드랍 3배(`killEnemy`의 `bombP`). 보스·보스 졸개는 그대로.
- **v8.1** — v8 합칠 때 로비 아이콘을 `assets/ui/icons.webp`로 분리(첫 접속 압축 437→262KB), 땅따먹기 못 차지한 땅 덮개를 진하게(81%→95%)·내 땅 테두리 선명하게.
- **v8 디자인** — 화면(`index.html`)과 그림 폴더(`assets/`)만 변경, 서버는 그대로. 스티커 보드 디자인, 3D 그림, ChatGPT 그림 5개 게임(배구·비행기·카트·땅따먹기·디펜스), 땅따먹기 조이스틱 8방향, 랙 줄이기. 자세한 내용은 `HANDOFF.md` 2번.

## 7. 그림 넣는 규칙 (ChatGPT 등에서 만든 그림을 합칠 때) — 랙이 1순위

사용자는 ChatGPT에서 게임별 그림·코드를 만들어 와서 합쳐 달라고 합니다. 받은 코드는 그림이 base64로 `index.html` 안에 들어 있는 경우가 많으니 아래대로 바꿔서 넣으세요.

1. **그림은 화면 파일 밖으로**: `assets/<게임>/` 에 webp 파일로 저장하고, 코드는 `new Image()`만 만들어 두었다가 **그 게임·그 단계가 될 때 `src`를 넣어** 받기. 다음 단계 그림은 미리 받아도 됨.
2. **받기 전에도 게임이 그려지게**: 그림이 아직 없으면(`naturalWidth === 0`) 원래 그림(`drawEmo`·예전 그리기 함수)으로 그리기. 게임이 그림을 기다리면 안 됨.
3. **매 장면 큰 그림을 줄이지 않기**: 그릴 크기에 맞춰 캔버스에 한 번 줄여 두고 찍기. 크기가 계속 바뀌는 그림(멀어지는 차 등)은 **정해진 크기 단계 몇 개만** 만들기 — 크기마다 만들면 메모리가 끝없이 늘어남(실제로 수 GB까지 늘었던 적 있음).
4. **배경은 한 번만 만들고 1:1 복사**: 화면 크기에 맞춘 배경을 미리 만들어 두고, 매 장면에는 보이는 부분만 **정수 픽셀 위치**로 복사. 소수점 위치·화면 축소 상태에서 복사하면 4배 느려짐. 투명이 필요 없는 배경은 `getContext('2d', { alpha: false })`.
5. **쓰지 말 것**: `shadowBlur`, `filter`, 매 장면 화면 전체 덮기 칠, 매 장면 큰 그림 뒤집기.
6. **크기 기준**: 게임 하나 그림 합계 500KB 이하, 캐릭터 320px 이하, 배경 800px 이하, 표시 크기의 2배 이하.
7. 넣은 뒤 원래 게임과 느린 기기 흉내로 속도를 비교해서 **느려지지 않았는지** 확인하고 숫자로 알려 주기.
