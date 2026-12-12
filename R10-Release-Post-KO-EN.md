# PhotoCraft R10 · ButterFly Edition

## 한국어

PhotoCraft R10은 ArtCraft Team과 기여자들이 만든 오픈소스 이미지 편집기 [PhotoCraft](https://github.com/storytold/photocraft)를 기반으로, ButterFly가 로컬 AI 편집 기능을 더한 독립 커뮤니티 포크입니다. 무료로 제공하며, 소스를 살펴보고 각자 작업에 맞게 고치거나 개선을 제안하는 분들을 환영합니다.

- **AI Fill** — 선택 영역에 오브젝트를 추가하거나 의상을 변경하고, 결과를 새 레이어로 편집할 수 있습니다.
- **Generative Expand** — 크롭으로 넓힌 영역을 생성하고 원본과 이어 붙입니다.
- **배경 제거와 피사체 선택** — 이미지 편집을 위한 마스크와 선택 영역을 만듭니다.
- **R10 레퍼런스** — Qwen 2.1에서 견본 이미지 한 장을 추가할 수 있습니다. 탐색기에서 AI Fill 창으로 끌어 넣고 프롬프트에서 `@image1`로 참조하세요. 최근 프롬프트 5개와 견본 경로 4개를 다시 선택할 수 있습니다.

Windows x64 설치용 ZIP을 모두 풀고 내부 Setup EXE를 실행하세요. 모델 가중치는 설치 과정에서 별도로 다운로드됩니다. 설치기는 디지털 서명 없이 제공되며, Windows에서 게시자 확인 경고가 표시될 수 있습니다. 릴리스에 게시된 SHA-256을 대조하고, 보안 프로그램이 구체적인 위협을 탐지하면 설치를 중단하고 이슈로 알려주세요.

Qwen Image 2.1 Turbo에는 비상업적 연구 라이선스가 적용됩니다. 모델별 출처와 조건은 배포 ZIP의 안내를 확인하세요. PhotoCraft 및 번들 구성품의 라이선스와 출처는 배포 고지에 있습니다.

## English

PhotoCraft R10 is a free, independent ButterFly community fork of [PhotoCraft](https://github.com/storytold/photocraft) by the ArtCraft Team and contributors. It adds local AI editing through ComfyUI. Forks, contributions, and reproducible issue reports are welcome.

- **AI Fill** generates edits in a selection on a new layer.
- **Generative Expand** fills the canvas added by cropping.
- **Remove Background and Select Subject** create masks and selections for editing.
- **R10 references** support one image with Qwen 2.1. Drop it into the AI Fill dialog and refer to it as `@image1`. The dialog remembers five recent prompts and four recently used reference paths.

Extract the Windows x64 ZIP and run the included installer. Setup downloads model weights separately. The installer is unsigned and may show a Windows publisher warning. Verify its SHA-256 against the release listing. If security software reports a named threat, stop and file an issue.

Qwen Image 2.1 Turbo is subject to the non-commercial Qwen Research License. See the distribution notices for upstream credits, bundled component licenses, and model sources.
