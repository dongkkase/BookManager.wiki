# YES24 API Key 발급 방법

YES24 검색을 사용하려면 YES24 Developers에서 API Key를 발급받아야 합니다. 키를 설정하면 만화책, 전자책, PDF와 오디오북 메타데이터 검색에서 YES24를 사용할 수 있습니다.

이 문서는 컴퓨터 사용이 익숙하지 않은 사용자를 기준으로 설명합니다. 화면 이름은 YES24 Developers 사이트 개편에 따라 다르게 보일 수 있습니다.

## 준비할 것

- YES24 Developers에 로그인할 수 있는 계정
- BookManager 앱

## 발급 페이지 열기

- 웹 브라우저에서 [YES24 Developers API Key 안내](https://developers.yes24.com/docs/apikey)를 엽니다.
- 로그인 또는 회원 등록 안내가 나오면 화면에 표시된 순서를 따릅니다.
- API Key 발급 또는 관리 화면에서 새 키를 만듭니다.

BookManager의 YES24 API Key 입력칸에는 보통 `yk_live_` 형태로 시작하는 키를 입력합니다.

## BookManager에 입력하기

- BookManager를 엽니다.
- 상단의 환경 설정 버튼을 누릅니다.
- `메타데이터 검색 및 API > 검색 API 설정`으로 이동합니다.
- YES24 API Key 입력칸에 발급받은 키를 붙여 넣습니다.
- YES24가 활성화되어 있는지 확인하고 `적용`을 누릅니다.
- 메타데이터 관리 탭에서 검색 API를 YES24로 선택해 검색합니다.

통합검색을 사용할 때도 YES24가 활성화되어 있고 키가 저장되어 있어야 YES24 결과가 함께 검색됩니다. YES24 카드의 `?` 버튼에서도 설정 방법과 키 발급 링크를 확인할 수 있습니다.

## 잘 안 될 때

- 키 앞뒤에 빈칸이 들어가지 않았는지 확인합니다.
- 키를 복사할 때 일부 글자가 빠지지 않았는지 확인합니다.
- 키가 올바르지 않다는 안내가 나오면 YES24 Developers에서 키 상태를 확인합니다.
- 호출 한도 초과 안내가 나오면 잠시 후 다시 시도하거나 YES24 Developers에서 사용량을 확인합니다.
- 환경 설정을 저장한 뒤 다시 검색합니다.

API Key는 비밀번호처럼 다루세요. 게시글, 스크린샷이나 GitHub 저장소에 올리지 않는 것이 좋습니다.

## 참고

- [YES24 Developers API Key 안내](https://developers.yes24.com/docs/apikey)
