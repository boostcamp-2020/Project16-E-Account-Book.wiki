# 📌 Component Story Format (CSF)

* CSF란 스토리북에서 사용(추천)하는 스토리 작성 포맷이다.
* 스토리들은 ES6 모듈 형태로 정의된다.

### Default export

*.stories.js에서 default export로 메타데이터가 담긴 객체를 내보내면 그 정보를 활용해서 스토리북을 구성한다.

```js
import MyComponent from './MyComponent';
export default {
    title: 'Path/To/MyComponent', 
    component: MyComponent, 
    decorators: [ ... ], 
    parameters: { ... } 
}
```

* `title` : 여기에 적힌 경로대로 스토리북 네비게이션에 표시된다.
* `componenet` : 해당 스토리북 파일에서 사용할 컴포넌트를 지정한다.
* `decorators` : 스토리북 addon을 정의한다.
* `parameters` : custom metadata를 정의한다.

### 스토리북의 이름 해석과 export

CSF와 함께 모든 named export된 스토리들은 하나의 스토리를 나타낸다.

```js
import MyComponent from './MyComponent';

export default { ... }
                
export const Basic = () => <MyComponent />;
export const WithProp = () => <MyComponent prop="value" />;
```

named export된 Basic과 WithProp는 스토리로 표시된다.

```js
export const Basic = () => <MyComponent />;
Basic.story = { name: '특수문자도 가능합니다!' }
```

그런데 자바스크립트상에서 이름을 표현하는데 한계가 많기 떄문에 내가 어떤 이름으로 스토리북에 표시할건지 위과 같이 지정해줄수있다.

```bash
name -> 'Name'
someName -> 'Some Name'
someNAME -> 'Some NAME'
some_custom_NAME -> 'Some Custom NAME'
someName1234 -> 'Some Name 1234'
someName1_2_3_4 -> 'Some Name 1 2 3 4'
```

* 스토리북은 이름을 위와 같이 해석한다.

```js
export const Simple = () => <MyComponent />;
Simple.story = {
    name: 'So simple!',
    decorators: [ ... ],
    parameters: { ... } 
};
```

* 스토리 단위로 decorator와 parameters를 지정할 수 있다.
* **story.name** 을 지정하게 되면 보여지는 이름만 달라지고(**display name**) 내부적으로 스토리북이 관리하는 스토리에 대한 ID는 달라지지 않는다.
* 스토리의 name을 커스텀 해야하는 경우
  * 자바스크립트에서 허용하지 않는 특별한 문자를 사용하고 싶을때 (이모지, 특수문자, 예약어 등)
  * display name과 스토리의 ID를 따로 관리하고 싶을때 (스토리의 ID를 안정적으로 유지하는것이 다른 라이브러리와의 충돌 가능성을 줄여준다.)

### 스토리가 아닌 것을 export 하기

```js
import React from 'react';
import MyComponent from './MyComponent';
import someData from './data.json';
export default {
    title: 'MyComponent',
    component: MyComponent,
    includeStories: ['SimpleStory', 'ComplexStory']
}

export const simpleData = { foo: 1, bar: 'baz' };
export const complexData = { foo: 1, { bar: 'baz', baz: someData }};

export const SimpleStory = () => <MyComponent data={simpleData} />;
export const ComplexStory = () => <MyComponent data={complexData} />;
```

* 아무런 메타데이터 설정 없이 이렇게 하면 스토리북은 모든 named export를 스토리로 생각하기 때문에 에러가 난다.

* 하지만 상단에 default export 메타데이터 부분에 includeStories란에 SimpleStory와 ComplexStory를 지정해줬기 때문에 스토리북이 이 두개의 스토리만 스토리로 인식할 수 있게 된다. 데이터는 다른곳에서 가져와서 사용할 수 있게 된다.

  ```js
  includeStories: ['SimpleStory', 'ComplexStory']
  includeStories: /.*Story$/
  excludeStories: ['simpleData', 'complexData']
  excludeStories: /.*Data$/
  ```

* 정규식을 사용하여 포함할 스토리, 제외할 스토리를 선언할 수도 있다.

