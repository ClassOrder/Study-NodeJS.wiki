노드JS와 몽고DB로 웹개발 시작하기

- morgan: 로깅을 담당하는 모듈로, 노드 서버를 디버깅하는데 아주 유용
- body-parser: 브라우저의 HTML 양식을 통해 제출된 양식 데이터의 해석을 도와줌, POST 요청을 통해 제출된 양식 데이터는 req.body 프로퍼티를 통해 접근 가능
- method-override: REST API를 위한 UPDATE와 PUT 같은 HTTP 메소드를 지원하지 않는 구형 브라우저들을 위해 method-override 미들웨어는 숨겨진 input 필드를 사용해 그러한 요청들을 흉내 낼 수 있게 해줌
- cookie-parser: 쿠키를 보내고 받을 수 있게 해줌
- error-handler: 전체 미들웨어 프로세스 중에 발생하는 어떤 에러든 처리할 수 있게 해줌, 일반적으로 자체 errorHandler를 작성해 기본 404HTML 페이지를 반환하거나 데이터 저장소에 에러를 남기는 작업 등을 할 수 있음
- Handlebars: 뷰를 위해 사용할 템플릿 엔진

routes(app): 익스프레스의 특별한 구성요소. 서버에서 라우터를 사용가능하게 해주고, GET, POST, PUT, UPDATE 같은 요청에 응답할 수 있게 해줌. 

express.static(): 미리 정의된 디렉토리의 정적 자원을 브라우저에 그려줄 때 사용. js나 css, 이미지 파일, html과 더불어 그 밖의 파일도 서버에서 제공할 수 있음

정적 자원 미들웨어는 app.router() 다음에 정의해야 정적 자원들이 부주의로 인해 사용자 정의 경로보다 우선순위가 더 높아지는 일을 방지할 수 있다.