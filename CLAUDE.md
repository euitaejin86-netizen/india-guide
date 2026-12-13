# flag-quiz (세계 국기·수도·명소·대륙 + 포켓몬 퀴즈) — 프로젝트 헌법

> 이 문서는 클로드 코드(Claude Code)가 이 프로젝트를 이어서 작업·검증할 때 알아야 할 **백엔드 정보 + 구조**를 담는다.
> ★ 특히 "기기 간 랭킹 공유"를 위해 **Firebase Firestore** 백엔드를 사용한다는 점을 반드시 인지하라.

## 1. 개요
- 대상: 초등학생 자녀용 세계 지리 퀴즈 게임 (가족용).
- 형태: **단일 HTML 파일** `flag-quiz.html` (약 1.4MB). 국기 SVG 194개가 파일 안에 내장, 외부 의존은 Google Fonts뿐.
- 명소 사진 194장: `images/<ISO2코드>.jpg` (별도 파일, 합계 ~13MB).
- 배포: GitHub Pages, 저장소 `india-guide` (main 브랜치 **루트**).
- URL: https://euitaejin86-netizen.github.io/india-guide/flag-quiz.html

## 2. ★ 백엔드 (랭킹 공유) — Firebase Firestore
랭킹은 원래 브라우저 localStorage에만 저장돼 **기기별로 분리**됐다. 이를 **모든 기기에서 동일하게** 공유하기 위해 **Firebase Firestore**를 붙였다.

- 프로젝트: `flag-quiz-7e2e1` (Google Firebase, Spark 무료 요금제)
- **firebaseConfig (웹 공개 키 — 노출돼도 안전, 비밀 아님):**
  ```js
  const FIREBASE_CFG = {
    apiKey: "AIzaSyBk-c16s5I6DbdJAh8KiW2citVfZbwObgQ",
    authDomain: "flag-quiz-7e2e1.firebaseapp.com",
    projectId: "flag-quiz-7e2e1",
    storageBucket: "flag-quiz-7e2e1.firebasestorage.app",
    messagingSenderId: "66096873147",
    appId: "1:66096873147:web:a2eb2f6b8f829541a3f39e"
  };
  ```
- **SDK (CDN, compat 빌드):** 게임 `<script>` 앞에 로드
  ```html
  <script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-app-compat.js"></script>
  <script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore-compat.js"></script>
  ```
- **초기화 코드 (게임 script 내부):**
  ```js
  let db=null;
  try{ if(window.firebase){ firebase.initializeApp(FIREBASE_CFG); db=firebase.firestore(); } }catch(e){ db=null; }
  ```
  ※ 게임 script는 `{ ... }` **블록 스코프**라 `db`는 전역에서 안 보임 (디버그용으로 `window.__fq_db`에 노출돼 있음).
- **데이터 모델:** 컬렉션 `scores` / 문서 = `{ id, name, score, mode, level, ts }`
  - `mode`: `'flag'`(국기→나라) | `'cap'`(수도) | `'spot'`(명소) | `'continent'`(대륙) | `'poke'`(포켓몬 그림) | `'sil'`(포켓몬 실루엣)
  - `id`: 문서 ID (문자열, 예: 타임스탬프+랜덤). **`__...__` 형식은 Firestore 예약어라 금지.**
- **읽기 (실시간):** `db.collection('scores').onSnapshot(snap => { ... renderRank() })`
- **쓰기:** `saveScore` → `await db.doc('scores/'+r.id).set(r)`. 성공 시 로컬 저장 생략, 실패 시 localStorage 폴백.
- **Firestore 보안 규칙 (게시됨):**
  ```
  rules_version = '2';
  service cloud.firestore {
    match /databases/{database}/documents {
      match /scores/{document} { allow read, write: if true; }
    }
  }
  ```
  (가족용이라 `scores`만 `if true`. 민감정보 없음 — 이름·점수뿐.)
- **로컬 폴백:** Firestore 불가 시 localStorage. 과거 가족 기록은 코드 내 `LEGACY` 배열로 하드코딩돼 있음.
- Firebase 콘솔에서 **Firestore Database 생성**(위치 asia-northeast3=서울) + **규칙 게시**를 사람이 1회 완료함.

## 3. 게임 구조
- 데이터: 백틱 문자열 `RAW=` — 형식 `단계|코드|나라|수도|명소|대륙`
  - 예: `1|kr|대한민국|서울|경복궁|아시아`
- 파싱: `const C=RAW.trim().split('\n').map(l=>{const [lv,code,name,cap,spot,cont]=l.split('|');return{lv:+lv,code,name,cap,spot,cont}})`
- `const FLAGS={...}` — 국기 SVG 194개 내장.
- `const SPOT_IMG={...}` — 명소 사진 경로 (`"kr":"images/kr.jpg"` …). 없는 나라는 텍스트만 표시.
- 모드 6개(`data-mode`): `flag`, `cap`, `spot`, `continent`, `poke`, `sil` — 모두 10단계 난이도. 포켓몬 2개는 3-B 참고.
- 랭킹 탭 6개(`data-r`): 위 6개 모드와 동일.
- `ask()` / `options()` / 클릭 판정이 모드별 분기. 명소(spot) 모드는 `#flag` 자리에 명소 사진을 표시.

