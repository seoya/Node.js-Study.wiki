## Express 사용
- Express 객체 생성
```javascript
var app = express();
```
- Server connect
```javascript
// connect
app.listen(3000, function(req, res){

});
```
## Routing (query string)
```javascript
// routing (basic)
app.get('/', function(req, res){ // 사용자가 홈으로 접속하면 함수 실행
    res.send('Home Page');
});
```
## Routing (semantic url)
```javascript
// query string / semantic url
app.get('/topic/:id', function(req, res) { // semantic url >> 'params' / query string >> 'query'
    var topics = [
        'java',
        'script',
        'is'
    ];
    var output = `
      <a href="/topic?id=1">A</a><br/>
      <a href="/topic?id=2">A</a><br/>
      <a href="/topic?id=3">A</a><br/><br/>
      ${topics[req.params.id]}
    `;

    res.send(output);
});
```