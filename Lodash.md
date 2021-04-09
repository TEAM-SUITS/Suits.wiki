# Lodash
## Lodash란?
- Lodash는 JS 유틸리티 라이브러리 중 하나로, React 프로젝트에서도 많이 쓰인다고 한다.

## Suits 프로젝트 사용 사례
- `useDetectViewport` custom hook 내부의 `resize` 이벤트에 대해 디바운스를 적용하기 위해 Lodash 라이브러리 사용
  > `scroll`, `resize`, `input`, `mousemove`, `mouseover`과 같은 이벤트는 짧은 시간 간격으로 연속해서 발생한다. 이러한 이벤트에 바인딩한 이벤트 핸들러는 과도하게 호출되어 성능에 문제를 일으킬 수 있다. (이웅모, 『모던 자바스크립트 Deep Dive』, 위키북스, p.803)

## 사용 방법
1. 작업 중인 디렉토리에 설치하기 ([NPM](https://www.npmjs.com/package/lodash))
    ```bash
    npm i lodash
    ```

2. Lodash를 사용할 js파일에 `_` import 해오기
    ```js
    import _ from "lodash";
    ```

3. `_.throttle()`의 첫 번째 인자로 디바운스를 적용할 함수를 전달하고, 두 번째 인자로는 기준 시간(ms)을 숫자 값으로 전달 ([공식 문서](https://lodash.com/docs#throttle))
    ```js
    _.throttle(func, [wait=0])
    ```

    - 이때 주의할 점! 첫 번째 인자로 **함수 호출문을 전달하는 게 아니라**, 그냥 함수를 전달해야 됨.

4. `addEventListener`의 두 번째 인자로, 앞서 `_.throttle()`로 감쌌던 함수를 전달
    ```js
    const throttledDetection = _.throttle(detectionViewport, 500);

    window.addEventListener('resize', throttledDetection);

    return () => { // clean up function
      window.removeEventListener('resize', throttledDetection);
    }
    ```

    - 이때 주의할 점! `removeEventListener`의 두 번째 인자에는 `addEventListener`의 두 번째 인자와 동일한 함수가 들어가야 이벤트가 정상적으로 제거된다. 만약 `const throttledDetection = _.throttle(detectionViewport, 500);`로 지정하고 `addEventListener`와 `removeEventListener`의 두 번째 인자로 `throttledDetection`를 전해주는 게 아니라, `addEventListener`와 `removeEventListener` 각각에 `_.throttle(detectionViewport, 500)`를 냅다 전달해버리면 각각 **다른 함수 객체를 전달하는 꼴**이므로 이벤트가 제거되지 않는다.

    - 이벤트가 제대로 제거되지 않으면 아래와 같은 Warning을 만날 수 있다.

      <img src="https://user-images.githubusercontent.com/54733637/114045756-3cbd0f80-98c3-11eb-9bbc-2175f43a06a2.png" alt="warning screenshot" width="400px" />

## 참고
- [PROGRAMMING ETC, [JS Lodash 튜토리얼]](https://choiseokwon.tistory.com/221?category=203299)
- [『모던 자바스크립트 Deep Dive』(이웅모 강사님)](https://book.naver.com/bookdb/book_detail.nhn?bid=16710547)
