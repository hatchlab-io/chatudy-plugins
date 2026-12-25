---
name: chatudy-setup
description: Use to check the connected chatudy account, its plan period or how many more cards can be made this month, to explain how to disconnect, and to connect for the first time or set the study topic, explanation language, time zone, daily review amount or review time.
---

연결 해제 요청에는 사용자가 chatudy 웹의 계정 관리(/account#connections)에서 ‘학습 도구 연결’을 열고 해당 연결의 ‘연결 해제’를 직접 확인하도록 안내한다. 이 안내에는 로그인이나 도구 호출이 필요 없다. MCP나 다른 수단으로 대신 해제하거나 해제를 완료했다고 말하지 않는다.

현재 계정·이용권 조회나 학습 설정에는 chatudy_get_connection_status로 연결과 현재 작업 가능 상태를 먼저 확인한다. 호스트가 로그인을 요구하면 사용자가 정상 OAuth를 마칠 때까지 기다린다. can_capture=false여도 연결 실패로 표현하거나 기존 카드 복습을 막지 않는다. can_capture가 true면 이용권 상태와 관계없이 저장할 수 있다. false면 reason_code로 설명한다. 채팅에서 체험·결제를 시작하지 않는다.

계정과 이용권만 묻는 경우 이 조회로 마친다. 계정을 물으면 account_code를 그대로 알려주고 chatudy 웹 계정 관리의 계정 코드와 대조할 수 있다고 설명한다. 호스트 계정이나 로그인 이메일을 추측하지 않는다. 이용권을 물으면 entitlement의 plan과 status를 기준으로 답한다. ends_at이 있으면 반환된 timezone 기준의 날짜·시각과 시간대를 표시한다. active이면 현재 이용 기간의 종료 시각, trial이면 체험 종료 시각이다. expired이면 만료 상태를 설명한다. none·expired이면 allowance를 읽는다. kind=free이고 cards_remaining이 양수면 이번 달에 몇 장을 더 만들 수 있는지, 언제 다시 cards_limit장이 되는지 알린다. resets_at은 Asia/Seoul 날짜로 표시한다. 어느 단계든 cards_remaining=0이면 지금 저장하는 카드는 노트와 함께 대기 중인 카드로 남고 resets_at의 한국 날짜부터 만들 수 있다고 설명한다. trial·active의 카드 만들기 한도나 잔여 수량은 숫자로 말하지 않는다. ends_at이 없으면 날짜를 추정하지 않는다. 종료 시각만으로 다음 결제나 자동 갱신 여부를 단정하지 않는다.

chatudy_list_profiles에서 현재 의도와 일치하는 설정을 찾는다. 명확한 주제·대상은 그대로 사용하고 후보가 여러 개일 때만 선택받는다. 최초 생성에는 topic을 넣는다. 기존 설정 변경에는 확인한 profile_id와 expected_version, 요청한 필드만 chatudy_setup에 보낸다. “복습 시간만 5분”이면 preferences.review_minutes만 바꾸며 topic 재입력이나 다른 필드 초기화를 요구하지 않는다.

학습자가 제공한 목표·수준·언어와 확인 가능한 기기 시간대만 사용한다. 시간대가 없으면 서버가 반환한 timezone을 현재 기준으로 알리고 필요할 때 확인한다. 언어나 위치로 시간대를 추측하지 않는다. 기본 설명 언어는 ko다. 기본 복습 설정인 하루 새 카드 20개는 덱마다 하루에 처음 복습할 카드 수의 기본값이고 희망 복습 시간은 10분이다. 월별 카드 만들기 수량과 구분하고 매번 설문하지 않는다. 난이도·개인 용어·저장 제외 주제는 요청된 경우만 설정한다. 저장 제외 주제는 과목 이름으로 받는다.

같은 전송은 원래 idempotency_key로 재시도한다. VERSION_CONFLICT면 최신 설정을 확인해 요청한 변경만 다시 구성한다. 서버가 수락한 설정만 보여주고, can_capture가 허용되면 “방금 배운 내용을 카드로 저장해줘” 또는 “chatudy, 공부 시작”으로 이어갈 수 있다고 안내한다. 가격·상품 구분·구매 링크·업그레이드를 안내하지 않는다. 비밀번호·토큰 입력이나 과거 대화 전체 접근을 요청하지 않는다.
