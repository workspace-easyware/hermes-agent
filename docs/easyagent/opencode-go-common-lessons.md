# OpenCode Go 공통 운용 교훈 (2026-12-28 메인 세션 정리)

모델별 특성이 다르고, 같은 모델 안에서도 등급(flash/본판/pro)마다
특성이 다를 수 있어 교훈은 모델·등급별 파일로 분리한다(사용자 지시 2026-12-28).
이 파일은 모델과 무관한 공통 운용(엔드포인트·헤더·토큰·루프 구조)만 담는다.
등급별 파일: [kimi-k3.1-pro](opencode-go-kimi-k3.1-pro-lessons.md) ·
[deepseek-v4.1-flash](opencode-go-deepseek-v4.1-flash-lessons.md) ·
[glm-5.3](opencode-go-glm-5.3-lessons.md) ·
[glm-5.3-flash](opencode-go-glm-5.3-flash-lessons.md) ·
인덱스 [opencode-go-lessons.md](opencode-go-lessons.md)

## 공통 운용 (실증)
- 엔드포인트: OpenAI 호환 `https://opencode.ai/inference/go/openai/v1/chat/completions`.
- `x-opencode-session: ses_<고정값>` 헤더가 필요하다. 계정·용도별로 고정 세션 ID를
  정해 재사용한다(호출마다 새로 만들지 않는다). 키 값은 채팅·문서에 남기지 않고
  보안 입력/서버 파일(600)로만 둔다.
- reasoning 토큰이 `max_tokens`에 합산된다. 작게 잡으면 본문이 잘린다.
  `max_tokens`는 8192~16384 권장. 적용 조건: reasoning 모델(Kimi·GLM·DeepSeek 전부).
  제외: 짧은 분류·추출 패킷은 실측 후 낮춰도 되나, 잘림이 보이면 먼저 이 값부터 올린다.
- 구독은 월 $10, 갱신 2027-01-26(2026-12-27 전달 정보, Merlin 직접 검증 아님).
  모델별 월 한도가 따로 있으니 라우팅 때 한도 소진을 같이 본다.
- 실증 범위 주의: 2026-12-28 기준 개발용 교훈 문서는 Solar Pro 4만 축적돼 있고,
  Kimi·GLM·DeepSeek(Go)는 개발 패킷 실증이 아직 얇다. 배치마다 등급별로
  1샷 통과율·평균 소요 시간을 재서 각 등급 파일에 갱신한다.
  모델당 100회 이상 써야 안정화돼 성능이 나오기 시작한다는 것이 사용자 기준이며,
  횟수는 등급별로 따로 센다.

## 루프 적용 원칙 (Solar 루프에서 검증된 구조를 그대로)
- 머리(강한 모델)가 선정·명세·최종 판정, Go 모델은 손발. 하드 게이트
  (구문·표면·import·합성 행동 테스트) 통과 전에는 합격으로 보지 않는다.
- 자가수정 최대 2회, 실패 출력(stderr)을 직전 최고 버전에 붙여 최소 수정.
  백지 재시도 금지.
- 교훈은 모델·등급별 문서로 분리해 프롬프트 앞단에 고정 프리픽스로 주입한다
  (KV 캐시 프리필 대용, prefix 캐시 재사용). 문서당 최대 30줄 유지,
  새 교훈은 실증 배치·수치와 적용/제외 조건을 함께 기록한다.
- 규칙을 바꾸면 고정 held-out 패킷으로 1샷 통과율 회귀를 검증하고,
  기준선보다 떨어지면 채택하지 않는다.
- 명세·핸드오프는 [HARD_REQUIREMENT]·[VERIFIED_FACT]·[OPEN_QUESTION]·
  [DO_NOT_ASSUME] 4블록으로 쓴다. 산문 핸드오프는 요구사항을 제안으로
  왜곡한다(16.8% 실측, 2026-12-26).
- 소설 글쓰기용 모델 추천은 이 문서 범위에서 제외한다(별도 기록 참조).
