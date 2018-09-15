## DB 생성
- mysql 접속 > 데이터베이스 생성 > 확인

## sample
- 첨부되어있는 파일(sample.sql)로 테이블을 생성하고 데이터를 추가합니다.

## mysql.js 파일 수정
```javascript
var mysql      = require('mysql');
var connection = mysql.createConnection({
  host     : 'localhost',
  user     : 'nodejs', // root로 해도됨
  password : 'dkssyd11',
  database : 'opentutorials' // 본인이 만든 데이터베이스 명
});

// db connect
connection.connect();
 
connection.query('SELECT * FROM topic', function (error, results, fields) {
  if (error) {
    console.log(error);
  }
  //console.log('The solution is: ', results[0].solution);
  console.log(results);
});

connection.end();
```