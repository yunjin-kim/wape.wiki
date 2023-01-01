### 문제상황

React를 사용할 때 컴포넌트의 props에 children을 내려줄 때 children으 타입을 JSX.Element로 지정한다. 왜냐하면 JSX.Element가 가장 좁은 타입이기 때문이다.
보통 3가지 타입을 children의 타입을 지정한다.

![img1 daumcdn](https://user-images.githubusercontent.com/79692272/210187712-1c39733c-9ae6-40a0-b111-2e45c092bfa8.png)

- ReactElement

```ts
    interface ReactElement<P = any, T extends string | JSXElementConstructor<any> = string | JSXElementConstructor<any>> {
        type: T;
        props: P;
        key: Key | null;
    }

```



<br />

- ReactNode

<br />

- JSX.Element

<br />


```tsx
interface AppProps {
  Component: JSX.Element;
  pageProps: any;
}

export default function App({Component, pageProps}: AppProps) {
  return <Component {...pageProps} />;
}
```

Next.js 에서 App 컴포넌트를 작성할 때 props로 받는 Component 파라미터를 JSX.Elment로 타입을 지정한 경우 발생한다.
이게 왜 발생하냐?