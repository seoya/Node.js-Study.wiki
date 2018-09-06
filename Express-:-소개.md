## Express
- Node.js framework
- [reference](http://expressjs.com/en/4x/api.html)

## 설치
1. 디렉토리(working directory) 생성
```bash
$ mkdir myapp
$ cd myapp
```
2. 프로젝트 (초기)설정
```bash
$ npm init
```
```bash
...
package name: (project)
version: (1.0.0)
description: node.js project
entry point: (test.js)
test command:
git repository: (https://github.com/seoya/Node.js-Study)
keywords:
author: yxxnah
license: (ISC)
About to write to /Users/seoyoonah/dev/js/project/package.json:

{
  "name": "project",
  "version": "1.0.0",
  "description": "node.js project",
  "main": "test.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "repository": {
    "type": "git",
    "url": "git+https://github.com/seoya/Node.js-Study.git"
  },
  "author": "yxxnah",
  "license": "ISC",
  "bugs": {
    "url": "https://github.com/seoya/Node.js-Study/issues"
  },
  "homepage": "https://github.com/seoya/Node.js-Study#readme"
}


Is this ok? (yes) yes
```
**=> package.json 파일이 생성됨을 확인하자!**

3. 설치
```bash
$ npm install express --save
```
**=> package-lock.json 파일, node_modules 폴더가 생성됨을 확인하자!**