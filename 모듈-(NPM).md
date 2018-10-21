## 모듈이란?
- 부품, 모델..
- [Node.js 의 모듈](https://nodejs.org/dist/latest-v8.x/docs/api/)

## NPM
- Node Package Manager
- javascript 모듈과 혼동하면 안됨! * Node.js 모듈은 Node.js 에서만 사용 가능
- Node 계의 앱스토어 (타인이 만든 앱을 사용할 수 있음)
- 설치, 삭제, 업그레이드, 의존성 관리
- Node.js 로 개발하지 않더라도 사용 가능
- [공식 사이트](https://www.npmjs.com/)

## 설치 및 사용
1. 모듈을 전역에 설치 (-g 옵션)
```
npm install uglify-js -g
```
2. 디렉토리에 설치
```
npm install uglify-js
```
3. 코드 작성
```javascript
// pretty.js
function hello(name) {
    console.log('Hi, ' + name);
}
hello('yoonah');
```
4. 실행
```
uglify pretty.js
```
```
uglify pretty.js -m
```
```
uglify pretty.js -o uglified.js -m
```
5. 결과


