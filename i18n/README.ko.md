<p align="center">
  <img src="../images/hero-banner.jpg" alt="pic-motion · 이미지 모션 Agent Skills" width="920">
</p>

<p align="center">
<a href="../README.md">简体中文</a> · <a href="README.en.md">English</a> · <a href="README.ja.md">日本語</a> · <strong>한국어</strong>
</p>

<p align="center">
  <img alt="Agent Skill" src="https://img.shields.io/badge/Agent-Skill-7C3AED?style=flat-square">
  <img alt="License CC BY 4.0" src="https://img.shields.io/badge/License-CC%20BY%204.0-000000?style=flat-square">
  <img alt="Python 3.12+" src="https://img.shields.io/badge/Python-3.12%2B-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="FFmpeg" src="https://img.shields.io/badge/FFmpeg-Required-007808?style=flat-square&logo=ffmpeg&logoColor=white">
  <img alt="HEVC NVENC optional" src="https://img.shields.io/badge/HEVC-NVENC%20optional-E34F26?style=flat-square">
</p>

<div align="center">

# pic-motion · 이미지 모션 Agent Skills

**이미지와 배경화면을 효과 영상으로 변환해 정지된 사진을 자연스럽게 움직입니다. 디지털 아트, 소셜 미디어, 스톡 소재, 필러 클립에도 적합합니다.**

[설치](#installation) · [사용 방법](#how-to-use) · [미리보기](#previews) · [소재 팩](#companion-packs) · [FAQ](#faq)

</div>

이 저장소는 Agent Skills를 지원하는 AI 어시스턴트가 사용하는 **pic-motion Agent Skill**입니다.

소프트웨어 버전 저장소: [pic-motion](https://github.com/yaoiori/pic-motion)

---

<a id="installation"></a>
## 🚀 설치

아래 메시지를 AI 에이전트에게 보내 설치를 요청하세요.

> 이 Agent Skill을 설치해 주세요: `https://github.com/yaoiori/pic-motion-agent`.

---

<a id="how-to-use"></a>
## 🎬 사용 방법

예시: “`pic-motion` Skill로 이 이미지를 애니메이션으로 만들어 줘.”

에이전트는 이미지, 효과, 출력 설정, 환경을 확인한 뒤 렌더링합니다.

<a id="previews"></a>
### 미리보기

패키지에 효과 미리보기 영상 25개가 포함되어 있습니다. [전체 효과 보기](../pic-motion/previews/previews-index.md).

먼저 보면 좋은 추천 3개:

**인물 미세 모션 강화**

https://github.com/user-attachments/assets/0210ec4d-39df-4ba1-a4d6-91c252dfd64d

**새벽 금빛 꽃잎**

https://github.com/user-attachments/assets/64aa923a-089b-499f-9c17-9fc554137530

**유사 호 아크 리본 라이트 스윕**

https://github.com/user-attachments/assets/424c9d62-d783-4057-9556-960c5f6801d3

---

## ✨ pic-motion의 장점

- **차별화된 효과**: 절차식 애니메이션으로 일반 필터와 다릅니다. 파일 용량이 작고 자원 사용량이 적으며 별도의 그래픽카드 요구사항이 없습니다.
- **가볍고 편리한 오픈소스**: 광고 없이 가볍습니다. 모델 의존성이 없고 연산 자원이 필요하지 않으며 제작 시 토큰을 소모하지 않습니다.

---

## 🧩 기술과 환경

- **기술 키워드**: Python, NumPy, Pillow, OpenCV, FFmpeg / FFprobe, HEVC / NVENC.
- **호환성**: Skill과 미리보기는 여러 플랫폼에서 로드할 수 있습니다. 현재 데스크톱 빌드는 Windows를 대상으로 합니다. macOS / Linux 소스 또는 CLI 사용에는 Python 3.12–3.13과 FFmpeg / FFprobe가 필요합니다. iOS / iPadOS에서는 미리보기와 효과 선택이 가능하며, 렌더링에는 컴퓨터 또는 원격 환경이 필요합니다.

---

<a id="companion-packs"></a>
## 📦 추가 소재 팩

| 소재 팩 | 상태 | 위치 |
|---|---|---|
| 🎵 BGM 팩 | 짧은 음악 클립 26개 | [`companion-packs/bgm-pack`](../companion-packs/bgm-pack/) |
| 🌄 배경화면 팩 | 준비 중 | [`companion-packs/wallpaper-pack`](../companion-packs/wallpaper-pack/) |

소재 팩은 나중에 별도 저장소로 분리할 수 있습니다. BGM은 기본적으로 추가하지 않으며, 요청한 경우에만 사용합니다.

---

<a id="faq"></a>
## 💬 자주 묻는 질문 · FAQ

### 🪄 더 많은 영상 애니메이션 효과를 직접 만들고 싶어요.

AI 에이전트에게 이렇게 말하세요: “더 멋지고 화려하며 역동적이고 부드러운 XXX 효과를 원해. 먼저 설계안을 만들고 한 묶음 제작해 줘.”

### 🪄 FFrames, Remotion, Hyperframes를 함께 사용해야 하나요?

필수는 아닙니다. 이들은 코드 기반 텍스트, 그래픽, 전환 애니메이션에 더 적합합니다. pic-motion은 이미지를 중심으로 하며 정지 이미지를 자연스럽게 움직이는 데 집중합니다. 이들 도구는 나중에 폰트 타이포그래피, 제목, 추가 효과를 확장하는 데 사용할 수 있습니다. pic-motion은 AI 이미지 생성 도구로 만든 이미지 소재와 함께 사용하기에 더 적합합니다.

---

## 📄 라이선스

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), 자세한 내용은 [LICENSE](../LICENSE)를 참고하세요.
