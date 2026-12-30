# Genimage 완벽 사용 가이드 — Chrome 확장 프로그램 설치부터 실전 이미지 생성까지 (v0.1.3)

![Genimage 가이드 표지](images/cover-genimage-guide.jpg)

AI 이미지 생성을 하다 보면 "조명, 구도, 비율, 금지 사항(워터마크·깨진 한글 등)"을 매번 길게 다시 쓰게 됩니다. **Genimage**는 Chrome 브라우저 **사이드패널**에서 칩을 클릭하듯 프롬프트를 구조적으로 조립하고, 열려 있는 **Gemini · ChatGPT · Google Flow** 탭에 바로 전송해 주는 무료 개인용 Chrome 확장 프로그램(MV3)입니다.

- **별도 API 키 불필요**: 이미 로그인된 브라우저 탭을 그대로 활용합니다.
- **개인정보·텔레메트리 없음**: 설정과 전송 히스토리는 모두 내 PC(`chrome.storage.local`)에만 저장됩니다.
- **한글 사용 가능 여부**: **지원 ✅** (한국어 UI 기본 제공, 자유 텍스트 한글 입력 가능, 이미지 내 한글 문구 생성은 `한글 정확도 강제` 토글로 보조)
- **버전 기준**: Genimage `v0.1.3` (Chrome 114 이상)

---

### 한글 사용 가능 여부 한눈에 보기

| 구분 | 지원 여부 | 상세 안내 |
|---|---|---|
| **확장 프로그램 UI (메뉴·칩·안내)** | **완전 지원 ✅** | 한국어(`KO`)가 기본값이며, 상단 `KO`/`EN` 버튼으로 영어도 즉시 전환됩니다. |
| **프롬프트 입력 (자유 텍스트)** | **지원 ✅** | 각 블록 아래 자유 텍스트 칸에 한국어로 편하게 설명을 적어도 ChatGPT·Gemini 등이 이해하고 이미지를 생성합니다. (구체적인 사진 용어나 스타일 키워드는 영어를 섞으면 결과가 더 안정적입니다.) |
| **이미지 안에 한글 글씨 넣기** | **조건부 지원 ⚠️** | `Text & Labels`에서 언어를 **한국어**로 고르고 **`한글 정확도 강제`** 토글을 켜면 `정확한 한글, 난독 금지` 지시가 자동 삽입됩니다. 다만 생성 모델 특성상 긴 문장은 자모가 깨질 수 있으므로 **짧은 제목·키워드 위주**로 사용하고, 글자가 필요 없는 사진·삽화는 **`텍스트 없음`**을 권장합니다. |

---

## 1. Chrome 확장 프로그램 설치 방법

Genimage는 Chrome 웹 스토어 대신 **배포용 ZIP 패키지(`genimage-vX.Y.Z.zip`)**를 내려받아 **개발자 모드(압축해제된 확장 프로그램 로드)**로 설치합니다.

> **배포본에는 실행에 필요한 파일(`manifest.json`, 번들·압축된 JS, 데이터, 아이콘)만 포함**되어 있어 별도 빌드 도구(Node.js 등) 없이 바로 설치할 수 있습니다.

