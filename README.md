# Genimage 사용 가이드 (v0.1.3)

![Genimage 가이드 표지](images/cover-genimage-guide.jpg)

Genimage는 Chrome 브라우저 사이드패널에서 이미지 프롬프트를 칩 선택 방식으로 조립하고, 로그인된 Gemini, ChatGPT, Google Flow 탭에 전송하는 개인용 Chrome 확장 프로그램(MV3)입니다. 별도 API 키는 필요하지 않습니다.

- 지원 브라우저: Chrome 114 이상
- 저장 위치: 설정과 전송 히스토리는 모두 로컬 `chrome.storage.local`에 저장됩니다.
- 버전 기준: v0.1.3

## 한글 지원 범위

| 구분 | 지원 여부 | 설명 |
|---|---|---|
| 확장 프로그램 UI(메뉴, 칩, 안내) | 지원 | 한국어(`KO`)가 기본값입니다. 상단 `KO`/`EN` 버튼으로 영어로 전환할 수 있습니다. |
| 프롬프트 자유 텍스트 입력 | 지원 | 각 블록 아래 자유 텍스트 입력란에 한국어로 장면을 적을 수 있습니다. 카메라와 조명 용어는 영문으로 적을 때 모델이 정확히 반영하는 경우가 많습니다. |
| 이미지 안의 한글 글씨 생성 | 조건부 지원 | `Text & Labels`에서 언어를 한국어로 고르고 `한글 정확도 강제` 토글을 켜면 `정확한 한글, 난독 금지` 지시가 프롬프트에 들어갑니다. 생성 모델 특성상 긴 문장은 자모가 깨질 수 있으므로 짧은 제목이나 키워드에만 쓰는 편이 낫습니다. 글자가 필요 없으면 `텍스트 없음`을 선택하세요. |

---

## 1. Chrome 확장 프로그램 설치 방법

Genimage는 Chrome 웹 스토어 대신 배포용 ZIP 패키지(`genimage-X.Y.Z.zip`)를 내려받아 개발자 모드로 설치합니다. 배포본에는 실행에 필요한 파일(`manifest.json`, 번들된 JS, 데이터, 아이콘)만 들어 있어 Node.js 같은 빌드 도구가 필요 없습니다.

### 1단계. 배포 ZIP 내려받기 및 압축 해제