# 📌 `.storeis.js` 파일 작성법 알아보기

아래 예제는 `js` 코드 바탕으로 예시를 작성하였습니다.

1. 필요한 컴포넌트 및 addon 불러오기

   ```js
   import React from 'react';
   import { action } from '@storybook/addon-actions';
   import Button from './Button';
   ```

2. export default 설정해주기

   export default는 스토리 그룹에 대한 메타데이터를 정의한다.

   ```js
   export default {
       component: Button,
       title: 'Button',
   };
   ```

   타이틀은 **유니크해야한다.**

### 데코레이터 알아보기

* 데코레이터는 스토리를 특정 컴포넌트로 감싸준다. 

* 데코레이터는 global, component, individually의 3가지 레벨로 정의할 수 있다.

  * `global decorators`는 스토리북 설정 파일에 적용 되어 있다.

    * **.storybook/preview.js**

      ```js
      import React from 'react';
      import { addDecorator }
      from '@storybook/react';
      
      addDecorator(storyFn => <div style={{ textAlign: 'center' }}>{storyFn()}</div>);
      ```

      global decorators를 preview 파일에 적용 시켜 뒀다. 이제 모든 스토리에 텍스트를 가운데 정렬 해주는 컴포넌트가 감싸지게 된다.

  *  `component` 레벨의 데코레이터는 스토리북 파일에 정의 되어 있다.

    * **src/components/MyComponent.stories.js**

      ```js
      import React from 'react';
      import MyComponent from './MyComponent';
      
      export default {
        title: 'MyComponent',
        decorators: [storyFn => <div style={{ backgroundColor: 'yellow' }}>{storyFn()}</div>],
      };
      ```

      스토리북 파일 상단에 default로 export된 객체를 정의해주면 메타데이터로 사용된다고 말했었다. 이곳에 데코레이터를 정의해주면 해당 컴포넌트에서 만들어지는 모든 스토리에 이 데코레이터가 적용된다.

  * `individually` 레벨의 데코레이터는 각 스토리에 정의 되어 있다.

    * special 이라고 하는 특정 스토리에만 해당 데코레이터가 적용된다.

      ```js
      export const normal = () => <MyComponent />;
      export const special = () => <MyComponent text="The Boss" />;
      special.story = {
          decorators: [storyFn => <div style={{ border: '5px solid red' }}>{storyFn()}</div>],
      };
      ```

* 예를들어, 어떤 스토리의 텍스트를 정렬 시키고 싶을때 스토리를 데코레이터로 감싸주면 된다.

#### 데코레이터가 유용한 상황

1. 테마를 적용할때 모든 스토리에 일일이 정의하는게 아니라 데코레이터로 적용함.

2. 리덕스와 같은 상태 관리 라이브러리를 사용할때 스토어에 있는 데이터를 가져올 수 있음.

3. 스토리북의 애드온들이 데코레이터에 아주 많이 의존하고 있다. 예를들어 Knobs 애드온을 적용할때 UI 컴포넌트에 전달되는 props를 조작할 수 있게 해주는데 변경된 props를 UI 컴포넌트에 반영하는 과정에서 데코레이터가 사용된다.

# 📌 addon 알아보기

## 📝 Knobs addon 이란?

> 컴포넌트의 props 를 스토리북 화면에서 바꿔서 바로 반영시켜줄 수 있는 addon 

### addon은 어떻게 적용할까?

**`Hello.stories.js` 예제**

```js
import React from 'react';
import Hello from './Hello';
import { withKnobs } from '@storybook/addon-knobs';

export default {
  title: 'components|basic/Hello', // 스토리북에서 보여질 그룹과 경로를 명시
  component: Hello,                // 어떤 컴포넌트를 문서화 할지 명시
  decorators: [withKnobs]          // 애드온 적용
};

export const standard = () => <Hello name="Storybook" />;
export const big = () => <Hello name="Storybook" big />;
```

* 기본적으로는, 스토리를 만들 때 `export const`를 사용하여 `default` 라는 이름으로 내보낼 수 없습니다. 키워드가 충돌되기 때문이다.

