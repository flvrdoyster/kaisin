# 환세쾌진극 웹 포팅 확장 노트

원본에 없는 요소를 적는다. 엔진을 원본과 다르게 바꾼 부분, 웹·모바일용으로 더한 부분, 팬 메이드로 게임을 넓히는 부분이 여기에 들어간다. 원본 분석과 재현은 `NOTES.md`에 있다.

## 화면과 텍스트

- 게임 진행 장면(0)일 때 `showText`로 띄우는 대사(퀴즈, 최종 보스, 방 소개)는 원본 x 대신 x=256px(방 영역 가운데)을 중심으로 가운데 정렬하고 앞뒤 공백은 뺀다(크레딧과 같은 방식). 이미 떠 있는 대사와 y가 44px 안이면 44px 떨어지게 위·아래로 민다. 표시 시간은 원본 그대로(두 언어 공통).
- 타이틀 메뉴 세 번째 항목의 그림을 `STATUS EDIT`에서 `OPTION`으로 다시 그렸다(`TITLE_P` kr·jp, x 0~143·y 256~271).
- 스크롤 크레딧 줄(대사 0x10~0x2a)은 원본의 줄별 x 대신 x=200px 중심으로 가운데 정렬하고 앞뒤 공백은 뺀다(두 언어 공통).

## 설정 화면

- 원본 HUD 칸 5줄 아래에 구역 제목 "게임 설정"(선택되지 않는 라벨, 대사 174)과 그 아래 줄 두 개를 더했다. 줄 5 "모드": 일반(0)·벌레(1)·무적(2)을 좌우로 고르고(무적은 대사 91, 벌레는 대사 92를 (0,448)px에 표시. 92는 원본에서 쓰이지 않는 문자열) 타이틀의 HUD 칸 조합 숨은 입력과 함께 동작한다. 줄 6 "언어": 한국어·일본어를 고르면 즉시 바뀐다. 선택값은 `localStorage`(`kaisin.mode`, `kaisin.lang`)에 저장한다. 줄 문구는 `assets/text/texts.tsv`의 번호 170~174.

## 터치와 모바일

- 터치 기기(또는 `?touch=1`)에서는 화면을 좌우로 나눠 왼쪽은 가상 조이스틱(처음 닿은 곳이 중심, 18px 안은 무시, 방향 8개)과 오른쪽은 공격 버튼(입력 0x140 = 결정+공격, Z 키와 같음)으로 쓴다. 오른쪽 위에 일시정지(0x80)·타이틀(0x200) 버튼이 있다. `src/input.ts`에서 키보드 입력과 OR로 합친다. 조이스틱과 공격 버튼은 둘 다 처음 누른 곳에 그려지고(화면 안으로 보정), 손을 떼도 마지막 위치를 유지한다. 화면 크기·방향이 바뀌면 기본 위치로 돌아간다. 세로 화면에서는 캔버스를 위로 붙이고 컨트롤을 아래 빈 공간 가운데에 둔다.
- 조이스틱 링·공격 버튼·위쪽 버튼은 `.touch`의 `--glass-bg`·`--glass-border`·`--glass-shadow`·`--glass-glow`를 공유한다(값은 gensei-pc98 가상 패드의 키캡을 따름). 공격 버튼은 둥근 사각형(96px, 반경 20px), 위쪽 두 버튼은 테두리가 없다.

## 백그라운드

- 탭이 숨겨지거나(`visibilitychange`) 페이지를 떠나면(`pagehide`) 장면 0이고 타임 트라이얼이 아니면 `G.world.paused`를 켠다(`Game.autoPause`, 해제는 원래 일시정지 키). 타임 트라이얼은 일시정지 키가 타이틀로 나가는 동작이라 제외하고, `blur`에는 걸지 않는다. 오디오는 컨텍스트가 `running`이 아니면 입력(`keydown`·`pointerdown`·`pointerup`·`touchend`·`click`)과 복귀(`focus`·`pageshow`·`visibilitychange`)마다 `resume()`을 부른다. iOS는 복귀만으로는 소리가 살아나지 않고 다음 터치에서 살아나는 경우가 있다. 터치 쪽은 `touch-action`·`user-select`·`-webkit-touch-callout`과 `gesture*` 이벤트 차단으로 더블탭 확대·길게 누르기 메뉴·핀치를 막는다.

## 페이지

