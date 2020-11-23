# 📌 CSS-in-JS

* `CSS-in-JS` 는 외부의 파일에 CSS를 정의하는 대신에 Javascript와 결합하는 패턴을 의미한다.
* React에 포함된 기능이 아니며, 별도의 라이브러리로 제공되고 있다.

### 인라인 스타일이 동작하는 방법

```jsx
const textStyles = {
  color: white,
  backgroundColor: black
}

<p style={textStyles}>inline style!</p>
```

**브라우저 DOM 연결 결과:**

```html
<p style="color: white; backgrond-color: black;">inline style!</p>
```

### CSS-in-JS가 동작하는 방법

```jsx
import styled from 'styled-components';

const Text = styled.div`
  color: white,
  background: black
`

<Text>Hello CSS-in-JS</Text>
```

**브라우저 DOM 연결 결과:**

```html
<style>
.hash136s21 {
  background-color: black;
  color: white;
}
</style>

<p class="hash136s21">Hello CSS-in-JS</p>
```

### CSS-in-JS 사용 장점

* 컴포넌트로 생각하기 - 스타일시트의 묶음을 유지보수 할 필요가 없음
* Javascript 환경을 최대한 활용하여 CSS를 향상시킴

* 코드 공유 - Javascript와 CSS 사이에 상수와 함수를 쉽게 공유할 수 있음
* 죽은 코드 제거
* CSS 유닛 테스트

* ... 등

### CSS-in-JS 사용 단점

* Learning curve
* 새로운 의존성
* 프론트엔드를 처음 접하는 사람이 적응하기 어려움

### 인기있는 CSS-in-JS 라이브러리

* styled-components
* JSS-React
* glamorous
* Radium
* Aphrodite
* Stylotron

### 기타

#### 다양한 웹 스타일링 기술

* Sass
* BEM
* CSS Module
* CSS in JS

### 💌 출처

https://d0gf00t.tistory.com/22



# 📌 styled-components

* 팀원 모두 CSS-in-JS가 처음이기 때문에 현존하는 CSS-in-JS 관련 리액트 라이브러리 중 가장 인기있는 라이브러리인 `styled-components`를 선택하였다.

### React 프로젝트에 styled-components 적용하기

1. styled-components 설치하기

   ```bash
   npm install --save-dev styled-components
   ```

2. 컴포넌트 파일에 적용하기

   **예제) 고정스타일링**

   ```jsx
   import React from "react"
   import styled from "styled-components"
   
   const StyledButton = styled.button`
     padding: 0.375rem 0.75rem;
     border-radius: 0.25rem;
     font-size: 1rem;
     line-height: 1.5;
     border: 1px solid lightgray;
     color: gray;
     backgroud: white;
   `
   
   function Button({ children }) {
     return <StyledButton>{children}</StyledButton>
   }
   ```

   **예제) 가변스타일링1**

   Styled Components는 React 컴포넌트에 넘어온 props에 따라 다른 스타일을 적용하는 기능을 제공한다.

   아래 예에서는, 자바스크립트의 `||` 연산자를 사용하여 props이 넘어오지 않은 경우, 기존에 정의한 기본 색상이 그대로 유지되도록 한다.

   여기서 주의할 점은 `<Button />`에 넘어온, `color`와 `background` prop을 `<StyledButton/>` 컴포넌트로 넘겨줘야 한다는 것이다. (그러지 않을 경우, `<StyledButton/>` 컴포넌트가 해당 prop을 인식하지 못한다.)

   ```jsx
   import React from "react"
   import styled from "styled-components"
   
   const StyledButton = styled.button`
     padding: 0.375rem 0.75rem;
     border-radius: 0.25rem;
     font-size: 1rem;
     line-height: 1.5;
     border: 1px solid lightgray;
   
     color: ${(props) => props.color || "gray"};
     background: ${(props) => props.background || "white"};
   `
   
   function Button({ children, color, background }) {
     return (
       <StyledButton color={color} background={background} Î>
         {children}
       </StyledButton>
     )
   }
   ```

   **예제) 가변스타일링2**

   prop에 따라 바꾸고 싶은 CSS 속성이 위와 같이 하나가 아니라 여러 개일 경우가 있다. 이럴 경우, Styled Components에서 제공하는 `css` 함수를 사용해서 여러 개의 CSS 속성을 묶어서 정의할 수 있다.

   참고로 넘겨야할 prop 값이 많아질 경우, 위와 같이 `...props` 구문을 사용해서 `children` 외에 모든 prop을 간편하게 전달할 수 있다.

   ```jsx
   import React from "react"
   import styled, { css } from "styled-components"
   
   const StyledButton = styled.button`
     padding: 0.375rem 0.75rem;
     border-radius: 0.25rem;
     font-size: 1rem;
     line-height: 1.5;
     border: 1px solid lightgray;
   
     ${(props) =>
       props.primary &&
       css`
         color: white;
         background: navy;
         border-color: navy;
       `}
   `
   
   function Button({ children, ...props }) {
     return <StyledButton {...props}>{children}</StyledButton>
   }
   ```

### 💌 출처

https://www.daleseo.com/react-styled-components/