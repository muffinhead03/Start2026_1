# 🛠 실행 가이드 — Do Not Open The Box

처음 보는 사람도 그대로 따라 하면 게임을 실행할 수 있도록 정리한 문서입니다.  
**Steam으로 플레이하기**와 **소스 코드로 직접 실행하기** 두 가지 방법이 있습니다.

| 문서 | 링크 |
|------|------|
| 🏠 프로젝트 소개 | [README.md](README.md) |
| 🎮 Steam 상점 페이지 | [store.steampowered.com/app/4868630](https://store.steampowered.com/app/4868630/) |
| ▶ 데모 영상 | [YouTube](https://www.youtube.com/watch?v=nRWqT2FWCNg) |
| 📝 회의록 | [meeting-log.md](meeting-log.md) |

---

## 목차

1. [Steam으로 플레이하기](#1-steam으로-플레이하기)
2. [조작법](#2-조작법)
3. [AI 힌트 사용법](#3-ai-힌트-사용법)
4. [소스 코드로 실행하기 (Unity Editor)](#4-소스-코드로-실행하기-unity-editor)
5. [문제 해결](#5-문제-해결)

---

## 1. Steam으로 플레이하기

가장 간단한 방법입니다. 별도 설치나 인터넷 연결 없이 AI 힌트까지 모두 동작합니다.

### 실행 환경

| 항목 | 요구 사항 |
|------|----------|
| 운영체제 | Windows 10 이상 (64bit) / macOS (Apple Silicon) |
| 저장 공간 | 약 3GB 이상 (AI 모델 약 2.3GB 포함) |
| 추가 설치 | 없음 — AI 모델이 게임에 내장되어 있음 |
| 가격 | 무료 |

### 순서

1. [Steam 상점 페이지](https://store.steampowered.com/app/4868630/)에서 **라이브러리에 추가** 후 설치
2. 게임 실행 → 로딩 화면에서 AI 모델을 불러옵니다 (PC에 따라 수십 초 걸릴 수 있음)
3. 시작 화면의 **설정**에서 언어(한국어 · English · 日本語)와 힌트 난이도(Easy · Medium · Hard) 선택
4. **시작** → 인트로부터 플레이

---

## 2. 조작법

| 키 | 동작 |
|:---:|------|
| `W` `A` `S` `D` / 방향키 | 이동 |
| 마우스 | 시점 조작 |
| `Shift` | 달리기 |
| `Ctrl` | 숙이기 |
| `Space` | 점프 |
| `E` | 상호작용 (조사 · 줍기 · 사용) |
| 마우스 휠 | 인벤토리 아이템 선택 |
| `I` | 인벤토리 열기 / 닫기 |
| `F` | 무전기(힌트) 열기 / 닫기 |
| `Q` | 설정 열기 / 닫기 |
| `Esc` | 열린 창 닫기 · 조사 화면에서 나가기 |
| `Space` / 마우스 왼쪽 클릭 | 대사 넘기기 |

> 화면 가운데 점이 향하는 물체와 상호작용할 수 있습니다. 화면 오른쪽 아래에 주요 키가 항상 표시됩니다.

---

## 3. AI 힌트 사용법

1. 막혔을 때 `F` 키로 무전기를 엽니다
2. 힌트를 요청하면 무전기 너머 목소리가 대답합니다
   - 먼저 **관찰 문장** (예: 방금 한 행동, 지금 있는 방)이 나오고
   - 이어서 **AI 힌트** 1\~2문장이 타이핑되듯 출력됩니다
3. 힌트는 **씬마다 10회**까지 쓸 수 있고, 게임을 다시 켜면 초기화됩니다
4. 오래 막혀 있을수록 힌트가 점점 구체적으로 바뀝니다

| 설정 난이도 | 힌트 범위 |
|:---:|------|
| Easy | 처음부터 구체적인 힌트 (레벨 3\~5) |
| Medium (기본) | 막힌 정도에 따라 전 구간 (레벨 1\~5) |
| Hard | 방향만 알려주는 힌트 (레벨 1\~3) |

> 힌트가 출력되는 동안 점(...)이 움직이면 AI가 답을 만드는 중입니다. 창을 닫지 말고 잠시 기다려 주세요.

---

## 4. 소스 코드로 실행하기 (Unity Editor)

### 준비물

| 항목 | 버전 · 비고 |
|------|------------|
| [Unity Hub](https://unity.com/download) | 최신 버전 |
| Unity Editor | **6000.3.11f1** (다른 버전은 렌더링 오류가 날 수 있음) |
| [Git](https://git-scm.com/) + [Git LFS](https://git-lfs.com/) | LlamaLib 네이티브 라이브러리가 Git LFS로 관리됨 |
| 저장 공간 | 프로젝트 + AI 모델 기준 약 10GB 이상 여유 권장 |

### Step 1. 저장소 받기

Git LFS를 먼저 설치한 뒤 클론합니다. LFS 없이 받으면 LlamaLib `.dll` 파일이 비어 있어 AI 모델을 불러올 수 없습니다.

```bash
git lfs install
git clone https://github.com/muffinhead03/Start2026_1.git
cd Start2026_1
git lfs pull
```

> GitHub의 `Code → Download ZIP`은 LFS 파일을 제대로 받지 못하므로 사용하지 마세요.

### Step 2. Unity에서 프로젝트 열기

1. Unity Hub → `Add` → `Add project from disk` → 클론한 `Start2026_1` 폴더 선택
2. 에디터 버전을 **6000.3.11f1**로 지정해 열기
3. 처음 열 때는 패키지(LLMUnity 등)를 내려받고 에셋을 가져오느라 시간이 걸립니다

### Step 3. AI 모델 준비

모델 파일(`gemma-3-4b-it-Q4_K_M.gguf`, 약 2.3GB)은 용량 때문에 저장소에 포함되어 있지 않습니다. 아래 둘 중 하나로 준비합니다.

**방법 A — 에디터에서 받기**

1. `Assets/Prefabs/AI_canvas/LLM_Manager.prefab` 열기
2. LLM 컴포넌트의 모델 다운로드 메뉴에서 **Gemma 3 4B** 선택
3. 다운로드가 끝나면 모델이 자동으로 연결됩니다

**방법 B — 직접 받기**

1. [gemma-3-4b-it-Q4_K_M.gguf](https://huggingface.co/lmstudio-community/gemma-3-4b-it-GGUF/resolve/main/gemma-3-4b-it-Q4_K_M.gguf) 다운로드
2. 파일 이름을 바꾸지 말고 `Assets/StreamingAssets/` 폴더에 넣기
3. `LLM_Manager.prefab`의 모델 항목이 `gemma-3-4b-it-Q4_K_M.gguf`로 되어 있는지 확인

> 모델을 사용하려면 [Gemma Terms of Use](https://ai.google.dev/gemma/terms)에 동의해야 합니다.  
> 모델이 없어도 게임은 실행됩니다. 이 경우 힌트는 레벨별 고정 문구(폴백)로 출력됩니다.

### Step 4. 실행

1. `Assets/Scenes/NamScene/LoadingScene.unity` 열기
2. ▶ **Play**
3. 로딩 씬에서 LLM을 미리 워밍업한 뒤 시작 화면으로 넘어갑니다

> 반드시 **LoadingScene에서 시작**해야 AI 힌트가 동작합니다. 다른 씬에서 바로 Play하면 LLM이 준비되지 않아 고정 문구 힌트만 나옵니다.

### 씬 구성

| 순서 | 씬 | 경로 |
|:---:|------|------|
| 0 | 로딩 (LLM 워밍업) | `Assets/Scenes/NamScene/LoadingScene.unity` |
| 1 | 시작 화면 | `Assets/Scenes/BeforeGame/StartingScene.unity` |
| 2 | 인트로 (골동품 상점) | `Assets/Scenes/Intro/Intro.unity` |
| 3 | 인형 방 | `Assets/Scenes/Scene_Tutorial/DollSceneUpdate.unity` |
| 4 | 와인 방 | `Assets/Scenes/NamScene/NamScene 1.unity` |
| 5 | 오르간 방 | `Assets/Scenes/Scene2/Scene2.unity` |
| 6 | 아웃트로 (엔딩) | `Assets/Scenes/Intro/Outro.unity` |

> 정확한 순서와 목록은 `File → Build Profiles`의 Scene List에서 확인할 수 있습니다.

---

## 5. 문제 해결

| 증상 | 해결 방법 |
|------|----------|
| 로딩 화면이 오래 걸림 | 저사양 PC에서는 모델을 불러오는 데 시간이 걸립니다. 일정 시간이 지나면 AI 없이 게임이 먼저 시작되고, 로딩이 끝나면 그때부터 AI 힌트가 나옵니다 |
| 힌트가 늘 같은 고정 문구로만 나옴 | AI 모델을 불러오지 못한 상태(폴백)입니다. 아래 항목을 확인하세요 |
| ↳ 소스 코드 실행 시 | ① Git LFS로 받았는지 (`git lfs pull`) ② 모델 파일이 `Assets/StreamingAssets/`에 있는지 ③ LoadingScene에서 Play했는지 |
| ↳ Windows | [Microsoft Visual C++ 재배포 가능 패키지 (x64)](https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist) 설치 후 다시 실행 |
| ↳ macOS | 오래된 macOS 버전에서는 AI 라이브러리를 불러오지 못할 수 있습니다. macOS를 최신 버전으로 업데이트해 주세요 |
| 저사양 PC에서 힌트가 느림 | 내장 그래픽 · CPU만 쓰는 환경에서는 힌트 1회에 20초 이상 걸릴 수 있습니다. 응답이 너무 늦으면 자동으로 고정 문구 힌트로 바뀝니다 |

### 로그 파일 위치

문제가 계속되면 아래 로그 파일을 확인해 주세요. 게임을 다시 실행하면 덮어써지므로 문제가 생긴 직후에 복사해 두는 것이 좋습니다.

| OS | 경로 |
|----|------|
| Windows | `%USERPROFILE%\AppData\LocalLow\DefaultCompany\DoNotOpenTheBox\Player.log` |
| macOS | `~/Library/Logs/DefaultCompany/DoNotOpenTheBox/Player.log` |

> 로그에서 `[LLMClient]`, `[힌트 결과]`, `fallback=` 를 검색하면 AI 힌트가 정상적으로 동작했는지 확인할 수 있습니다.

---

<div align="center">

Team 05 규교굥 — 정혜교 · 윤민주 · 박남규 | 2026 이화여자대학교 캡스톤디자인과창업프로젝트

</div>
