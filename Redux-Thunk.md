### 원문
- [Dave Ceddia, 「What the heck is a 'thunk'?」](https://daveceddia.com/what-is-a-thunk/)

### 'Thunk'란 도대체 무엇일까?
- **'Thunk'**(이하 썽크)란, 함수의 또 다른 이름인데, 일반적인 함수를 칭하는 것이 아니다. 다른 함수로부터 반환되는 함수를 지칭하는 "특별"하고도 일반적이지 않은 이름이다.

- 다른 함수로부터 반환되는 함수의 예
  ```js
    function wrapper_function() {
    // 이 함수가 바로 썽크다. 작업을 나중으로 미루는 함수이기 때문이다.
    return function thunk() {   // 이처럼 기명 함수여도 되고, 익명 함수여도 된다.
      console.log('do stuff now');
    };
  }
  ```

- 우리는 이미 이런 식의 함수를 알고 있다. 다만 그동안 "썽크"라고 부르지 않았을 뿐이다.

- 위 예제에서 `'do stuff now'` 부분을 실행하고 싶다면, 기본적으로 `wrapper_function()()` 이와 같이 호출을 두 번 해야 한다.

### Redux Thunk
- 그래서 이걸 리덕스에 어떻게 적용한다는 말인가? 🤔

- 당신이 리덕스에 익숙한 사람이라면, 리덕스의 몇 가지 주요 개념을 알고 있을 것이다.

  - `action`(액션 또는 액션 객체)

    > 옌: state에 어떤 변화가 필요하게 될 때는 액션이라는 **객체**가 있어야 함. 액션에는 `type`이라는 프로퍼티가 필수로 있어야 하며, 그 밖에 다른 값들도 payload로서 전달할 수 있음.

  - `action creators`(액션 생성 함수)

    > 옌: 매개변수로 인자를 받아서 액션을 생성하는 함수가 바로 액션 생성 함수로서, 필수로 만들 필요는 없지만서도 액션 객체를 일일이 만들어야 하는 번거로움에서 벗어날 수 있게 해주는 유용한 친구

  - `reducers`(리듀서)

    > 옌: 리듀서는 변화를 일으키는 함수인데, 현재 state와 action 객체를 인자로서 전달 받음. 이때 action type이 무엇인지에 따라 다른 업데이트 작업을 수행함. 리듀서는 순수 함수여야 함! 그 말인 즉슨 리듀서는 어떠한 외부 상태에 의존하지도 않고 외부 상태를 변경하지도 않아야 한다는 것!

  - `middleware`(미들웨어)

    > 옌: 리덕스 미들웨어는 **액션과 리듀서 사이의 중간자**로서, 액션을 디스패치할 때 리듀서에서 이를 처리하기에 앞서 사전에 지정된 작업을 실행할 수 있게 해줌. ([참고](https://1day1commit.tistory.com/134))

- 액션은 그저 평범한 객체(plain object)여야 하고, 반드시 `type` 프로퍼티를 가져야 한다. `type` 프로퍼티와 별개로, 수행하고 싶은 액션을 설명할 수 있는 그 어떠한 프로퍼티라도 포함시킬 수 있다. 예를 들어 액션은 아래와 같이 생겼다.

  ```js
  // 1. 평범한 객체일 것
  // 2. type 프로퍼티를 갖고 있을 것
  // 3. 그 밖에 뭐든지 당신이 원하는 프로퍼티도 추가할 수 있다.
  {
    type: "USER_LOGGED_IN",
    username: "dave"
  }
  ```

- 이와 같은 액션 객체를 매번 작성하기는 번거로우니, 리덕스에선 액션 생성 함수라는 것을 통해 액션 객체들을 필요할 때마다 찍어낼 수 있도록 한다. 액션 생성 함수는 아래와 같이 생겼다.

  ```js
  function userLoggedIn() {
    return {
      type: 'USER_LOGGED_IN',
      username: 'dave'
    };
  }

  // 옌: 또는 아래와 같이 화살표 함수로 나타낼 수도 있다.
  const userLoggedIn = () => ({
    type: 'USER_LOGGED_IN',
    username: 'dave'
  }); 
  ```

- 이를 통해 반환되는 객체도 우리가 직접 작성하는 액션 객체와 같이 액션 객체다. 이제는 단순히 `userLoggedIn` 함수를 호출함으로써 손쉽게 액션 객체를 생성할 수 있을 뿐이다. 액션 생성 함수를 만드는 것은 하나의 *추상화 계층*([클릭하여 위키백과로 이동](https://ko.wikipedia.org/wiki/%EC%B6%94%EC%83%81%ED%99%94_%EA%B3%84%EC%B8%B5))만 추가한다.

- 액션을 우리가 직접 작성할 필요 없이, 우리는 객체를 반환하는 함수를 그저 호출하기만 하면 된다. 만약 우리가 애플리케이션 내부의 이곳저곳에서 동일한 액션을 디스패치해야 한다면 위와 같은 액션 생성 함수들을 만들어 놓고 사용하는 것이 훨씬 효율적일 것이다.

  > 옌: 썽크를 사용하기 전에는 액션 생성 함수를 아래와 같이 각각의 액션 타입마다 작성해주었음.
    <img src="https://user-images.githubusercontent.com/54733637/116034959-1d81f880-a69f-11eb-8768-dd7bea68e460.png" alt="액션 생성 함수 예시" />

### 액션은 따분해!
- 리덕스에서 "액션"이라고 불리는 이러한 객체들이 실제로는 아무것도 안 한다는 사실이 조금 웃기지 않은가? 이들은 그저 단순하고 평범한 객체일 뿐이다.

- 근데 만약에 이러한 액션들이 실제로 뭔가를 하도록 만들 수 있다면?

  - 예를 들어, API 호출을 하거나, 또 다른 액션을 유발한다던지 하는 등의 작업 말이다.

- 리듀서가 순수 함수(즉, 자신의 스코프 밖의 것들에 영향을 주지 않고 자신도 영향을 받지 않는 함수)여야 하므로 우리는 리듀서 내에서는 API 호출을 하거나 액션을 디스패치할 수 없다.

- 그래서 만약에 액션이 뭔가를 하게끔 만들고 싶다면, 그 동작에 대한 코드는 리듀서가 아니라 다른 함수 내부, 그러니까 썽크 함수 내부에서 존재해야 한다.

  - 즉 썽크는 수행되어야 하는 작업들의 묶음(bundle)인 것이다!

- 만약에 액션 생성 함수가 액션 객체 대신 그와 같은 작업 꾸러미로 이루어진 또 다른 함수(썽크 함수)를 반환한다면 좋을 것 같지 않은가? 아래와 같이 말이다.

  ```js
  function getUser() {
    return function() {
      return axios.get('/current_user');
    };
  }
  ```

- 다만 이와 같은 바람을 리덕스에게 알려줄 수만 있다면 얼마나 좋을까...!

  - 그렇다. 이 역할을 하는 것이 바로 리덕스 썽크인 것이다!

- Redux Thunk는 디스패치에 인자로 전달되는 모든 액션을 보면서, 만약 함수가 인자로 전달된다면 그 함수를 호출한다. 그게 리덕스 썽크가 하는 전부다.

- 리덕스는 썽크 함수에 두 개의 인자를 전달할 것이다. 첫 번째 인자로 전달되는 `dispatch` 함수로는 새로운 액션을 디스패치할 수 있고, 두 번째 인자로 전달되는 `getState` 함수로는 현재의 state에 접근할 수 있다. 그래서 아래와 같은 작업이 가능해진다.

  ```js
  function logOutUser() {
    return function(dispatch, getState) {
      return axios.post('/logout').then(function() {
        // pretend we declared an action creator
        // called 'userLoggedOut', and now we can dispatch it
        dispatch(userLoggedOut());
      });
    };
  }
  ```

  - `getState` 함수는 현재 state에 따라 새로운 데이터를 fetch할 것인지 아니면 기존의 캐시되어 있던 결과를 반환할 것인지를 결정할 때 유용하다.

- 이것이 리덕스 썽크의 존재 이유다~

### 증말 매우 작은 라이브러리
- 아래가 바로 `redux-thunk` 라이브러리의 전체 코드다.

  ```js
  function createThunkMiddleware(extraArgument) {
    return ({ dispatch, getState }) => next => action => {
	  	// 이 함수는 당신이 액션을 디스패치할 때마다 호출된다.
	  	// 그리고 만약에 전달 받은 액션이 함수다? 그러면 액션을 호출한다.
      if (typeof action === 'function') {
        return action(dispatch, getState, extraArgument);
      }

		// 액션이 함수가 아니라면, 일반적인 경우와 마찬가지로 액션을 처리한다.
      return next(action);
    };
  }

  const thunk = createThunkMiddleware();
  thunk.withExtraArgument = createThunkMiddleware;

  export default thunk;
  ```

- 당신이 프로젝트에 `redux-thunk`를 설치하고 미들웨어로 적용(apply)한다면, 당신이 디스패치하는 모든 액션이 위의 코드를 거치게 된다.

- 당신이 디스패치하는 액션이 함수라면 그 함수를 호출하고 (그 함수가 반환값이 있다면 반환할 것이고) 액션이 함수가 아니라면 다음 미들웨어나 리덕스에게로 액션이 전달된다. (`next(action)`)

### 당신의 프로젝트에 `redux-thunk`를 설치하세요!
- 리덕스로 구성한 프로젝트가 이미 있다면, `redux-thunk`를 설치하기 위해선 단 두 단계만 거치면 된다.

- 우선, 패키지를 설치한다.
  ```bash
  npm install --save redux-thunk
  ```

- 다음으로, 리덕스 셋업 코드를 작성한 파일(ex - `store.js`)에서 `redux-thunk`를 import 해오고 리덕스의 미들웨어로 적용한다.
  ```js
  // 당신은 아마도! 이미 'redux'에서 createStore를 import 해왔을 것이다.
  // 그럼 이제 'redux'에서 applyMiddleware도 아래와 같이 import 해오자.
  import { createStore, applyMiddleware } from 'redux';

  // 그리고 'thunk' 미들웨어도 import 해오자.
  import thunk from 'redux-thunk';

  // 당신이 만들어 놓은 rootReducer도 import 해오자.
  // 아래의 경로는 당신의 디렉토리 구조에 따라 작성하시면 됨.
  import rootReducer from './reducers/index';

  // createStore는 마지막 인자로 "store enhancer"를 전달 받는다.
  // 여기서 우리는 applyMiddleware를 사용해서 썽크 미들웨어를 기반으로 한
  // store enhancer를 생성하여 인자로 전달해준다.
  const store = createStore(
    rootReducer,
    applyMiddleware(thunk)
  );
  ```

- `thunk`를 `applyMiddleware`로 꼭 감싸라. 그렇게 하지 않을 경우 작동을 안 한다.

- 이 과정이 끝나면 당신은 모든 준비를 마쳤다. 이젠 당신이 원하는 작업을 수행하는 함수를 디스패치할 수 있다.

- 그럼 이제 리덕스 썽크 준비를 마쳤으니, 리덕스에서 데이터를 어떻게 fetch 하는지 배우러 가보자~

  > 옌: 이에 대한 포스팅([링크](https://daveceddia.com/where-fetch-data-redux/))은 추후 번역 예정
