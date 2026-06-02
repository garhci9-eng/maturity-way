# 성숙으로 가는 길 · Path to Maturity

> **"성숙은 도착지가 아니라 방향입니다."**  
> *"Maturity is not a destination — it is a direction."*

<br>

## 🌱 소개 · Introduction

**성숙으로 가는 길**은 자기 이해와 성장을 위한 AI 기반 공익 웹 애플리케이션입니다.  
"당신은 앞으로 어떻게 살 것인가?"라는 핵심 질문을 처음과 마지막에 제시하며, 세 가지 층위(자기 이해 → 관계 탐구 → 삶의 방향)를 통해 사용자가 자신의 삶을 깊이 성찰하도록 돕습니다.

**Path to Maturity** is an AI-powered public benefit web application for self-understanding and personal growth.  
The app opens and closes with a core question: *"How do you wish to live from here?"* — guiding users through three layers of reflection: self-understanding → relationships → direction of life.

<br>

## ✦ 핵심 질문 · Core Questions

| 시작 Opening | 마지막 Closing |
|---|---|
| 당신은 지금 어떤 삶을 살고 있나요? | 당신은 앞으로 어떻게 살 것인가요? |
| *How are you living right now?* | *How do you wish to live from here?* |

<br>

## 🗺️ 여정의 구조 · Journey Structure

```
[1단계] 자기 이해 · Self-Understanding
   └─ 나는 어떤 사람인가? 무엇을 소중히 여기는가? 무엇이 두려운가?

[2단계] 관계 탐구 · Relationships
   └─ 나는 타인과 어떻게 연결되는가? 어떤 관계를 원하는가?

[3단계] 삶의 방향 · Direction of Life
   └─ 앞으로 어떻게 살 것인가? 어떤 일을 하며 살아갈 것인가?

[4단계] 통합 성찰 · Integration
   └─ 전체 여정의 핵심 통찰 + 마지막 질문
```

<br>

## 🛠️ 기술 스택 · Tech Stack

| 구성 | 기술 |
|---|---|
| Frontend | Vanilla HTML5, CSS3, JavaScript (ES2022) |
| AI Engine | Anthropic Claude API (claude-sonnet-4) |
| 폰트 Fonts | Cormorant Garamond, Noto Serif KR, Noto Sans KR |
| 저장 Storage | LocalStorage (browser-only, no server) |
| 배포 Deploy | Static hosting (GitHub Pages, Vercel, Netlify) |

풀스택 단일 파일(single-file fullstack) 구조로 서버 없이 바로 실행됩니다.  
*Single-file fullstack — runs directly without a server.*

<br>

## 🚀 시작하기 · Getting Started

### 바로 실행 · Quick Start

```bash
# 저장소 클론
git clone https://github.com/YOUR_USERNAME/maturity-journey.git
cd maturity-journey

# index.html을 브라우저에서 바로 열기
open index.html
```

### API 키 설정 · API Key Setup

이 앱은 Anthropic Claude API를 사용합니다.  
*This app uses the Anthropic Claude API.*

Claude.ai에서 사용할 경우 API 키가 자동으로 처리됩니다.  
자체 서버에 배포할 경우 백엔드 프록시를 통해 API 키를 보호하세요.

*When used via Claude.ai, the API key is handled automatically.  
For self-hosted deployment, protect your API key via a backend proxy.*

### GitHub Pages 배포 · Deploy to GitHub Pages

```bash
# 저장소를 public으로 설정 후
# Settings → Pages → Source: main branch / root
# index.html이 자동으로 서빙됩니다
```

<br>

## 📁 파일 구조 · File Structure

```
maturity-journey/
├── index.html          # 전체 앱 (풀스택 단일 파일)
├── README.md           # 이 문서
└── LICENSE             # MIT 라이선스
```

<br>

## 🌍 공익 선언 · Public Benefit Declaration

이 프로젝트는 **상업적 이익이 아닌 공익을 위해** 제작되었습니다.

- 광고 없음 · No advertisements
- 데이터 수집 없음 · No data collection  
- 서버 저장 없음 (브라우저 로컬만) · No server-side storage
- 무료 사용 · Free to use
- 오픈 소스 · Open source (MIT)

*This project was created for public benefit, not commercial profit.*  
*All user reflections are stored locally in the browser only — never transmitted to any server.*

<br>

## 🤝 기여하기 · Contributing

```bash
# 1. Fork this repository
# 2. Create your feature branch
git checkout -b feature/your-feature

# 3. Commit your changes
git commit -m "Add: 새로운 성찰 영역 추가"

# 4. Push to the branch
git push origin feature/your-feature

# 5. Open a Pull Request
```

기여 환영 영역 · Contributions welcome in:
- 새로운 성찰 질문 · New reflection questions
- 다국어 지원 · Multi-language support  
- 접근성 개선 · Accessibility improvements
- 오프라인 지원 · Offline support (PWA)
- 새로운 성찰 영역 · New growth domains

<br>

## 📋 로드맵 · Roadmap

- [ ] 성찰 일지 내보내기 (PDF/텍스트) · Journal export
- [ ] 다국어 지원 (영어, 일본어) · Multi-language
- [ ] PWA 오프라인 지원 · PWA offline mode
- [ ] 성장 기록 타임라인 · Growth timeline
- [ ] 그룹 성찰 모드 · Group reflection mode

<br>

## 📜 라이선스 · License

MIT License — 자유롭게 사용, 수정, 배포하실 수 있습니다.  
단, 상업적 목적으로 이 앱 자체를 판매하는 것은 공익 정신에 반합니다.

*MIT License — Free to use, modify, and distribute.  
Please preserve the public benefit spirit of this project.*

<br>

## 💛 감사의 말 · Acknowledgments

- [Anthropic](https://www.anthropic.com) — Claude AI
- 이 앱을 사용하며 자신을 탐구하는 모든 분들께  
  *To everyone who uses this app to explore themselves*

<br>

---

<p align="center">
  <strong>성숙은 도착지가 아니라 방향입니다.</strong><br>
  <em>Maturity is not a destination — it is a direction.</em><br><br>
  공익 프로젝트 · Public Benefit Project · MIT License
</p>
