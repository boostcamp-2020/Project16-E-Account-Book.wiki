# 📌 SVG란 무엇인가요?

* SVG는 **Scalable Vector Graphic** 이라는 뜻을 갖고 있으며 2차원 백터 그래픽을 표현하기 위해서 탄생하였다.
* SVG의 장점
  * 백터기반이기 때문에 기존의 비트맵 기반의 포맷과 달리 사이즈의 변경에도 깨지지 않고 매끄러운 표현이 가능하다.
  * 기존의 HTML/CSS로는 조금 어려운 Animation이나 효과들을 구현하기 쉽다.
* SVG의 단점
  * Path가 많아지다보면 기존 이미지 포맷들보다 용량이 커질 수 있다.

# 📌 SVG 시작하기

```html
<svg version="1.1" xmlns="http://www.w3.org/2000/svg" width="300px" height="300px" viewBox="0 0 500 500">
```

위 예시를 통해 자세히 알아보자

* `<svg>` 태그는 svg의 루트 태그이며 XHTML 스펙을 따르고 있기 때무네 xmls의 속성을 namespace로 부여하여야 동작한다.
* **version**은 사용할 svg의 스펙의 버전을 말하고 일반적으로 **1.1**을 사용한다.
* **width**와 **height**는 svg 엘리먼트의 크기를 지정해주며 이는 **무조건 지정**해주어야 한다.
* **viewbox**라는 속성은 실제 svg영역 중에 보여줄 기준점을 정하는 속성이다. viewbox는 viewbox = "x  y  width  height"로 이루어져 있는데 width나 height는 0 값 이하를 지정하면 SVG가 렌더링 되지 않는다.
  * viewbox의 위치나 크기에 따라서 svg Element는 300x300 이지만 100x100만 표시될 수도 있고 좌표값도 0,0이 아닌 100,100 기준으로 보여줄 수도 있다.

### Path

* 선과 곡선, 호 등 다양한 형태를 그릴 수 있다.
* 패스는 여러 개의 직선과 곡선을 합쳐서 복잡한 도형을 그릴 수 있게 해준다. 

* 각각 명령은 특정 알파벳으로 시작한다. 예를 들면 현재 그려지는 위치를 XY 좌표계의 (10, 10)으로 이동할 때 "Move To" 명령을 사용하게 되는데, 이 명령은 알파벳 M으로 호출한다. SVG 처리기가 이 문자를 읽게 되면 다른 위치로 이동하라는 명령으로 이해하게 된다. 즉, (10, 10)으로 이동하려면 명령어 "M 10 10"을 쓰면 된다. 이후에 처리기는 다음 명령어를 읽기 시작한다.
* 모든 명령어는 2가지 변형이 존재한다.
  * 알파벳이 **대문자**일 경우(예를 들면 대문자 M), 뒤따르는 좌표는 페이지의 절대 좌표를 참조한다.
  * **소문자** 알파벳(m)일 경우 마지막 위치에 대한 상대적 좌표로 참조된다.
* "d" 속성의 좌표는 **절대 단위가 붙지 않는다.** 

[Path 명령어 상세](https://developer.mozilla.org/ko/docs/Web/SVG/Tutorial/Paths)

### SVG에서 사용하는 태그들

* 사각형: `<rect />`
* 원: `<circle />`
* 타원: `<eclipse />`
* 선: `<line />`
* 다각형: `<polygon />`
* 연속선: `<polyline />`

# 📌 Typescript Component에서 SVG color 변경하기

같은 SVG Icon에 대해 상황에 따라 다른 색을 채우고 싶다면 어떻게 해야할까? 예시를 통해 알아보자.

### component 파일

```tsx
import React from 'react';
import styled from 'styled-components';
import myColor from '@theme/color';
import InformationButton from '@svg/information.svg.tsx';

interface Props extends ColorProps {
  name: string;
  onClick?: () => void;
}

interface ColorProps {
  color?: string;
}

const defaultProps = {
  color: myColor.primary.darkGray,
  onClick: undefined,
};

const iconDetailButton: React.FC<Props> = ({ color, onClick }: Props) => {
  };

  return (
    <Button onClick={onClick} color={color}>
        <InformationButton height={16} width={16} fill={color} />
    </Button>
  );
};

iconDetailButton.defaultProps = defaultProps;

export default iconDetailButton;
```

### svg.tsx 파일

```tsx
import React from 'react';

const InformationSVG = (props: React.SVGProps<SVGSVGElement>): JSX.Element => (
  <svg xmlns="http://www.w3.org/2000/svg" version="1.1" viewBox="0 0 512 512" {...props}>
    <path
      d="M256,0C114.613,0,0,114.617,0,256c0,141.391,114.613,256,256,256s256-114.609,256-256C512,114.617,397.387,0,256,0z
	 M256,128c17.674,0,32,14.328,32,32c0,17.68-14.326,32-32,32s-32-14.32-32-32C224,142.328,238.326,128,256,128z M304,384h-96
	c-8.836,0-16-7.156-16-16c0-8.836,7.164-16,16-16h16v-96h-16c-8.836,0-16-7.156-16-16c0-8.836,7.164-16,16-16h64
	c8.836,0,16,7.164,16,16v112h16c8.836,0,16,7.164,16,16C320,376.844,312.836,384,304,384z"
    />
  </svg>
);

export default InformationSVG;
```

위 예시와 같이 tsx 파일을 생성하고 `props: React.SVGProps<SVGSVGElement>` 를 선언하여 props를 넘겨줄 수 있다. fill 외에도 필요한 속성이 있다면 위의 코드를 응용하여 넘겨주면 된다.


# 💌 참고

[SVG란?](https://jw910911.tistory.com/26)

[Path](https://developer.mozilla.org/ko/docs/Web/SVG/Tutorial/Paths)