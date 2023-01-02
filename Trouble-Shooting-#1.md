React를 사용할 때 컴포넌트의 props에 children을 내려줄 때 children으 타입을 JSX.Element로 지정한다. 왜냐하면 JSX.Element가 가장 좁은 타입이라고 알고 있기 때문이다.
하지만 문제를 해결하다가 d.ts에 가서 작접 타입을 살펴보니 이런 집합관계가 맞는지가 의문이 생겼다. 

![img1 daumcdn](https://user-images.githubusercontent.com/79692272/210187712-1c39733c-9ae6-40a0-b111-2e45c092bfa8.png)

(보통 블로그에 이렇게 첨부되어있고 나도 그냥 이렇게만 인지를 하고 사용했다.)


- ReactNode

```ts
type ReactNode = ReactElement | string | number | ReactFragment | ReactPortal | boolean | null | undefined;
```

ReactElement 타입과 다른 원시타입까지 포함하는 굉장히 넓은 타입이다. 제너릭을 통해 타입을 좁힐수는 없으나 extends로는 가능하다.

<br />

- ReactElement

```ts
interface ReactElement<P = any, T extends string | JSXElementConstructor<any> = string | JSXElementConstructor<any>> {
    type: T;
    props: P;
    key: Key | null;
}

type JSXElementConstructor<P> =
    | ((props: P) => ReactElement<any, any> | null)
    | (new (props: P) => Component<any, any>);
```

interface Component<P = {}, S = {}, SS = any> extends ComponentLifecycle<P, S, SS> { }
// ComponentLifecycle 은 class Component 타입

<br />

ReactElement는 제네릭을 통해서 props의 타입을 넓히거나 좁힐 수 있다. JSXElementConstructor 타입이 바로 props가 JSX인 경우 해당 props를 값이 아닌 컴포넌트로 사용할 수 있도록하는 타입이다.


<br />

- JSX.Element

```ts
declare global {
    namespace JSX {
        interface Element extends React.ReactElement<any, any> { }
        interface ElementClass extends React.Component<any> {
            render(): React.ReactNode;
        }

    ...other more
}
```

JSX는 전역에 타입을 지정해놓았다. 이 경우 외부 라이브러리나 개발자가 JSX 타입을 재정의할 수 있다. 
여기서 의문이 드는게 `JSX.Element` 타입은 `React.ReactElement<any, any>{}` 타입을 extends 한다. `React.ReactElement<any, any>{}` 타입의 제네릭이 any라는 것인데 ReactElement보다 좁은 타입이라고 말하기는 힘들다고 생각한다. `JSX.Element`타입은 제네릭으로 타입을 좁힐 수 없기 때문이다. 


<br />

### 문제상황

```tsx
interface AppProps {
  Component: JSX.Element;
  pageProps: any;
}

export default function App({Component, pageProps}: AppProps) {
  return <Component {...pageProps} />;
}
```

- 오류메시지

JSX element type 'Component' does not have syntax or call signatures.
JSX 요소 형식 'Component'에 구문 또는 호출 시그니처가 없습니다.

<hr />

Next.js 에서 App 컴포넌트를 작성할 때 props로 받는 Component 파라미터를 JSX.Elment로 타입을 지정한 경우 발생한다.
이게 왜 발생하냐?
바로 props로 받은 값을 값으로 사용하지 않고 JSX 컴포넌트로 사용했기 때문이다.

```tsx
interface AppProps {
  Component: JSX.Element;
  pageProps: any;
}

export default function App({Component, pageProps}: AppProps) {
  return {Component}
}
```
이렇게 값으로 사용해야 하는 것이다. 하지만 Component를 JSX 컴포넌트로 사용하고 싶을 때는 어떻게 해야 할까?

<br />

1. React.ComponentType 타입

```tsx
interface AppProps {
  Component: React.ComponentType;
  pageProps: any;
}

export default function App({Component, pageProps}: AppProps) {
  return <Component {...pageProps} />;
}

type ComponentType<P = {}> = ComponentClass<P> | FunctionComponent<P>;

interface FunctionComponent<P = {}> {
    (props: P, context?: any): ReactElement<any, any> | null;
    propTypes?: WeakValidationMap<P> | undefined;
    contextTypes?: ValidationMap<any> | undefined;
    defaultProps?: Partial<P> | undefined;
    displayName?: string | undefined;
}
```

`FunctionComponent` 타입의 필드로 `ReactElement` 타입이 반환값인 함수 타입이 지정되어 있기 때문에 가능하다.

2. 화살표 함수 

```tsx
interface AppProps {
  Component: () => ReactElement;
  pageProps: any;
}

export default function App({Component, pageProps}: AppProps) {
  return <Component {...pageProps} />;
}
```

JSX 문법으로 작성된 UI 코드를 트랜스파일링하면 createElement 함수이기 때문에 화살표 함수를 통해 함수 타입을 만들어서 타입을 지정하는 것도 가능하다.

<br />

### 추가로 알아볼 것

`(): void` 와 `() => void` 둘의 차이

<br />


### 참고

[Stack overflow](https://stackoverflow.com/questions/58123398/when-to-use-jsx-element-vs-reactnode-vs-reactelement/59840095#59840095)
