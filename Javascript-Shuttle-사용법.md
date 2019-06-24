### Javascript (Client Only)

Shuttle 파일을 \<script\> 를 이용해서 로드 한 뒤에 다음처럼 사용할 수 있습니다.

```javascript
// 주의사항: 이 코드는 클라이언트 셔틀의 사용법을 다룹니다. 

// 생성
var shuttle = new SampleSentinelShuttle();

// 필드(컬럼) 값 세팅
// 기록해야 하는 컬럼과 같은 이름을 가진 setter 메소드를 이용할 수 있습니다.
// 예를 들어 `page_id` 값을 기록해야 한다면 `setPage_id` 메소드를 이용하면 됩니다. 
shuttle.setPage_id("new page").setAction_id("hello action");


// 그러나 위 방법보다는 setBodyOf 메소드를 이용하는 것을 권장합니다.
// 위 처럼 사용할 경우, 실수로 메소드 호출을 누락할 수 있기 때문입니다.
// setBodyOf 메소드는 필요한 컬럼들을 모두 파라미터로 넘겨야 하기 때문에, 실수로 누락할 일이 없습니다.
// setBodyOf 메소드를 이용하면, page_id, action_id 는 자동으로 기록됩니다.
shuttle.setBodyOf_event_purchase__event_purchase("event_name","purchase_id", purchase_amount);

// setBodyOf 메소드는 Body 값을 기록하므로 추가적인 Header 값을 기록하기 위해서는 다음처럼 체이닝해서 사용합니다.
shuttle.setSession_id("AFD0104").setBodyOf_event_purchase__event_purchase("event_name","purchase_id", purchase_amount);

// Sentinel에서 `setBodyOf` 메소드를 사용하지 않음을 표기한 경우에는 `bodyByJSonString` 값을 세팅해 Body 값을 기록 할 수 있음
// (!) 사용을 권장하지 않습니다.
// 주의사항
// - 세팅한 값이 올바른 JSon 형태의 string이 아니라면, `getImmutableJSONObject` 메소드 이용시 parsing이 되지 않아 빈 body가 리턴 됨
// - 정의하지 않은 key값을 넣어도 오류가 발생하지 않음
// - body에 `set` 메소드를 사용 후 `setBodyByJSonString` 메소드를 이용하면 기존 `set` 메소드로 세팅한 Body 값이 사라짐
// - `set` 메소드로 세팅 후 `setBodyByJSonString` 메소드를 이용하여 Body를 재 세팅하면 `getImmutableJSONObject` 메소드 호출 시에는 `setBodyByJSonString`로 세팅한 Body 값 만이 출력되게 됨.  
shuttle.setBodyByJSonString("{\"auth_no\":\"A213213\",\"card_order\":2,\"app_version\":\"2.3.1\"}");

// clearBody 메소드를 이용해서, 값을 비울 수 있습니다.
shuttle.clearBody();
```

<br/>

**Rake** 에 값을 기록한 Shuttle 을 넘겨주려면 다음처럼 사용합니다. ([Rake-Web API](https://github.com/skpdi/rake-document/wiki/3.-Rake-Web-(%ED%95%9C%EA%B5%AD%EC%96%B4)) 참고)

```javascript
rake.track(shuttle.getImmutableJSONObject());
```