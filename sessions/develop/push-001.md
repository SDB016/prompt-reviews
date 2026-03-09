# Push #1 — develop (2026-03-09)

## Prompts

1. 사용자가 현재 구현된 코드들을 파악하여 컨텍스트 복원 요청
2. 사칙연산 validation 조건을 더 구체적으로 하고 싶다고 요청, 질문을 해달라고 함
3. 질문을 통해 요구사항 확정 후 구현 요청:
   - 입력값 범위 제한 (-1,000,000 ~ 1,000,000)
   - 결과값 오버플로우 검증 (입력 범위와 동일)
   - 연산자 대소문자 무시 + 기호(+,-,*,/) 지원
   - 구조화된 에러 응답 모델 (error_code, message, field)
4. 커밋 후 푸시 요청

## Changes

 main.py | 81 +++++++++++++++++++++++++++++++++++++++++++++++++++++++----------
 1 file changed, 69 insertions(+), 12 deletions(-)

## Commits

54e6f74 feat: 계산기 API validation 강화
abe1eab docs: 일본어 README 추가 및 전체 README에 언어 전환 링크 연결
e4e7717 docs: 한글/영어 README 추가 및 메인 README에 언어 전환 링크 연결
