## jade
: node.js용으로 만들어진 view 템플릿 엔진이다.
## 설치 
: Express에는 별도의 템플릿 엔진이 없어서 직접 다운로드 해준다.
```bash
$ npm install jade --save
```
## jade, express 연결
: express가 jade를 렌더링 하려면 설정이 필요하다.
1. express에게 template view engine을 알려주는 설정 
2. express에게 template 파일이 모여있는 디렉토리를 알려주는 설정
```javascript
// app.js (main file)
var express = require('express');
var app = express();

app.set('view engine', 'jade')
// 사용할 view engine을 express에게 알려주는 코드
// express 프레임워크와 jade 엔진을 연결!
app.set('views', './views')
// 템플릿이 있는 디렉토리를 express에게 알려주는 코드 (생략가능, 디폴트 경로 ./views)
```