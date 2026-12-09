# 감정 프리즘 (Emotion Prism)

발표·면접·시험을 앞둔 대학생을 위한 **100% 온디바이스 멀티모달 정서 케어 AI** 웹 애플리케이션입니다.  
웹캠 안면 표정 분석(MediaPipe 478 랜드마크)과 대화 텍스트의 감정 불일치를 실시간으로 포착하고, 7가지 감정에 맞춰 음악·메뉴·행운의 색·즉석 시·호흡 가이드·감정 일기 서재를 제공합니다.

## 프로젝트 구조
```text
emotion-prism/
├── index.html                                  # 메인 웹 애플리케이션 (밤샘 서재 UI · 탭 스튜디오)
├── assets/
│   ├── study_mood_lamp.jpg                     # 밤샘 서재 무드등 배경 이미지
│   └── lucky_color_amber.jpg                   # 행운의 색 컬러 테라피 이미지
├── docs/
│   └── 2026_감성컴퓨팅_기말과제_보고서_완성본.docx  # 기말 프로젝트 보고서
└── README.md
```

## 실행 방법 (`git clone` 후 바로 실행)
웹캠(`getUserMedia`)과 MediaPipe 모듈은 보안상 로컬 HTTP 서버 환경에서 실행해야 정상 동작합니다.

```bash
git clone https://github.com/yooyooej-bot/emotion-prism.git
cd emotion-prism

# Python 내장 서버로 실행 (별도 설치 불필요)
python3 -m http.server 8000
```
브라우저에서 `http://localhost:8000`으로 접속하면 바로 사용할 수 있습니다.  
(GitHub 저장소의 **Settings → Pages → Branch: main**을 활성화하면 웹 링크로도 바로 배포됩니다.)

## 주요 기능
- **실시간 안면 감정 인식**: MediaPipe Face Landmarker(478 랜드마크 · 52 Blendshapes), 웹캠 시작/중지, 무표정 기준선 보정, 7종 시뮬레이션 프리셋
- **Russell 2D 정서 나침반 & 시계열 그래프**: Valence-Arousal 실시간 좌표 추적 및 Chart.js 감정 변화 추이(CSV 내보내기 지원)
- **말-표정 불일치(Incongruence) 탐지 & 공감 챗봇**: 감정 은폐·억지 미소 등 4가지 상태 판별, 동적 System Prompt 인젝션 뷰어, 100% 로컬 맥락 공감 엔진
- **7색 감정 맞춤 케어 도구**: ISO 2단계 음악 추천, 감정별 푸드 메뉴, 행운의 색, 4행 즉석 시, 4-7-8 호흡 가이드, **감정 일기 서재**(`localStorage` 책장·양장 다이어리)
- **프라이버시 & UX**: **화면 잠금·비밀번호 설정**, **밤샘 서재 무드등 밝기 조절**, **6종 다크 테마 & 커스텀 컬러 스튜디오**
