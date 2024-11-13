## useContextの使い方とThemeProviderの適切な配置について
### 問題点

以下のNGソースでは、`ThemeProvider`が`useContext`の呼び出し後に存在しているため、`useContext`を使用するタイミングで`ThemeContext`のプロバイダーが提供されていません。そのため、`themeContext`が`null`になり、適切にテーマ情報を取得できません。

#### NGソース

```jsx
'use client';
import { useContext } from 'react';
import { ThemeContext, ThemeProvider } from './contexts/ThemeContext';

export default function Home() {
  // 1. useContextでテーマ情報を取得
  const themeContext = useContext(ThemeContext);

  // 2. コンテキストが存在しない場合はnullチェック
  if (!themeContext) {
    return <div>テーマのコンテキストが見つかりません。</div>;
  }

  {/* ...省略... */}

  return (
    <ThemeProvider>
      <main className="flex min-h-screen flex-col items-center justify-between p-24">
        {/* ...省略... */}
      </main>
    </ThemeProvider>
  );
}
```

### 解決策

`ThemeProvider`で`Home`コンポーネント全体をラップすることで、`useContext`を呼び出すときにコンテキストの値が正しく提供されるようにします。

#### OKソース

```jsx
'use client';
import { useContext } from 'react';
import { ThemeContext, ThemeProvider } from './contexts/ThemeContext';

export default function Home() {
  return (
    <ThemeProvider>
      <HomePageContent />
    </ThemeProvider>
  );
}

function HomePageContent() {
  // 1. useContextでテーマ情報を取得
  const themeContext = useContext(ThemeContext);

  // 2. コンテキストが存在しない場合はnullチェック
  if (!themeContext) {
    return <div>テーマのコンテキストが見つかりません。</div>;
  }

  {/* ...省略... */}

  return (
    <main className="flex min-h-screen flex-col items-center justify-between p-24">
      {/* ...省略... */}
    </main>
  );
}
```



## Use Memo
### 状態の変化と再レンダリングの流れについて

以下のコードに基づいて、Reactにおける状態の変化と再レンダリングの動作について説明する。

```jsx
<hr className="w-full border-gray-300" />
<div className="flex flex-col items-center justify-center p-10 bg-white shadow-xl rounded-lg transform transition duration-500 hover:scale-105">
  <h1 className="text-5xl font-extrabold text-gray-900 mb-6">UseMemo</h1>
  <div className="text-3xl text-gray-800 mb-4">Count1: {count1}</div>
  <div className="text-3xl text-gray-800 mb-4">Count2: {count2}</div>
  <div className="text-3xl text-gray-800 mb-4">Result: {square}</div>
  <div className="space-x-4">
    <button
      onClick={() => setCount1((prev) => prev + 1)}
      className="px-6 py-2 bg-blue-600 text-white text-xl font-bold rounded-full shadow-lg hover:bg-blue-500 transform transition duration-300 hover:scale-110"
    >
      Count1 +
    </button>
    <button
      onClick={() => setCount2((prev) => prev + 1)}
      className="px-6 py-2 bg-green-600 text-white text-xl font-bold rounded-full shadow-lg hover:bg-green-500 transform transition duration-300 hover:scale-110"
    >
      Count2 +
    </button>
  </div>
</div>
```

### 状態と再レンダリング
このコードでは、`count1`と`count2`という2つの状態があり、それらを増加させるボタンが存在する。ボタンをクリックするたびに、それに対応する状態が更新される。

- **`setCount1`ボタンをクリック**すると、`count1`の値が1増加する。
- **`setCount2`ボタンをクリック**すると、`count2`の値が1増加する。

#### どのコンポーネントが再レンダリングされるのか？
- **`count1`または`count2`が変更されると、それを持つコンポーネント全体が再レンダリングされる**。つまり、この場合、`UseMemo`セクションのコンポーネントが再レンダリングされる。
- 再レンダリングされる部分には、`<div>`要素内のすべての内容が含まれる。具体的には、以下が再レンダリングされる：
  - **`<div>Count1: {count1}</div>`**: `count1`の変更に応じて表示が変わる部分。
  - **`<div>Count2: {count2}</div>`**: `count2`の変更に応じて表示が変わる部分。
  - **`<div>Result: {square}</div>`**: `count2`に基づく計算結果である`square`。

#### `useMemo`の役割と再レンダリング
- **`square`の計算には`useMemo`を使っている**：
  ```jsx
  const square = useMemo(() => {
    let i = 0;
    while (i < 999999999) {
      i++;
    }
    console.log('square');
    return count2 * count2;
  }, [count2]);
  ```
- **`useMemo`を使う理由**：
  - 例えば、**`count1`のボタンをクリック**して`count1`の値が増加すると、このコンポーネント全体が再レンダリングされる。
  - しかし、`square`の計算は`count2`が変更されたときのみ再計算すべきである。このため、`useMemo`を使用して、`count2`が変更されない限りは、重い計算（ループ処理）を再度実行しないようにしている。
  - もし`useMemo`を使わない場合、`count1`が変更されるたびに**毎回999,999,999回のループを実行**することになり、パフォーマンスが非常に悪く、UIの応答性が低下する。

#### 具体的な動作
- **`count1`を増やすボタンをクリック**：
  - **`count1`の状態が更新**されるので、コンポーネントが再レンダリングされる。
  - しかし、`square`は`count2`に依存しているため、**`useMemo`によって計算がスキップ**され、計算の負荷を減らすことができる。

- **`count2`を増やすボタンをクリック**：
  - **`count2`が更新**されると、`useMemo`内の計算も再実行される。
  - このときのみ、`count2 * count2`の重い計算が再度行われる。

### まとめ
- **状態が変更されると、その状態を持つコンポーネント全体が再レンダリングされる**。
- **`useMemo`を使うことで、重い計算を不要に繰り返すのを防ぐことができ、パフォーマンスを向上**させられる。
- このコードでは、**`count1`の変更時に無駄な計算を行わない**ように`useMemo`が役立っている。`count2`の変更時にのみ計算が実行されるため、効率的に動作する。

したがって、今回のコードでの`useMemo`の使い方は、**不要な再計算を避け、Reactコンポーネントのパフォーマンスを最適化する**ための適切な方法である。