1. [Releases](https://github.com/eyspark/genimage-releases/releases/latest)에서 최신 버전의 `genimage-0.1.3.zip` 파일을 내려받습니다.
2. 원하는 폴더(예: `C:\Extensions\genimage` 또는 `~/Extensions/genimage`)에 압축을 풉니다.
3. 압축을 푼 폴더 안에 `manifest.json` 파일이 바로 있는지 확인합니다.

### 2단계. Chrome 개발자 모드 켜기

1. Chrome 주소창에 `chrome://extensions`를 입력하고 이동합니다.
2. 오른쪽 위의 `개발자 모드` 스위치를 켭니다.

### 3단계. 압축해제된 확장 프로그램 로드

1. 왼쪽 위의 `압축해제된 확장 프로그램 로드` 버튼을 클릭합니다.
2. 1단계에서 압축을 푼 폴더(`manifest.json`이 있는 폴더)를 선택합니다.
3. 확장 프로그램 목록에 `Genimage 0.1.3` 카드가 표시되면 설치가 끝난 것입니다.

Chrome은 압축을 푼 폴더를 계속 참조합니다. 설치 후 해당 폴더를 삭제하거나 옮기지 마세요.

### 4단계. 툴바 고정 및 최초 로그인

1. Chrome 우상단 확장 프로그램(퍼즐 아이콘) 메뉴에서 Genimage 옆의 고정 아이콘을 켭니다.
2. 사용할 전송 대상 탭에 미리 로그인해 둡니다.
   - Gemini: `https://gemini.google.com/app`
   - ChatGPT: `https://chatgpt.com/`
   - Google Flow (Imagen): `https://labs.google/fx/tools/flow` (최초 1회 직접 이미지를 생성하면 이후 사이드패널에서 API로 결과를 바로 받습니다.)

설치 시 요청하는 권한은 `sidePanel`(사이드패널 표시), `storage`(로컬 저장), 호스트 권한(`chatgpt.com`, `gemini.google.com`, `labs.google`, `aisandbox-pa.googleapis.com`)입니다. 이 권한은 프롬프트 자동 입력과 결과 수신에만 사용합니다.

---

## 2. 화면 구성

툴바의 Genimage 아이콘을 클릭하면 브라우저 오른쪽에 폭 약 400px 크기의 사이드패널이 열립니다.

![초기 화면 및 사용사례 피커](images/overview-01-start-picker.jpg)

![소셜 미디어 사용사례 적용 및 칩 팝오버](images/overview-02-chips-popover.jpg)

---

## 3. 메뉴별 사용법

### 3-1. 상단 바 메뉴

| 메뉴 | 동작 |
|---|---|
| `사용사례` 드롭다운 | 13개 사용사례 중 하나를 선택합니다. 사용사례를 바꾸면 각 블록의 기본 칩과 금지 사항이 채워집니다. 현재 사용사례에 없는 옵션은 회색 비활성 칩으로 남아 전체 선택지를 확인할 수 있습니다. |
| `🕘 히스토리` | 전송을 시도할 때마다 프롬프트와 칩 상태를 로컬에 저장합니다. 목록 행을 클릭하면 사용사례, 칩, 자유 텍스트 입력란까지 복원됩니다. 하단에서 보관 개수(기본 20건, 최대 200건) 변경, 개별 삭제, 전체 삭제를 할 수 있습니다. 같은 전송 대상과 프롬프트를 연속으로 보내면 중복 저장하지 않습니다. |
| `KO` / `EN` | UI 언어를 한국어와 영어로 전환합니다. 버튼에는 현재 적용된 언어 이름이 표시됩니다. 클릭하면 설정을 저장하고 패널을 새로고침합니다. |
| `🌸 시나리오` | 스토리보드 모드입니다. `asset/scenarios/`의 다중 씬 JSON을 불러오면 상단에 씬 이동 바와 내레이션이 표시됩니다. 공통 설정(`defaults`)을 유지한 채 장면별(`scenes[]`)로 프롬프트를 바꿔 Google Flow로 생성하고, 스토리보드 JSON으로 내보낼 수 있습니다. |

### 3-2. 노트북 6개 입력 블록

각 블록은 위쪽 옵션 칩과 아래쪽 자유 텍스트 입력란으로 나뉩니다. 칩으로 구조를 고르고 자유 텍스트 입력란에 구체적인 장면 설명을 추가합니다.

| 블록 | 포함 옵션 및 동작 규칙 |
|---|---|
| Subject (주제) | 주제 유형(`subjectKind`, 다중 선택), 인물(국적, 성별, 나이), 국가와 자연/도시/휴양지 세부 분류 및 명소 체인, 건축/실내 공간으로 구성됩니다. `국가` 칩은 주제 유형에 `자연/풍경`, `도시/거리`, `휴양지` 중 하나가 들어 있을 때만 활성화됩니다. `나이` 슬라이더는 `성별`을 골랐을 때만 활성화됩니다. 47개국, 428곳 명소는 선택한 국가와 세부 분류에 맞춰 필터링됩니다. |
| Composition (구도) | 중앙 히어로, 3분할, 1점/2점 투시, 샷 유형, 분위기 등 화면 배치를 정합니다. `product`만 선택하면 기기 프레임을 뺀 평면 UI 구도로 자동 조정됩니다. |
| Visual Style (스타일) | 사진, 시네마틱, 수채화, 일러스트 같은 스타일(다중 선택), 카메라/렌즈, 필름 스톡, Look 모디파이어(필름 그레인, 하이라이트 할레이션 등)를 조합합니다. 선택지가 8개 이하인 항목은 팝오버 대신 인라인 토글 칩으로 표시됩니다. |
| Text & Labels (텍스트) | 이미지 안에 넣을 언어(30개 언어), 텍스트 배치, `한글 정확도 강제` 토글을 제공합니다. Subject에서 국가를 고르면 해당 국가 언어가 자동으로 선택되며, 사용자가 직접 바꾸면 자동 변경이 잠깁니다. `텍스트 없음(no readable text)`을 고르면 텍스트 배치와 `한글 정확도 강제` 칩이 비활성화됩니다. |
| Aspect & Format (포맷) | 비율(`1:1 정사각`, `4:5 세로`, `3:4 세로`, `4:3`, `16:9 가로`, `9:16 세로`, `3:2`, `21:9`, `2.39:1`), 품질(`2K`, `4K`, `8K`), 단일 출력 강제 토글을 고릅니다. 블로그 표지나 썸네일은 `16:9`, 본문 삽화는 `4:3` 또는 `1:1` 비율이 맞습니다. |
| Pitfalls (피해야 할 것) | 워터마크, 깨진 텍스트, 슬라이드 레이아웃, 가짜 아이디 같은 제외 요소를 관리합니다. 일부 사용사례에는 최소 선택 개수(`min`)가 걸려 있어 `지우기`를 눌러도 기본 금지 항목이 남습니다. 팝오버 하단 `+ 직접 입력...`으로 항목을 추가할 수 있습니다. |

### 3-3. 전송 미리보기 및 하단 액션 바

| 메뉴 | 동작 |
|---|---|
| `전송 미리보기` (접이식) | 제목을 눌러 접거나 펼칩니다. 읽기 전용이며 위 6개 블록을 바꿀 때마다 실제 전송될 프롬프트가 갱신됩니다. 수정은 위쪽 칩과 자유 텍스트 입력란에서 합니다. |
| `🎲 랜덤` | 현재 선택한 사용사례 안에서 스타일, 구도, 분위기 칩을 무작위로 다시 고릅니다. 직전 상태는 `Ctrl+Z`(Mac: `Cmd+Z`)로 1단계 되돌릴 수 있습니다. |
| `주제 고정` | 체크한 상태로 `🎲 랜덤`을 누르면 Subject 블록(선택한 주제 칩과 자유 텍스트 입력란)을 유지하고 나머지 블록만 바꿉니다. |
| `복사` | 조합된 최종 프롬프트를 클립보드에 복사합니다. |
| 전송 대상 드롭다운 | `Gemini`, `ChatGPT`, `Flow` 중 하나를 고릅니다. `Gemini`와 `ChatGPT`에는 블록 라벨이 포함된 LLM 구조 프롬프트를 보냅니다. `Flow`에는 라벨을 제거하고 금지 사항을 `negative`로 분리한 이미지 모델용 프롬프트를 API로 보냅니다. |
| `전송 ↗` | 선택한 전송 대상 탭을 찾아 프롬프트를 입력하고 전송합니다. 열려 있는 탭이 없으면 새 탭을 열어 로딩을 기다린 뒤 보냅니다. Flow 결과 이미지는 사이드패널 하단 카드에 표시되며 다운로드와 `🌀 미로 변환`(풀 수 있는 미로 SVG 생성) 버튼을 제공합니다. |
| `자동 전송` | 기본값(체크)은 붙여넣기 후 자동 제출입니다. 체크를 해제하면 입력창에 붙여넣기만(`pasted_only`) 하고 멈추므로 내용을 수정한 뒤 직접 보낼 수 있습니다. `Flow`에는 적용되지 않습니다. |

### 3-4. 키보드 단축키

- `Tab` / `Shift+Tab`: 다음 또는 이전 블록의 자유 텍스트 입력란으로 이동
- `Ctrl+/`: 현재 블록의 첫 번째 칩으로 포커스 이동
- `←` / `→`: 같은 블록 안에서 활성화된 칩 간 이동
- `Esc`: 열린 사용사례 피커, 히스토리, 시나리오, 칩 팝오버를 닫고 원래 버튼으로 포커스 복귀

### 3-5. 지원하는 13개 사용사례

| 사용사례 | 용도 |
|---|---|
| 프로필 / 아바타 (`profile-avatar`) | 프로필 사진, 셀카, 캐릭터 아바타 단일 컷 |
| 소셜 미디어 (`social-media`) | 인스타그램, X, 블로그, 스레드 단일 컷 |
| 인포그래픽 / 교육용 시각자료 (`infographic-educational`) | 데이터, 개념, 과정을 한 장으로 정리 |
| YouTube 썸네일 (`youtube-thumbnail`) | 고대비, 큰 헤드라인, 표정 강조 컷 |
| 만화 / 스토리보드 (`comic-storyboard`) | 단일 패널, 캐릭터 시트, 다중 패널 |
| 제품 마케팅 (`product-marketing`) | 캠페인 키비주얼, 광고 포스터, 랜딩 히어로 |
| 전자상거래 메인 이미지 (`ecommerce-main`) | 상세 페이지 팩샷, 라이프스타일, 분해도 |
| 게임 에셋 (`game-asset`) | 캐릭터 시트, 아이템 카드, 스플래시 아트 |
| 포스터 / 전단지 (`poster-flyer`) | 이벤트 및 전시 포스터, A4/B2 전단지 |
| 앱 / 웹 디자인 (`app-web-design`) | 앱 목업, 웹 랜딩 페이지, 디자인 시스템 |
| 조선시대 사극 (`joseon-dynasty`) | 시대, 계급, 배경, 진경산수화, 풍속화, 민화 |
| 미로 퍼즐 (`maze-puzzle`) | 미로 아트와 Flow 결과의 미로 SVG 변환 |
| 어반스케치 (`urban-sketch`) | 펜과 수채화 기반 도시 풍경 스케치 |

---

## 4. 입력 예제 1: 서울 동네 카페 사진 (`소셜 미디어`)

블로그 표지나 SNS 피드에 쓸 카페 창가 사진 프롬프트를 조립하는 과정입니다.

![예제 1 서울 카페 사이드패널 입력 요약](images/example-01-panel.jpg)

`소셜 미디어` 사용사례의 기본 주제 유형(`subjectKind`)은 `인플루언서/모델`입니다. 인물 없이 카페 풍경과 소품만 나오게 하려면 주제 유형 팝오버에서 `인플루언서/모델`을 해제하고 `음식/음료`나 `도시/거리`를 고르세요.

### 조합된 프롬프트

LLM 전송용(`Gemini`, `ChatGPT`):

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

이미지 모델 전용(`Google Flow`, 블록 라벨 제거 및 Negative 분리):

- Positive: `Influencer/model, a quiet Seoul neighborhood cafe wooden table with a ceramic latte cup and an open notebook by the window, Centered hero (feed), thumb-stoppable, single focal point, photorealistic, cinematic film still, warm soft morning daylight, natural film grain, shallow depth of field, No text, 16:9, 4K resolution, single finished post, not a carousel sheet`
- Negative: `carousel or slide-deck layout, watermarks / stock-photo logos, gibberish / placeholder text, fake handle or fake username, no text, no letters, no watermark`

### 생성 결과

![서울 카페 예제 생성 이미지](images/example-01-cafe.jpg)

---

## 5. 입력 예제 2: 북촌 한옥마을 어반스케치 (`어반스케치`)

펜 선과 수채화 채색으로 표현한 북촌 한옥마을 골목 일러스트 예제입니다.

![예제 2 북촌 한옥마을 어반스케치 입력 요약](images/example-02-panel.jpg)

### 조합된 프롬프트

LLM 전송용(`Gemini`, `ChatGPT`):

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

### 생성 결과

![북촌 한옥마을 어반스케치 생성 이미지](images/example-02-urban-sketch.jpg)

---

## 5-1. 칩 선택만으로 만든 5종 앨범

자유 텍스트 입력란을 비우고 사용사례와 옵션 칩만 조합해 만든 결과물 5종입니다. 아래 프롬프트는 Google Flow API 형식(`Positive` / `Negative`)으로 출력했습니다.

### 1. 인물 프로필 (`profile-avatar`)

![앨범 1 인물 프로필](images/album01.jpg)

- Positive: `Influencer/model, Korean, female, 28 years old, Head-and-shoulders, shallow depth of field, subject slightly off-center, photorealistic, cinematic film still, shot on Leica M11 with 50mm Summilux f/1.4, Kodak Portra 400, natural skin texture, soft falloff, true-to-life tones, No text, 4:5 portrait, 4K resolution, single frame, not a contact sheet, not a moodboard`
- Negative: `plastic or waxy skin texture, CGI artifacts (extra fingers, melted ears, asymmetric eyes), watermarks / stock-photo logos, moodboard / contact sheet`

### 2. 도시와 명소 (`social-media`, 국가 및 명소 체인)

![앨범 2 도시 명소 북촌 한옥마을](images/album02.jpg)

- 선택 칩: `subjectKind: urban/street`, `country: Korea`, `subCategoryUrban: historic-oldtown`, `urbanLocation: Bukchon Hanok Village, Seoul`, `Leica Q3 28mm`, `Kodak Gold 200`, `subtle film grain`, `16:9 horizontal`
- Positive: `Urban/street, Korea, Historic/old town, set in Bukchon Hanok Village, Seoul, centered single subject with negative space, diagonal leading lines, thumb-stoppable, single focal point, photorealistic, cinematic film still, shot on Leica Q3 with 28mm Summilux f/1.7, Kodak Gold 200, subtle film grain across frame, vibrant but cohesive palette, No text, 16:9 horizontal, 4K resolution, single finished post, not a carousel sheet`
- Negative: `carousel or slide-deck layout, watermarks / stock-photo logos, gibberish / placeholder text, fake handle or fake username`

### 3. 미니멀 포스터 (`poster-flyer`)

![앨범 3 미니멀 포스터](images/album03.jpg)

`poster-flyer` 사용사례는 `한글 정확도 강제`가 기본값이라 영문 헤드라인 `Genimage`와 함께 한글 정확도 지시가 그대로 포함됩니다.

- Positive: `Text/typography, Centered + negative space, headline upper 70%, info strip lower 30%, generous negative space, Apple keynote minimal, minimalism, bold flat color blocks, Huge headline, 정확한 한글, 난독 금지, 타이틀 철자 정확, 헤드라인: 'Genimage', 3:4 vertical, Print 300dpi, single finished poster, no moodboard, no grid, no series`
- Negative: `yellowed-paper / aged-parchment texture, rounded card frames, watermarks / signatures / stock-photo overlays, moodboard / grid / process sheet, gibberish / placeholder / misspelled text`

### 4. 조선시대 진경산수화 (`joseon-dynasty`)

![앨범 4 조선시대 진경산수화](images/album04.jpg)

- 선택 칩: `wide cinematic shot`, `melancholic, contemplative silence`, `Jingyeong sansuhwa (true-view landscape)`, `soft morning fog`, `desaturated ink tones`, `textured hanji paper grain`, `16:9 cinematic widescreen`
- Positive: `historical figure / portrait, Late Joseon - 18-19th C, Korean historical drama scene, cinematic, Wide cinematic, melancholic, contemplative silence, cinematic composition, emotional storytelling, photorealistic, cinematic film still, Jingyeong sansuhwa - true-view, soft morning fog, diffused light, Ink & earth - desaturated, ultra detailed, authentic Korean period aesthetics, 16:9 - cinematic, textured hanji paper grain, cinematic composition`
- Negative: `chinese architecture, pagoda, japanese kimono, samurai, torii gate, CGI artifacts (extra fingers, melted fabric), modern objects, electricity poles, cars`

### 5. 제품 마케팅 (`product-marketing`)

![앨범 5 제품 마케팅 팩샷](images/album05.jpg)

- Positive: `Product, Pack-shot + tagline, product occupies 40-60% of frame, photorealistic, premium editorial, high-end studio lighting, No text, 4:5 portrait, 4K resolution, single composed key visual, not a moodboard, not a grid of options`
- Negative: `invented brand logos, gibberish text on packaging, watermarks / stock-photo logos, cheap plastic feel / low-end CGI, lorem ipsum placeholder text`

---

## 6. 외부 프로젝트에서 재사용하기

v0.1.3부터 Chrome을 실행하지 않고 Node ESM 또는 CLI로 프롬프트 조립 엔진을 호출할 수 있습니다.

Node ESM:

```js
import { listTemplates, composeFromSpec } from "genimage/compose";
```

CLI (Python, Go 등 언어 무관):

```bash
node bin/genimage-compose.mjs --list-templates
echo '{"templateId":"social-media","format":"image","defaults":{},"scenes":[]}' | node bin/genimage-compose.mjs
```

---

## 7. 자주 묻는 질문

**Q. `전송 ↗`을 눌렀는데 응답이 없거나 실패로 표시됩니다.**  
전송 대상 탭(Gemini 또는 ChatGPT)이 로그인되어 있고 이미지 생성 가능한 모델이 선택되어 있는지 확인하세요. 탭이 처음 열리는 중이면 5~15초 기다린 뒤 다시 시도하거나 `복사` 버튼으로 직접 붙여넣을 수 있습니다.

**Q. Cloudflare 인증 안내가 뜹니다.**  
ChatGPT 탭으로 이동해 화면의 사람 확인을 완료한 뒤 다시 전송하세요.

**Q. `국가`나 `나이` 칩이 회색으로 비활성화되어 있습니다.**  
의존 조건 때문입니다. `국가`는 주제 유형(`subjectKind`)에 자연, 도시, 휴양지가 포함될 때 활성화됩니다. `나이`는 `성별`을 선택했을 때 활성화됩니다.

**Q. Chrome을 재시작하면 작업하던 내용이 사라지나요?**  
현재 상태, 사용사례, 시나리오 위치, 히스토리는 `chrome.storage.local`에 저장되어 다시 열어도 복원됩니다.

---

## 8. 사용 전 안내 및 라이선스

개인 비상업적 용도 전용 확장 프로그램입니다. 모든 설정과 전송 히스토리는 사용자 PC의 `chrome.storage.local`에만 저장되며 외부 서버로 전송하지 않습니다. ChatGPT(OpenAI), Gemini(Google), Google Flow(Google) 이용 약관 준수와 생성 결과물 책임은 사용자에게 있습니다.

배포용 ZIP은 [eyspark/genimage-releases](https://github.com/eyspark/genimage-releases/releases/latest)에서 내려받을 수 있습니다. 라이선스는 MIT License(AS-IS 무보증)이며 자세한 내용은 배포 ZIP 안의 `LICENSE` 파일에 있습니다.
