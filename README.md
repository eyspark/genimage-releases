# Genimage Releases

Chrome MV3 사이드패널 **Genimage**의 **배포용 패키지(dist/ ZIP)** 전용 저장소입니다. (소스코드 미포함)

## 설치 방법

1. [Releases](https://github.com/eyspark/genimage-releases/releases/latest)에서 최신 `genimage-X.Y.Z.zip` 파일을 다운로드합니다.
2. 원하는 폴더에 압축을 풉니다. (폴더 안에 `manifest.json`이 바로 있어야 합니다.)
3. Chrome 주소창에 `chrome://extensions` 입력 후 이동합니다.
4. 우상단 **개발자 모드**를 켭니다.
5. **압축해제된 확장 프로그램 로드** → 압축을 푼 폴더를 선택합니다.
6. 툴바의 Genimage 아이콘을 고정하고, 사용할 사이트(Gemini / ChatGPT / Google Flow)에 로그인한 뒤 사용하세요.

> 설치 후에는 압축을 푼 폴더를 삭제하거나 이동하지 마세요.

## 한글 사용 가능 여부

- **UI**: 한국어(KO) 기본 지원 · 영어(EN) 전환 가능
- **프롬프트 입력**: 자유 텍스트 한글 입력 가능
- **이미지 내 한글 텍스트**: 한글 정확도 강제 토글 지원 (짧은 문구 권장)

## 안내

- 개인 비상업적 용도 전용, MIT 라이선스 (AS-IS 무보증)
- 데이터 수집 및 원격 전송 없음 (설정은 chrome.storage.local에만 저장)