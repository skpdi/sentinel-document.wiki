> Notice : 작성중입니다.

Sentinel Schema를 통해 정의된 규격대로 로그를 남길 수 있도록 Format 을 담당하는 라이브러리입니다. 
Sentinel [센티넬 홈페이지](http://sentinel.skplanet.com:9090/) 에서 다운 받을 수 있습니다. 
Shuttle 은 포맷만 담당하며, 전송을 위해서는 Rake 와 같이 사용해야 합니다.

- Client용 Shuttle 사용법 (Java, Objective-C, JavaScript)
- Server용 Shuttle 사용법 (Java)

## 효과
- 필드 이름 오타를 방지할 수 있습니다. (IDE 자동완성)
- 필드 값 escaping 을 지원합니다. (\n, \r, 기타 이상한 아스키 코드등)
- 필드 타입 불일치 방지 (Integer 가 필요한데, String 을 넣으면 컴파일이 되지 않습니다.)
- 로그 버전 자동 생성
- 로그버전 형식 : #define시트내의 #version : shuttle version : schema version (공백없이 ":"로 concat)
- 로그 형식(JSON/TSV) 자동 생성

## 관련페이지
- LogAgent 사용자를 위한 Shuttle 포맷 가이드
- Sentinel Shuttle Class Design
- Sentinel Shuttle Maintainer Guide
- Sentinel Shuttle 에서 사용 가능한 타입
- Server 용 Shuttle 사용법