### 1단계. 배포 ZIP 내려받기 및 압축 해제
1. [Releases](https://github.com/eyspark/genimage-releases/releases/latest)에서 최신 버전의 **`genimage-0.1.3.zip`** 파일을 다운로드합니다.
2. 원하는 폴더(예: `C:\Extensions\genimage` 또는 `~/Extensions/genimage`)에 압축을 풉니다.
3. 압축을 푼 폴더 안에 **`manifest.json`** 파일이 바로 있는지 확인합니다.

### 2단계. Chrome 개발자 모드 켜기
1. Chrome 주소창에 `chrome://extensions` 를 입력하고 이동합니다.
2. 오른쪽 위의 **개발자 모드** 스위치를 켭니다.

### 3단계. 압축해제된 확장 프로그램 로드
1. 왼쪽 위의 **압축해제된 확장 프로그램 로드** 버튼을 클릭합니다.
2. 1단계에서 압축을 푼 **폴더**(`manifest.json`이 들어 있는 폴더)를 선택합니다.
3. 확장 프로그램 목록에 **Genimage `0.1.3`** 카드가 표시되면 설치 완료입니다.

> **설치 후 주의**: Chrome은 압축을 푼 폴더를 계속 참조합니다. 설치가 끝난 뒤 해당 폴더를 삭제하거나 다른 위치로 옮기지 마세요.

### 4단계. 툴바 고정 및 최초 로그인
1. Chrome 우상단 퍼즐 아이콘(확장 프로그램)을 눌러 **Genimage** 옆의 📌 **고정** 아이콘을 켭니다.
2. 사용할 AI 이미지 서비스 탭에 평소처럼 **미리 로그인**해 둡니다.
   - **Gemini**: `https://gemini.google.com/app`
   - **ChatGPT**: `https://chatgpt.com/`
   - **Google Flow (Imagen)**: `https://labs.google/fx/tools/flow` (최초 1회 직접 이미지를 생성해 두면 이후 사이드패널에서 API로 바로 결과를 받아올 수 있습니다.)

> **권한 안내**: 설치 시 요청되는 `sidePanel`(사이드패널 UI 표시), `storage`(히스토리·설정 로컬 저장), 사이트 호스트 권한(`chatgpt.com`, `gemini.google.com`, `labs.google`, `aisandbox-pa.googleapis.com`)은 프롬프트 자동 입력과 결과 수신 용도로만 사용됩니다. 외부 서버로 데이터를 보내지 않습니다.

---

## 2. 화면 구성 한눈에 보기

툴바의 Genimage 아이콘을 클릭하면 브라우저 오른쪽에 폭 약 400px 크기의 사이드패널이 열립니다.

![초기 화면 및 사용사례 피커](images/overview-01-start-picker.jpg)

![소셜 미디어 템플릿 적용 및 칩 팝오버](images/overview-02-chips-popover.jpg)

---

## 3. 메뉴별 상세 사용법

### 3-1. 상단 바 메뉴

| 메뉴 | 기능 및 사용 팁 |
|---|---|
| **`사용사례` 드롭다운** | 13개 템플릿 중 하나를 선택합니다. 템플릿을 바꾸면 각 블록의 기본 칩·금지 사항이 자동으로 채워지고, 해당 템플릿에서 쓰지 않는 옵션은 회색 비활성 칩으로 표시돼 전체 선택지를 한눈에 확인할 수 있습니다. |
| **`🕘 히스토리`** | 전송을 **시도할 때마다** 프롬프트와 전체 칩 상태를 자동 저장합니다. 목록 행을 클릭하면 사용사례·칩·자유 텍스트까지 통째로 복원됩니다. 하단에서 **보관 개수(기본 20건, 최대 200건)** 변경, 개별 삭제, 전체 삭제가 가능합니다. 같은 타깃·프롬프트를 연속 재전송하면 중복으로 쌓이지 않습니다. |
| **`KO` / `EN`** | 인터페이스 언어를 한국어·영어로 전환합니다. 현재 표시 중인 언어 이름이 버튼에 적혀 있으며, 클릭하면 즉시 설정이 저장되고 패널이 새로고침됩니다. |
| **`🌸 시나리오`** | 스토리보드 모드입니다. `asset/scenarios/`의 다중 씬 JSON을 불러오면 상단에 씬 이동 바·내레이션이 표시됩니다. 공통 톤(`defaults`)을 유지한 채 장면별(`scenes[]`)로 프롬프트를 바꾸며 Google Flow로 생성하고, **스토리보드 JSON 내보내기**로 전체 결과를 묶어 저장할 수 있습니다. |

### 3-2. 노트북 6개 입력 블록 (칩 + 자유 텍스트)

각 블록은 **위쪽 옵션 칩**과 **아래쪽 자유 텍스트 영역**으로 구성됩니다. 칩을 클릭해 고르면 기본 구조가 완성되고, 자유 텍스트에 구체적인 장면 묘사를 덧붙이면 됩니다.

| 블록 | 포함 옵션 및 핵심 사용법 |
|---|---|
| **Subject · 주제** | **주제 유형(`subjectKind`, 다중 선택)** → **인물(국적·성별·나이)** → **국가 → 자연/도시/휴양지 세부 분류 → 명소 체인** → **건축/실내 공간** 순서입니다.<br>• `국가` 칩은 주제 유형에 `자연/풍경`, `도시/거리`, `휴양지` 중 하나가 포함될 때만 활성화됩니다.<br>• `나이` 슬라이더는 `성별`을 선택했을 때만 활성화됩니다.<br>• 47개국·428곳 명소는 선택한 국가·세부 분류에 따라 자동 필터링됩니다. |
| **Composition · 구도** | 중앙 히어로, 3분할, 1점/2점 투시, 샷 유형, 분위기 등 화면 배치를 정합니다. `product` 단독 선택 시 기기 프레임을 뺀 풀스크린 평면 UI 구도로 자동 조정됩니다. |
| **Visual Style · 스타일** | 사진·시네마틱·수채화·일러스트 등 스타일(다중 선택), 카메라/렌즈, 필름 스톡, Look 모디파이어(은은한 필름 그레인, 하이라이트 할레이션 등)를 조합합니다. 선택지가 8개 이하인 항목은 팝오버 없이 **인라인 토글 칩**으로 바로 켜고 끌 수 있습니다. |
| **Text & Labels · 텍스트** | 이미지 안에 넣을 **언어(30개 언어)**, **텍스트 배치**, **한글 정확도 강제** 토글을 제공합니다.<br>• `Subject`에서 국가를 고르면 해당 국가 언어가 자동 선택됩니다(사용자가 직접 바꾸면 이후 자동 변경이 잠깁니다).<br>• **`텍스트 없음(no readable text)`**을 선택하면 텍스트 배치·한글 정확도 칩이 자동으로 비활성화되어 프롬프트 모순을 막아 줍니다.<br>• 한글 문구가 필요하면 **`한글 정확도 강제`**를 켜 `정확한 한글, 난독 금지` 지시를 자동 삽입하세요. |
| **Aspect & Format · 포맷** | 비율(`1:1 정사각`, `4:5 세로`, `3:4 세로`, `4:3`, `16:9 가로`, `9:16 세로`, `3:2`, `21:9`, `2.39:1`), 품질(`2K`/`4K`/`8K`), **단일 출력 강제** 토글을 고릅니다. 블로그 표지·썸네일은 `16:9`, 본문 삽화는 `4:3` 또는 `1:1`이 안정적입니다. |
| **Pitfalls · 피해야 할 것** | 워터마크, 깨진 텍스트, 슬라이드/캐러셀 레이아웃, 가짜 아이디 등 피해야 할 요소를 관리합니다. 일부 사용사례는 품질 저하를 막기 위한 **최소 선택 개수(`min`)**가 걸려 있어, `지우기`를 눌러도 기본 금지 항목은 유지됩니다. 팝오버 하단 **`+ 직접 입력...`**으로 원하는 금지어를 추가할 수 있습니다. |

### 3-3. 전송 미리보기 & 하단 액션 바

| 메뉴 | 기능 및 사용 팁 |
|---|---|
| **`전송 미리보기` (접이식)** | 제목을 눌러 접거나 펼 수 있습니다. 읽기 전용 영역이며, 위 6개 블록을 변경할 때마다 실제로 전송될 최종 프롬프트가 실시간으로 갱신됩니다. 수정은 위쪽 칩·자유 텍스트에서 하세요. |
| **`🎲 랜덤`** | **현재 선택한 사용사례 안에서** 스타일·구도·분위기 칩을 한 번에 무작위 조합합니다. 직전 상태는 **`Ctrl+Z` (Mac: `Cmd+Z`)**로 1단계 즉시 되돌릴 수 있습니다. |
| **`주제 고정`** | 체크한 상태로 `🎲 랜덤`을 누르면 `Subject · 주제` 블록(선택한 주제 칩 + 직접 쓴 주제 문장)은 그대로 유지하고 나머지 스타일·구도만 바꿔 줍니다. |
| **`복사`** | 현재 조합된 최종 프롬프트를 클립보드에 복사합니다. 다른 AI 툴에 직접 붙여넣어 쓰고 싶을 때 유용합니다. |
| **타깃 드롭다운** | `Gemini` / `ChatGPT` / `Flow` 중 전송 대상을 고릅니다. `Gemini`·`ChatGPT`는 블록 라벨이 포함된 **LLM 구조 프롬프트**를 보내고, `Flow`는 라벨을 제거하고 금지 사항을 `negative`로 분리한 **이미지 모델 전용 프롬프트**를 직접 API로 보냅니다. |
| **`전송 ↗`** | 선택된 타깃 탭을 찾아 프롬프트를 입력·전송합니다. 열려 있는 탭이 없으면 새 탭을 열고 로딩을 기다린 뒤 전송합니다. `Flow`로 받은 결과 이미지는 사이드패널 하단 카드에 바로 표시되며 다운로드 및 **`🌀 미로 변환`(실제 풀 수 있는 미로 SVG 생성)** 버튼이 제공됩니다. |
| **`자동 전송`** | 기본값(체크)은 붙여넣기 후 **자동 제출**입니다. 체크를 해제하면 입력창에 **붙여넣기만(`pasted_only`)** 하고 멈추므로, 내용을 한 번 더 검토·수정한 뒤 직접 전송할 수 있습니다(`Flow`에는 영향 없음). |

### 3-4. 키보드 단축키

- **`Tab` / `Shift+Tab`**: 다음 / 이전 블록 자유 텍스트 입력 칸으로 이동
- **`Ctrl+/`**: 현재 작업 중인 블록의 첫 번째 칩으로 포커스 이동
- **`←` / `→`**: 같은 블록 안에서 활성화된 칩 간 이동
- **`Esc`**: 열려 있는 사용사례 피커·히스토리·시나리오·칩 팝오버 닫기 및 원래 버튼으로 포커스 복귀

### 3-5. 지원하는 13개 사용사례 템플릿

| 템플릿 | 용도 |
|---|---|
| 프로필 / 아바타 (`profile-avatar`) | 프로필 사진, 셀카, 캐릭터 아바타 단일 컷 |
| 소셜 미디어 (`social-media`) | 인스타그램·X·블로그·스레드 단일 컷 |
| 인포그래픽 / 교육용 시각자료 (`infographic-educational`) | 데이터·개념·과정을 한 장으로 정리 |
| YouTube 썸네일 (`youtube-thumbnail`) | 고대비 + 큰 헤드라인 + 표정 강조 컷 |
| 만화 / 스토리보드 (`comic-storyboard`) | 단일 패널, 캐릭터 시트, 다중 패널 |
| 제품 마케팅 (`product-marketing`) | 캠페인 키비주얼·광고 포스터·랜딩 히어로 |
| 전자상거래 메인 이미지 (`ecommerce-main`) | 상세 페이지 팩샷·라이프스타일·분해도 |
| 게임 에셋 (`game-asset`) | 캐릭터 시트·아이템 카드·스플래시 아트 |
| 포스터 / 전단지 (`poster-flyer`) | 이벤트·전시 포스터, A4/B2 전단지 |
| 앱 / 웹 디자인 (`app-web-design`) | 앱 목업, 웹 랜딩 페이지, 디자인 시스템 |
| 조선시대 사극 (`joseon-dynasty`) | 시대·계급·배경·진경산수화/풍속화/민화 |
| 미로 퍼즐 (`maze-puzzle`) | 미로 아트 + Flow 결과의 **풀 수 있는 미로 SVG 변환** |
| 어반스케치 (`urban-sketch`) | 펜·수채화 현장 도시 풍경 스케치 |

---

## 4. 단계별 입력 예제 ① — 서울 동네 카페 감성 사진 (`소셜 미디어`)

블로그 표지나 SNS 피드에 어울리는 따뜻한 아침 빛 카페 사진을 만들어 봅니다.

![예제 1 서울 카페 사이드패널 입력 요약](images/example-01-panel.jpg)

> **팁**: `소셜 미디어` 기본 주제 유형(`subjectKind`)은 `인플루언서/모델`로 잡혀 있습니다. 인물 없이 카페 풍경·소품만 정확히 찍고 싶다면 주제 유형 칩 팝오버에서 `인플루언서/모델`을 해제하고 `음식/음료` 또는 `도시/거리`를 선택하세요.

### Genimage가 조합한 최종 프롬프트

**LLM 전송용 (`Gemini` / `ChatGPT`)**:
```text
SUBJECT:
Influencer/model, a quiet Seoul neighborhood cafe wooden table with a ceramic latte cup and an open notebook by the window

COMPOSITION:
Centered hero (feed), thumb-stoppable, single focal point

VISUAL STYLE:
photorealistic, cinematic film still, warm soft morning daylight, natural film grain, shallow depth of field

TEXT & LABELS:
No text

ASPECT & FORMAT:
16:9, 4K resolution, single finished post, not a carousel sheet

AVOID:
carousel or slide-deck layout, watermarks / stock-photo logos, gibberish / placeholder text, fake handle or fake username, no text, no letters, no watermark
```

**이미지 모델 전용 (`Google Flow` — 블록 라벨 제거 + Negative 분리)**:
- **Positive**:
  `Influencer/model, a quiet Seoul neighborhood cafe wooden table with a ceramic latte cup and an open notebook by the window, Centered hero (feed), thumb-stoppable, single focal point, photorealistic, cinematic film still, warm soft morning daylight, natural film grain, shallow depth of field, No text, 16:9, 4K resolution, single finished post, not a carousel sheet`
- **Negative**:
  `carousel or slide-deck layout, watermarks / stock-photo logos, gibberish / placeholder text, fake handle or fake username, no text, no letters, no watermark`

### 생성된 결과 이미지

![서울 카페 예제 생성 이미지](images/example-01-cafe.jpg)

---

## 5. 단계별 입력 예제 ② — 북촌 한옥마을 어반스케치 (`어반스케치`)

사진이 아닌 펜 선과 수채화 번짐 느낌이 살아 있는 여행 일러스트를 만들어 봅니다.

![예제 2 북촌 한옥마을 어반스케치 입력 요약](images/example-02-panel.jpg)

### Genimage가 조합한 최종 프롬프트

**LLM 전송용 (`Gemini` / `ChatGPT`)**:
```text
SUBJECT:
Urban/street, South Korea, Bukchon Hanok Village narrow alley in Seoul with traditional tiled roofs and warm autumn trees

COMPOSITION:
Eye-level, 1-pt perspective, strong eye-level perspective, confident hand-drawn linework

VISUAL STYLE:
ink line + watercolor wash (classic urban sketch), loose fountain-pen line drawing, fountain pen linework with loose watercolor washes on textured cold-press paper

TEXT & LABELS:
No text

ASPECT & FORMAT:
4:3, 4K resolution, single composed page, not multiple variants

AVOID:
photo-realistic rendering, over-saturated digital colors, gibberish text in annotations, watermarks / signatures
```

### 생성된 결과 이미지

![북촌 한옥마을 어반스케치 생성 이미지](images/example-02-urban-sketch.jpg)

---

## 5-1. 칩 선택만으로 만든 5종 앨범 (자유 텍스트 입력 없음)

직접 영문 문장을 쓰지 않아도 **사용사례와 옵션 칩만 클릭**해서 아래와 같이 전혀 다른 결의 이미지를 만들 수 있습니다.

### ① 인물 프로필 (`profile-avatar`)
![앨범 1 인물 프로필](images/album01.jpg)

- **Positive**: `Influencer/model, Korean, female, 28 years old, Head-and-shoulders, shallow depth of field, subject slightly off-center, photorealistic, cinematic film still, shot on Leica M11 with 50mm Summilux f/1.4, Kodak Portra 400, natural skin texture, soft falloff, true-to-life tones, No text, 4:5 portrait, 4K resolution, single frame, not a contact sheet, not a moodboard`
- **Negative**: `plastic or waxy skin texture, CGI artifacts (extra fingers, melted ears, asymmetric eyes), watermarks / stock-photo logos, moodboard / contact sheet`

### ② 도시 · 명소 (`social-media` — 국가→명소 체인)
![앨범 2 도시 명소 북촌 한옥마을](images/album02.jpg)

- **선택 칩**: `subjectKind: urban/street` · `country: Korea` · `subCategoryUrban: historic-oldtown` · `urbanLocation: Bukchon Hanok Village, Seoul` · `Leica Q3 28mm` · `Kodak Gold 200` · `subtle film grain` · `16:9 horizontal`
- **Positive**: `Urban/street, Korea, Historic/old town, set in Bukchon Hanok Village, Seoul, centered single subject with negative space, diagonal leading lines, thumb-stoppable, single focal point, photorealistic, cinematic film still, shot on Leica Q3 with 28mm Summilux f/1.7, Kodak Gold 200, subtle film grain across frame, vibrant but cohesive palette, No text, 16:9 horizontal, 4K resolution, single finished post, not a carousel sheet`
- **Negative**: `carousel or slide-deck layout, watermarks / stock-photo logos, gibberish / placeholder text, fake handle or fake username`

### ③ 미니멀 포스터 (`poster-flyer`)
![앨범 3 미니멀 포스터](images/album03.jpg)

- **Positive**: `Text/typography, Centered + negative space, headline upper 70%, info strip lower 30%, generous negative space, Apple keynote minimal, minimalism, bold flat color blocks, Huge headline, 정확한 한글, 난독 금지, 타이틀 철자 정확, 헤드라인: 'Genimage', 3:4 vertical, Print 300dpi, single finished poster, no moodboard, no grid, no series`
- **Negative**: `yellowed-paper / aged-parchment texture, rounded card frames, watermarks / signatures / stock-photo overlays, moodboard / grid / process sheet, gibberish / placeholder / misspelled text`

### ④ 조선시대 사극 · 진경산수화 (`joseon-dynasty`)
![앨범 4 조선시대 진경산수화](images/album04.jpg)

- **선택 칩**: `wide cinematic shot` · `melancholic, contemplative silence` · `Jingyeong sansuhwa (true-view landscape)` · `soft morning fog` · `desaturated ink tones` · `textured hanji paper grain` · `16:9 cinematic widescreen`
- **Positive**: `historical figure / portrait, Late Joseon — 18–19th C, Korean historical drama scene, cinematic, Wide cinematic, melancholic, contemplative silence, cinematic composition, emotional storytelling, photorealistic, cinematic film still, Jingyeong sansuhwa — true-view, soft morning fog, diffused light, Ink & earth — desaturated, ultra detailed, authentic Korean period aesthetics, 16:9 — cinematic, textured hanji paper grain, cinematic composition`
- **Negative**: `chinese architecture, pagoda, japanese kimono, samurai, torii gate, CGI artifacts (extra fingers, melted fabric), modern objects, electricity poles, cars`

### ⑤ 제품 마케팅 (`product-marketing`)
![앨범 5 제품 마케팅 팩샷](images/album05.jpg)

- **Positive**: `Product, Pack-shot + tagline, product occupies 40-60% of frame, photorealistic, premium editorial, high-end studio lighting, No text, 4:5 portrait, 4K resolution, single composed key visual, not a moodboard, not a grid of options`
- **Negative**: `invented brand logos, gibberish text on packaging, watermarks / stock-photo logos, cheap plastic feel / low-end CGI, lorem ipsum placeholder text`

---

## 6. 다른 프로젝트(예: 자동 블로그 작성기)에서 재사용하기

`v0.1.3`부터는 Chrome을 띄우지 않고도 Node ESM 또는 CLI로 동일한 프롬프트 조립 엔진을 호출할 수 있습니다.

- **Node ESM**:
  ```js
  import { listTemplates, composeFromSpec } from "genimage/compose";
  ```
- **CLI (Python · Go 등 언어 무관)**:
  ```bash
  node bin/genimage-compose.mjs --list-templates
  echo '{"templateId":"social-media","format":"image","defaults":{...},"scenes":[...]}' | node bin/genimage-compose.mjs
  ```

---

## 7. 자주 묻는 질문 (FAQ)

**Q. `전송 ↗`을 눌렀는데 응답이 없거나 실패로 표시됩니다.**  
대상 탭(Gemini/ChatGPT)이 로그인되어 있고 이미지 생성 가능한 모델이 선택되어 있는지 확인하세요. 탭이 처음 열리는 중이면 5~15초 정도 기다린 뒤 다시 전송하거나, `복사` 버튼으로 클립보드에 복사해 직접 붙여넣을 수 있습니다.

**Q. Cloudflare 인증 안내가 뜹니다.**  
ChatGPT 탭으로 이동해 화면의 사람 확인(인증)을 직접 완료한 뒤 다시 전송하세요.

**Q. `국가`나 `나이` 칩이 회색으로 비활성화되어 있습니다.**  
의존 조건 때문입니다. 예를 들어 `국가`는 주제 유형(`subjectKind`)에 자연·도시·휴양지가 포함될 때 활성화되며, `나이`는 `성별`을 선택했을 때 활성화됩니다.

**Q. Chrome을 재시작하면 작업하던 내용이 사라지나요?**  
아니요. 현재 상태, 사용사례, 시나리오 위치, 히스토리는 `chrome.storage.local`에 자동 저장되어 다시 열어도 그대로 복원됩니다.

---

## 8. 사용 전 안내 및 라이선스

- **개인 비상업적 용도 전용**: Chrome 웹 스토어가 아닌 개발자 모드(압축해제된 확장 프로그램 로드)로 설치합니다.
- **데이터 수집 없음**: 모든 설정·전송 히스토리는 사용자 PC의 `chrome.storage.local`에만 저장됩니다.
- **제3자 서비스 약관 준수**: ChatGPT(OpenAI)·Gemini(Google)·Google Flow(Google)의 이용 약관 준수 및 생성 결과물 책임은 사용자에게 있습니다.
- **배포 저장소**: [eyspark/genimage-releases](https://github.com/eyspark/genimage-releases/releases/latest) (`dist/` 전용 ZIP)
- **라이선스**: MIT License (AS-IS 무보증) — 배포 ZIP 내 `LICENSE` 파일 참조
