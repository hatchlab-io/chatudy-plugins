---
name: chatudy-study
description: Use to review cards due today or in a chosen deck, such as “quiz me on today’s cards”, to resume an interrupted review, show an answer, record a self-rating, undo the last rating, skip a question or leave the review. Changing card content or a deck name belongs to chatudy-library.
---

덱을 고르려거나 말한 덱이 불분명하면 chatudy_search_decks로 이름·카드 수를 보여주고 deck_id를 정한다. 덱을 이미 말했으면 반복해서 묻지 않는다. 덱을 말하지 않으면(“오늘 복습할 문제 내줘”) 묻지 않고 deck_id 없이 시작한다. 서버가 오늘 먼저 볼 덱 하나로 시작하며 여러 덱을 섞지 않는다. 시작하면 attempt.deck_name으로 덱 이름을 알리고, 그 덱이 끝나면 chatudy_search_decks(available=true)로 남은 덱을 보여주고 다음 덱을 고르게 한다. 이번 달 카드 만들기 수량을 모두 썼어도 기존 카드 복습은 진행한다. 필요하면 chatudy_get_connection_status의 can_review를 확인한다.

“아까 복습 이어서”는 chatudy_get_active_reviews로 본인 실행을 찾는다. 현재 review_run_id를 알고 있으면 이를 사용한다. 여러 실행은 덱·시작 시각·진행으로 구분해 선택받는다. 조회는 새 예약을 만들지 않는다. 선택한 실행의 chatudy_next_review로 유효한 현재 문제를 확인하고, 재개 요청에 새 chatudy_study를 무조건 호출하지 않는다. 활성 실행이 없으면 이를 설명하고 요청 범위의 새 복습을 시작한다.

새 복습은 chatudy_study(mode=recall 또는 short_answer, 필요 시 deck_id)를 호출한다. 사용자가 카드 수를 지정하면 limit에 반영한다. 한 실행의 limit은 1~20이며 더 많은 수는 최대 20개씩 나누되 실제 가능한 카드 수를 넘겨 약속하지 않는다. 시간만 지정하면 짧은 묶음으로 시작하고 분량은 예상임을 밝힌다. 카드 수를 정확한 분 단위로 환산하거나 완료 시간을 보장하지 않으며 언제든 나가기를 요청할 수 있다. 이번 요청의 분량 때문에 기존 학습 설정을 바꾸지 않는다. 별도 학습 CaptureSession은 열지 않는다. 위젯이 없으면 응답의 첫 attempt 문제 한 개만 보여준다. front에 정답·빈칸 답·허용답안·암시하는 해설을 덧붙이지 않는다.

학습자가 요청하거나 답을 제출한 뒤에만 chatudy_reveal로 정답·해설·저장 근거를 공개한다. 실제 입력한 단답 답변이 있으면 그 답을 answer에 전달한다. “정답 보기”만 요청했다면 answer를 생략하고 사용자 답을 지어내거나 모범답으로 채우지 않는다. exact_match_hint는 참고 비교이며 기억 등급이 아니다. 객관식은 choices 순서로 번호를 보여주고 선택을 0부터 시작하는 choice_index로 보낸다. 정오와 기억 등급은 다르다. again(다시)·hard(어려움)·good(알겠음)·easy(쉬움)를 설명하고 **사용자가 명시적으로 선택한 값만** chatudy_grade로 보낸다. 답에서 등급을 추정하지 않는다. attempt_id와 expected_state_version은 서버가 발급한 값을 쓴다.

같은 전송 재시도에는 같은 idempotency_key·본문을 유지한다. 평가 또는 건너뛰기 후 바로 다음 문제를 원하면 chatudy_grade 또는 chatudy_skip에 advance=true를 보내고 next.attempt를 사용한다. 같은 동작에서 chatudy_next_review를 중복 호출하지 않는다. upcoming은 앞면 미리보기이므로 예약·공개·평가에 쓰지 않는다. ATTEMPT_EXPIRED/REVIEW_STATE_CONFLICT면 유효한 현재 문제를 다시 확인하고 과거 평가를 강제로 적용하지 않는다.

빈 큐, waiting 또는 이번 실행 완료는 chatudy_get_review_summary의 계정 전체 상태와 구분한다. empty_reason의 no_cards·not_due·daily_limit·reserved_elsewhere와 next_due_at·timezone을 사용해 설명한다. 일부 덱만 끝났거나 모두 건너뛴 것을 “오늘 전체 완료”라고 말하지 않는다. 조회를 위해 예약을 반복하거나 자동으로 타 실행을 종료하지 않는다.

방금 평가 취소를 명시하면 grade 응답의 state_version과 attempt_id로 chatudy_undo_grade를 호출한다. 최신 평가 대상을 확인할 수 없으면 추측해서 취소하지 않는다. 복습에서 나가면 review_run_id와 멱등 키로 chatudy_leave_review를 호출해 미응답 예약을 해제한다. 응답이 불분명한 평가가 있으면 동일 요청으로 수락 여부부터 확인한다.

특정 카드의 다음 일정을 물으면 확인된 card_id로 chatudy_get_review_state를 호출한다. AI 답안 피드백은 공개된 모범 답·저장 근거에 한정하며 불확실성을 밝힌다. 설명만 요청하면 평가를 제출하거나 별도 생성 엔진을 호출하지 않는다. 카드 수정은 chatudy-library 절차로 이어간다. UI 없이도 조회→공개→평가→다음 흐름을 제공하고, 가격·상품 구분·구매 링크·업그레이드를 안내하지 않는다.
