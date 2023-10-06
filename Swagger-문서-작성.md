### @Schema
Schema에 대한 정보를 작성하는 곳입니다.
Schema를 설정할 시, 더욱 완성도 높은 Swagger UI 문서를 만들 수 있습니다.
주로, RequestBody, ResponseBody에 사용하는 요청/응답 dto에 작성합니다.

### @Tag
@Tag에 설정된 name이 같은 것 끼리 하나의 api 그룹으로 묶습니다.
주로 Controller Class 나 Controller Method 영역에 설정합니다.

### @Parameter
url에 사용되는 쿼리스트링에 대한 값과 설명, 예시를 정의합니다.
<img width="701" alt="image" src="https://github.com/sixes-sense/back-end/assets/94158097/d0662fde-3d59-4985-b528-6c34347a10fe"> 
<br/>
schema : 매개변수에 사용되는 유형을 정의하는 스키마입니다.

참고
https://swagger.io/docs/specification/describing-parameters/