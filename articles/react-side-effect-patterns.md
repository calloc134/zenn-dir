---
title: "useEffect の使いどころを、外部システムとのやり取りのパターンから考える"
emoji: "⚛️"
type: "tech"
topics: ["react", "frontend", "javascript", "typescript"]
published: false
---

# はじめに

皆さんこんにちは、かろっくです。

React を使っていて、`useEffect` の使いどころがいまいちわからない・・・
と思ったことはありませんか？

今回は、`useEffect` の使いどころを経験で覚えるよりも、
**外部システムとのやり取りをパターン化して考えた方が良い** というお話です！

# まずは結論から

`useEffect` は、React のコンポーネントと外部システムを同期させるためのフックです。

`useEffect` の使いどころを判断するには、
そもそも何のために外部システムとやり取りするのかを考えることが重要です。

React における外部システムとの典型的なやり取りは、
その目的によって大きく以下の 2 つに分けられます。

- **外部システムとの継続的な同期（パターン A）**
- **特定のイベントに応じた処理（パターン B）**

更に、それぞれを細分化すると、以下の 5 つのパターンに分類できます。

![A は外部システムとの継続的な同期、B は特定のイベントに応じた処理です。A-1 はコンポーネントのライフサイクルに合わせた外部システムの初期化・破棄、A-2 は React の値の外部システムへの反映、A-3 は外部システムの値の React への取り込みです。B-1 では JSX のイベントハンドラ属性を利用し、B-2 では外部イベントを自前で購読します。](/images/react-side-effect-patterns/five-patterns.png =480x)

| パターン | 内容 | 記述手段 |
| --- | --- | --- |
| A-1 | コンポーネントのライフサイクルに合わせた外部システムの初期化・破棄 | `useEffect` |
| A-2 | React の値を外部システムに反映 | `useEffect` |
| A-3 | 外部システムの値を React に取り込む | 専用フック・ライブラリを優先 |
| B-1 | JSX のイベントハンドラ属性を利用 | イベントハンドラ |
| B-2 | 外部イベントを自前で購読 | `useEffect` による購読管理<br>+ イベントハンドラ |

外部システムとやり取りする際に、まずどのパターンに当てはまるのかを考え、
それに応じた記述手段を選ぶようにすれば、`useEffect` の使いどころを間違えるケースは減らせるはずです。

本記事では、この分類をもとに、それぞれのパターンをどのように実装すればよいのかを解説していきます。

# レンダー処理と外部システムとのやり取り

本記事では、ブラウザ API や外部サーバ、外部ライブラリなど、
React が直接管理していないものを外部システムと呼びます。

外部システムとのやり取りには、大きく分けて以下の 2 つがあります。

- 外部システムからの読み取り
- 外部システムへの書き込み・操作（副作用）

