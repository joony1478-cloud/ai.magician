# 릴스 → 카드뉴스 리메이크 후보 (2026-12-11)

기준: 주문서 사이트(scrolls/)의 19편 = 지금까지 올린 릴스 주제. guide.md '직관성 필터'(무료·휴대폰·3단계·결과가 보임) 통과한 것만.
장점: 댓글 키워드 DM 자료(주문서)가 이미 있어 바로 연결됨. 조회수 데이터는 아직 없음 → 인사이트 숫자 받으면 순서 재조정.

| 순위 | 원본 릴스(주문서) | 카드뉴스 표지 훅 | 한 문장 | 보여줄 장면 | DM 키워드 → 주문서 |
|---|---|---|---|---|---|
| 1 | gpt-image-real | AI 사진 티 / 세 줄이면 사라져요 | 프롬프트 세 줄만 붙이면 진짜 사진 같아져요 | 플라스틱 같은 AI 사진 → 실사 사진 좌우 비교 | 사진 → scrolls/gpt-image-real |
| 2 | apple-banner-prompt | 사진 한 장이 / 애플 광고가 됐어요 | 제품 사진 올리고 붙여넣으면 애플 홈페이지 같은 배너 | 책상 위 폰 사진 → 애플풍 배너로 변신 | 배너 → scrolls/apple-banner-prompt |
| 3 | gpt-100 | 질문 끝에 / 이것만 붙이세요 | 질문 끝에 붙이는 코드 한 줄로 답이 달라져요 (TOP 5 소개) | 같은 질문, 코드 붙이기 전/후 답 비교 | 비밀코드 → scrolls/gpt-100 |
| 4 | gpt-fact-check | GPT 거짓말 / 한 줄로 잡아요 | 이 한 줄을 붙이면 출처 링크와 신뢰도까지 표시 | 그럴듯한 가짜 출처 → 링크·신뢰도 표시된 답 | 팩트 → scrolls/gpt-fact-check |
| 5 | gpt-instructions | 설정 한 번에 / GPT 답이 달라져요 | 설정에 이 문구만 붙여넣으면 매번 똑똑하게 답해요 | 설정 → 맞춤 지침 → 붙여넣기 3탭 + 답변 전/후 | 설정 → scrolls/gpt-instructions |
| 6 | claude-move-prompt | 대화 길어지면 / 이사시키세요 | 길어진 대화를 새 채팅으로 그대로 옮기는 프롬프트 | 느려진 긴 대화 → 프롬프트 → 새 채팅에서 이어감 | 이사 → scrolls/claude-move-prompt |
| 7 | better-ai-answers | 시키는 법만 바꿔도 / 답이 달라져요 | 질문 틀 하나로 8점짜리 답이 95점으로 | 대충 질문 vs 틀 질문 답 비교 + 점수 | 질문법 → scrolls/better-ai-answers |
| 8 | ai-image-edit-layers | AI 이미지 / 다시 뽑지 말고 고치세요 | 통짜 AI 이미지를 레이어로 나눠 글자만 고쳐요 | 이미지 → 레이어 분리 → 글자 수정 | 레이어 → scrolls/ai-image-edit-layers |

확인 필요: 8번 캔바 매직 레이어가 무료 계정에서 되는지(유료면 순위 제외).

## 제외 (설치 명령어·플러그인 필요 → 카드뉴스로는 복잡)
claude-code, claude-skills-top5, claude-x-gpt, claude-pdf-markitdown, marketing, token-saving, video-edit, web-design, viral-reels-archive
## 이미 카드뉴스로 만듦
writing (2026-10-09-ai-tone), remove-ai-look 은 그와 겹침
