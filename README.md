# ⏱️ 몰입의 시간 (Flow Time)

표정으로 읽고 AI가 공감하는 스마트 집중 도우미
2026학년도 한신대학교 감성컴퓨팅 기말 과제 — 멀티모달 정서 인터랙션 AI (Affective Loop)

🔗 **배포 주소**: https://pchanj.github.io/korean-poetry-emotion-map2/

## 주요 기능

- **표정 인식**: MediaPipe로 468개 얼굴 랜드마크와 52종 Blendshape를 분석해 6가지 감정 확률 계산
- **Russell 2D 정서 모델**: Valence(긍정-부정) · Arousal(각성) 좌표와 이동 궤적 시각화
- **언어-비언어 불일치 탐지**: 입력한 말과 표정이 다르면 감지하고 AI 응답 톤을 변경
- **인강 집중 알림**: 졸음·시선 이탈·하품·자리 비움이 이어지면 휴식 알림과 영상 자동 일시정지
- **집중·휴식 타이머와 기록**: 날짜별 집중 시간, 7일 리포트, 감정 타임라인, CSV 로그
- **AI 코치**: Gemini 2.5 Flash(빠른 버전) / 2.5 Pro(정밀 버전) 선택, 음악·간식·컬러·시·일기 추천

## 사용 방법

1. 위 배포 주소에 접속하고 **카메라 권한을 허용**합니다.
2. 카메라가 없으면 수동 감정 시연 버튼으로 체험할 수 있습니다.
3. AI 코치를 쓰려면 [Google AI Studio](https://aistudio.google.com)에서 발급한 **Gemini API 키**를 설정 탭에 입력합니다. 키가 없어도 표정 감지, 타이머, 기록은 동작합니다.

## 개인정보 및 안내

- 카메라 영상과 얼굴 랜드마크는 브라우저 안에서만 분석하며 서버로 전송·저장하지 않습니다.
- API 키와 집중 기록은 사용자의 브라우저(localStorage)에만 저장됩니다.
- 본 서비스는 집중과 기분 전환을 돕는 보조 도구이며 전문 심리상담·의료 진단을 대체할 수 없습니다.

## 기술 스택

HTML5 · Vanilla JavaScript · MediaPipe Face Landmarker · Google Gemini API · Chart.js · GitHub Pages