## 3-A. ★ 모드 4개 상세 (명소·대륙 맞추기도 있음!)
이 게임은 **처음엔 2개 모드**(국기→나라, 수도 맞추기)였으나, 이후 **'명소 맞추기'와 '대륙 맞추기'를 새 모드로 추가**했다. 클로드가 명소·대륙을 "없는 기능"으로 착각하면 안 된다. **지금은 모드 4개, 랭킹 탭 4개다.**

### 모드 목록 (`data-mode` = 랭킹 탭 `data-r` 동일)
1. `flag` — **국기 → 나라** (기존). `#flag`에 국기 SVG, 선택지=나라 이름. 정답=`c.name`.
2. `cap` — **나라 → 수도** (기존). 문제에 나라 이름, `#flag`에 국기, 선택지=수도. 정답=`c.cap`.
3. `spot` — **명소(이름+사진) → 나라** (신규). `#flag` 자리에 **명소 사진**(`SPOT_IMG[c.code]`) 표시, 문제 텍스트에 명소 이름. 선택지=나라 이름. 정답=`c.name`. 사진 없으면 텍스트만.
4. `continent` — **국기 → 대륙** (신규). `#flag`에 국기, 선택지=대륙 6개(아시아·유럽·아프리카·북아메리카·남아메리카·오세아니아). 정답=`c.cont`.

### 코드상 위치 (핵심)
- 모드 분기: `options()`, `ask()`, 클릭 정답 판정이 모두 **`S.mode`로 분기**.
- `options(ans)` — 선택지 key: flag/spot→`name`, cap→`cap`, continent→ 전용(대륙 목록에서 3개 추출).
- `ask()` — `S.mode==='spot'`이면 `img.src=SPOT_IMG[c.code]`로 명소 사진, 아니면 국기 SVG. 문제 텍스트도 모드별.
- 클릭 판정: `const ans = (S.mode==='flag'||S.mode==='spot') ? c.name : S.mode==='cap' ? c.cap : c.cont;`
- 홈 모드 버튼: `<button class="mode" data-mode="spot">`, `<button class="mode" data-mode="continent">`.
- 랭킹 탭: `<button role="tab" data-r="spot">`, `<button role="tab" data-r="continent">`.

> ★ 이 4개 모드는 **모두 10단계 난이도 체계**(`lv`)를 공유한다. 즉 같은 `RAW` 데이터를 모드만 바꿔 출제한다.

## 3-B. 포켓몬 모드 2개 (2026-12-13 추가, 모드는 모두 6개)
5. `poke` — **포켓몬 그림 → 이름**. `#flag`에 포켓몬 그림, 선택지=포켓몬 이름. 정답=`c.name`.
6. `sil` — **포켓몬 실루엣 → 이름**. 같은 그림에 `.flag.sil`(CSS `filter:brightness(0)`)을 걸어 검은 그림자로 보여 주고, 답을 고르면 `sil`을 빼서 색을 보여 줌.

- 데이터: 백틱 문자열 `PRAW=` — 형식 `단계|도감번호|이름|타입|분류|그림코드` (500마리, 포켓몬코리아 공식 도감 기준). 파싱 결과 `P`.
  - 단계별 마리 수: 1~2단계 각 20, 3~5단계 각 40, 6~10단계 각 68.
- 그림: 파일로 두지 않고 문제를 풀 때 공식 도감(`PIMG` + 그림코드 + `.png`)에서 불러온다. 저작권 때문에 그림을 복사해 두지 않기로 함.
- `isP(mode)`가 포켓몬 모드인지 판별. `pool()`이 모드에 따라 `C` 또는 `P`를 돌려주고, `byLv()`·`options()`는 `pool()`을 쓴다.
- `options()`: 포켓몬 6단계부터는 타입이 같은 포켓몬을 먼저 오답으로 고른다.
- 정답 카드: 포켓몬 모드는 `타입 · 분류`를 보여 준다. 도감 설명 문장은 저작권 때문에 넣지 않음.
- 목록 만드는 스크립트와 원본 데이터: `~/pokemon-quiz/` (`build_list.py`, `pokemon.tsv`, `poke.txt`). 기획서: 포켓몬 이름 맞추기 퀴즈 PRD(claude.ai 문서).

## 4. 이미지 출처
- 명소 사진: **위키데이터(P18) + 위키백과(한국어/영어)** 400px 썸네일. 총 194장.
- 라이선스: 위키미디어(CC0/PD/CC-BY-SA 혼재). 공개 사이트이므로 **출처 표기 의무** 있음(현재 미표기 — 개선 여지).

## 5. 작업 규칙
- `flag-quiz.html`은 배포본 자체. 수정하려면 원본을 직접 편집하거나 재빌드.
- `images/` 폴더: 게임과 같은 위치(루트) 기준 상대경로 `images/xx.jpg`.
- firebaseConfig는 공개 키 → 비밀 취급 불필요. 실제 보안은 Firestore 규칙으로.
- 파일 수정은 사람(형) 승인 후. 검증자는 수정 금지.

## 6. 배포
```bash
# deploy 저장소에서
git pull --rebase origin main
cp <새 flag-quiz.html> ./flag-quiz.html
cp <새 images>/*.jpg ./images/
git add flag-quiz.html images/
git commit -m "..."
git push origin main
```
- GitHub Pages 반영까지 약 1~2분.
