# AI 원제 검색

AI 원제 검색은 한국어 제목으로 해외 메타데이터를 찾을 때 쓰는 보조 기능입니다. 주로 AniList와 Comic Vine 검색에서 사용합니다.

예를 들어 한국어 제목만 알고 있을 때 AI가 원제, 로마자 표기, 공식 영문명을 추정해 검색어로 사용합니다. BookManager는 나무위키 문서를 먼저 참고하고, 부족한 경우 선택한 AI 모델의 답변을 이용합니다.

## 언제 필요한가

다음 상황에서 도움이 됩니다.

- 한국어 제목으로 AniList 검색이 잘 되지 않을 때
- Comic Vine에서 영문 제목을 몰라 검색이 어려울 때
- 일본어 원제, 로마자 표기, 공식 영문명이 필요한 경우
- 국내 제목과 해외 제목이 크게 다른 작품을 찾을 때

## 사용할 수 있는 AI

BookManager에서는 두 가지 AI 제공자를 선택할 수 있습니다.

- Gemini
- OpenAI

기본값은 Gemini입니다. OpenAI를 선택하면 OpenAI API Key를 입력해야 합니다.

## BookManager에서 켜는 방법

1. BookManager를 엽니다.
2. 환경 설정을 엽니다.
3. API 및 검색 설정 탭으로 이동합니다.
4. AI 원제 검색 영역에서 한국어 제목으로 원제·영문명 찾기를 켭니다.
5. AI 모델 선택에서 Gemini 또는 OpenAI를 고릅니다.
6. 선택한 AI에 맞는 API Key를 입력합니다.
7. 저장을 누릅니다.
8. 메타데이터 관리 탭에서 AniList 또는 Comic Vine 검색을 실행합니다.

## API Key 입력칸

AI 원제 검색에는 API Key 입력칸이 하나만 있습니다. 선택한 AI 제공자에 맞는 키를 넣어야 합니다.

- Gemini 선택 시: Gemini API Key를 입력합니다. 보통 AIza로 시작합니다.
- OpenAI 선택 시: OpenAI API Key를 입력합니다. 보통 sk-로 시작합니다.

Gemini 키를 넣은 상태에서 OpenAI로 바꾸면 검색이 실패합니다. 반대의 경우도 마찬가지입니다.

## Gemini와 OpenAI 중 무엇을 고르면 좋나

처음 설정한다면 Gemini를 먼저 시도하는 편이 쉽습니다. Google AI Studio에서 키를 만들 수 있고, BookManager 기본 모델도 Gemini 기준으로 설정되어 있습니다.

이미 OpenAI API를 사용하고 있거나 OpenAI 결제 설정이 되어 있다면 OpenAI를 선택해도 됩니다. 단, ChatGPT Plus 구독과 OpenAI API 사용량 결제는 별개입니다.

## 비용과 사용량

AI API는 무료 할당량이나 요금 정책이 수시로 바뀔 수 있습니다. 검색 한 번에도 API 호출이 발생할 수 있으므로 대량 검색을 반복하기 전에는 각 서비스의 가격과 사용량 제한을 확인하세요.

## 주의할 점

- AI가 항상 정확한 원제를 찾는 것은 아닙니다.
- 검색 결과가 이상하면 AI 원제 검색을 끄고 직접 검색어를 입력해 보세요.
- 같은 제목의 다른 작품이 검색될 수 있으므로 결과를 선택하기 전에 표지, 작가, 연도, 설명을 확인하세요.
- API 키는 비밀번호처럼 관리하세요. 스크린샷이나 GitHub 저장소에 올리지 마세요.

## API 키 발급 문서

- [[Gemini API Key 발급 방법|API-키-Gemini]]
- [[OpenAI API Key 발급 방법|API-키-OpenAI]]
