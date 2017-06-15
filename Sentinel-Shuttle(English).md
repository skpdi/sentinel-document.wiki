
Sentinel Schema를 통해 정의된 규격대로 로그를 남길 수 있도록 Format 을 담당하는 라이브러리입니다.
This is a library managing a format to leave logs based on the defined standard through Sentinel Schema.
기록해야 하는 컬럼을 Setter 메소드를 이용해서 편리하게 남길 수 있습니다.
It is convinient to record the column using Setter method.
[센티넬 홈페이지](http://sentinel.skplanet.com:9090/)에서 다운 받을 수 있습니다. 
You can download Shuttle from [Sentinel Webpage](http://sentinel.skplanet.com:9090/)
Shuttle 은 포맷만 담당하며, 전송을 위해서는 [Rake](https://github.com/skpdi/rake-document/wiki)와 같이 사용해야 합니다.
Shuttle is in charge of a format only. In order to transfer data, Shuttle must be used with [Rake](https://github.com/skpdi/rake-document/wiki).

- Client용 Shuttle (Java, Objective-C, JavaScript) 
Shuttle for Client (Java, Objective-C, JavaScript)
- Server용 Shuttle (Java) 
Shuttle for Server (Java)

## 효과 Effect
- 필드 이름 오타를 방지할 수 있습니다. (IDE 자동완성) 
It can prevent field name error. (IDE auto-fill)
- 필드 값 escaping 을 지원합니다. (\n, \r, 기타 이상한 아스키 코드등)
 It supports field value escaping. (\n, \r, other odd ASCII code)
- 필드 타입 불일치 방지 (Integer 가 필요한데, String 을 넣으면 컴파일이 되지 않습니다.) It prevents field type discordance (If you enter String where Integer is needed, it would not be compiled)
- 로그 버전 자동 생성 Create log version automatically
- 로그버전 형식 : #define시트내의 #version : shuttle version : schema version (공백없이 ":"로 concat) Log version format:  #define within the sheet #version: shuttle version: schema version (concat with ":" without a gap)
- 로그 형식(JSON/TSV) 자동 생성 Create a log format (JSON/TSV) automatically

## 주의사항 - Client Shuttle 과 Server Shuttle 차이 Caution - differences between Client Shuttle and Server Shuttle
- Shuttle 은 스레드 세이프 하지 **않습니다**. 멀티 스레드 이슈가 있는 위치에서는 (e.g *Controller*) 매번 생성하거나, 무거울 경우 [ThreadLocal], Spring scope 등을 이용해주세요.
-  Shuttle is **not** thread safe. If you need to use multi thread (e.g. *Controller*), create shuttle every time, and if it is too heavy to create shuttle every time, please use Thread Local, Spring scope.  (https://docs.oracle.com/javase/7/docs/api/java/lang/ThreadLocal.html)
- Client 용 Shuttle 은 Android, iOS, Javascript 버전을 지원하며, 의존성이 없습니다. Shuttle for Client supports Android, iOS, Javascript version without a dependency
- Server 용 Shuttle 은 Java 버전만 제공합니다. 의존성도 있으며, Shuttle.toString 을 사용해서 로깅합니다. (*toJSONObject* 가 아닙니다) 
- Shuttle for Server provides a Java version only. It has a dependency. You need to use  Shuttle.toString (Not *toJSONObject*)

## Schema Type - Shuttle Type

| Header / Body | Schema Type (= Hive Table Type) | Java Type (default value in the parentheses) | Javascript | Objective-C | Note |
| ------------- | ------------------------------- | ------------------------- | ---------- | ----------- | ---- |
| Header / Body | string                          | String (*null*) | var | NSString* (*nil*) | |
| Header / Body | int                             | Long (*null*) | var | NSNumber* (*nil*) | |
| Header / Body | float                           | Double (*null*) | var | NSNumber* (*nil*) | |
| Header Only   | fixed string(n)                 | String (*null*) | var | NSString* (*nil*) | |
| Body Only     | list\<int\>                     | List\<Long\> (*new ArrayList\<Long\>*) | var | NSMutableArray* (*nil*) | |
| Body Only     | list\<float\>                   | List\<Double\> (*new ArrayList\<Double\>*) | var | NSMutableArray* (*nil*) | |
| Body Only     | list\<string\>                    | List\<String\> (*new ArrayList\<String\>*) | var | NSMutableArray* (*nil*) | |
| Body Only     | map\<int\>                        | Map\<String, Long\> (*new LinkedHashMap\<String, Long\>*) | var | NSMutableDictionary* (*nil*) | |
| Body Only     | map\<float\>                      | Map\<String, Double\> (*new LinkedHashMap\<String, Double\>*) | var | NSMutableDictionary (*nil*) | |
| Body Only     | map\<string\>                     | Map\<String, String\> (*new LinkedHashMap\<String, String\>*) | var | NSMutableDictionary* (*nil*) | |
| Body Only     | json                            | JSONObject (*null*) | var | NSString* (*nil*) | 암호화 및 검증 지원 불가 encipherment and verification will not be provided  |

<br/>

> Body 컬럼의 타입으로 JSON 타입을 사용하는 경우 다음과 같은 문제가 발생할 수 있습니다. If you use JSON type for Body column type, such errors below might occur.

> Body가 1depth 이기 때문에, 이 경우 2 depth 이상이 됩니다.) 
> Since Body is 1depth, Body will be more than 2 depth in this case.
> json 의 depth가 2 이상인 값에 대해 암호화를 지원하지 않습니다. 
> Encipherment would not be provided for the value which json depth is more than 2
> Json 의 depth가 2 이상인 값에 대해 검증을 지원하지 않습니다. 
> Verification would not be provided for the value which Json depth is more than 2

> 위 사항에 대해서 고려하시고 사용하셔야 하며, 로그 암호화나 검증 문제는 DAS/DA 와 상의하셔야 합니다. You should be aware of those issues and discuss DAS/DA for log encipherment or verification issues. 
 
> 참고로 여러 depth의 json 값도 Hive의 get_json_object() 함수를 이용해 추출이 가능합니다.  For your information, json value with several depth can be extracted using get_json_object() function in Hive.

<br/>

## Usage

### Java (Client, Server)

#### For Obfuscation

Android APK 난독화 시에는, Shuttle 을 난독화 대상에서 **반드시** 제외해야 합니다. 
When you obfuscate Android APK, Shuttle must be exempted from the obfuscation object. 

```
-keep class com.skplanet.pdp.sentinel.shuttle.** { *; }
```

<br/>

#### For default value (default value), null, Empty string(Empty String)

| Field: Header / Body | Shuttle: Client / Server |  INPUT: none / `null` / `""` | STORAGE: Kafka, HDFS | OUTPUT | note | migration |
| -------------------- | ------------------------ | ---------------------------- | -------------------- | -------| ----- | ----- |
| Header | Client | none (default value, nothing has been entered) | Kafka (intermediate stage) | `""` | Represent empty value with `""`빈값을 `""` 로 표현 | 추후 `JSONObject.NULL` 로 변경예정 Later, it will be changed to JSONObject.NULL. `JSONObject.NULL` 로 빈값을 표현하게 되면, Client 셔틀로 전송된 로그는 `""` 를 HDFS 에서 *TSV* 로 저장할 때 `''` 빈 문자로 변경됨 If an empty value is represented as `JSONObject.NULL`, logs trasferred to client shuttle will be changed to an empty string `''` when saving `""` in TSV at HDFS.  |
| Header | Client | `null` | Kafka (Intermediate stage) | `""` | 빈값을 `""` 로 표현Represent empty value with `""` | 추후 `JSONObject.NULL` 로 변경예정.Later, it will be changed to `JSONObject.NULL`.   `JSONObject.NULL` 로 빈값을 표현하게 되면, Client 셔틀로 전송된 로그는 `""` 를 HDFS 에서 *TSV* 로 저장할 때 `''` 빈 문자로 변경됨 If an empty value is represented as `JSONObject.NULL`, logs transferred to the client shuttle will be changed to an empty string `''` when saving `""`in TSV at HDFS.|
| Header | Server | `null` | Kafka (Intermediate stage) | `""` | 빈값을 `""` 로 표현 Represent an empty value with `""` | 서버 로그는 중간 단계부터 *TSV* 포맷 Server log will be *TSV* format since the intermediate stage. |
| Header | Server | none (default value, nothing has been entered) | Kafka (Intermediate stage) | `""` | 빈값을 `""` 로 표현 Represent an empty value with `""` | 서버 로그는 중간 단계부터 *TSV* 포맷 Server logs will be *TSV* format since the intermediate stage|
| Header | Header | `""`  (empty string) | Kafka (Intermediate stage) | `""` | | |
| Header | Header | ALL | HDFS (The final stage) | `''` | *TSV* 포맷으로 로그를 저장하므로 중간단계의 `""` 가 `''` (빈 문자, 값이 없음)As logs are saved in *TSV* format, `""` in the intermediate stage becomes `''` (empty string, null value) | |
| Body | Client | none | ALL | Delete the key | 바디에서는 빈 값을 표현하기 위해 해당 키를 삭제 Delete the key to represent an empty value at the body | 추후 `JSONObject.NULL` 로 변경예정 Later, it will be changed to `JSONObject.NULL` |
| Body | Client | `null` | ALL | Delete the key | 바디에서는 빈 값을 표현하기 위해 해당 키를 삭제 Delete the key to represent empty value at the body | 추후 `JSONObject.NULL` 로 변경예정 Later, it will be changed to `JSONObject.NULL` |
| Body | Server | none | ALL | Delete the key | 바디에서는 빈 값을 표현하기 위해 해당 키를 삭제 Delete the key to represent the empty value at the body | |
| Body | Server | `null` | ALL | 키 삭제 Delete the key| 바디에서는 빈 값을 표현하기 위해 해당 키를 삭제 Delete the key to represent the empty value at the body | |
| Body | ALL | `""` | ALL | `""` | | |

정리하면, 셔틀에 **빈 값** 을 표현하기 위해 `null` 값을 이용할 수 있으나, *Header* (*TSV*) 와 *Body* (*JSON*) 에서 **빈 값이 다르게 표현되고**, 저장된 위치 (Kafka 또는 HDFS) 에 따라 다르니 알고 사용하시면 됩니다. 
To sum up, be aware that even though `null` value can be used to express **empty value** in Shuttle, **the empty value will be represented differently** in *Header* (*TSV*) and *Body* (*JSON*), and the value will also be different based on saved location (Kafka or HDFS).

<br/>

#### 사용법 무엇의?
Shuttle **jar** 파일을 클래스패스에 포함하고 아래처럼 사용할 수 있습니다.  
Shuttle **jar** file can be included in class pass and use like the below

- 서버용 Shuttle 의 경우 암호화 관련 의존성이 있습니다. [서버용 셔틀 사용법] (http://wiki.skplanet.com/pages/viewpage.action?pageId=73762456) 페이지 참조 부탁드립니다. (내부망) 
- In terms of Shuttle for server, it has a dependency regarding to ecipherment. Please refer to [how to use Shuttle for server](http://wiki.skplanet.com/pages/viewpage.action?pageId=73762456) web page. (Internal network)

```java
// 생성 Create
SampleSentinelShuttle shuttle = new SampleSentinelShuttle();

// 헤더 또는 바디에 기록하기 위해 같은 이름을 가진 setter 메소드를 이용할 수 있습니다. Setter method with the same name as the field to record data for each field in the header or body
// 예를 들어 `page_id` 값을 기록해야 한다면 `page_id` 메소드를 이용하면 됩니다. 
For example, use 'page_id' method to record 'page_id' value. 
shuttle.page_id("/main/card/list").action_id("tap.my_card").card_num("2012-3XXX-XXXX-XXXX").card_company("Hana SK").expired_date("MM/YY"); 


// `setBodyOf` 메소드를 이용해서 한번에 세팅할 수 있습니다. 이 경우 메소드 이름처럼 *Body* 만 세팅되고, 
You can set Body value at once using 'setBodyOf' method. In this case, only *Body* is set like a method name
// 메소드 이름에 나와있는 *KEY* 헤더값이 자동 세팅됩니다. (이 예제에서는 `page_id`, `action_id` 가 `main_card_list`, `tap_my_card` 로 세팅) 
*KEY* header value in the method name will be set automatically. (In this example, 'page_id', 'action_id' are set to 'main_card_list'. 'tap_my_card')
shuttle.setBodyOfMain_card_list__tap_my_card("2012-3XXX-XXXX-XXXX", null /* if you don't want to record the value */,"MM/YY");
// session_id 헤더 값을 기록하고, 나머지 Body 값을 setBodyOf 메소드를 이용해서 기록하는 경우 
When you record session_id header value and record other Body value using setBodyOf method.
shuttle.session_id("AF0EF").setBodyOfMain_card_list__tap_my_card("2012-3XXX-XXXX-XXXX", null ,"MM/YY"); 

// Sentinel에서 `setBodyOf` 메소드를 사용하지 않음을 표기한 경우에는 `setBodyByJSonString` 메소드를 이용해 Body 값을 기록 할 수 있음 
When you selected not to use 'setBodyOf' method in Sentinel, use 'SetBodyByJSonString' method to record Body value. 
// (!) 사용을 권장하지 않습니다. Using (!) is not recommended
// 주의사항 Caution
// - 세팅한 값이 올바른 JSon 형태의 String이 아니라면, JSonObject로 parsing이 되지 않아 `toJSonObject` 메소드 이용시 빈 body가 리턴 됨 
If a set value is not String in appropriate JSon format, it would not be parsing to JSonObject so that an empty body will be returned when you use 'toJSonObject' method. 
// - 정의하지 않은 key값을 넣어도 오류가 발생하지 않음 Error does not occur even though undefined key value is entered.
// - body에 `set` 메소드를 사용 후 `setBodyByJSonString` 메소드를 이용하면 기존 `set` 메소드로 세팅한 Body 값이 사라짐 
If you use 'SetBodyByJSonString' method after using 'set' method in body, the current Body value set by 'set' method would disappear. 
// - `set` 메소드로 세팅 후 `setBodyByJSonString` 메소드를 이용하여 Body를 재 세팅하면 `set` 메소드로 세팅한 값을 `get` 메소드로 얻을 수는 있지만, toJSONObject() 메소드나, toString() 메소드 호출 시에는 `setBodyByJSonString`의 Body값만이 출력되게 됨.    
If you reset Body using 'setBodyByJSonString' method after setting with 'set' method, you would obtain a value set by 'set' method using 'get' method, but if you call toJSONObject() method or toString() method, only Body value of 'setBodyByJSonString' would be printed.
shuttle.setBodyByJSonString("{\"auth_no\":\"A213213\",\"card_order\":1,"\"app_version\":\"2.3.1\"}"); 
```

<br/>

**Rake** 에 값을 기록한 Shuttle 을 넘겨주려면 다음처럼 사용합니다. To transfer value entered Shuttle to Rake, use  like the below.  ( Refer to [Rake-Android API](https://github.com/skpdi/rake-document/wiki/1.-Rake-Android-(%ED%95%9C%EA%B5%AD%EC%96%B4)) ) 

```java
// 서버용 셔틀은 `toJSONObject()` 가 아니라 `toString()` 을 호출해주세요. Please call 'toString()' not 'toJSONObject()' for Server Shuttle
// 서버용 셔틀 위키 - http://wiki.skplanet.com/pages/viewpage.action?pageId=73762456 Server Shuttle wiki

rake.track(shuttle.toJSONObject());
```

디버깅을 위해 `toString` 메소드를 사용할 수 있습니다. 
`toString` method can be used for debugging

```java
logger.debug(shuttle.toString());
```

<br/>

### Objective-C (Client Only)

Shuttle 파일을 프로젝트에 포함하고 다음처럼 사용할 수 있습니다. 
Shuttle file can be included into the project and used like the below. 

```objective-c
// 주의사항: 이 코드는 클라이언트 셔틀의 사용법을 다룹니다. 
Caution: this code is an instruction for client shuttle

// 생성 Create
SampleSentinelShuttle *shuttle = [[SampleSentinelShuttle alloc] init];

// 필드(컬럼) 값 세팅 Setting field (column) value
// 기록해야 하는 컬럼과 같은 이름을 가진 setter 메소드를 이용할 수 있습니다. 
You can use the setter method that the name is same as the column name that you need to record
// 예를 들어 `page_id` 값을 기록해야 한다면 `page_id` 메소드를 이용하면 됩니다. 
For example, if you need to record 'page_id' value, use 'page_id' method.
[shuttle page_id:@"/main/card/list"];
[shuttle action_id:@"tap.my_card"]; 

// 그러나 위 방법보다는 setBodyOf 메소드를 이용하는 것을 권장합니다. 
However, it is recommended to use setBodyOf method rather than the method above.
// 위 처럼 사용할 경우, 실수로 메소드 호출을 누락할 수 있기 때문입니다. This is because if you use like the above, calling a method could be omitted by accident. 
// setBodyOf 메소드는 필요한 컬럼들을 모두 파라미터로 넘겨야 하기 때문에, 실수로 누락할 일이 없습니다. 
Since setBodyOf method must transfer all the needed columns to parameter, the columns would not be omitted. 
// setBodyOf 메소드를 이용하면, page_id, action_id 는 자동으로 기록됩니다. 이외의 Header 값은 직접 체이닝해서 사용해야 합니다. 
If you use setBodyOf method, page_id, action_id are recorded automatically. You need to chaining other Header values by yourself. 
[shuttle setBodyOf_allcoupon_brand_brandcoupon__list_tap_coupon_with_brand_id:@"123123"];

// Sentinel에서 `setBodyOf` 메소드를 사용하지 않음을 표기한 경우에는 `bodyByJSonString` 값을 세팅해 Body 값을 기록 할 수 있음 
If you selected not to use 'setBodyOf' method in Sentinel, you can set 'bodyByJSonString' value to record Body value. 
// (!) 사용을 권장하지 않습니다. It is not recommended to use (!)
// 주의사항 Caution
// - 세팅한 값이 올바른 JSon 형태의 NSString이 아니라면, `toString` 메소드나 `toNSDictionary` 메소드 이용시 JSonObject로 parsing이 되지 않아 빈 body가 리턴 됨 `{}` 
If the set value is not NSString in an appropriate JSon format, empty body would be returned '{}' because it would not be parsing to JSonObject when you use either 'toSting' method or 'toNSDictionary' method.
// - 정의하지 않은 key값을 넣어도 오류가 발생하지 않음 
Error would not occur even though you enter the undefined key value.
// - body에 `setter` 메소드를 사용 후 `bodyByJSonString setter` 메소드를 이용하면 기존 `setter` 메소드로 세팅한 Body 값이 사라짐 
If you use 'bodyByJSonString setter' method after using 'setter' method to body, the Body value set by 'setter' method would disappear. 
// - `setter` 메소드로 세팅 후 `bodyByJSonString setter` 메소드를 이용하여 Body를 재 세팅하면 `setter` 메소드로 세팅한 값을 `getter` 메소드로 얻을 수는 있지만, `getImmutableJSONObject` 메소드나 호출 시에는 `bodyByJSonString`의 Body값 만이 출력되게 됨. 
You can obtain a value set by 'setter' method using 'getter' method if you reset Body using 'bodyByJSonString setter' method after set using 'setter' method but, only Body value of 'bodyByJSonString' would be extracted when you call 'getImmutableJSONObject' method.
[shuttle bodyByJSonString:@"{\"auth_no\":\"A213213\",\"card_order\":1,","\"app_version\":\"2.3.1\"}"];                     

// clearBody 메소드를 이용해서, 값을 비울 수 있습니다. You can empty the value using clearBody method.
[shuttle clearBody];
```

<br/>

**Rake** 에 값을 기록한 Shuttle 을 넘겨주려면 다음처럼 사용합니다. Use  the code below to transfer value recorded Shuttle to Rake. ( Refer to [Rake-iPhone API](https://github.com/skpdi/rake-document/wiki/2.-Rake-iPhone-(%ED%95%9C%EA%B5%AD%EC%96%B4)) ) 

```objective-c
[rake track:[shuttle toNSDictionary]];
```

디버깅을 위해 `toString` 메소드를 사용할 수 있습니다.
`toString` method can be used for debugging
```objective-c
NSLog(@"%@",[shuttle toString]);
```
<br/>

### Javascript (Client Only)

Shuttle 파일을 <\script\> 를 이용해서 로드 한 뒤에 다음처럼 사용할 수 있습니다. Shuttle file can be used after loading with <\script\> like the below. 

```javascript
// 주의사항: 이 코드는 클라이언트 셔틀의 사용법을 다룹니다. 
Caution: this code is an instruction for client shuttle.

// 생성 Create
var shuttle = new SampleSentinelShuttle();

// 필드(컬럼) 값 세팅 Setting field (column) value
// 기록해야 하는 컬럼과 같은 이름을 가진 setter 메소드를 이용할 수 있습니다. 
You can use setter method that the name is same as the column you need to record. 
// 예를 들어 `page_id` 값을 기록해야 한다면 `setPage_id` 메소드를 이용하면 됩니다. For example, if you need to record 'page_id' value, use 'setPage_id' method. 
shuttle.setPage_id("new page").setAction_id("hello action");


// 그러나 위 방법보다는 setBodyOf 메소드를 이용하는 것을 권장합니다. 
However, it is recommended to use setBodyOf method rather than the method above
// 위 처럼 사용할 경우, 실수로 메소드 호출을 누락할 수 있기 때문입니다. 
If you use like the above, calling a method could be omitted by accident.
// setBodyOf 메소드는 필요한 컬럼들을 모두 파라미터로 넘겨야 하기 때문에, 실수로 누락할 일이 없습니다. 
Since setBodyOf method must transfer all the needed columns to parameter, the columns would not be omitted by accident. 
// setBodyOf 메소드를 이용하면, page_id, action_id 는 자동으로 기록됩니다. If you use setBodyOf method, page_id, action_id would be recorded automatically.
shuttle.setBodyOf_event_purchase__event_purchase("event_name","purchase_id", purchase_amount);  

// setBodyOf 메소드는 Body 값을 기록하므로 추가적인 Header 값을 기록하기 위해서는 다음처럼 체이닝해서 사용합니다. Since setBodyOf method records Body value, you need to chaining like the below in order to record additional Header value
shuttle.setSession_id("AFD0104").setBodyOf_event_purchase__event_purchase("event_name","purchase_id", purchase_amount);

// Sentinel에서 `setBodyOf` 메소드를 사용하지 않음을 표기한 경우에는 `bodyByJSonString` 값을 세팅해 Body 값을 기록 할 수 있음 
If you selected not to use 'setBodyOf' method in Sentinel, you can record Body value by setting 'bodyByJSonString' value. 
// (!) 사용을 권장하지 않습니다. It is not recommended to use (!)
// 주의사항 Caution
// - 세팅한 값이 올바른 JSon 형태의 string이 아니라면, `getImmutableJSONObject` 메소드 이용시 parsing이 되지 않아 빈 body가 리턴 됨 If set value is not string in an appropriate JSon format, empty body would be returned because it would not be parsing when you use 'getImmutableJSONObject' method.
// - 정의하지 않은 key값을 넣어도 오류가 발생하지 않음 
Error would not occur even though you enter the undefined key value. 
// - body에 `set` 메소드를 사용 후 `setBodyByJSonString` 메소드를 이용하면 기존 `set` 메소드로 세팅한 Body 값이 사라짐 
If you use 'setBodyByJSonString' method after using 'set' method in the body, the existed Body value set by 'set' method would disappear.
// - `set` 메소드로 세팅 후 `setBodyByJSonString` 메소드를 이용하여 Body를 재 세팅하면 `getImmutableJSONObject` 메소드 호출 시에는 `setBodyByJSonString`로 세팅한 Body 값 만이 출력되게 됨.  
If you reset Body using 'setBodyByJSonString' method after setting with 'set' method, only Body value set by 'setBodyByJSonString' would be extracted when you call 'getImmutableJSONObject' method
shuttle.setBodyByJSonString("{\"auth_no\":\"A213213\",\"card_order\":2,\"app_version\":\"2.3.1\"}");

// clearBody 메소드를 이용해서, 값을 비울 수 있습니다. 
You can clear value using clearBody method
shuttle.clearBody();
```

<br/>

**Rake** 에 값을 기록한 Shuttle 을 넘겨주려면 다음처럼 사용합니다.  Use the code below to transfer value entered Shuttle to Rake (Refer to [Rake-Web API](https://github.com/skpdi/rake-document/wiki/3.-Rake-Web-(%ED%95%9C%EA%B5%AD%EC%96%B4)) )

```javascript
rake.track(shuttle.getImmutableJSONObject());
```
## Related web-page
- [Types that you can use at the Sentinel Shuttle](http://wiki.skplanet.com/display/DIT/Types+that+you+can+use+at+the+Sentinel+Shuttle)
- [Instruction to use Shuttle for Server - adding dependency](http://wiki.skplanet.com/display/DIT/Instruction+to+use+Shuttle+for+Server)