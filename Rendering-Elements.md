# Elements 란?
* Elements are the smallest building blocks of React apps
* 리액트 앱을 구성하는 가장 작은 블록들 
* Elements는 화면에서 보이는 것들을 기술한다.
* react Elements는 자바스크립트 객체형태로 존재한다.(불변성을 가지고있다.)

### 
<img width="730" alt="스크린샷 2023-07-01 오후 8 45 10" src="https://github.com/sojung2/react/assets/123873860/e430ab47-db93-4ab4-971c-0f57fdb8d4bf">

React Elements는 DOM Elements 의 가상표현이라고 볼 수 있다.

DOM Elements는 React Elements에 비해 많은 정보를 가지고 있어서 크고 무겁다.


***
### 사용예시
`React.createElement(
type,
[props],
[...children]
)`

***

### Element의 특징 
1. 불변성
* Elements 생성 후에는 children이나 attributes를 바꿀 수 없다. 
* component 는 일종의 틀, component를 이용해 element를 생성한다. 
* 화면에 변경된 Element를 보여주기 위해서는 새로운 element를 만들어 기존의 element와 바꿔치기한다.


***

### Element 렌더링하기

