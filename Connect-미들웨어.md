노드JS와 몽고DB로 웹개발 시작하기

- morgan: 로깅을 담당하는 모듈로, 노드 서버를 디버깅하는데 아주 유용
- body-parser: 브라우저의 HTML 양식을 통해 제출된 양식 데이터의 해석을 도와줌, POST 요청을 통해 제출된 양식 데이터는 req.body 프로퍼티를 통해 접근 가능
- method-override: REST API를 위한 UPDATE와 PUT 같은 HTTP 메소드를 지원하지 않는 구형 브라우저들을 위해 method-override 미들웨어는 숨겨진 input 필드를 사용해 그러한 요청들을 흉내 낼 수 있게 해줌
- cookie-parser: 쿠키를 보내고 받을 수 있게 해줌
- error-handler: 전체 미들웨어 프로세스 중에 발생하는 어떤 에러든 처리할 수 있게 해줌, 일반적으로 자체 errorHandler를 작성해 기본 404HTML 페이지를 반환하거나 데이터 저장소에 에러를 남기는 작업 등을 할 수 있음
- Handlebars: 뷰를 위해 사용할 템플릿 엔진