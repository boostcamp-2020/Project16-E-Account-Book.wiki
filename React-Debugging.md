## React Debugging

간단한 extension 설치로 프론트엔드 프로젝트 디버깅을 수행할 수 있다.

1. vscode extension에서 Debugger for Chrome을 검색한 후에 설치한다.  
설치된 Debugger for Chrome을 이용해서 특정 포트의 특정 경로에 로드된 코드에 debugger를 listen 시킬 수 있다.

2. .vscode 폴더 밑에 launch.json 파일을 생성한다.

3. 다음과 같은 코드를 launch.json 파일에 작성한다.
```
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "chrome",
            "request": "launch",
            "name": "chrome debugger",
            "url": "http://localhost:8000", // 개발 모드 port 로 작성하면 됨
            "webRoot": "${workspaceFolder}/src"
        }
    ]
}
```

4. npm run start(혹은 start_window 등)을 통해 React app을 실행시킨다.

5. 확인하고 싶은 곳에 break point를 생성한 뒤에, 좌측에 Run and Debug 탭에서 start debugging 버튼 클릭하여 debugging을 수행할 수 있다.

[참고] : https://thxwelchs.github.io/react-debug/