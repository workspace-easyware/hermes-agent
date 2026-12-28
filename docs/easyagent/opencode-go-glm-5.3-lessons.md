# GLM-5.3 (OpenCode Go) 교훈 (2026-12-28 메인 세션 정리)

공통 운용은 [opencode-go-common-lessons.md](opencode-go-common-lessons.md),
GLM 계열 인덱스는 [opencode-go-glm-lessons.md](opencode-go-glm-lessons.md) 참조.
등급(본판/flash)마다 특성이 다를 수 있어 교훈은 등급별로 따로 모은다
(사용자 지시 2026-12-28). 이 파일은 `glm-5.3` 본판 전용이다.
flash 교훈은 [opencode-go-glm-5.3-flash-lessons.md](opencode-go-glm-5.3-flash-lessons.md)에 따로 기록한다.

## 상태 (정직 표기)
- 개발 패킷 개별 교훈(불합격 사유 축적)은 아직 없다. 첫 배치부터
  1샷 통과율·소요 시간·불합격 사유를 기록해 이 파일을 채운다.
- 모델당 100회 이상 써야 안정화돼 성능이 나오기 시작한다는 것이 사용자 기준이다.
  횟수는 등급별로 따로 센다(본판 사용 횟수를 flash에 합산하지 않는다).

## 라우팅 가설 (초기, 실측으로 조정)
- `glm-5.3`: 중간 난도 패킷 후보.
- 평가 계획: 중간 난도 패킷 배치에서 1샷 통과율·평균 소요 시간·자가수정
  회복률을 재고, Kimi·DeepSeek 같은 배치 수치와 비교해 라우팅을 확정한다.
  flash와 같은 패킷으로 나란히 재서 등급 차이를 수치로 남긴다.
