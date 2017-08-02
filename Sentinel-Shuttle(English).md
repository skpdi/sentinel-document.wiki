
This is a library managing a format to leave logs based on the defined standard through Sentinel Schema.
You can conveniently leave logs to the column using Setter method.You can download Shuttle from [Sentinel Webpage](http://sentinel.skplanet.com:9090/)
Shuttle is in charge of a format only. In order to transfer data, Shuttle must be used with [Rake](https://github.com/skpdi/rake-document/wiki).

- Shuttle for Client (Java, Objective-C, JavaScript)
- Shuttle for Server (Java)

## Effect
- It can prevent field name error. (IDE auto-fill)
- It supports field value escaping. (\n, \r, other odd ASCII code)
- It prevents field type discordance (If you enter String where Integer is needed, it would not be compiled)
-  Create log version automatically
-  Log version format:  #define within the sheet #version: shuttle version: schema version (concat with ":" without a space)
-  Create a log format (JSON/TSV) automatically

## Caution - differences between Shuttle for Client and Shuttle for Server
- Shuttle is **not** thread safe. If you need to use multi thread (e.g. *Controller*), create shuttle every time, and if it is too heavy to create shuttle every time, please use [Thread Local](https://docs.oracle.com/javase/7/docs/api/java/lang/ThreadLocal.html), Spring scope.  
- Shuttle for Client supports Android, iOS, Javascript version without a dependency
- Shuttle for Server supports a Java version only. It has a dependency. You need to use  Shuttle.toString (Not *toJSONObject*)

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
| Body Only     | json                            | JSONObject (*null*) | var | NSMutableDictionary* (*nil*) | encryption and verification will not be supported|

<br/>

> If you use JSON type for Body column type, the errors like below might occur.

> In this case, the body, which is 1 depth originally, will be more than 2 depth.
> Encryption would not be supproted for the value which json is more than 2 depth
> Verification would not be supported for the value which Json is more than 2 depth

> You should be aware of those issues and discuss log encryption or verification issues with DAS/DA
 
> For your information, json value with several depths can be extracted using get_json_object() function in Hive.

<br/>

## Usage

### Java (Client, Server)

#### For Obfuscation
 
When you obfuscate Android APK, Shuttle **must** be exempted from the obfuscation object. 

```
-keep class com.skplanet.pdp.sentinel.shuttle.** { *; }
```

<br/>

#### For default value (default value), null, Empty string(Empty String)

| Field: Header / Body | Shuttle: Client / Server |  INPUT: none / `null` / `""` | STORAGE: Kafka, HDFS | OUTPUT | note | migration |
| -------------------- | ------------------------ | ---------------------------- | -------------------- | -------| ----- | ----- |
| Header | Client | none (default value, nothing has been entered) | Kafka (intermediate stage) | `""` | `""` represents an empty value| Later, it will be changed to JSONObject.NULL If `JSONObject.NULL` represents empty values, logs trasferred to client shuttle would be changed to an empty string `''` when saving `""` in TSV at HDFS.  |
| Header | Client | `null` | Kafka (Intermediate stage) | `""` | `""` represents an empty value|Later, it will be changed to `JSONObject.NULL`.  `JSONObject.NULL` represents empty values, logs transferred to the client shuttle would be changed to an empty string `''` when saving `""`in TSV at HDFS.|
| Header | Server | `null` | Kafka (Intermediate stage) | `""` |`""` represents an empty value| Server log will be *TSV* format since the intermediate stage. |
| Header | Server | none (default value, nothing has been entered) | Kafka (Intermediate stage) | `""` | `""` represents an empty value | Server logs will be *TSV* format since the intermediate stage|
| Header | Header | `""`  (empty string) | Kafka (Intermediate stage) | `""` | | |
| Header | Header | ALL | HDFS (The final stage) | `''` |As logs are saved in *TSV* format, `""` in the intermediate stage becomes `''` (empty string, null value) | |
| Body | Client | none | ALL | Delete the key | Delete the key if there is no value in the body | Later, it will be changed to `JSONObject.NULL` |
| Body | Client | `null` | ALL | Delete the key | Delete the key to if there is no value in the body | Later, it will be changed to `JSONObject.NULL` |
| Body | Server | none | ALL | Delete the key | Delete the key if there is no value in the body| |
| Body | Server | `null` | ALL | Delete the key| Delete the key if there is no value in the body | |
| Body | ALL | `""` | ALL | `""` | | |

To sum up, be aware that even though `null` value can be used to express **empty value** in Shuttle, **the empty value will be represented differently** in *Header* (*TSV*) and *Body* (*JSON*), and the value will also be different based on saved location (Kafka or HDFS).

<br/>

#### How to use Shuttle
Shuttle **jar** file can be included into class pass and used like the below

- In terms of Shuttle for server, it has a dependency regarding to encryption. Please refer to [how to use Shuttle for server](http://wiki.skplanet.com/pages/viewpage.action?pageId=73762456) web page. (Internal network)

```java
// Create
SampleSentinelShuttle shuttle = new SampleSentinelShuttle();

// You can use setter method that the name is same as the field name to record data in the header or body
// For example, use 'page_id' method to record 'page_id' value. 
shuttle.page_id("/main/card/list").action_id("tap.my_card").card_num("2012-3XXX-XXXX-XXXX").card_company("Hana SK").expired_date("MM/YY"); 


// You can set Body value at once using 'setBodyOf' method. In this case, only *Body* is set like the method name
// *KEY* header value in the method name will be set automatically. (In this example, 'page_id', 'action_id' are set to 'main_card_list'. 'tap_my_card')
shuttle.setBodyOfMain_card_list__tap_my_card("2012-3XXX-XXXX-XXXX", null /* if you don't want to record the value */,"MM/YY");
// When you record session_id header value and record other Body value using setBodyOf method.
shuttle.session_id("AF0EF").setBodyOfMain_card_list__tap_my_card("2012-3XXX-XXXX-XXXX", null ,"MM/YY"); 

// When you selected not to use 'setBodyOf' method in Sentinel, use 'SetBodyByJSonString' method to record Body value. 
// It is not recommended to use (!)
// Caution
// -If a set value is not String an in appropriate JSon format, it would not be parsing to JSonObject so that an empty body will be returned when you use 'toJSonObject' method. 
// - Error does not occur even though undefined key value is entered.
// - If you use 'SetBodyByJSonString' method after using 'set' method in body, the current Body value set by 'set' method would disappear. 
// - If you reset Body using 'setBodyByJSonString' method after setting with 'set' method, you would be able to obtain a value, which is set by 'set' method, using 'get' method but, if you call toJSONObject() method or toString() method, only Body value of 'setBodyByJSonString' would be printed.
shuttle.setBodyByJSonString("{\"auth_no\":\"A213213\",\"card_order\":1,"\"app_version\":\"2.3.1\"}"); 
```

<br/>

To transfer the Shuttle that values are entered to **Rake**, use like the below.  ( Refer to [Rake-Android API](https://github.com/skpdi/rake-document/wiki/1.-Rake-Android-(%ED%95%9C%EA%B5%AD%EC%96%B4)) ) 

```java
// Please call 'toString()' not 'toJSONObject()' for Shuttle for Server
// Shuttle for server wiki - http://wiki.skplanet.com/pages/viewpage.action?pageId=73762456 

rake.track(shuttle.toJSONObject());
```

`toString` method can be used for debugging

```java
logger.debug(shuttle.toString());
```

<br/>

### Objective-C (Client Only)

Shuttle file can be included into the project and used like the below. 

```objective-c
// Caution: this code is an instruction for shuttle for client

// Create
SampleSentinelShuttle *shuttle = [[SampleSentinelShuttle alloc] init];

// Setting the field (column) value
// You can use the setter method that the name is same as the column name that you need to record
// For example, if you need to record 'page_id' value, use 'page_id' method.
[shuttle page_id:@"/main/card/list"];
[shuttle action_id:@"tap.my_card"]; 

// However, it is recommended to use setBodyOf method rather than the method above.
// This is because if you use like the above, calling a method could be omitted by accident. 
// Since setBodyOf method must transfer all the necessary columns to parameter, the columns would not be omitted. 
// If you use setBodyOf method, page_id, action_id are recorded automatically. You need to chaining by yourself for other Header values. 
[shuttle setBodyOf_allcoupon_brand_brandcoupon__list_tap_coupon_with_brand_id:@"123123"];

// If you selected not to use 'setBodyOf' method in Sentinel, you can set 'bodyByJSonString' value to record Body value. 
// It is not recommended to use (!)
// Caution
// -If the set value is not NSString in an appropriate JSon format, empty body would be returned '{}' because it would not be parsing to JSonObject when you use either 'toSting' method or 'toNSDictionary' method.
// - Error would not occur even though you enter the undefined key value.
// - If you use 'bodyByJSonString setter' method after using 'setter' method in body, the Body value, which is set by 'setter' method, would disappear. 
// - If you reset Body using 'bodyByJSonString setter' method after set using 'setter' method, you could obtain a value, which is set by 'setter' method, using 'getter' method. However, only Body value of 'bodyByJSonString' would be extracted when you call 'getImmutableJSONObject' method.
[shuttle bodyByJSonString:@"{\"auth_no\":\"A213213\",\"card_order\":1,","\"app_version\":\"2.3.1\"}"];                     

// You can empty the value using clearBody method.
[shuttle clearBody];
```

<br/>

Use  the code below to transfer Shuttlet that values are entered to **Rake**. ( Refer to [Rake-iPhone API](https://github.com/skpdi/rake-document/wiki/2.-Rake-iPhone-(%ED%95%9C%EA%B5%AD%EC%96%B4)) ) 

```objective-c
[rake track:[shuttle toNSDictionary]];
```

`toString` method can be used for debugging
```objective-c
NSLog(@"%@",[shuttle toString]);
```
<br/>

### Javascript (Client Only)

Shuttle file can be used after loading with <\script\> like the below. 

```javascript
// Caution: this code is an instruction for client shuttle.

// Create
var shuttle = new SampleSentinelShuttle();

// Setting the field (column) value
// You can use setter method that the name is same as the column you need to record. 
// For example, if you need to record 'page_id' value, use 'setPage_id' method. 
shuttle.setPage_id("new page").setAction_id("hello action");


// However, it is recommended to use setBodyOf method rather than the method above
// If you use like the above, calling a method could be omitted by accident.
// Since setBodyOf method must transfer all the necessary columns to parameter, the columns would not be omitted by accident. 
// If you use setBodyOf method, page_id, action_id would be recorded automatically.
shuttle.setBodyOf_event_purchase__event_purchase("event_name","purchase_id", purchase_amount);  

// Since setBodyOf method records Body value, you need to chaining like the below in order to record additional Header value
shuttle.setSession_id("AFD0104").setBodyOf_event_purchase__event_purchase("event_name","purchase_id", purchase_amount);

// If you selected not to use 'setBodyOf' method in Sentinel, you can record Body value by setting 'bodyByJSonString' value. 
// It is not recommended to use (!)
// Caution
// - If the set value is not string in an appropriate JSon format, the empty body would be returned because it would not be parsing when you use 'getImmutableJSONObject' method.
// - Error would not occur even though you enter the undefined key value. 
// - If you use 'setBodyByJSonString' method after using 'set' method in the body, the existed Body value set by 'set' method would disappear.
// - If you reset Body using 'setBodyByJSonString' method after setting with 'set' method, only Body value set by 'setBodyByJSonString' would be extracted when you call 'getImmutableJSONObject' method
shuttle.setBodyByJSonString("{\"auth_no\":\"A213213\",\"card_order\":2,\"app_version\":\"2.3.1\"}");

// You can clear value using clearBody method
shuttle.clearBody();
```

<br/>

Use the code below to transfer Shuttle that values are entered to **Rake** (Refer to [Rake-Web API](https://github.com/skpdi/rake-document/wiki/3.-Rake-Web-(%ED%95%9C%EA%B5%AD%EC%96%B4)) )

```javascript
rake.track(shuttle.getImmutableJSONObject());
```

## Related web-page
- [Types that you can use at the Sentinel Shuttle](http://wiki.skplanet.com/display/DIT/Types+that+you+can+use+at+the+Sentinel+Shuttle)
- [Instruction to use Shuttle for Server - adding dependency](http://wiki.skplanet.com/display/DIT/Instruction+to+use+Shuttle+for+Server)