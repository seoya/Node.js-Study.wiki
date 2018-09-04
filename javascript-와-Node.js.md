## javascript의 역사
- web > web browser > javascript (1990 ~ 2002)
- 초기에 javascript는 철저히 웹에서만 동작하였음 (웹이라는 틀에 갖혀있었음)
- 2004 google에서 GMAIL, GMAP 출시 (javascript로 구현)
- 2008 google에서 브라우저의 성능을 높이기 위하여 javascript 엔진을 직접 개발 => V8
- 점차 웹 뿐만 아니라 다른 서비스를 구현할 수 있게 됨
- 2009 Node.js 탄생

## Node.js
- [V8](https://en.wikipedia.org/wiki/Chrome_V8) + [event-driven](http://jasonim.me/dev/146) + [non-blocking IO](https://tech.peoplefund.co.kr/2017/08/02/non-blocking-asynchronous-concurrency.html)
- 브라우저 뿐 아니라 서버에서도 동작 가능
- javascript = language / Node.js = runtume
- ex) alert('Hello World!'); 를 실행 할 때 alert function 자체는 웹 브라우저에서 동작하는 javascript 함수이므로 브라우저에서는 동작하지만, Node.js에서는 동작하지 않음
- Python, Ruby, PHP, JAVA 와 동일 선상에 있는 언어
- 성능이 좋음 (V8 엔진 사용)
- client = server 하나의 언어로 온전한 애플리케이션 구현 가능

## 참고 동영상
https://youtu.be/AkMjAlHwCy0