### 사용할 수 있는 Knobs 의 종류  [[상세 스펙 및 예시](https://www.npmjs.com/package/@storybook/addon-knobs#available-knobs)]

* **text 예시**

  ```js
  import { text } from '@storybook/addon-knobs';
   
  const label = 'Your Name';
  const defaultValue = 'James';
  const groupId = 'GROUP-ID1';
   
  const value = text(label, defaultValue, groupId);
  ```

#### Knobs 종류

- text: 텍스트를 입력 할 수 있습니다.
- boolean: true/false 값을 체크박스로 설정 할 수 있습니다.
- number: 숫자를 입력 할 수 있습니다. 1~10과 같이 간격을 설정 할 수도 있습니다.
- color: 컬러 팔레트를 통해 색상을 설정 할 수 있습니다.
- object: JSON 형태로 객체 또는 배열을 설정 할 수 있습니다.
- array: 쉼표로 구분된 텍스트 형태로 배열을 설정 할 수 있습니다.
- select: 셀렉트 박스를 통하여 여러가지 옵션 중에 하나를 선택 할 수 있습니다.
- radios: Radio 버튼을 통하여 여러가지 옵션 중에 하나를 선택 할 수 있습니다.
- options: 여러가지 옵션을 선택 하는 UI 를 커스터마이징 할 수 있습니다 (radio, inline-radio, check, inline-check, select, multi-select)
- files: 파일을 선택 할 수 있습니다.
- date: 날짜를 선택 할 수 있습니다.
- button: 특정 함수를 실행하게 하는 버튼을 만들 수 있습니다.



## 📝 Actions addon 이란?

> 컴포넌트를 통하여 특정 함수가 호출됐을 때 어떤 함수가 호출됐는지, 그리고 함수에 어떤 파라미터를 넣어서 호출했는지에 대한 정보를 확인 할 수 있게 해주는 addon

* Storybook CLI로 만든 프로젝트에 기본적으로 적용이 되어있기 때문에 별도로 설치하실 필요가 없다.
* 간단한 함수 호출부터, 리액트 라우터의 주소 변경을 확인하거나 `dispatch`되는 액션의 정보를 확인할 때도 사용될 수 있다.

**`Hello.stories.js` 예제**

```js
import React from 'react';
import Hello from './Hello';
import { withKnobs, text, boolean } from '@storybook/addon-knobs';
import { action } from '@storybook/addon-actions';

export default {
  title: 'components|basic/Hello', // 스토리북에서 보여질 그룹과 경로를 명시
  component: Hello,                // 어떤 컴포넌트를 문서화 할지 명시
  decorators: [withKnobs]          // 애드온 적용
};

export const hello = () => {
  // knobs 만들기
  const big = boolean('big', false);
  const name = text('name', 'Storybook');
  return (
    <Hello
      name={name}
      big={big}
      onHello={action('onHello')}
      onBye={action('onBye')}
    />
  );
};
hello.story = {
  name: 'Default'
};

export const standard = () => <Hello name="Storybook" />;
export const big = () => <Hello name="Storybook" big />;
```

* 새로운 액션을 만들 땐 위 코드와 같이 `action('액션 이름')` 이라고 작성하고 Storybook  페이지의 `Actions` 탭에서 확인하면 된다.



## 📝 Docs addon 이란?

> MDX 형식으로 문서를 작성 할 수 있게 해주고, 컴포넌트의 props와 주석에 기반하여 자동으로 아주 멋진 문서를 자동생성해주는 addon이다.

* `@storybook/addon-docs` 을 설치 후, `.storybook` 경로에 `presets.js` 파일을 만들어서 적용시킬 수 있다.

* props 문서화, 컴포넌트에 부제목 및 설명 넣기 등의 작업이 가능하다.

## 💌 출처

[스토리북에서 Component Story Format (CSF) 란?](https://simsimjae.tistory.com/394)

[스토리북에서 스토리를 작성하는 방법](https://simsimjae.tistory.com/395)

[Storybook을 다양한 Addon과 함께 활용해보면서 사용법 정복하기](https://velog.io/@velopert/start-storybook)