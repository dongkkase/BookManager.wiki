# OpenAI API Key 발급 방법

OpenAI를 사용해 AI 표지 제목 검색 또는 내장 뷰어 OpenAI TTS를 쓰려면 OpenAI Platform에서 API Key를 만들어야 합니다.

주의할 점이 있습니다. ChatGPT Plus, Pro 같은 ChatGPT 구독과 OpenAI API 사용은 별개입니다. ChatGPT 유료 구독이 있어도 API 사용을 위해서는 OpenAI Platform에서 API Key와 결제 설정이 필요할 수 있습니다.

## 준비할 것

- OpenAI 계정
- 웹 브라우저
- BookManager 앱
- API 사용량 결제 설정이 가능한 결제 수단

## 전체 순서

1. OpenAI Platform에 로그인합니다.
2. API Keys 페이지를 엽니다.
3. 새 API Key를 만듭니다.
4. 키를 바로 복사해 안전한 곳에 보관합니다.
5. 필요한 경우 Billing에서 결제 설정을 확인합니다.
6. BookManager에 붙여 넣습니다.

## 1. OpenAI Platform 열기

1. 웹 브라우저를 엽니다.
2. 아래 주소로 이동합니다.

    https://platform.openai.com/api-keys

3. OpenAI 계정으로 로그인합니다.
4. 처음 사용하는 계정이면 조직 또는 프로젝트 선택 화면이 나올 수 있습니다. 화면 안내에 따라 진행합니다.

## 2. API Key 만들기

1. API keys 페이지에서 Create new secret key 또는 새 비밀 키 만들기 버튼을 찾습니다.
2. 버튼을 누릅니다.
3. 이름을 입력하라는 화면이 나오면 BookManager처럼 알아보기 쉬운 이름을 입력합니다.
4. Create 또는 생성 버튼을 누릅니다.
5. 화면에 표시된 API Key를 복사합니다.

OpenAI API Key는 보통 sk-로 시작합니다.

## 3. 꼭 바로 복사하기

OpenAI 공식 안내에 따르면 API Key의 전체 값은 만들 때 한 번만 표시됩니다. 나중에 다시 전체 값을 볼 수 없습니다.

키를 복사하지 않고 창을 닫았다면 같은 키를 다시 확인할 수 없습니다. 이 경우 새 키를 다시 만들고 BookManager에 새 키를 입력해야 합니다.

## 4. 결제 설정 확인하기

OpenAI API는 사용량 기반 과금 방식입니다. 계정 상태에 따라 결제 설정이 없으면 API 호출이 실패할 수 있습니다.

1. OpenAI Platform에서 Billing 또는 결제 메뉴를 엽니다.
2. 결제 수단이 등록되어 있는지 확인합니다.
3. prepaid billing 또는 크레딧 충전 안내가 나오면 화면 안내를 확인합니다.
4. 사용량 한도나 예산 알림을 설정할 수 있다면 설정해 둡니다.

비용이 걱정된다면 소량으로 테스트하고, 대량 검색은 사용량을 확인한 뒤 진행하세요.

## 5. BookManager에 입력하기

1. BookManager를 엽니다.
2. 환경 설정을 엽니다.
3. `메타데이터 검색 및 API → AI 표지 제목 검색`으로 이동합니다.
4. AI 표지 제목 검색에서 AI 모델을 OpenAI로 선택합니다.
5. API Key 입력칸에 복사한 OpenAI API Key를 붙여 넣습니다.
6. `적용`을 누릅니다.
7. 메타데이터 관리의 검색 결과 창에서 AI 원제 찾기 버튼을 테스트합니다.

OpenAI TTS에만 사용할 경우에는 환경 설정의 `음성 읽기`에서 OpenAI TTS API Key 입력칸에 붙여 넣습니다. AI 표지 제목 검색 API Key와 TTS API Key는 별도로 저장되므로 필요한 기능의 입력칸에 각각 넣어야 합니다. API Key 없이 로컬에서 음성을 생성하려면 같은 카테고리에서 Supertonic 3 모델을 설치할 수 있습니다.

## 잘 안 될 때

- API Key가 sk-로 시작하는지 확인합니다.
- 키 앞뒤에 빈칸이 들어가지 않았는지 확인합니다.
- AI 모델 선택이 OpenAI인지 확인합니다.
- OpenAI TTS가 안 되면 환경 설정의 `음성 읽기`에 키가 들어 있는지 확인합니다.
- OpenAI Platform의 결제 설정이 완료됐는지 확인합니다.
- 키를 잃어버렸다면 새 키를 만들어 다시 입력합니다.
- BookManager 설정 저장 후 앱을 다시 실행해 봅니다.

## 키를 삭제하거나 교체해야 할 때

키가 노출됐다고 생각되면 OpenAI Platform의 API Keys 페이지에서 해당 키를 삭제하고 새 키를 만드세요. 새 키를 BookManager에 다시 입력하면 됩니다.

## 참고

- OpenAI API Key 페이지: https://platform.openai.com/api-keys
- OpenAI API Key 안내: https://help.openai.com/en/articles/4936850-where-do-i-find-my-openai-api-key
- OpenAI API Quickstart: https://platform.openai.com/docs/quickstart
- OpenAI prepaid billing 안내: https://help.openai.com/en/articles/8264644-how-can-i-set-up-prepaid-billing
