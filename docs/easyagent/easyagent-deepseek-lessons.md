# DeepSeek 개발 루프 교훈 — 등급별 파일 안내

2026-12-28 준호 지시로 등급별 분리했다. 플래시와 프로 등급은 성능·실패 양상이 다를 수 있어 교훈을 따로 모은다. 이 파일에는 교훈을 더 쌓지 않는다.

- [deepseek-v4.1-flash](easyagent-deepseek-v4.1-flash-lessons.md) — Go 경로 시험 "OK" 1.4초, 개발 실증 없음
- [deepseek-v4-pro](easyagent-deepseek-v4-pro-lessons.md) — 실증 없음 (모델 목록 존재만 확인)

루프 원칙: 루프당 메인 외부 모델 1개 + grep/read는 제일 싼 모델. 루프 병행 가능. 등급 간 교훈·통과율 합산 금지. 암스테르담 로컬판은 제외.