- 게임 캔버스 밖 글꼴은 KoddiUD온고딕(jsDelivr CDN, 400·700, 실패하면 `system-ui`)이고 캔버스 안 글자는 Noto 그대로다. 푸터는 다른 프로젝트와 같은 `https://atah.io/footer.js`(에뮬레이터가 아니므로 `data-emulator` 없음)를 쓰고, 스크립트가 만드는 `#footer`는 `position: fixed`로 띄워 레이아웃과 터치 조작부에 영향이 없다(터치 오버레이보다 아래층이라 터치 기기에서는 링크를 누를 수 없다). 가로는 화면 아래, 세로는 캔버스 바로 아래에 놓고, 화면 높이 560px 이하에서는 크레딧 줄을 숨긴다. 모바일 글자 자동 확대는 `text-size-adjust`로 끈다. 로딩·오류 문구(`#status`)도 `fixed`로 화면(세로는 캔버스) 중앙에 둔다.

- 분석 이벤트: GTM(`GTM-PR4S897C`, atah.io 주소가 아니거나 자동화 브라우저이면 불러오지 않음)의 `dataLayer`로 보내고 모든 이벤트에 `game: "kaisin"`이 붙는다(`src/analytics.ts`). `play_start`(페이지당 1회, 타이틀에서 본편·타임 트라이얼을 처음 시작할 때, `lang`), `play_milestone`(실제 플레이 5·15·30·60·120분에 도달할 때마다 1회, `minutes`. 탭이 보이고 그 1분 동안 입력이 있던 분만 셈, `src/playTime.ts`), `gamepad_activate`(터치 조작부를 켬, 터치 기기는 페이지마다), `load_failed`(부팅 실패), `language_change`(`lang`). GTM은 이벤트 이름 정규식(`emulator_start|save_created|save_restored|load_failed|gamepad_activate|feedback_sent|play_milestone`)에 맞는 것만 GA4로 넘기므로, 거기에 없는 `play_start`·`language_change`는 GTM 트리거를 고쳐야 GA4에 들어간다.

## 캐릭터와 확장 모드

- 캐릭터 분리(`src/game/characters.ts`): `G.char`가 시트 표면 번호·초상화·애니 표·포즈 오프셋·공격 판정·타격점·피격 영역을 가진다. 플레이어 객체, 게임 시작 시 초기 스프라이트, 게임 오버의 달리는 캐릭터·무덤 석상은 `G.char`를 따르고, 타이틀 데모·엔딩은 스마슈(표면 5) 그대로다. 캐릭터는 `registerCharacter(id, build)`로 등록하고 `selectCharacter(id)`로 고른다. 본체에는 스마슈만 있다. 스마슈도 이 공용 경로(`G.char` 표, `G.hurt` 판정)를 지나므로 그 부분을 고칠 때는 스마슈 플레이가 원본과 같은지 따로 확인한다.
- 피격 영역(`hurt`): 적이 플레이어를 맞히는 판정은 모두 `core.ts`의 `touchPlayer`·`healTouch`를 거치며 원래는 플레이어 중심 한 점이었다. 이제 `G.hurt`(몸 중심 기준 사각형, 고정소수점)와 겹치는지로 판정한다. 점(l==r, t==b==0)이면 원본과 같다. 적의 조준 등 다른 `playerCX` 사용처는 그대로 중심점을 쓴다. 스마슈는 항상 점이다.
- 디버그 훅(`G.debug`, `src/game/state.ts`의 `DebugHooks`): 공격 판정이 정해질 때(`attack`), 블록 타격점을 칠 때(`strikes`), 화면을 내보내기 직전(`overlay`)에 부른다. 기본은 비어 있다.
- 확장 모드(`mods/<이름>/`): 원본에 없는 캐릭터 같은 큰 확장을 본체와 떼어 둔다. `src/index.ts`가 진입점이고 `takeover(params)`(참이면 게임 대신 다른 화면을 띄움)와 `setup(ctx)`(본체가 그림·시트·상태·렌더러를 넘김, `Runner`를 돌려주면 게임 루프 대신 그것을 돌림)를 내보낼 수 있다(`src/mods.ts`). 개발 서버(localhost·127.0.0.1)에서만 `/dev/mods`로 목록을 받아 불러오고, 배포 빌드는 `tsconfig.build.json`(`src/`만 컴파일)과 `tools/pack.ts`(`dist/src/`만 복사)로 확장을 뺀다. 모드 안은 `src/`(게임에 들어갈 코드), `dev/`(브라우저 개발 도구), `art/`(브라우저·Node 공용 로직), `tools/`(Node 전용)로 나누고, 의존은 `tools → art`, `dev → src·art` 한 방향이며 `src/`는 개발용 주소 인자가 있을 때만 `dev/`를 동적으로 불러온다. 개발 서버는 `mods/<이름>/tools/serve.ts`가 있으면 불러와 `start()`·`handle(req, res, path)`로 `/dev/` 요청을 넘기고, `/mods/`는 루프백 접속에만 내준다.
- 키리(`mods/kiri/`): 환세기담의 키리를 `GAME START+`로 플레이하게 하는 확장. 계획·판정·그림 작업은 `mods/kiri/README.md`.
