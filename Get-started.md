# 소개

> 귀찮은 비동기/백그라운드 처리 대신해 드립니다.
>
> 여러분들은 핵심 서비스 개발에만 집중하세요!

Asyncia는 비동기/백그라운드 작업 클라우드 처리 솔루션 입니다.

+ 현재 지원 서비스:
  - OpenAi API
  - (향후 확장 예정)

현재 서비스 중인 항목은 OpenAi API 응답 결과에 대한 비동기/백그라운드 작업 처리 지원으로 서버에서 OpenAi API를 사용할 경우 본 서비스로 작업할 내용을 전달해주면 대신 처리후 Webhook 방식으로 지정된 서버로 결과값을 전달해드립니다.


# 가입

[https://asyncia.com/login](https://asyncia.com/login)

Asyncia는 소셜 로그인 통해 가입할 수 있습니다.

현재 지원하는 제공자는 다음과 같습니다.
+ Google

# API 관리

## 발급

Api는 다음 페이지에서 발급 받을 수 있습니다. [https://asyncia.com/apis/detail](https://asyncia.com/apis/detail)

API 발급은 위해 다음 정보가 필요합니다.
+ API 이름 (중복 허용)
+ Webhook Callback URL
+ 작업 유형 (현재 OpenAi API로 고정)

## 조회

자신이 생성한 Api는 다음 페이지에서 확인할 수 있습니다. [https://asyncia.com/apis](https://asyncia.com/apis)

## 수정

조회 페이지에서 수정을 원하는 API를 선택하여 수정 페이지로 접속할 수 있습니다.


## 삭제

1. 조회 페이지에서 수정을 원하는 API를 선택
2. 수정 페이지로 접속하여 삭제 버튼을 눌러 삭제 진행

(삭제한 API는 복구가 불가 합니다)

# API를 통해 작업 요청 보내기

API를 통해 작업 요청을 보내는 방법은 API 호출 방법 문서를 참고하세요.





