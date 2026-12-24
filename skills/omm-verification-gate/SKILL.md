---
name: "omm-verification-gate"
description: "[omm] 완료 검증. 적대적 시나리오로 깨뜨려 보고 증거가 있을 때만 완료로 판정할 때. (ulw-qa/verification-gate 이식)"
license: MIT
metadata:
  muse:
    tags: [workflow, oh-my-muse, qa, verification, evidence]
    category: 운영
    lane: deep
    upstream: ulw-qa / omh-verification-gate
    quality_tier: evidence-gated
---

# 검증 게이트·적대 QA

만든 쪽의 "됐다"는 증거가 아니다. 깨뜨리려는 쪽에서 공격해 보고, 통과한 것만 완료다.

## 워크플로

1. 완료 기준을 검증 가능한 문장으로 적는다. "잘 동작"이 아니라 입력→기대 출력으로.
2. 적대 시나리오: 경계값, 빈 입력, 중복 실행, 순서 뒤집기, 권한 없는 호출, 중간 실패 후 재실행.
3. 실제로 실행해 관측한다. 코드 읽기로 대체하지 않는다. 실행 못 하면 못 했다고 적는다.
4. 실패는 재현 절차와 함께 기록하고, 수정 후 같은 시나리오로 재검증한다.
5. 스텁·건너뛴 테스트·목업 결과를 증거로 받지 않는다.

## 판정

- `Test · verified`: 게이트를 실제로 통과함
- `Code · reported done`: 만들었다는 보고만 있음
- `Plan · not run`: 아직 실행 전
부분 통과는 부분으로 적는다. 전체 초록으로 뭉개지 않는다.

## 출력

시나리오 표(시나리오 / 기대 / 관측 / 판정) + 남은 리스크 + 최종 단계 판정.
