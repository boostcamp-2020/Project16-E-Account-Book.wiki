### 참고할 만한 문서
- [타입스크립트 공식 문서 번역본](https://typescript-kr.github.io/)
- [캡틴 판교님 핸드북](https://joshua1988.github.io/ts/)

### 개발 환경 설정
1. 타입스크립트 설치
``` 
npm install -g typescript 
```

2. 샘플 타입스크립트 파일 작성
```typescript
//index.ts

let value:number;

value = 10;

console.log(value);
```

3. ts를 js로 컴파일
```
tsc index.ts
```
컴파일을 하게되면 index.js로 파일이 생성

4. node index.js 를 실행
```
node index.js
```

### 에러 발생 예시
1. 다음 코드를 tsc로 컴파일시 오류가 발생하게 된다
```typescript
let value :number = "hello";
```

```typescript
index.ts:1:5 - error TS2322: Type 'string' is not assignable to type 'number'.

1 let value :number = "hello";
      ~~~~~

Found 1 error.
```