React 公式ドキュメントの
「[コンポーネントとフックを純粋に保つ](https://ja.react.dev/reference/rules/components-and-hooks-must-be-pure#side-effects-must-run-outside-of-render)」では、
副作用を、値を返すこと以外にも観察可能な影響を及ぼす処理として説明しています。

値を読み取るだけの処理は、それ自体が副作用ではありませんが、
外部の可変な値を直接参照することにも問題があります。

それぞれをレンダー処理中に行うと、どのような問題が生じるのでしょうか？

## 外部システムの値を直接参照すると何が問題なのか？

React の関数コンポーネントは、
props・state・context などを入力として、
あるべき UI を表す React 要素などを生成する関数です。

概念的には、以下のような関数として捉えることができます。

![props・state・context を入力として、関数コンポーネントがあるべき UI を計算します。](/images/react-side-effect-patterns/render-inputs.png =440x)

$$
f(\mathrm{props}, \mathrm{state}, \mathrm{context}) = \mathrm{UI}
$$

開発者は、現在の状態において UI がどうあるべきかを記述し、
**その計算をいつ、どのように実行するかは React に任せます。**

しかし、レンダー処理が React の管理外にある可変な値に依存していたらどうでしょうか？

React は、その値が変化したことを自動では把握できません。

また、同じ props・state・context を受け取った場合でも、
外部システムの値によって異なる UI が生成される可能性があります。

そのため、外部システムの値を UI に反映したい場合には、
**React がその変化を把握できる形で取り込む** 必要があります。

![外部の値を直接読んでも React に変更は伝わりません。変更を購読して state に取り込むと、React は新しい値を使って UI を計算できます。](/images/react-side-effect-patterns/external-change.png =480x)

## レンダー処理中に外部システムを操作すると何が問題なのか？

例えば、レンダー処理中に外部サーバへの注文リクエストを送信すると、
ユーザが注文ボタンを押していなくても、
コンポーネントがレンダーされるたびに注文が送信されてしまいます。

![注文ボタンを一度も押さなくても、注文処理をレンダー中に書くと、初回レンダーでも再レンダーでも注文が送られます。](/images/react-side-effect-patterns/order-on-render.png =480x)

そもそもレンダー処理は、あるべき UI を導出するための処理であり、
注文を送信するための処理ではありません。

外部システムへの書き込みや操作は、
**レンダー処理とは分離し、その目的に応じたタイミングで実行する** 必要があります。

## React における外部システムとのやり取り

ここまでの解説を整理してみましょう。

![外部の変化は React が把握できる形で入力に取り込みます。レンダーは UI の計算に専念し、外部への操作はエフェクトやイベントハンドラに分けます。](/images/react-side-effect-patterns/render-boundary.png =480x)

| 外部システムとのやり取り | レンダー処理中に行う場合の問題 | 対処方法 |
| --- | --- | --- |
| 可変な値の読み取り | 値の変化を React が把握できない | React が変化を把握できる形で取り込む |
| 書き込み・操作 | レンダーのたびに副作用が実行され得る | レンダー処理から分離する |

このように、外部システムとのやり取りを適切に管理し、
**レンダー処理を純粋に保つ** ことが求められています。

# React が提供する主な仕組み

## useEffect

`useEffect` は、React のコンポーネントと外部システムを同期させるためのフックです。

具体的には、以下のようなインターフェースを持っています。

```tsx
useEffect(() => {
  // セットアップ処理

  return () => {
    // クリーンアップ処理
  };
}, [dependency1, dependency2]);
```

`useEffect` を構成する要素は、以下の通りです。

![useEffect にセットアップ関数を渡し、必要に応じて依存配列を指定します。セットアップ関数は、同期を停止するクリーンアップ関数を返せます。](/images/react-side-effect-patterns/effect-arguments.png =480x)

| 要素 | 説明 |
| --- | --- |
| **セットアップ関数** | 外部システムとの同期を開始する関数 |
| **クリーンアップ関数** | セットアップ処理によって開始した処理の停止や解除などを行う関数 (省略可能) |
| **依存配列** | エフェクトが依存するリアクティブな値の配列 (省略可能) |

では、依存配列の指定方法ごとに、具体的な挙動を見ていきましょう。

### 依存配列に空配列を指定した場合

まずは、依存配列に空配列 `[]` を指定した場合を考えてみましょう。

```tsx
useEffect(() => {
  // セットアップ処理

  return () => {
    // クリーンアップ処理
  };
}, []);
```

基本的には、以下のような流れで処理が実行されます。

![依存配列が空の場合の基本的な流れです。マウント後にセットアップし、通常の再レンダーでは同期を保ち、アンマウント時にクリーンアップします。](/images/react-side-effect-patterns/empty-dependencies.png =480x)

### 依存配列に値を指定した場合

更に、依存配列には、props・state などの値を指定することができます。

```tsx
useEffect(() => {
  // セットアップ処理

  return () => {
    // クリーンアップ処理
  };
}, [value]);
```

この場合、先程の挙動に加えて、
**依存値の変化に応じた処理の再実行** が行われます。

コンポーネントが再レンダーされる際に、
React は前回と今回の依存配列の各要素を `Object.is` によって比較します。

いずれかの値が変化していた場合は、
レンダー結果が反映された後に、
前回のクリーンアップ処理と今回のセットアップ処理が順に実行されます。

処理の流れは以下のようになります。

![マウント後に同期を開始し、依存値が同じ間は継続します。値が変わるたびにコミット後、前の値でクリーンアップし、新しい値でセットアップします。アンマウント時には最後の同期を解除します。](/images/react-side-effect-patterns/dependency-cycle.png =520x)

なお、依存配列自体を省略した場合は、
レンダー結果がコミットされるたびにエフェクトが実行されます。

:::message
開発環境で Strict Mode が有効な場合などには、
セットアップ・クリーンアップのサイクルが追加で実行されることがあります。

また、React 19.2 で導入された [`Activity`](https://ja.react.dev/reference/react/Activity) を利用する場合には、
コンポーネントの state を保持したまま、
非表示時にクリーンアップ処理、再表示時にセットアップ処理が実行されます。

このように、エフェクトのライフサイクルは、
必ずしもコンポーネントのマウント・アンマウントに対応するものではありません。
:::

## イベントハンドラ

React では、JSX の属性としてイベントハンドラを指定することができます。

```tsx
function Button() {
  const handleClick = () => {
    // 実行したい処理
  };

  return <button onClick={handleClick}>クリック</button>;
}
```

`handleClick` は、レンダー処理中ではなく、
クリックイベントが発生した際に実行されます。

このように、**特定のイベントに応じて実行したい処理** を、
レンダー処理から分離して記述することができます。

## useRef

外部システムとのやり取りでは、
DOM ノードや外部システムのインスタンスへの参照を保持したい場合もあります。

そのような場合に役立つ `useRef` についても触れておきます。

`useRef` は、`current` プロパティを持つオブジェクトを返します。

```tsx
const ref = useRef(0);
```

このオブジェクトは再レンダーをまたいで保持され、
`ref.current` の値を変更しても再レンダーは引き起こされません。

また、JSX の `ref` 属性にこのオブジェクトを指定することで、
React が生成した DOM ノードへの参照を取得できます。

```tsx
const inputRef = useRef<HTMLInputElement>(null);

return <input ref={inputRef} />;
```

例えば、イベントハンドラ内で `inputRef.current?.focus()` を実行することで、
入力欄にフォーカスを当てることができます。

`useRef` は、処理を実行するタイミングを管理するものではなく、
**処理に必要な値や DOM ノードへの参照を保持するための補助的な手段** です。

![クリック回数は開発者が countRef.current に書き込みます。JSX の ref 属性に inputRef を指定すると、React が入力欄の DOM ノードへの参照を inputRef.current に格納します。](/images/react-side-effect-patterns/ref-two-uses.png =440x)

なお、`ref.current` は可変な値であるため、
原則としてレンダー処理中には読み書きせず、
イベントハンドラやエフェクト内で利用します。

:::details useRef を任意の値を保持する格納ポケットとして利用する

例えば、クリックされた回数を UI に反映する必要はなく、
イベントハンドラ内でのみ利用したい場合です。

```tsx
function Button() {
  const countRef = useRef(0);

  const handleClick = () => {
    countRef.current += 1;
    console.log(countRef.current);
  };

  return <button onClick={handleClick}>クリック</button>;
}
```

コンポーネント内で値を保持する手段を比較すると、以下のようになります。

| 値を保持する手段 | 再レンダーをまたいだ値の保持 | 値の更新による再レンダー |
| --- | --- | --- |
| コンポーネント内の通常の変数 | できない | なし |
| `useState` | できる | 必要に応じてあり |
| `useRef` | できる | なし |

つまり、`useRef` は、レンダーのデータフローから独立した
**値の格納ポケット** として捉えることができます。

また、実際の開発においては、以下のような値を保持する用途でも利用されます。

- `setTimeout()` や `setInterval()` の返り値であるタイマー ID
- 外部ライブラリのインスタンス
- WebSocket のインスタンス

これらの値は、複数のイベントハンドラやエフェクトから参照したい場合がある一方で、
値の変化に応じて UI を更新する必要がない場合も多いです。

:::

:::details useRef と JSX の ref 属性の関係

例えば、ボタンが押された際に入力欄にフォーカスを当てたい場合です。

```tsx
function Form() {
  const inputRef = useRef<HTMLInputElement>(null);

  const handleClick = () => {
    inputRef.current?.focus();
  };

  return (
    <>
      <input ref={inputRef} />
      <button onClick={handleClick}>
        フォーカスする
      </button>
    </>
  );
}
```

この例では、初回のレンダー時点では、
`inputRef.current` の値は `null` です。

しかし、React がレンダー結果を DOM に反映する際に、
対応する DOM ノードへの参照が `inputRef.current` に格納されます。

また、対応する DOM ノードが取り除かれる際には、
React によって `null` が設定されます。

処理の流れを図にすると、以下のようになります。

![useRef で初期値を null にし、JSX の ref 属性に渡します。React が DOM ノードへの参照を current に設定すると、イベントハンドラから操作できます。ノードが取り除かれると current は null に戻ります。](/images/react-side-effect-patterns/dom-ref-cycle.png =480x)

`useRef` 自体が DOM ノードへの参照を取得するための仕組みなのではありません。

`useRef` が返すオブジェクトを JSX の `ref` 属性に指定することで、
React に DOM ノードへの参照を格納してもらっています。

それぞれの用途を整理すると、以下のようになります。

| 用途 | `current` に値を格納する主体 |
| --- | --- |
| 任意の値を保持する | 開発者自身 |
| DOM ノードへの参照を保持する | JSX の `ref` 属性を通じて React が格納する |

:::

詳しくは、React 公式ドキュメントの [`useRef` の解説](https://ja.react.dev/reference/react/useRef) を参照してください。

# 処理を実行する目的に着目する

`useEffect` の仕組みを理解することと、
その使いどころを判断できることは別です。

外部システムとやり取りする際には、
「何を実行するか」だけでなく、
**「何のために実行するのか」** に着目することが重要です。

例えば、外部サーバとの HTTP リクエストによるやり取りでも、
以下のようなケースが考えられます。

- React が管理する設定値を、外部サーバにも常に反映しておきたい
- ユーザが保存ボタンを押した際に、外部サーバへ設定値を送信したい

前者は外部システムとの継続的な同期、
後者は特定のイベントに応じた処理を目的としています。

冒頭で示したパターン A・B は、この違いに着目したものです。

![どちらも React から外部サーバへ設定値を送信します。A-2 では useEffect で設定値を同期し続けます。B-1 では保存ボタンを押したときだけ、onClick ハンドラで送信します。](/images/react-side-effect-patterns/request-purpose.png =480x)

# 外部システムとの継続的な同期（パターン A）

React は、props や state などに基づいて UI を計算し、
その結果を実 DOM に反映します。

一方、React が直接管理していない外部システムについても、
React のコンポーネントと同期させたい場合があります。

例えば、以下のようなケースです。

- コンポーネントのライフサイクルに合わせて、外部サーバとの接続を維持する
- React の state に合わせて、動画の再生・一時停止を切り替える
- ブラウザのオンライン・オフライン状態を UI に反映する

これらに共通するのは、
**React と外部システムの間で、あるべき関係を継続的に維持したい**
という点です。

![A-1 はコンポーネントのライフサイクルに合わせて外部システムを初期化・破棄します。A-2 は React の値を外部に反映し、A-3 は外部の値を React に取り込みます。](/images/react-side-effect-patterns/sync-relationships.png =520x)

このような同期処理について、3 つのパターンに分けて解説します。

## 外部システムの初期化・破棄（パターン A-1）

コンポーネントのライフサイクルに合わせて、
外部システムの初期化・破棄を行いたい場合があります。

このような場合には、`useEffect` のセットアップ処理と
クリーンアップ処理を利用します。

ここで、実際に記述するのは、
**外部システムとの同期を開始・停止するための処理** です。

### 外部サーバとの接続確立・解除

例えば、コンポーネントのライフサイクルに合わせて、
WebSocket などを用いて外部サーバとの接続を維持したい場合を考えてみましょう。

```tsx
useEffect(() => {
  const connection = createConnection();
  connection.connect();

  return () => {
    connection.disconnect();
  };
}, []);
```

ここでは、`createConnection()` は、
外部サーバとの接続を管理するオブジェクトを生成する関数とします。

接続の確立をセットアップ関数に、
接続の解除をクリーンアップ関数に記述することで、
外部サーバとの接続をコンポーネントのライフサイクルに紐づけることができます。

![マウント後にセットアップ関数で connect() を呼び、接続を維持します。アンマウント時にはクリーンアップ関数で disconnect() を呼んで切断します。](/images/react-side-effect-patterns/connection-lifetime.png =480x)

:::details React に対応していないライブラリの初期化・破棄

React に対応していない UI ライブラリを利用する場合にも、
同様のパターンが見られます。

例えば、DOM ノードを受け取り、
そのノード上に UI を構築するライブラリが存在するとします。

```tsx
function Widget() {
  const ref = useRef<HTMLDivElement>(null);

  useEffect(() => {
    const element = ref.current;
    if (!element) return;

    const widget = createWidget(element);

    return () => {
      widget.destroy();
    };
  }, []);

  return <div ref={ref} />;
}
```

ここでは、`createWidget()` は外部ライブラリが提供する初期化関数とします。

React が生成した DOM ノードをライブラリに渡し、
セットアップ処理で UI を構築してもらいます。

クリーンアップ処理では、ライブラリによって構築された UI などを破棄しています。

:::

:::details コンポーネントの表示時にアクセスログを送信する場合

外部システムに対する操作の中には、
対応する解除処理が存在しないものもあります。

例えば、コンポーネントが表示されたことを記録するために、
アクセス解析用のログを外部サーバへ送信する場合です。

```tsx
useEffect(() => {
  logPageView();
}, []);
```

これは厳密には、外部システムとの状態を継続的に維持する処理ではありません。

しかし、コンポーネントの表示に紐づく処理として、
A-1 に近い記述方法を取ることができます。

なお、空の依存配列を指定しても、
アプリケーション全体で一度だけ実行されることが保証されるわけではありません。

:::

## React の値を外部システムに反映する（パターン A-2）

パターン A-1 では、
コンポーネントのライフサイクルに合わせた外部システムとの同期について解説しました。

一方、パターン A-2 では、
React が管理する値と外部システムの状態を同期させることを考えます。

例えば、React の state によって動画の再生状態を管理し、
その値に応じて実際の動画を再生・一時停止したい場合などが該当します。

このような同期にも `useEffect` を利用します。

![React が管理する値をレンダー結果に反映した後、useEffect が外部 API を呼び出して外部システムの状態を合わせます。](/images/react-side-effect-patterns/state-to-system.png =440x)

ただし、外部システムが提供する API の性質によって、
同期処理の記述方法は異なります。

### 現在の値を繰り返し反映することで同期できる場合

まずは、現在の値に応じた操作を繰り返し行うだけで、
外部システムの状態を同期できる場合を考えてみましょう。

#### 動画の再生・一時停止

HTML の `<video>` 要素には、
動画を再生・一時停止するための `play()`・`pause()` メソッドが存在します。

React が管理する `isPlaying` という値に合わせて、
動画の再生状態を同期させる場合は、以下のように記述できます。

```tsx
function VideoPlayer({ isPlaying }: { isPlaying: boolean }) {
  const ref = useRef<HTMLVideoElement>(null);

  useEffect(() => {
    const video = ref.current;
    if (!video) return;

    if (isPlaying) {
      video.play().catch(console.error);
    } else {
      video.pause();
    }
  }, [isPlaying]);

  return <video ref={ref} src="/sample.mp4" />;
}
```

依存配列に `isPlaying` を指定することで、
マウント時および `isPlaying` の値が変化した際に、
その値に応じた再生・一時停止の指示を行います。

![isPlaying が true なら play()、false なら pause() を呼び出します。useEffect が、React の値に合わせて video 要素に指示を出します。](/images/react-side-effect-patterns/video-sync.png =440x)

この例では、現在の値に応じて操作を行うだけで同期できるため、
セットアップ処理のみで実装しています。

:::message
実際の動画再生では、ブラウザの自動再生制限や、
ユーザによる動画プレイヤーの直接操作なども考慮する必要があります。

ここでは、同期処理の基本的な構造に焦点を当てています。
:::

### 一度成立させた状態を明示的に解除する必要がある場合

一方、外部システムが提供する API によっては、
ある状態を成立させる操作と、その状態を解除する操作を組み合わせる必要があります。

このような場合には、
**その状態を維持したい期間を、一つの同期処理として捉える** ことができます。

#### ダイアログの開閉

例えば、HTML の `<dialog>` 要素を、
React が管理する `isOpen` という値に合わせて開閉する場合を考えてみましょう。

`<dialog>` 要素には、
非モーダルダイアログとして開くための `show()` メソッドと、
閉じるための `close()` メソッドが存在します。

ここでは、ダイアログの開閉を `isOpen` の値によってのみ制御するものとします。

以下のように記述することができます。

```tsx
function Dialog({ isOpen }: { isOpen: boolean }) {
  const ref = useRef<HTMLDialogElement>(null);

  useEffect(() => {
    const dialog = ref.current;
    if (!dialog || !isOpen) return;

    dialog.show();

    return () => {
      dialog.close();
    };
  }, [isOpen]);

  return (
    <dialog ref={ref}>
      ダイアログの内容
    </dialog>
  );
}
```

この例では、`isOpen` が `true` である間、
ダイアログが開いている状態を維持することが、同期処理の目的となります。

では、`isOpen` が `true` から `false` に変化し、
再び `true` になった場合の処理の流れを見てみましょう。

![isOpen が true でマウントされると、1 回目のセットアップで show() を呼びます。false に変わると、1 回目のクリーンアップで close() を呼びます。2 回目のセットアップでは何もせず、クリーンアップ関数も返しません。再び true になると、3 回目のセットアップで show() を呼び、アンマウント時にそのクリーンアップで close() を呼びます。](/images/react-side-effect-patterns/dialog-cleanup.png =480x)

ここで、`isOpen` が `false` に変化した際に、
ダイアログを閉じているのは、2 回目のセットアップ処理ではなく、
1 回目のセットアップ処理に対応するクリーンアップ処理です。

また、2 回目のセットアップ処理では何も行っていないため、
対応するクリーンアップ関数も返していません。

この例では、セットアップ処理内で `isOpen` の値に応じて
`show()` と `close()` を呼び分けることも可能です。

しかし、セットアップ処理とクリーンアップ処理を対にすることで、
**ダイアログを開いておく期間を、一つの同期処理として捉える** ことができます。

このように、セットアップ処理によって成立させた状態を、
対応するクリーンアップ処理によって解除する、という形で記述することもできます。

### 依存配列には何を指定するべきか？

先程の動画プレイヤーの例では、
`isPlaying` の値に合わせて動画の再生状態を同期しています。

そのため、依存配列に `isPlaying` を指定しています。

依存配列は、エフェクトを特定のタイミングで実行するために、
開発者が任意の値を選んで指定するものではありません。

原則として、エフェクト内で参照するリアクティブな値を含める必要があります。

実際にどのような値を指定すべきかについては、
`eslint-plugin-react-hooks` の `exhaustive-deps` ルールなどを利用し、
リンタの指摘に従うと良いでしょう。

ただし、依存配列を指定した結果、
意図しないタイミングで再同期が行われる場合もあります。

このような場合には、依存配列から値を取り除くのではなく、
**エフェクトの処理自体を見直す** ことが重要です。

例えば、エフェクト内でのみ利用する変数・関数については、
エフェクト内で定義することで、不要な依存関係を減らせる場合があります。

詳しくは、React 公式ドキュメントの
「[エフェクトの依存値を取り除く](https://ja.react.dev/learn/removing-effect-dependencies)」
を参照してください。

### 宣言的な世界と命令的な世界の橋渡し

React では、props や state などの値を用いて、
UI がどのような状態であるべきかを宣言的に記述します。

一方、外部システムには、
命令的な API を通じて状態を変更する必要があるものも存在します。

先程の動画やダイアログの例では、
React が管理する値によって「どのような状態であるべきか」を表現し、
`useEffect` 内で命令的な API を呼び出すことで、
その状態を外部システムに反映しています。

つまり、パターン A-2 における `useEffect` は、
**React の宣言的な世界と、外部システムの命令的な世界を橋渡しする役割**
を担っているとも言えます。

![React 側で再生中・表示中といった望む状態を表し、useEffect で play() や show() などの命令的な API を呼び出します。](/images/react-side-effect-patterns/declarative-to-imperative.png =480x)

### パターン A-1 と A-2 の関係

実際の開発では、A-1 と A-2 の性質を併せ持つ同期処理も存在します。

例えば、チャット画面に紐づけて外部サーバとの接続を管理しつつ、
現在選択されているチャットルームに応じて接続先を切り替えたい場合です。

```tsx
useEffect(() => {
  const connection = createConnection(roomId);
  connection.connect();

  return () => {
    connection.disconnect();
  };
}, [roomId]);
```

この例では、以下の 2 つを行っています。

- 外部サーバとの接続の開始・終了を管理する (A-1)
- `roomId` の値に応じて接続先を変更する (A-2)

このように、A-1 と A-2 は組み合わせて利用することもできます。

![A-1 の接続管理に A-2 の接続先の同期を組み合わせます。roomId が変わると以前のルームから切断し、新しいルームに接続します。](/images/react-side-effect-patterns/room-connection.png =520x)

## 外部状態を React に取り込む（パターン A-3）

これまでは、React が管理する値に合わせて外部システムを同期させる例を見てきました。

一方、ブラウザのオンライン・オフライン状態など、
**外部システムが管理する値を React に取り込みたい** 場合もあります。

このような場合にも `useEffect` を利用することはできますが、
より適した仕組みが存在します。

詳しくは、後述する「useEffect 以外の手段を優先したいケース」で解説します。

# 特定のイベントに応じた処理（パターン B）

一方、アプリケーションでは、
特定のイベントに応じて処理を実行したい場合もあります。
ここでは、外部システムとのやり取りを伴うケースを考えます。

例えば、以下のようなケースです。

- 保存ボタンが押された際に、外部サーバへデータを送信する
- 特定のキーが押された際に、通知を閉じる
- ブラウザがオフラインになった際に、通知を表示する

これらの処理は、現在の状態に合わせて外部システムと同期することではなく、
**特定のイベントが発生したこと自体に応答すること** が目的です。

![保存ボタンのクリックでデータを送信し、特定のキーを押したら通知を閉じ、オフラインになったら通知を表示します。いずれもイベントの発生に応答する処理です。](/images/react-side-effect-patterns/event-response.png =480x)

このような処理は、イベントハンドラ内に記述します。

イベントハンドラの登録方法によって、B-1・B-2 の 2 つに分けられます。

## JSX のイベントハンドラ属性を利用する（パターン B-1）

対応する JSX のイベントハンドラ属性が存在する場合は、
基本的にこの手段を利用します。

### ボタンのクリックに応じたデータ送信

例えば、ユーザが保存ボタンを押した際に、
外部サーバへ設定値を送信したい場合を考えてみましょう。

具体的には、以下のように記述することができます。

```tsx
function SettingsForm({ settings }: Props) {
  const handleSaveClick = () => {
    saveSettings(settings);
  };

  return (
    <button onClick={handleSaveClick}>
      保存
    </button>
  );
}
```

ここでは、`saveSettings()` は外部サーバに設定値を送信する関数とします。

`settings` の値が変化しただけでは、
外部サーバに設定値を送信する必要はありません。

設定値を送信したいのは、
**ユーザが保存ボタンを押したとき** です。

そのため、イベントハンドラ内で `saveSettings()` を呼び出しています。

また、JSX のイベントハンドラ属性を利用する場合、
イベントハンドラの登録・解除については React に管理を委ねることができます。

### イベントに応じた副作用を useEffect で実行するアンチパターン

例えば、先程の処理を以下のように記述することもできます。

```tsx
const [shouldSave, setShouldSave] = useState(false);

useEffect(() => {
  if (shouldSave) {
    saveSettings(settings);
    setShouldSave(false);
  }
}, [shouldSave, settings]);

return (
  <button onClick={() => setShouldSave(true)}>
    保存
  </button>
);
```

この実装では、ボタンが押された際に `shouldSave` を更新し、
その値を利用してエフェクト内で `saveSettings()` を呼び出しています。

しかし、イベントハンドラ内に直接副作用を記述すれば、
state や `useEffect` を経由する必要はありません。

副作用を実行するきっかけと、その処理自体を同じ場所に記述できるため、
コードの意図も明確になります。

![ボタンのクリックを shouldSave に記録して useEffect から送信する方法に対し、イベントハンドラから直接 saveSettings() を呼ぶと、保存のきっかけと処理を一緒に記述できます。](/images/react-side-effect-patterns/save-on-click.png =480x)

## 外部イベントを自前で購読する（パターン B-2）

一方、イベントに応じて処理を実行したいものの、
対応する JSX のイベントハンドラ属性を利用できない場合もあります。

このような場合には、
イベントハンドラの登録・解除を自前で管理する必要があります。

### ブラウザのオフラインイベント

例えば、ブラウザがオフラインになった際に、
通知を表示したい場合を考えてみましょう。

ブラウザの `offline` イベントを購読するには、
`window.addEventListener()` などを利用します。

ここで、**イベントハンドラの登録・解除自体も副作用である** ことに着目してみましょう。

ブラウザが管理するイベントの購読状態を変更しているためです。

![ブラウザにイベントハンドラを登録すると購読中になり、同じイベントハンドラを解除すると購読が終了します。どちらの操作もブラウザ側の状態を変えます。](/images/react-side-effect-patterns/browser-listeners.png =480x)

コンポーネントのライフサイクルに合わせて購読を管理したい場合には、
パターン A-1 と同様に `useEffect` を利用します。

```tsx
useEffect(() => {
  const handleOffline = () => {
    showToast("オフラインになりました");
  };

  window.addEventListener("offline", handleOffline);

  return () => {
    window.removeEventListener("offline", handleOffline);
  };
}, []);
```

ここでは、`showToast()` は外部の通知ライブラリが提供する、
通知を表示するための関数とします。

このコードには、目的の異なる 2 種類の副作用が存在しています。

![A-1 はコンポーネントのライフサイクルに合わせてイベントハンドラを登録・解除します。B は offline イベントの発生に応じて通知します。](/images/react-side-effect-patterns/subscription-and-response.png =480x)

| 副作用 | 実行する目的 |
| --- | --- |
| イベントハンドラの登録・解除 | コンポーネントのライフサイクルとの同期 (A-1) |
| 通知を表示する処理 | 特定のイベントに応じた処理 (B) |

処理の流れを図にすると、以下のようになります。

![セットアップでハンドラを登録します。購読中に offline イベントが起きるたびにハンドラが通知を表示し、購読は続きます。クリーンアップで登録を解除します。](/images/react-side-effect-patterns/offline-listener-flow.png =520x)

つまり、パターン B-2 は、
**外部イベントの購読管理（A-1）と、イベントへの応答を組み合わせたパターン**
として捉えることができます。

`useEffect` はイベントハンドラの登録・解除に利用し、
イベントに応じて実行したい処理は、イベントハンドラ内に記述します。

:::details ウィンドウ全体のキーボードイベント

特定の React 要素に対するキーボードイベントであれば、
JSX の `onKeyDown` 属性を利用できます。

一方、ウィンドウ全体に対するキーボードイベントを購読したい場合には、
イベントハンドラを自前で登録する必要があります。

例えば、Escape キーが押された際に通知を閉じたい場合です。

```tsx
useEffect(() => {
  const handleKeyDown = (event: KeyboardEvent) => {
    if (event.key === "Escape") {
      dismissAllToasts();
    }
  };

  window.addEventListener("keydown", handleKeyDown);

  return () => {
    window.removeEventListener("keydown", handleKeyDown);
  };
}, []);
```

ここでは、`dismissAllToasts()` は外部の通知ライブラリが提供する、
通知を閉じるための関数とします。

:::

また、イベントの購読に限らず、
一定時間の経過を契機として処理を実行したい場合にも、
同様の考え方を適用できます。

`useEffect` を利用してタイマーの設定・解除を管理し、
時間が経過した際に実行したい処理は、コールバック関数内に記述します。

:::details 一定時間の経過に応じた処理

例えば、コンポーネントがマウントされてから 5 秒後を目安に、
通知を表示したい場合です。

```tsx
useEffect(() => {
  const timeoutId = setTimeout(() => {
    showToast("5 秒が経過しました");
  }, 5000);

  return () => {
    clearTimeout(timeoutId);
  };
}, []);
```

通知を表示する前にクリーンアップ処理が実行された場合には、
タイマーによる通知の表示をキャンセルできます。

一定時間ごとに処理を実行したい場合には、
`setInterval()` と `clearInterval()` を利用します。

```tsx
useEffect(() => {
  const intervalId = setInterval(() => {
    showToast("1 分が経過しました");
  }, 60000);

  return () => {
    clearInterval(intervalId);
  };
}, []);
```

:::

更に、WebSocket のように、
外部システム自体の初期化・破棄と、
その外部システムが発生させるイベントの購読管理を組み合わせる場合もあります。

:::details WebSocket のメッセージ受信イベント

外部サーバとの接続を維持しつつ、
メッセージを受信した際に通知を表示したい場合です。

```tsx
useEffect(() => {
  const socket = new WebSocket("wss://example.com/ws");

  const handleMessage = (event: MessageEvent) => {
    if (typeof event.data === "string") {
      showToast(event.data);
    }
  };

  socket.addEventListener("message", handleMessage);

  return () => {
    socket.removeEventListener("message", handleMessage);
    socket.close();
  };
}, []);
```

この例では、外部サーバとの接続管理と、
メッセージ受信イベントの購読管理を、
一つの `useEffect` 内で行っています。

:::

### useEffectEvent によるイベントの購読と処理の分離

先程のオフラインイベントの例において、
通知をミュートしている場合には通知を表示したくないとします。

```tsx
useEffect(() => {
  const handleOffline = () => {
    if (!muted) {
      showToast("オフラインになりました");
    }
  };

  window.addEventListener("offline", handleOffline);

  return () => {
    window.removeEventListener("offline", handleOffline);
  };
}, [muted]);
```

この実装では、`muted` の値が変化するたびに、
イベントハンドラの登録・解除が行われます。

しかし、`muted` が変化したからといって、
イベントハンドラを登録し直したいわけではありません。

イベントが発生した際に、
その時点での最新の `muted` の値を参照したいだけです。

このような場合には、React 19.2 で導入された
`useEffectEvent` フックを利用できます。

```tsx
const onOffline = useEffectEvent(() => {
  if (!muted) {
    showToast("オフラインになりました");
  }
});

useEffect(() => {
  const handleOffline = () => {
    onOffline();
  };

  window.addEventListener("offline", handleOffline);

  return () => {
    window.removeEventListener("offline", handleOffline);
  };
}, []);
```

これにより、イベントハンドラを登録し直すことなく、
イベント発生時にコミット済みの最新の `muted` の値を参照できます。

![useEffect は購読を管理し、購読に必要な値が変わると再同期します。useEffectEvent で定義した処理は、イベント発生時にコミット済みの最新の props や state を読み取れます。そこで読むだけの値が変わっても購読は続きます。](/images/react-side-effect-patterns/effect-event-roles.png =520x)

ここで、パターン B-2 に含まれる 2 種類の処理について整理してみましょう。

| 処理 | リアクティブな値が変化した際の扱い |
| --- | --- |
| イベントハンドラの登録・解除 | 購読に必要な値が変化した場合は再同期する |
| イベント発生時の処理 | 次にイベントが発生した際に最新の値を参照する |

`useEffectEvent` は、
**リアクティブな同期処理と非リアクティブなイベント処理を分離するためのフック** です。

なお、単に依存配列から値を除外するための仕組みではありません。

詳しくは、React 公式ドキュメントの
「[エフェクトからイベントを分離する](https://ja.react.dev/learn/separating-events-from-effects)」
を参照してください。

# useEffect 以外の手段を優先したいケース

外部システムとの同期が目的であっても、
`useEffect` を直接利用するよりも適した手段が存在する場合があります。

ここでは、先程詳細な解説を割愛したパターン A-3 について考えてみましょう。

## 外部システムの値を React に取り込む（パターン A-3）

パターン B-2 では、ブラウザがオフラインになった際に、
通知を表示する例を解説しました。

一方、現在のオンライン・オフライン状態を UI に反映したい場合は、
パターン A-3 に該当します。

どちらもブラウザのイベントを購読することになりますが、
前者はイベントに応じた処理、
後者は外部システムとの同期を目的としている点が異なります。

![A-3 はブラウザの現在のオンライン・オフライン状態を UI に反映し続けます。B-2 はオフラインになった瞬間に通知を表示します。](/images/react-side-effect-patterns/offline-state-and-event.png =480x)

ブラウザのオンライン・オフライン状態は、
`navigator.onLine` という値を参照することで取得できます。

しかし、レンダー処理中にこの値を直接参照しても、
値の変化に応じて React が再レンダーを行うわけではありません。

そのため、現在の値を読み取ることに加えて、
値が変化したことを React に伝える必要があります。

### 外部システムの値を依存配列に指定すれば良いのでは？

ここで、`useEffect` の依存配列に `navigator.onLine` を指定すれば、
その値の変化を検知できるのではないか、と考えるかもしれません。

しかし、依存配列は **任意の値の変化を監視するための仕組みではありません。**

前述した通り、React はコンポーネントが再レンダーされる際に、
前回と今回の依存配列の値を比較しています。

`navigator.onLine` が変化しても、
それだけで再レンダーが行われるわけではないため、
依存配列に指定するだけでは外部状態を同期できません。

![navigator.onLine が変わっても、それだけでは再レンダーされず、依存値の比較も行われません。別のきっかけで再レンダーしたときに前回の値と比較できます。](/images/react-side-effect-patterns/dependency-comparison.png =480x)

### useEffect と useState を組み合わせた実装

ブラウザが提供する `online`・`offline` イベントを購読し、
イベントが発生した際に React の state を更新することで、
ブラウザのオンライン・オフライン状態を UI に反映できます。

![useEffect で online と offline を購読します。登録直後とイベント発生時に navigator.onLine を読み、state を更新して現在の通信状態を UI に反映します。](/images/react-side-effect-patterns/online-state-update.png =480x)

また、パターン B-2 の通知の例とは異なり、
初回の値の取得も行う必要があります。

:::details useEffect と useState を組み合わせた実装例

```tsx
function OnlineStatus() {
  const [isOnline, setIsOnline] = useState<boolean | null>(null);

  useEffect(() => {
    const handleChange = () => {
      setIsOnline(navigator.onLine);
    };

    window.addEventListener("online", handleChange);
    window.addEventListener("offline", handleChange);

    handleChange();

    return () => {
      window.removeEventListener("online", handleChange);
      window.removeEventListener("offline", handleChange);
    };
  }, []);

  if (isOnline === null) {
    return <div>確認中</div>;
  }

  return <div>{isOnline ? "オンライン" : "オフライン"}</div>;
}
```

セットアップ処理では、イベントハンドラの登録に加えて、
`handleChange()` を呼び出し、現在の値を state に取り込んでいます。

その後、ブラウザのオンライン・オフライン状態が変化した際にも、
`handleChange()` が実行され、state が更新されます。

:::

ただし、このような実装では、
外部状態の購読や state への反映などを自前で管理する必要があります。

React には、外部状態を取り込むための専用のフックが存在します。

## useSyncExternalStore による外部状態の読み取り・購読

React 18 では、
外部システムの値を React に取り込むためのフックとして、
`useSyncExternalStore` が導入されました。

`useSyncExternalStore` は、主に以下の 2 つの関数を受け取ります。

| 関数 | 役割 |
| --- | --- |
| `subscribe` | 外部システムの値の変化を購読する関数 |
| `getSnapshot` | 外部システムの現在の値を読み取る関数 |

ブラウザのオンライン・オフライン状態を取り込む場合は、
以下のように記述できます。

```tsx
const subscribe = (callback: () => void) => {
  window.addEventListener("online", callback);
  window.addEventListener("offline", callback);

  return () => {
    window.removeEventListener("online", callback);
    window.removeEventListener("offline", callback);
  };
};

const getSnapshot = () => {
  return navigator.onLine;
};

function OnlineStatus() {
  const isOnline = useSyncExternalStore(
    subscribe,
    getSnapshot,
  );

  return <div>{isOnline ? "オンライン" : "オフライン"}</div>;
}
```

開発者は、外部状態の読み取り方と、
その変化を購読する方法を記述します。

実際の購読管理や、値の変化に応じた再レンダーについては、
React に管理を委ねることができます。

![開発者は subscribe で購読と解除の方法を、getSnapshot で現在値の読み取り方を定義します。React は購読を管理し、変更通知を受けて現在値を読み直し、値が変われば再レンダーします。](/images/react-side-effect-patterns/external-store-contract.png =520x)

`useEffect` と `useState` を組み合わせた実装と比較すると、
以下のようになります。

| 処理 | useEffect + useState | useSyncExternalStore |
| --- | --- | --- |
| 外部状態の購読管理 | 自前で管理 | React に委ねる |
| 外部状態の保持 | 自前で state を用意する | 自前の state は不要 |
| レンダー時の外部状態の整合性 | 自前で考慮する | React の仕組みを利用できる |

また、React が複数のコンポーネントをレンダーしている途中で、
外部状態が変化する場合もあります。

`useSyncExternalStore` には、
このような場合にも外部状態について一貫性のある UI を生成するための仕組みが備わっています。

単に実装が簡潔になるだけでなく、
外部状態との整合性を保つという観点でも利点があるわけです。

:::message
上記はクライアントレンダリングを前提とした例です。

サーバ上でもこのコンポーネントをレンダーする場合には、
第 3 引数に `getServerSnapshot` を指定する必要があります。

サーバレンダリング時とハイドレーション時には、
同じ初期データを返す必要があります。

また、`getSnapshot` がオブジェクトを返す場合には、
外部状態が変化していない間は同じスナップショットを返し、
変化した場合には新しい不変のスナップショットを返す必要があります。
:::

詳しくは、[React 公式ドキュメントの useSyncExternalStore の解説](https://ja.react.dev/reference/react/useSyncExternalStore) を参照してください。

## データフェッチ支援ライブラリによる非同期データの取得

外部サーバから HTTP リクエストを通じてデータを取得する場合など、
外部システムの値を非同期に取得するケースも存在します。

このような場合にも、
`useEffect` と `useState` を組み合わせることで、
外部サーバから取得したデータを React に取り込むことはできます。

しかし、実際のアプリケーションにおけるデータフェッチでは、
以下のような処理についても考慮する必要があります。

- ローディング・エラー状態の管理
- 取得したデータのキャッシュ管理
- リクエストの競合への対処
- リクエストの重複排除
- リクエスト失敗時の再試行
- 取得したデータを最新の状態に保つための再取得

例えば、表示するユーザの ID が短時間に変化し、
複数のリクエストが並行して実行された場合を考えてみましょう。

以前のリクエストが新しいリクエストよりも後に完了した場合、
古いデータで state を上書きしてしまう可能性があります。

![ユーザ 1 の取得中にユーザ 2 を選ぶと、2 の応答が先に届くことがあります。遅れて届いた 1 の応答で state を更新すると、選択と表示が食い違います。](/images/react-side-effect-patterns/request-race.png =520x)

これらの問題に対処する仕組みをすべて自前で実装するのは、
なかなか大変です。

利用しているフレームワークがデータ取得のための仕組みを提供している場合は、
まずはその利用を検討すると良いでしょう。

また、クライアント側でデータの取得やキャッシュを管理する場合には、
TanStack Query (React Query) や SWR といった、
データフェッチ支援ライブラリを利用することもできます。

![開発者が取得対象を識別するキーと取得処理を指定します。TanStack Query や SWR がキーごとにデータを保持し、取得や再取得の結果をコンポーネントに返します。](/images/react-side-effect-patterns/query-cache.png =520x)

:::details TanStack Query を利用したデータ取得

TanStack Query v5 を利用して、
指定されたユーザ ID に対応するデータを取得する場合は、
以下のように記述できます。

```tsx
const { data, isPending, error } = useQuery({
  queryKey: ["user", userId],
  queryFn: () => fetchUser(userId),
});
```

ここでは、`fetchUser()` は、
外部サーバからユーザのデータを取得する非同期関数とします。

開発者は、どのデータをどのように取得するのかを記述し、
データの取得・保持・再取得などの管理はライブラリに委ねることができます。

:::

## パターン A-3 の記述手段のまとめ

外部システムの値の取得方法に応じて、
優先して検討する記述手段は異なります。

| 外部システムの値の取得方法 | 優先して検討する記述手段 |
| --- | --- |
| 同期的な読み取り・購読 | `useSyncExternalStore` |
| 非同期なデータフェッチ | フレームワークのデータ取得機構・データフェッチ支援ライブラリ |

**外部システムとの同期だからといって、必ずしも `useEffect` を直接利用する必要はない**
という点を覚えておきましょう。

# 記述手段を判断するためのフローチャート

ここまでの解説を踏まえて、
適切な記述手段を判断するためのフローチャートを作成してみました。

![外部とのやり取りがなければ React 内で完結します。イベントへの応答は JSX で登録できれば B-1、自前で購読するなら B-2 です。外部の値を取り込むなら A-3、React の値を反映するなら A-2、ライフサイクルに合わせて初期化・破棄するなら A-1 です。いずれにも当てはまらなければ目的や記述場所を見直します。](/images/react-side-effect-patterns/effect-decision-tree.png =520x)

このフローチャートは、コンポーネントに紐づく処理について、
外部システムとのやり取りの有無や目的に応じて、
記述手段を判断するためのものです。

一つの機能に目的の異なる複数の処理が含まれる場合には、
処理ごとにどのパターンに該当するのかを判断します。

なお、コンポーネントが表示されたことを記録する場合など、
5 つのパターンに厳密には当てはまらない場合もあります。

ここで、いくつかの補足をしておきます。

## そもそも React 内で完結できないか？

フローチャートの最初の分岐では、
そもそも実行したい処理が外部システムとのやり取りを伴うのか、
という問いを設けています。

外部システムとのやり取りを伴わない処理であれば、
React の内部の仕組みだけで実現できる場合があります。

では、いくつかの具体例を見てみましょう。

### props や state から別の値を算出する

例えば、姓と名を管理する state から、
氏名を算出したい場合を考えてみましょう。

このような処理を、以下のように記述することができます。

```tsx
const [firstName, setFirstName] = useState("");
const [lastName, setLastName] = useState("");
const [fullName, setFullName] = useState("");

useEffect(() => {
  setFullName(`${lastName} ${firstName}`);
}, [firstName, lastName]);
```

この例では、`firstName` や `lastName` の値が変化した際に、
`useEffect` を利用して `fullName` を更新しています。

しかし、`fullName` は `firstName` と `lastName` から算出できる値です。

わざわざ state として管理する必要はなく、
レンダー処理中に直接算出できます。

```tsx
const [firstName, setFirstName] = useState("");
const [lastName, setLastName] = useState("");

const fullName = `${lastName} ${firstName}`;
```

`firstName` や `lastName` の値が変化して再レンダーされる際には、
新しい値に基づいて `fullName` が算出されます。

![lastName と firstName からレンダー中に fullName を算出します。名を変更すると、次のレンダーで新しい氏名が得られます。fullName 用の state は不要です。](/images/react-side-effect-patterns/derived-full-name.png =440x)

また、計算処理のコストが高い場合には、
必要に応じて `useMemo` を利用することもできます。

### 特定の値の変化に合わせて state を初期化する

例えば、特定のユーザのプロフィールを表示するコンポーネントにおいて、
コメントの入力内容を state として管理している場合を考えてみましょう。

表示するユーザが切り替わった際に、
コンポーネント全体の state を初期化したいとします。

以下のように、`useEffect` を利用してコメントの入力内容を初期化することもできます。

```tsx
function Profile({ userId }: { userId: string }) {
  const [comment, setComment] = useState("");

  useEffect(() => {
    setComment("");
  }, [userId]);

  // ...
}
```

しかし、表示するユーザが異なる場合には、
そもそも別のコンポーネントとして扱うという考え方もできます。

このような場合には、React が提供する `key` 属性を利用できます。

```tsx
function ProfilePage({ userId }: { userId: string }) {
  return <Profile key={userId} userId={userId} />;
}

function Profile({ userId }: { userId: string }) {
  const [comment, setComment] = useState("");

  // ...
}
```

React は、同じ位置にあるコンポーネントでも、
`key` が変化した場合には以前とは別のコンポーネントとして扱います。

そのため、`userId` が変化すると、
`Profile` とその配下のコンポーネントの state が初期化されます。

このように、**コンポーネント全体の state を初期化したい場合** には、
`key` 属性を利用できます。

![Profile の key に userId を指定すると、ユーザの切り替え時に別の Profile として扱われます。前のユーザのコメントは引き継がれず、配下の state も初期化されます。](/images/react-side-effect-patterns/profile-key.png =440x)

### ユーザの操作に応じて state を更新する

例えば、クリアボタンが押された際に、
テキストの入力内容を空にしたい場合です。

```tsx
<button onClick={() => setText("")}>クリア</button>
```

イベントハンドラ内に記述する処理は、
必ずしも外部システムとのやり取りを伴うものとは限りません。

今回のように React の state を更新するだけの処理についても、
イベントハンドラ内に直接記述できます。

### ここまでの具体例のまとめ

以上の 3 つの具体例について整理してみましょう。

![氏名はレンダー中に計算します。ユーザごとに入力欄を初期化するなら key を切り替えます。クリア操作ではイベントハンドラから state を更新します。](/images/react-side-effect-patterns/react-internal-tools.png =480x)

| 実現したいこと | 記述手段 |
| --- | --- |
| props や state から別の値を算出する | レンダー処理中に値を導出する |
| 特定の値の変化に合わせてコンポーネント全体の state を初期化する | `key` 属性を利用する |
| ユーザの操作に応じて state を更新する | イベントハンドラ内で state を更新する |

外部システムとのやり取りを伴わない処理については、
React が提供する内部の仕組みを利用して実現できないか検討しましょう。

詳しくは、React 公式ドキュメントの
「[そのエフェクトは不要かも](https://ja.react.dev/learn/you-might-not-need-an-effect)」
でも解説されています。

## コンポーネントに紐づく処理なのか？

ここまで、主にコンポーネントに紐づく処理について解説してきました。

一方、アプリケーション全体で利用する SDK の初期化など、
特定のコンポーネントのライフサイクルとは関係なく実行したい処理も存在します。

例えば、クライアントレンダリングを行うアプリケーションでは、
以下のようにエントリーポイントで初期化処理を実行することもできます。

```tsx
// main.tsx
import { createRoot } from "react-dom/client";
import { App } from "./App";
import { initializeAnalytics } from "./analytics";

initializeAnalytics();

createRoot(document.getElementById("root")!).render(
  <App />
);
```

今回のように、アプリケーション全体の初期化が目的であれば、
わざわざルートコンポーネントの `useEffect` 内に記述する必要はありません。

![クライアント側のエントリーポイントで initializeAnalytics() を実行してから、ルートを作成して App をレンダーします。初期化はコンポーネントのライフサイクルから独立しています。](/images/react-side-effect-patterns/app-entry.png =440x)

**何のライフサイクルに紐づく処理なのか** についても、
考慮することが重要です。

# useEffect の分割境界を考える

実際の開発では、複数のパターンを組み合わせて実装する場合もあります。

ここで注意したいのは、
**処理をパターンに分類することと、`useEffect` を分割することは別の話である**
という点です。

では、どのような基準で `useEffect` の分割境界を考えれば良いのでしょうか？

## 独立した同期処理を一つの useEffect に記述した場合

例えば、チャットルームを表示するコンポーネントにおいて、
以下の 2 つの処理を行いたいとします。

- 現在選択されているチャットルームとの接続を維持する
- ユーザが設定した時間間隔で、休憩を促す通知を表示する

これらの処理を、一つの `useEffect` 内に記述してみましょう。

```tsx
useEffect(() => {
  const connection = createConnection(roomId);
  connection.connect();

  const intervalId = setInterval(() => {
    showToast("そろそろ休憩しましょう");
  }, intervalMs);

  return () => {
    connection.disconnect();
    clearInterval(intervalId);
  };
}, [roomId, intervalMs]);
```

ここでは、`roomId` がチャットルームの ID、
`intervalMs` が通知を表示する時間間隔 (ミリ秒) であるとします。

この実装では、通知の時間間隔を変更しただけでも、
チャットルームとの接続が解除され、再接続が行われます。

また、チャットルームを切り替えた場合にも、
タイマーが設定し直され、次の通知までの待ち時間がリセットされます。

それぞれの同期処理について整理してみましょう。

| 同期の目的 | 同期に必要なリアクティブな値 |
| --- | --- |
| チャットルームとの接続を維持する | `roomId` |
| 設定された時間間隔で通知する | `intervalMs` |

これらは、本来互いに独立した同期処理です。

### 独立した同期処理ごとに useEffect を分割する

先程の例について、それぞれの同期処理を別々の `useEffect` に分割してみましょう。

```tsx
useEffect(() => {
  const connection = createConnection(roomId);
  connection.connect();

  return () => {
    connection.disconnect();
  };
}, [roomId]);

useEffect(() => {
  const intervalId = setInterval(() => {
    showToast("そろそろ休憩しましょう");
  }, intervalMs);

  return () => {
    clearInterval(intervalId);
  };
}, [intervalMs]);
```

それぞれの同期処理に必要な値が変化した際に、
対応するエフェクトのみが再実行されるようになります。

通知の時間間隔を変更した場合にも、
チャットルームとの接続を維持したまま、
タイマーのみを設定し直すことができます。

![チャット接続とタイマーが同じエフェクトにあると、intervalMs を変えたときにチャットも再接続します。同期処理を分けると、タイマーだけを設定し直せます。](/images/react-side-effect-patterns/independent-effects.png =520x)

React の公式ドキュメントでも、
**それぞれのエフェクトを独立した同期処理として考えること** が推奨されています。

https://ja.react.dev/learn/lifecycle-of-reactive-effects

## 密接に関係する同期処理を別々の useEffect に記述した場合

逆に、密接に関係する同期処理を、
別々の `useEffect` に分割した場合についても考えてみましょう。

例えば、WebSocket を利用して外部サーバに接続し、
メッセージを受信した際に通知を表示したい場合です。

ここでは、React が管理する `socketUrl` に応じて、
WebSocket の接続先を変更するものとします。

WebSocket の生成・破棄とイベントハンドラの登録・解除を、
それぞれ別々の `useEffect` に記述してみましょう。

```tsx
const socketRef = useRef<WebSocket | null>(null);

useEffect(() => {
  const socket = new WebSocket(socketUrl);
  socketRef.current = socket;

  return () => {
    socket.close();
    socketRef.current = null;
  };
}, [socketUrl]);

useEffect(() => {
  const socket = socketRef.current;
  if (!socket) return;

  const handleMessage = (event: MessageEvent) => {
    if (typeof event.data === "string") {
      showToast(event.data);
    }
  };

  socket.addEventListener("message", handleMessage);

  return () => {
    socket.removeEventListener("message", handleMessage);
  };
}, []);
```

この実装では、WebSocket の参照を別のエフェクトに受け渡すために、
`useRef` を利用しています。

しかし、`socketUrl` が変化した際には、
新しい WebSocket が生成される一方で、
2 つ目のエフェクトは再実行されません。

そのため、新しい WebSocket に対して、
イベントハンドラが登録されないという問題が発生します。

この問題に対処するためには、
2 つ目のエフェクトも接続先の変化に合わせて再同期する必要があります。

### 一つの同期処理として useEffect にまとめる

今回の例では、WebSocket の接続先が変化した際に、
イベントの購読対象も変化します。

これらの処理は密接に関係しているため、
一つの `useEffect` 内に記述することができます。

```tsx
useEffect(() => {
  const socket = new WebSocket(socketUrl);

  const handleMessage = (event: MessageEvent) => {
    if (typeof event.data === "string") {
      showToast(event.data);
    }
  };

  socket.addEventListener("message", handleMessage);

  return () => {
    socket.removeEventListener("message", handleMessage);
    socket.close();
  };
}, [socketUrl]);
```

WebSocket の生成・破棄と、それに対するイベントハンドラの登録・解除を、
一つの同期処理として管理できるようになります。

また、複数のエフェクト間で WebSocket の参照を受け渡す必要もありません。

![socketUrl が変わったとき、依存配列が空の別のエフェクトは新しい WebSocket にハンドラを登録しません。接続と購読を一緒に管理すると、新しい接続先にハンドラも登録されます。](/images/react-side-effect-patterns/websocket-subscription.png =520x)

## useEffect の分割境界を判断するための指標

先程の 2 つの具体例について整理してみましょう。

![チャット接続とタイマーは独立してやり直せるので useEffect を分けます。WebSocket の購読先は接続に依存するため、接続と購読を一つの useEffect で管理します。](/images/react-side-effect-patterns/effect-boundaries.png =520x)

| 具体例 | 同期処理の関係 | `useEffect` の記述方法 |
| --- | --- | --- |
| チャットルームとの接続管理とタイマーの管理 | 互いに独立している | 別々に分割する |
| WebSocket の接続管理とイベントの購読管理 | 購読対象が接続管理に依存している | 一つにまとめる |

同期処理ごとに依存するリアクティブな値が異なる場合には、
`useEffect` を分割できないか検討すると良いでしょう。

ただし、依存する値が同じだからといって、
必ずしも一つの `useEffect` にまとめる必要はありません。

例えば、たまたま同じ `roomId` に依存しているものの、
互いに独立した外部システムとの同期を行っている場合などです。

このような場合にも、それぞれの同期処理を
別々の `useEffect` として記述する方が自然でしょう。

あくまで、**一つの独立した同期処理として捉えることができるかどうか** に着目して、
`useEffect` の分割境界を考えることが重要です。

# おわりに

`useEffect` の使いどころに迷った際には、
まずは React 内で完結できないかを考えてみてください。

外部システムとのやり取りが必要であれば、
何のためにやり取りするのかに着目してみましょう。

本記事で紹介したパターンが、
記述手段を判断する際の参考になれば嬉しいです！

ここまで読んでいただきありがとうございました！
