<div align="center">

<br/>

<img src="images/game_logo.png" alt="Do Not Open The Box 로고" width="460"/>

# Do Not Open The Box

### 온디바이스 LLM 힌트 시스템을 탑재한 1인칭 3D 공포 방탈출 게임

<br/>

[![Steam](https://img.shields.io/badge/Steam_상점_페이지-1B2838?style=for-the-badge&logo=steam&logoColor=white)](https://store.steampowered.com/app/4868630/)
[![데모 영상](https://img.shields.io/badge/▶_데모_영상-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=nRWqT2FWCNg)
[![실행 방법](https://img.shields.io/badge/🛠_실행_방법-24292E?style=for-the-badge)](#실행-방법)
[![회의록](https://img.shields.io/badge/📝_회의록-6E5494?style=for-the-badge)](meeting-log.md)

<br/>

*Do Not Open The Box is a first-person horror escape room where a voice on a walkie-talkie guides you out.  
An on-device LLM reads how stuck you are and hints just enough — no server, no API cost, no internet required.*

</div>

<br/>

## Overview

**Do Not Open The Box**는 열지 말라는 상자를 연 뒤 낯선 방들에 갇힌 플레이어가, 무전기 너머 목소리의 도움을 받아 탈출하는 1인칭 3D 공포 방탈출 게임입니다. 2026년 12월 10일 Steam에 Windows · macOS 버전으로 **무료** 출시했습니다.

플레이어가 막혔을 때 무전기를 들면, 게임에 내장된 소형 LLM이 **지금 플레이어의 상황**에 맞는 힌트를 건넵니다. 힌트의 수위는 AI가 아니라 코드가 결정하고, AI는 그 결정을 자연스러운 문장으로 옮기는 역할만 맡습니다. 퍼즐을 스스로 푸는 재미는 지키면서, 외부 공략을 찾아 게임을 떠나는 일은 줄이는 것이 목표입니다.

| 구성 | 내용 |
|------|------|
| 🎮 게임 | Unity 6 · URP — 인트로 → 인형 방 → 와인 방 → 오르간 방 → 아웃트로, 한국어 · 영어 · 일본어 지원 |
| 🤖 AI 힌트 시스템 | Gemma 3 4B를 LLMUnity(llama.cpp)로 게임 안에서 직접 구동 — 플레이어 상태 기반 5단계 적응형 힌트 |
| 📦 오픈소스 패키지 | 인벤토리 · 방탈출 퍼즐 · AI 힌트 시스템을 Unity 패키지(UPM)로 분리해 공개 |

<br/>

## Release

<div align="center">

<a href="https://store.steampowered.com/app/4868630/"><img src="images/steam_banner.jpg" alt="Do Not Open The Box - Steam 상점 페이지" width="820"/></a>

### 🎉 2026.12.10 Steam 정식 출시

</div>

캡스톤 프로젝트로 시작해 실제 상용 플랫폼인 Steam에 정식 출시까지 마쳤습니다. 기획부터 Steamworks 심사, 빌드 업로드, 출시까지 팀이 직접 진행했습니다.

| 항목 | 내용 |
|------|------|
| 🗓 출시일 | 2026년 12월 10일 |
| 💰 가격 | **무료** |
| 💻 플랫폼 | Windows · macOS 동시 출시 |
| 🌐 지원 언어 | 한국어 · English · 日本語 |
| 🤖 AI | 게임에 LLM 내장 — 오프라인 플레이 가능, 출시 후 AI 운영 비용 0원 |
| 📜 라이선스 고지 | Gemma 이용 약관 준수 ("Built with Gemma"), 서드파티 라이선스 빌드 동봉 |

<br/>

## 실행 방법

### ▶ 플레이하기 (Steam)

| 항목 | 요구 사항 |
|------|----------|
| 운영체제 | Windows 10 이상 (64bit) / macOS (Apple Silicon) |
| 저장 공간 | 약 3GB 이상 (AI 모델 약 2.3GB 포함) |
| 추가 설치 | 없음 — AI 모델이 게임에 내장되어 있음 |

1. [Steam 상점 페이지](https://store.steampowered.com/app/4868630/)에서 게임 설치 (무료)
2. 실행 후 설정 화면에서 언어 · 힌트 난이도 선택
3. 게임 중 `F` 키로 무전기를 열고 힌트 요청

> AI 힌트는 플레이어 PC 안에서만 동작하며, 인터넷 연결 없이도 사용할 수 있습니다.  
> 처음 힌트를 요청할 때는 모델을 불러오느라 시간이 조금 걸릴 수 있습니다.

### 🛠 소스 코드로 실행하기

조작법, AI 힌트 사용법, Unity Editor에서 소스 코드로 실행하는 방법, 문제 해결은 **[실행 가이드 (Self_demo.md)](Self_demo.md)** 에 정리되어 있습니다.

<br/>

## Story

### 📦 "당신이라면 이 상자를 여시겠습니까?"
당신은 작은 골동품 상점을 운영하고 있습니다.<br/>
오픈 준비를 마친 어느 날, 한 손님이 오래된 상자 하나를 팔러 찾아옵니다.<br/>
경매에서 비싸게 구했다는 묵직한 상자, 그리고 그 위에 새겨진 단 하나의 경고.<br/>
**"이 상자를 절대 열지 마시오."**<br/>
손님이 떠나고, 상점에는 당신과 상자만 남았습니다.<br/>
당신은 이 상자를 여시겠습니까?

### 📻 "낯선 방에서 들려오는 목소리, 그 목소리를 따라 탈출하세요."
상자를 연 순간, 정신을 차려 보니 당신은 낯선 방 안에 있습니다.<br/>
그리고 무전기 너머로 누군가의 목소리가 들려옵니다.<br/>
아주 오래전부터 이곳에 있었다는 그는 물건을 만질 수도, 움직일 수도 없습니다.<br/>
문을 열고 나가는 건 오직 당신의 몫입니다.<br/>
인형 방, 와인 방, 오르간 방. 주인을 잃은 물건들로 가득한 방에서 단서를 모으고 퍼즐을 풀어 문을 여세요.<br/>
막힐 때는 무전기를 들어 보세요. 그가 지금 당신의 상황에 맞는 힌트를 건네줄 겁니다.<br/>
그리고 마지막 문을 열었을 때, 당신은 이 방들에 숨겨진 진실과 마주하게 됩니다.

<br/>

## Problem

방탈출 · 퍼즐 게임은 "막히는 순간"에 몰입이 깨집니다. 그리고 그 순간을 AI로 해결하려 하면 비용 문제가 따라옵니다.

| 대상 | 현재 겪는 어려움 |
|------|----------------|
| 🎮 플레이어 | 특정 퍼즐에서 막히면 외부 공략을 찾게 되고, 공략을 보는 순간 공포 분위기와 몰입이 함께 깨집니다. 기존 게임의 힌트는 미리 정해진 문구라 플레이어가 지금 어디서, 왜 막혔는지를 반영하지 못합니다. |
| 🛠 인디 개발팀 | 클라우드 LLM으로 맞춤형 힌트를 만들면 플레이 시간에 비례해 API 비용이 쌓이고, 출시 후에도 서버를 계속 운영해야 합니다. 인터넷이 끊기면 힌트도 사라집니다. |

게임 속 LLM은 이미 등장했지만, 대부분 클라우드 서버에 의존합니다.

| 항목 | 인조이 | 언커버 더 스모킹 건 | **Do Not Open The Box** |
|------|:-----:|:-----:|:-----:|
| 사용 모델 | NVIDIA ACE | GPT-4o | **Gemma 3 4B** |
| 사용 목적 | NPC 대화 | NPC 대화 | **힌트 제공** |
| 서비스 방식 | 클라우드 서버 | 클라우드 서버 | **플레이어 PC (온디바이스)** |
| 출시 이후 LLM 비용 | 발생 | 발생 | **없음** |
| 오프라인 플레이 | 불가 | 불가 | **가능** |

<br/>

## Background Evidence

"막히면 떠난다"는 문제가 실제로 일어나는지 베타 테스트로 직접 확인한 뒤, 그 결과를 공개 통계 · 선행 연구와 대조했습니다.

**자체 베타 테스트** <sub>2026.09.29 – 10.08 · 온라인 설문 · 참여 10명</sub>

| 결과 | 내용 | 응답 기준 |
|:---:|------|------|
| **4 / 4** | 끝까지 클리어하지 못한 테스터 전원이 "무엇을 해야 할지 몰라 막힌 적"이 **여러 번 이상** 있었다 | 미클리어 4명 |
| **3 / 4** | 클리어하지 못한 가장 큰 이유로 "무엇을 해야 하는지 알기 어려웠다", "목표가 명확하지 않았다", "AI 힌트가 충분히 도움이 되지 않았다"를 꼽았다 | 미클리어 4명 |
| **8 / 10** | 플레이 중 무전기 **AI 힌트를 1회 이상 사용**했다 | 전체 10명 |

막히는 순간은 실제로 존재했고, 테스터 대부분은 그 순간 게임 안의 힌트를 찾았습니다. 문제는 힌트가 있느냐가 아니라 **얼마나 정확한 힌트를 주느냐**였습니다.

**공개 통계 · 선행 연구**

| | 확인된 사실 (외부 연구) | 출처 |
|:---:|------|------|
| ① | **대부분의 플레이어는 게임을 끝까지 하지 않는다** — 2023·2024년 호평작 100개의 엔딩 업적 달성률 평균 **38.8%** | Digitec, 2025 |
| ② | **막힘(stuck)은 부정적 감정과 몰입 단절로 이어진다** — 게임 속 "막힘" 개념에 대한 체계적 문헌 연구 | Drey et al., CHI PLAY 2021 |
| ③ | **막힌 상태를 감지해 주는 적응형 힌트는 경험을 개선한다** — 퍼즐 게임 플레이어 30명 대조 실험에서, 적응형 힌트를 받은 그룹의 게임 경험 · 힌트 유용성 점수가 대조군보다 유의하게 높고 좌절감은 낮았다 | He et al. (CUHK-Shenzhen) |

**그래서 Do Not Open The Box는**

플레이어가 막혀서 떠나기 전에 게임 안에서 도움을 받을 수 있어야 합니다. 하지만 정답을 바로 알려주면 스스로 푸는 재미가 사라집니다. 그래서 힌트는 **플레이어가 원할 때만**, **지금 얼마나 막혀 있는지에 맞는 수위로**, **정답은 빼고** 건네도록 설계했습니다.

<sub>Sources — ① [Belancic, "Hardly anyone finishes games", Digitec, 2025](https://www.digitec.ch/en/page/hardly-anyone-finishes-games-so-why-are-they-so-long-37002) · ② [Drey et al., "To Be or Not to Be Stuck, or Is It a Continuum?", Proc. ACM HCI (CHI PLAY), 2021](https://doi.org/10.1145/3474656) · ③ [He, Zhu & Cai, "An Adaptive Hint System for Puzzle Games: A Multimodal-based Approach", CUHK-Shenzhen](https://faculty.washington.edu/weicaics/paper/papers/HaoHZC2022.pdf)</sub>

<br/>

## Solution

> **"판단은 코드가, 문장은 AI가"**

힌트를 얼마나 직접적으로 줄지는 `HintEngine`이 플레이어 상태를 점수로 계산해 결정하고, LLM은 그 결정과 씬 정보를 받아 1\~2문장의 힌트로 옮기기만 합니다. 정답 정보는 LLM에 넘기지 않아 스포일러를 막고, 꼭 전달돼야 하는 "관찰 문장"은 코드가 직접 만듭니다.

```
플레이어 행동 기록 → HintEngine 레벨 판단(1~5) → 프롬프트 조립 → 내장 LLM 문장 생성 → 무전기로 출력
```

소형 모델이 잘하는 일(자연스러운 표현)과 코드가 잘하는 일(정확한 판단)을 나눠, 작은 모델로도 예측 가능한 힌트 품질과 표현의 다양성을 함께 확보했습니다.

<br/>

## Key Features

| 기능 | 설명 |
|------|------|
| 📻 무전기 힌트 | `F` 키로 무전기를 열고 힌트를 요청합니다. 씬당 10회, 게임을 다시 켜면 초기화됩니다. |
| 🎚 5단계 적응형 힌트 | 힌트 이력 · 요청 방식 · 정체 시간 · 진행률 · 반복 조사 5가지 지표로 힌트 수위를 1\~5단계로 조절합니다. 오래 막힐수록 더 구체적인 힌트가 나옵니다. |
| 👀 관찰 문장 + AI 힌트 | "곰 인형을 한 번 던져봤지"처럼 플레이어가 방금 한 행동을 코드가 먼저 짚고, 이어서 LLM이 다음 방향을 제시합니다. 같은 단계를 다시 물으면 내용은 같되 다른 표현으로 답합니다. |
| ⚙️ 난이도 연동 | 설정 화면의 Easy(3\~5단계) · Medium(1\~5단계) · Hard(1\~3단계)에 따라 힌트 범위가 달라집니다. |
| 🌐 3개 언어 | 게임 UI와 AI 힌트 모두 한국어 · 영어 · 일본어로 출력됩니다. 게임 언어를 바꾸면 힌트 언어도 따라 바뀝니다. |
| 🛟 폴백 힌트 | LLM 로드에 실패하거나 응답이 늦으면(첫 글자 30초 / 글자 사이 10초 초과) 현재 단계 · 레벨에 맞는 고정 힌트로 대신합니다. 어떤 PC에서도 힌트가 끊기지 않습니다. |
| 🧩 3개의 방, 서로 다른 퍼즐 | 인형 방 · 와인 방 · 오르간 방. 레이캐스트 기반 상호작용과 인벤토리로 단서를 모으고 퍼즐을 풀어 다음 방으로 나아갑니다. |

<br/>

## Screenshots

<div align="center">

<img src="images/HintAI_UI.png" alt="AI 힌트 UI: 무전기로 힌트를 요청한 화면" width="820"/>

**AI 힌트 UI** · 무전기를 열면 남은 횟수(9/10)와 함께, 플레이어의 현재 상황에 맞춘 힌트가 출력됩니다.

<br/>

| 인형 방 | 와인 방 | 오르간 방 |
|:---:|:---:|:---:|
| <img src="images/dollScene_play.png" alt="인형 방" width="270"/> | <img src="images/Wine_Play.png" alt="와인 방" width="270"/> | <img src="images/Organ_Play.png" alt="오르간 방" width="270"/> |
| 주인을 잃은 장난감들이 흩어진 방 | 와인병과 술장이 늘어선 오래된 바 | 계단 사이에 홀로 놓인 낡은 오르간 |

</div>

## Demo

<div align="center">

<a href="https://www.youtube.com/watch?v=nRWqT2FWCNg"><img src="https://img.youtube.com/vi/nRWqT2FWCNg/hqdefault.jpg" alt="데모 영상 보기" width="640"/></a>

▶ 이미지를 누르면 YouTube에서 데모 영상이 재생됩니다.

</div>

<br/>

## AI Hint Pipeline

플레이어가 무전기로 힌트를 요청하면, 아래 흐름이 모두 플레이어 PC 안에서 처리됩니다. 외부 서버, 인터넷 연결, API 비용이 필요 없습니다.

```mermaid
flowchart LR
    A["📻 힌트 요청<br/>F키 · 씬당 10회"] --> B["🎚 HintEngine<br/>5개 지표로<br/>레벨 1~5 결정"]
    B --> C["⚙️ 난이도 보정<br/>Easy · Medium · Hard"]
    C --> D["🧩 PromptBuilder<br/>씬 정보 + 플레이어 상태<br/>+ 게임 언어"]
    D --> E["🤖 Gemma 3 4B<br/>게임 내장 LLM"]
    E --> F["💬 무전기 출력<br/>관찰 문장 + 힌트 1~2문장"]
    E -. 로드 실패 · 응답 지연 .-> G["🛟 폴백<br/>레벨별 고정 힌트"]
    G --> F

    classDef step fill:#1f1f1f,stroke:#8b0000,stroke-width:1.5px,color:#f2f2f2
    classDef ai fill:#8b0000,stroke:#ff6b6b,stroke-width:2px,color:#ffffff
    classDef fb fill:#2b2b2b,stroke:#777,stroke-dasharray:4 3,color:#cccccc
    class A,B,C,D,F step
    class E ai
    class G fb
```

| 단계 | 담당 | 하는 일 |
|------|------|--------|
| 판단 | `HintEngine` (코드) | 플레이어 상태를 점수로 계산해 힌트 수위(레벨 1\~5)를 결정 |
| 조립 | `PromptBuilder` (코드) | 정답은 빼고, 씬 정보 · 레벨 · 게임 언어로 프롬프트를 구성 |
| 표현 | Gemma 3 4B (AI) | 결정된 수위에 맞춰 1\~2문장의 자연스러운 힌트를 생성 |

<br/>

<details>
<summary><b>힌트 레벨 결정 로직 자세히 보기</b></summary>

<br/>

`HintEngine`이 플레이어 상태(`PlayerState`)를 5가지 지표로 분석해 가중합산 점수를 계산하고, 점수 구간에 따라 `hintLevel 1~5`를 결정합니다.

| 지표 | 가중치 | 주요 판단 기준 |
|------|:------:|--------------|
| 힌트 이력 점수 (체류 시간 + 힌트 횟수 + 실패 횟수) | **35%** | 플레이어 답답함 추정 |
| 힌트 요청 방식 (direct / indirect) | **25%** | 플레이어가 직접 힌트를 선택했는지 여부 (현재는 indirect 고정) |
| 정체 점수 (실패 횟수 + 체류 시간) | **20%** | 같은 자리에서 막힌 정도 |
| 진행률 (완료 단계 / 전체 단계) | **15%** | 남은 퍼즐 단계 비율 |
| 반복 조사 횟수 | **5%** | 같은 오브젝트를 3회 이상 반복 조사 |

| 점수 | 0 \~ 2 미만 | 2 \~ 3 미만 | 3 \~ 4 미만 | 4 \~ 5 미만 | 5 이상 |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 힌트 레벨 | Level 1 (가장 간접적) | Level 2 | Level 3 | Level 4 | Level 5 (가장 직접적) |

| 설정 난이도 | 힌트 레벨 범위 | 설명 |
|:--------:|:--------:|------|
| Easy | 3 \~ 5 | 첫 힌트부터 물건 이름을 분명하게 알려줌 |
| Medium (기본) | 1 \~ 5 | 점수에 따라 전 구간 사용 |
| Hard | 1 \~ 3 | 행동 · 정답 단계(4\~5)는 끝까지 보여주지 않음 |

</details>

> 모델 선정 과정 및 실험 결과 → [experiments/ollama-experiments/README.md](experiments/ollama-experiments/README.md)

<br/>

## Validation

### 모델 선정 — 왜 Gemma 3 4B인가

게임 힌트에 맞는 모델을 고르기 위해 같은 프롬프트로 1B와 4B 모델을 비교했습니다. (2026.04)

| 평가 항목 | Gemma 3 1B | **Gemma 3 4B** |
|------|:---:|:---:|
| 문장 수 제한 (1\~2문장) | ❌ 3\~5문장 초과 빈번 | ✅ 대체로 준수 |
| 힌트 레벨 반영 | ❌ 레벨 차이 거의 없음 | ✅ 레벨에 따라 강도 차별화 |
| 씬 정보 활용 | ❌ 일반적인 힌트에 그침 | ✅ 방 안의 물건 · 구조 기반 힌트 |
| 공포 분위기 유지 | ❌ 안내원 말투 | ✅ 불길한 분위기 유지 |
| 언어 안정성 | ❌ 영어 단어 혼입 | ⚠️ 간헐적 이물질 → 후처리로 제거 |

### 응답 속도

| 환경 | 힌트 1회 응답 시간 | 비고 |
|------|:---:|------|
| macOS · Apple Silicon | **약 1.9 \~ 3.0초** | 인형 · 와인 · 오르간 3개 씬 측정 (2026.09) |
| Windows 저사양 (i3-1115G4 · RAM 8GB · 내장 그래픽, CPU 전용) | 약 17 \~ 27초 | 대기 중 점 애니메이션 표시, 지연 시 폴백 |

> 토큰 스트리밍으로 첫 글자가 나오는 즉시 타이핑을 시작하고, 관찰 문장을 먼저 출력하는 동안 LLM 요청을 미리 보내 체감 대기 시간을 줄였습니다.  
> 전체 실험 기록 → [experiments/ollama-experiments/](experiments/ollama-experiments/README.md)

<br/>

### 베타 테스트 — 피드백으로 고친 것

<sub>2026.09.29 – 10.08 · 테스터 10명 (Windows 9 · macOS 1, 내장 그래픽부터 고사양 GPU까지)</sub>

| 지표 | 결과 |
|------|:---:|
| 끝까지 클리어 | 6 / 10명 |
| AI 힌트 사용 | 8 / 10명 |
| AI 힌트를 기다리는 동안 몰입이 떨어졌다 (5점 척도 1\~2점 = 거의 그렇지 않다) | 7명 중 6명 |
| AI 응답 속도가 적절하거나 빨랐다 | 7명 중 5명 |
| AI 힌트가 일반 고정형 힌트보다 유용했다 (5점 척도 4점 이상) | 7명 중 4명 |
| 상황과 맞지 않는 힌트를 받은 적이 있다 | 8명 중 6명 |

대기 시간과 몰입 면에서는 온디바이스 LLM이 충분히 통한다는 걸 확인했고, 동시에 **힌트의 정확도**가 가장 큰 숙제라는 걸 알게 됐습니다. 베타 이후 피드백을 하나씩 반영했습니다.

| 베타 피드백 | 출시 버전에서 바뀐 것 |
|------|------|
| "3스테이지에서 2스테이지 와인랙 힌트가 나왔다", "이미 끝낸 단계의 힌트를 또 준다" | 씬별 진행 상태를 직접 추적해 현재 단계만 힌트로 연결, 코드가 만든 **관찰 문장**으로 방금 한 행동을 먼저 짚음 |
| "Easy인데도 힌트가 너무 추상적이다" | 설정 난이도와 힌트 레벨 연동 — Easy는 처음부터 3\~5단계의 구체적인 힌트 |
| "같은 위치에서는 같은 힌트만 준다" | 같은 단계를 다시 물으면 내용은 같되 다른 표현으로 답하도록 개선 |
| "점(...)이 움직일 때 로딩 중인지 몰라서 힌트를 끌 뻔했다" | 대기 문구 · 무전기 효과음 추가, 관찰 문장을 먼저 출력하는 동안 응답을 받아 이어서 타이핑 |
| "두 번째 방의 퍼즐 개연성이 부족하다" | 와인 방 퍼즐을 단서 흐름부터 다시 설계 |
| "AI로 무전기 인물의 캐릭터성을 살려보면 좋겠다" | 무전기 너머 조력자 캐릭터를 설정하고 인트로 · 아웃트로 대사로 이야기를 이끔 |

## Engineering Highlights

| 주제 | 내용 |
|------|------|
| 🧠 소형 LLM으로 상용 품질 내기 | 4B 모델은 지시를 여러 개 주면 일부를 빠뜨리는 경향이 있어, 판단은 코드에 맡기고 LLM에는 "하나의 명확한 지시"만 전달하도록 설계했습니다. 정답 정보는 LLM에 넘기지 않아 스포일러를 원천 차단했습니다. |
| ⚡ 체감 대기 시간 줄이기 | 로딩 씬에서 모델을 미리 워밍업하고, 토큰 스트리밍으로 첫 글자부터 바로 출력합니다. 관찰 문장을 타이핑하는 동안 LLM 요청을 먼저 보내 대기 시간을 가렸습니다. (Apple Silicon 기준 힌트 1회 약 2\~3초) |
| 🛟 어떤 PC에서도 멈추지 않기 | 베타 테스트에서 일부 PC가 모델 로딩에서 멈추는 문제를 발견해, LLM 로드 실패 · 타임아웃 시 게임은 계속 진행되고 힌트만 고정 문구로 바뀌는 폴백 구조를 만들었습니다. |
| 🔧 Gemma 4 이식 실험 | 차세대 모델 적용을 위해 LLMUnity의 네이티브 백엔드인 LlamaLib을 포크해 Gemma 4를 이식하고, Windows 크래시 버그 4건을 직접 수정했습니다. ([png401/LlamaLib `v0.2.0-gemma4`](https://github.com/png401/LlamaLib/releases/tag/v0.2.0-gemma4)) |
| 🌐 다국어 힌트 | 게임 전체 로컬라이제이션 키 시스템에 힌트 시스템을 연결해, 고정 문구와 LLM 응답 언어가 게임 언어 설정을 그대로 따릅니다. |

<br/>

## Tech Stack

| 영역 | 사용 기술 |
|------|----------|
| Engine | Unity 6 (6000.3.11f1) · URP · New Input System · TextMesh Pro |
| Language | C# |
| AI | Gemma 3 4B (Q4_K_M, 약 2.3GB) · LLMUnity · LlamaLib (llama.cpp) — 토큰 스트리밍, 로딩 씬 사전 워밍업 |
| 3D · Art | Blender · Clip Studio |
| Platform | Windows (x64) · macOS (Apple Silicon) · Steam |
| Collaboration | GitHub (이슈 · PR 템플릿, 브랜치 전략) |

<br/>

## Repository Structure

| 경로 | 내용 |
|------|------|
| `Assets/Scenes/` | 게임 씬 — 로딩 · 시작 · 인트로 · 인형 방 · 와인 방 · 오르간 방 · 아웃트로 |
| `Assets/Scripts/AI_test/Core/` | AI 힌트 판단 로직 — `HintEngine`, `PromptBuilder`, `PlayerState` 등 (게임 콘텐츠와 분리) |
| `Assets/Scripts/AI_test/Runtime/` | 힌트 런타임 — `HintManager`, `LLMClient`, 씬별 `HintBridge` · `RoomData`, 힌트 다국어 데이터 |
| `Assets/Scripts/Localization/` | 게임 전체 다국어(한/영/일) 시스템 |
| `Assets/Prefabs/` | 재사용 프리팹 (`LLM_Manager` 등) |
| `Assets/StreamingAssets/` | LlamaLib 네이티브 런타임 · 모델 파일 위치 |
| `experiments/` | AI 힌트 모델 선정 실험 · 프롬프트 버전 · 응답 로그 |
| `Licenses/` · `THIRD_PARTY_NOTICES.md` | 빌드에 함께 배포되는 서드파티 라이선스 (Gemma, LLMUnity, llama.cpp) |
| `doc/` · `meeting-log.md` | 프로젝트 문서 · 팀 회의록 |
| `AI_TRANSPARENCY.md` | AI 도구 활용 및 검수 내역 |

<br/>

## Open Source

게임에 쓴 핵심 시스템을 다른 Unity 프로젝트에서도 쓸 수 있도록 UPM 패키지로 분리해 공개했습니다.

| 패키지 | 내용 |
|--------|------|
| [HintAIPackage](https://github.com/OpenSource2026Team05/HintAIPackage) | 플레이어 상태 기반 적응형 힌트 엔진 + 온디바이스 LLM 연동 파이프라인 |
| [EscapeRoomKit](https://github.com/OpenSource2026Team05/EscapeRoomKit) | 열쇠 · 번호 잠금 · 소품 배치 등 방탈출 퍼즐 기믹 |
| [InventoryPackage](https://github.com/OpenSource2026Team05/InventoryPackage) | 아이템 획득 · 사용 인벤토리 시스템 |

<br/>

## Expansion

"판단은 코드가, 문장은 AI가" 구조와 온디바이스 LLM 파이프라인은 방탈출 게임 밖에서도 쓸 수 있습니다.

| 분야 | 활용 방향 |
|------|----------|
| 🎮 게임 산업 | 방탈출 · 포인트 앤 클릭 어드벤처 · 추리 게임 등 단서 조사와 퍼즐이 핵심인 게임의 힌트 · 가이드 시스템 |
| 🗣 오프라인 NPC | 서버 비용이나 인터넷 연결 없이 성격과 말투를 유지하며 플레이어에게 말을 거는 NPC 대화 엔진 |
| 🎓 교육 · 전시 | 학습자의 오답 패턴과 정체 시간을 보고 단계별 설명을 주는 교육용 퀴즈, 박물관 · 과학관의 오프라인 전시 안내 |

<br/>

## Journey

| 시기 | 마일스톤 |
|------|---------|
| 2026.03 | 기획 · 타깃 유저 설문 조사 |
| 2026.09 | 한이음 드림업 ICT 공모전 개발보고서 · 제작설계서 제출 |
| 2026.09 | Ollama → LLMUnity 전환, 게임 내장형 LLM 구조 완성 |
| 2026.09.29 – 10.08 | 베타 테스트 (테스터 10명) · 피드백 반영 시작 |
| 2026.10 | 캡스톤 중간 발표 · 와인 방 퍼즐 재설계 |
| 2026.11 | 캡스톤 포스터 발표 · 한/영/일 로컬라이제이션 · Steam 상점 페이지 공개 |
| 2026.12.03 | 캡스톤 졸업 발표회 |
| **2026.12.10** | **🎉 Steam 정식 출시** |

<br/>

## Team

<div align="center">

| 정혜교 | 윤민주 | 박남규 |
|:---:|:---:|:---:|
| <a href="https://github.com/muffinhead03"><img src="https://github.com/muffinhead03.png" width="120" alt="정혜교 프로필 사진"/></a> | <a href="https://github.com/mjyuung"><img src="https://github.com/mjyuung.png" width="120" alt="윤민주 프로필 사진"/></a> | <a href="https://github.com/png401"><img src="https://github.com/png401.png" width="120" alt="박남규 프로필 사진"/></a> |
| [@muffinhead03](https://github.com/muffinhead03) | [@mjyuung](https://github.com/mjyuung) | [@png401](https://github.com/png401) |
| 일정 조율, Localization 담당,<br/>인벤토리 시스템 개발, 튜토리얼 씬 개발 | 아트 에셋 제작,<br/>Raycast 기반 상호작용 시스템 개발,<br/>Organ 씬 기획 및 개발 | AI 힌트 시스템 개발,<br/>mac 버전 빌드 및 Steam 제출용 통합 담당,<br/>Wine 씬 기획 및 개발 |

지도교수: 윤명국 교수님 (이화여자대학교 · 컴퓨터공학과)

</div>

<br/>

## License

본 프로젝트의 소스 코드는 [MIT License](LICENSE) 하에 배포됩니다. 게임에 포함된 Gemma 모델은 [Gemma Terms of Use](Licenses/Gemma_Terms_of_Use.txt)를, 그 밖의 서드파티 소프트웨어는 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)를 따릅니다.

<br/>

<div align="center">

**Built with Gemma**

2026 이화여자대학교 캡스톤디자인과창업프로젝트

Team 05 규교굥 — 정혜교 · 윤민주 · 박남규

</div>
