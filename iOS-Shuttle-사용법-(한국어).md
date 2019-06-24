#iOS Shuttle 사용법

Sentinel 로그정의서 페이지에서 생성한 iOS용 Shuttle 라이브러리 사용법 입니다.

iOS용 Shuttle은 Objective-C로 개발되었습니다.

```objective-c
// Shuttle 인스턴스를 생성합니다.
SampleSentinelShuttle *shuttle = [[SampleSentinelShuttle alloc] init];

// 필드(컬럼) 값 세팅
// 기록해야 하는 컬럼과 같은 이름을 가진 setter 메소드를 이용할 수 있습니다.
// 예를 들어 `page_id` 값을 기록해야 한다면 `page_id` 메소드를 이용하면 됩니다. 
[shuttle page_id:@"/main/card/list"];
[shuttle action_id:@"tap.my_card"];

// 또는 setBodyOf 메소드를 이용하여 한번에 필요한 값을 셋팅할 수 있습니다.
// setBodyOf 메소드는 필요한 컬럼들을 모두 파라미터로 넘겨야 하기 때문에, 실수로 누락할 일이 없습니다.
// setBodyOf 메소드를 이용하면, page_id, action_id 는 자동으로 기록됩니다.
// setBodyOf 메소드를 이용할 경우, 이전에 입력했던 모든 body 값을 삭제한 다음 인자로 받은 body 값을 새로 입력한다는 점을 참고 바랍니다.
[shuttle setBodyOfMain_card_list__tap_my_card__with__serial_no:@"2012-3XXX-XXXX-XXXX", card:nil, date:@"MM/YY"];                  

// 이외의 Header 값은 직접 체이닝해서 사용해야 합니다.
[[shuttle session_Id:@"AF0EF"] setBodyOfMain_card_list__tap_my_card__with__serial_no:@"2012-3XXX-XXXX-XXXX", card:nil, date:@"MM/YY"];
```

<br/>

**Rake iOS** 에 값을 기록한 Shuttle 을 넘겨주려면 다음처럼 사용합니다. ([Rake-iPhone API](https://github.com/skpdi/rake-document/wiki/2.-Rake-iPhone-(%ED%95%9C%EA%B5%AD%EC%96%B4)) 참고)

```objective-c
[rake track:[shuttle toNSDictionary]];
```

디버깅을 위해 `toJSONString` 메소드를 사용할 수 있습니다.

```objective-c
NSLog(@"%@",[shuttle toJSONString]);
```