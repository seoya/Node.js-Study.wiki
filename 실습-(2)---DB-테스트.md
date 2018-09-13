## MYSQL 연동 테스트

### mysql.js
```javascript
var mysql      = require('mysql');
var connection = mysql.createConnection({
  host     : 'localhost',
  user     : 'nodejs', // 사용자명
  password : '비번',
  database : 'opentutorials' // DB명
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
## 실행
```
$ node mysql.js
```