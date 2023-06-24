테스트를 작성하는 도중 `<form>` 태그의 기본 전송 방식으로 POST 요청을 보낼 때, 겪었던 문제에 대한 학습

## Content-Type

- `Content-Type` 은 api 연동시에 보내는 자원을 명시하기 위해 사용
<img width="541" alt="header" src="https://github.com/MHC-1Day/1Day/assets/31503178/a7061b4d-82de-4b31-a66d-80c3b1a2faac">

- 위 그림에서 `Message Body` 에 들어가는 타입을 `HTTP Header` 에 명시해 줄 수 있는데 이때 명시해줄 수 있도록 해주는 필드가 `Content-Type` 이다.
- 기본적으로 GET 방식인 경우에는 무조건 URL 끝에 쿼리스트링으로 key=value 형식으로 날아가기 때문에 굳이 `Content-Type` 헤더가 필요없다.
    - 웹 서버 입장에서도 요청 메시지의 METHOD 가 GET 이면 key=value 형식의 테이터라는 것을 유추 가능하기 때문이다.
- `Content-Type` 은 POST, PUT 처럼 BODY 에 데이터를 싣어 보낼때 중요.
    - json 형식으로 데이터를 전송하는 경우 `Content-Type` 값을 `application/json` 으로 지정하여 보낼 수 있다
- `<form>` 태그를 통해 첨부파일 등을 전송하는 경우라면 브라우저가 자동으로 `Content-Type`을 `multipart/form-data` 로 설정하여 요청 메시지를 보낼 것 이다.

## Content-Type의 종류

### application/json

- RESTful API 를 사용하게 되며 request를 날릴 때 대부분 json 을 많이 사용하게됨에 따라 자연스럽게 사용이 많이 늘게 되었다

### application/x-www-form-urlencoded

- html 의 form 의 기본 `Content-Type` 으로 요즘은 자주 사용하지 않지만 여전히 사용하는 경우가 종종 존재한다.

### 차이점

- `application/json` 은 `{key:value}` 의 형태로 전송된다.
- `application/x-www-form-urlencoded` 는 `key=value&key=value` 의 형태로 전달된다.
- `application/x-www-form-urlencoded` 는 보내는 데이터를 URL 인코딩 이라고 부르는 방식으로 인코딩후에 웹서버로 보내는 방식을 의미한다.

### multipart/form-data

- 파일 업로드를 구현할 때 클라이언트가 web 브라우저라면 form 을 통해서 파일을 전송한다.
- 웹 브라우저가 보내는 HTTP 메시지는 `Content-Type` 속성이 `multipart/form-data` 로 지정되고 정해진 형식에 따라 메시지를 인코딩하여 전송합니다.
- 이미지 파일도 문자로 이루어져 있기 때문에 이미지 파일을 문자로 생성하여 HTTP request body 에 담아 서버로 전송한다

### multipart 가 생긴 배경

- 기본적으로 form 이 submit 되면 HTTP 헤더에 지정한 타입의 데이터가 Body에 담겨서 서버로 보내지게 된다.
    - HTTP Request의 Body에 클라이언트가 전송하려는 데이터가 담김
    - Body에 들어가는 데이터의 타입을 HTTP Header에 명시해 줌으로써 서버가 타입에 따라 알맞게 처리
    - 해당 Body의 타입을 명시하는 Header 가 `Content-Type`
- 이때 중요한 점은 HTTP Request 의 Body 가 한 종류의 타입이라는 것
- `Content-Type`도 한 종류만 명시할 수 있는데, text 면 `text/plain,` xml 이면 `text/xml` , png 이미지 이면 `image/png` 이런 식으로 명시하여 데이터를 전송하게 된다.
    - 하지만 사진을 업로드 하는 경우 사진에 대한 설명을 위한 input 과 사진 파일을 위한 input 2개가 들어가게된다.
    - 두 input의 `Content-Type`은 전혀 다른데, 이미지의 설명에 대한 것은 `application/x-www-form-urlencoded` 이고, 사진 파일에 대한  것은 `image/png` 이다.
- 두 종류에 대한 `Content-Type`이 하나의 `HTTP Request Body` 에 들어가야 하는데 이때 2종류의 데이터를 구분해서 넣어주는 방법이 필요해서 multipart 개념이 생기게 되었다.