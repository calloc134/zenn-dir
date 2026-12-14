---
title: "SPA + API 構成における CSRF 攻撃の成立条件と防御機構を整理する"
emoji: "🛡️"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["csrf", "security", "spa", "cors", "hono"]
published: false
---

# はじめに

こんにちは。かろっく@calloc134 です。

CSRF 攻撃というと、従来の MPA におけるフォーム送信を利用した攻撃をイメージする方も多いかと思います。

しかし、クッキーを用いてセッション管理を行うモダンな SPA + API 構成においても、
CSRF 攻撃が成立し得ることは、意外と見落とされがちです。

実は、CORS ポリシーを適切に設定していたとしても、CSRF 攻撃を防ぎきれない場合があるのです。

では、SPA + API 構成において、CSRF 攻撃が成立するためには、どのような条件が揃う必要があるのでしょうか？

今回は、**CSRF 攻撃が成立する条件を 3 つの要素に分解** し、
それらすべてが満たされることで攻撃が成立する過程を図解しながら、
それぞれの防御機構について解説していきたいと思います。

# 想定する状況

今回は、SPA + API 構成において、
クッキーを用いたセッション管理を行っている場合を考えます。

既にログイン済みのユーザが攻撃者の用意したサイトにアクセスし、
正規 API に対して意図しない状態変更操作を行わされる状況を想定します。

![ログイン済みのユーザが攻撃者サイトを開くと、ブラウザから正規 API へのリクエストが誘発されます。認証クッキーが付き、API が受理すると意図しない状態変更が起こり得ます。](/images/spa-api-csrf-defense-chain/session-scenario.png =480x)

なお、今回は HTTPS での通信を前提とし、
XSS やログイン CSRF、クライアントサイド CSRF などは考慮しません。

また、主に Fetch API を用いた攻撃を想定し、
HTML のフォーム送信については、挙動に違いがある場合に適宜言及します。

## 前提知識：オリジンとサイトの違い

今回 CSRF 攻撃について考える上で、
オリジン (Origin) とサイト (Site) の違いを理解しておく必要があります。

ブラウザのセキュリティ機構では、2 つの URL の関係について、
オリジンが同一であるか、サイトが同一であるかという、異なる基準での判定が用いられます。

### オリジン (Origin)

オリジンは、以下の 3 つの要素の組み合わせによって決まります。

![https://app.example.com:8443 のオリジンは、スキーム https、ホスト名 app.example.com、ポート番号 8443 の組み合わせです。](/images/spa-api-csrf-defense-chain/origin-parts.png =440x)

- スキーム
- ホスト名
- ポート番号

これらすべてが一致する場合を **same-origin**、
いずれかが異なる場合を **cross-origin** と呼びます。

### サイト (Site)

サイトは、以下の 2 つの要素の組み合わせによって決まります。

![同じ URL のサイトは、スキーム https と登録可能ドメイン example.com から決まります。サブドメイン app とポート番号は含めません。](/images/spa-api-csrf-defense-chain/site-parts.png =440x)

- スキーム
- 登録可能ドメイン (eTLD+1)

これらが一致する場合を **same-site**、
いずれかが異なる場合を **cross-site** と呼びます。

そのため、サブドメインやポート番号が異なっていたとしても、same-site となり得ます。

### SPA + API 構成における具体例

例えば、SPA と API の配置について、以下の 3 つのパターンを考えてみましょう。

| パターン | SPA | API | オリジンの関係 | サイトの関係 |
| --- | --- | --- | --- | --- |
| 同一ドメイン | `example.com` | `example.com` | same-origin | same-site |
| 異なるサブドメイン | `app.example.com` | `api.example.com` | cross-origin | same-site |
| 完全に異なるドメイン | `example.com` | `example.net` | cross-origin | cross-site |

なお、いずれも HTTPS・同一ポートでの通信を前提とします。

このように、**cross-origin であっても same-site となる場合がある** ことに注意してください。

![https://app.example.com と https://api.example.com はホスト名が異なるため別オリジンです。スキームと登録可能ドメインは共通なので、同じサイトに属します。](/images/spa-api-csrf-defense-chain/origin-and-site.png =440x)

後述する CORS ポリシーではオリジンの関係が、
クッキーの SameSite 属性ではサイトの関係が重要になります。

## 今回考える 4 つのケース

SPA と API は、必ずしも同一オリジンに存在するとは限りません。

また、攻撃者サイトについても、
API と same-site である場合と、cross-site である場合が考えられます。

今回は、SPA と API が同一ドメイン、あるいは異なるサブドメインに存在する構成を対象として、
以下の 4 つのケースについて考えていきます。

![正規 SPA と API の配置は①②が同一ホスト、③④が別サブドメインです。攻撃者サイトは①③が別サイト、②④が API と同じサイトです。](/images/spa-api-csrf-defense-chain/four-configurations.png =480x)

| ケース | SPA | API | 攻撃者サイト |
| --- | --- | --- | --- |
| ① | `example.com` | `example.com` | `attacker.net` |
| ② | `example.com` | `example.com` | `evil.example.com` |
| ③ | `app.example.com` | `api.example.com` | `attacker.net` |
| ④ | `app.example.com` | `api.example.com` | `evil.example.com` |

それぞれについて、先ほど解説したオリジンとサイトの関係を整理してみましょう。

![正規 SPA と API は全ケースで same-site、うち①②は same-origin です。攻撃者サイトと API は全ケースで cross-origin ですが、②④は same-site です。](/images/spa-api-csrf-defense-chain/origin-site-cases.png =520x)

| ケース | SPA → API | 攻撃者サイト → API |
| --- | --- | --- |
| ① | same-origin / same-site | cross-origin / cross-site |
| ② | same-origin / same-site | cross-origin / same-site |
| ③ | cross-origin / same-site | cross-origin / cross-site |
| ④ | cross-origin / same-site | cross-origin / same-site |

なお、防御機構によって着目すべきオリジン・サイトの関係は異なるため、
以降の解説では適宜これらのケースをまとめて考えていきます。

# CSRF 攻撃が成立する条件

では、そもそも CSRF 攻撃が成立するためには、どのような条件が必要なのでしょうか？

今回は、攻撃者が誘発するリクエストについて、
以下の **3 つのステップ** に分解して考えてみます。

1. ブラウザが API に対してリクエストを送信できる
2. リクエストにユーザの認証クッキーが付与される
3. サーバがリクエストを受理し、状態変更を行う

ここで重要なのは、これら 3 つの条件がすべて満たされ、
**攻撃のチェーンがつながって初めて CSRF 攻撃が成立する** という点です。

逆に言えば、攻撃者が取り得るすべての経路について、
いずれかのステップで **チェーンを断ち切る** ことができれば、CSRF 攻撃を防御できるわけです。

![本リクエストの送信、認証クッキーの付与、サーバでの受理と状態変更がすべてそろうと CSRF が成立します。例えば、送信元を検証してサーバが拒否すれば、その経路を断ち切れます。](/images/spa-api-csrf-defense-chain/csrf-chain.png =520x)

ここで、代表的な CSRF 防御機構を、それぞれのステップに対応させてみましょう。

| ステップ | 防御機構 |
| --- | --- |
| ① リクエストの送信 | CORS ポリシー (プリフライトリクエスト) |
| ② 認証クッキーの付与 | SameSite 属性 |
| ③ サーバでの受理 | Origin ヘッダ検証・CSRF トークン検証など |

なお、それぞれの防御機構は完全に独立しているわけではなく、
あるステップにおける防御が、別のステップでの検証を前提とする場合もあります。

では、それぞれのステップについて、
どのような条件で攻撃のチェーンを断ち切ることができるのか、詳しく見ていきましょう。

# ステップ 1：ブラウザがリクエストを送信できるか

まずは、攻撃者サイトから API に対して、
そもそもリクエストを送信できるのか？という点について考えていきます。

ここで関係してくるのが、**CORS ポリシー** です。

## CORS ポリシーによる防御

ブラウザには、同一オリジンポリシー (Same-Origin Policy) というセキュリティ機構が存在します。

これにより、あるオリジンの JavaScript から、異なるオリジンのリソースを自由に読み取ることはできません。

一方、SPA と API が異なるオリジンに存在する場合など、
cross-origin な通信を行いたい場合もあります。

そこで利用されるのが CORS (Cross-Origin Resource Sharing) です。

CORS を利用することで、サーバ側で許可したオリジンからのリソースの読み取りが可能になります。

更に、cross-origin なリクエストのうち、一定の条件を満たすものについては、
本リクエストの送信に先立って **プリフライトリクエスト (Preflight Request)** が必要になります。

プリフライトリクエストでは、`OPTIONS` メソッドを用いて、
そのオリジンからのリクエストを送信しても良いか、ブラウザがサーバに確認します。

ここでサーバから適切な許可が得られなかった場合、
ブラウザは本リクエストを送信しません。

![攻撃者サイトからの通信を例に、ブラウザが OPTIONS で事前に確認します。正規 API の応答が送信元を許可しなければ、本リクエストは送られません。](/images/spa-api-csrf-defense-chain/preflight-denied.png =520x)

つまり、プリフライトリクエストが必要な場合、
攻撃者のオリジンを CORS ポリシーで許可しなければ、
**本リクエストの送信自体を阻止できる** わけです。

これにより、ステップ 1 で攻撃のチェーンを断ち切ることができます。

### 今回考えるケースにおける有効性

ここで、先ほどの 4 つのケースを振り返ってみましょう。

| ケース | SPA → API | 攻撃者サイト → API |
| --- | --- | --- |
| ① | same-origin | cross-origin |
| ② | same-origin | cross-origin |
| ③ | cross-origin | cross-origin |
| ④ | cross-origin | cross-origin |

CORS はオリジン単位で機能するため、
攻撃者サイトが API と same-site であるかどうかは関係ありません。

ケース①・②では、正規 SPA が API を利用するための CORS 設定は不要です。
ケース③・④では、正規 SPA のオリジンのみを許可すれば良いことになります。

したがって、プリフライトリクエストが必要になるという前提のもとでは、
4 つのケースすべてにおいて防御が可能です。

![①②では正規 SPA と API が同一オリジンです。③④では正規 SPA のオリジンだけを許可します。どのケースでも攻撃者のオリジンを許可しなければ、必要なプリフライトで本リクエストを止められます。](/images/spa-api-csrf-defense-chain/preflight-four-cases.png =480x)

:::message
同一サイト内のオリジンを一律に許可するような CORS 設定を行うと、
ケース②・④の攻撃者サイトも許可されてしまいます。

許可するオリジンは、必要なものに限定することが重要です。
:::

しかし、ここまでの話は、あくまで **プリフライトリクエストが必要になること** が前提となっています。

では、プリフライトリクエストが発生しない場合はどうなるのでしょうか？

## safe method と unsafe method

ここで、HTTP メソッドの性質について整理しておきましょう。

HTTP メソッドは、その操作の意味論によって、safe method と unsafe method に分類できます。

![safe method は状態変更を要求しません。unsafe method は状態変更を伴うことがあります。ここではデータの取得と更新を例に比べます。](/images/spa-api-csrf-defense-chain/method-semantics.png =480x)

| 分類 | メソッドの例 | 操作の性質 |
| --- | --- | --- |
| safe method | GET, HEAD, OPTIONS | 状態変更を要求しない操作 |
| unsafe method | POST, PUT, PATCH, DELETE | 状態変更を伴い得る操作 |

本来、データの更新などを行う API には unsafe method を利用するべきです。

一方、safe method は、データの取得などに利用することが期待されています。

https://www.rfc-editor.org/rfc/rfc9110.html#section-9.2.1

### safe method の誤用

では、仮に `GET` メソッドでデータの更新を行う API が存在していた場合はどうなるのでしょうか？

`GET` メソッドによるリクエストは、追加のヘッダなどがなければ、
プリフライトリクエストを伴わずに送信することができます。

つまり、攻撃者はプリフライトリクエストによる防御を受けることなく、
状態変更リクエストを送信できてしまうわけです。

これは、本来の HTTP メソッドの使い分けを守っていないことに起因する問題です。

そのため、まずは **safe method で状態変更操作を行わない** ことが重要です。

![GET で設定を読み取るときは、取得後も設定値を維持します。GET を受けただけで設定が変わる設計は避けます。](/images/spa-api-csrf-defense-chain/get-read-only.png =440x)

しかし、unsafe method を利用していれば問題ないのでしょうか？

## simple request という例外

実は、unsafe method であっても、
プリフライトリクエストを伴わずに送信できるリクエストが存在します。

いわゆる **simple request** です。

simple request の主な条件は以下の通りです。

![メソッドは GET、HEAD、POST のいずれかです。JavaScript で指定するヘッダは CORS の許可条件を満たし、Content-Type を指定するときは図の 3 種類のいずれかに限られます。](/images/spa-api-csrf-defense-chain/simple-conditions.png =480x)

- HTTP メソッドが `GET`, `HEAD`, `POST` のいずれかである
- JavaScript から指定するリクエストヘッダが CORS-safelisted の条件を満たす
- Content-Type を指定する場合、以下のいずれかのメディアタイプである
  - `application/x-www-form-urlencoded`
  - `multipart/form-data`
  - `text/plain`

https://developer.mozilla.org/ja/docs/Web/HTTP/Guides/CORS

ここで注意したいのが、**safe method と simple request は異なる概念** であるという点です。

HTTP メソッドについて、それぞれの関係を整理してみましょう。

| HTTP メソッド | safe method | simple request になり得るか |
| --- | --- | --- |
| GET | ○ | ○ |
| HEAD | ○ | ○ |
| OPTIONS | ○ | × |
| POST | × | ○ |
| PUT | × | × |
| PATCH | × | × |
| DELETE | × | × |

ここで、`POST` メソッドに着目してみましょう。

`POST` は unsafe method ですが、
リクエストヘッダや Content-Type によっては simple request として送信することが可能です。

つまり、HTTP メソッドを正しく使い分けていたとしても、
プリフライトリクエストが必ず発生するとは限らないわけです。

![記事で扱う HTTP メソッドのうち GET と HEAD は safe で、条件次第で simple request にもなります。OPTIONS は safe だけに該当し、POST は safe ではありませんが simple request になり得ます。](/images/spa-api-csrf-defense-chain/safe-and-simple.png =480x)

### simple request を利用した攻撃の具体例

例えば、ユーザのプロフィールを更新する API が存在するとします。

正規 SPA では、この API に対して `application/json` を Content-Type とする `POST` リクエストを送信しているものとします。

では、攻撃者サイトから以下のようなリクエストを送信した場合はどうなるでしょうか？

```html
<!-- 攻撃者サイトの HTML -->
<script>
  fetch("https://api.example.com/api/profile", {
    method: "POST",
    credentials: "include",
    headers: {
      "Content-Type": "text/plain",
    },
    body: JSON.stringify({
      displayName: "example",
    }),
  });
</script>
```

ここで着目してほしいのが、Content-Type の値です。

リクエストボディは JSON 形式ですが、
Content-Type としては `application/json` ではなく、`text/plain` を指定しています。

これにより、このリクエストは simple request の条件を満たし、
プリフライトリクエストを伴わずに送信されます。

![本文の POST は simple request の条件を満たし、プリフライトなしで API に届きます。API に届いた時点では、認証クッキーの付与やサーバでの受理は確定しません。](/images/spa-api-csrf-defense-chain/simple-post.png =440x)

また、`credentials: "include"` を指定することで、
cross-origin なリクエストにおいてもクッキーの送信を要求しています。

:::message
この時点では、まだ CSRF 攻撃が成立するとは限りません。

実際に認証クッキーが付与されるか、
また、サーバが `text/plain` で送信された JSON 形式のデータを受理するかについては、
それぞれステップ 2・3 で考えていきます。
:::

### simple request における CORS の挙動

では、simple request に対して、
攻撃者のオリジンを許可しない CORS ポリシーを設定していた場合はどうなるのでしょうか？

![送信元が許可されない場合、必要なプリフライトで許可が得られなければブラウザは本リクエストを送りません。simple request は API に届き、JavaScript が応答を読めなくても処理は実行され得ます。](/images/spa-api-csrf-defense-chain/cors-two-stops.png =520x)

この場合も、CORS ポリシーによってレスポンスの読み取りは阻止されます。

しかし、**リクエスト自体は既にサーバに到達している** ことに注意してください。

攻撃者サイトの JavaScript 上では CORS エラーが発生しますが、
サーバ側では既に状態変更操作が行われている可能性があるわけです。

CSRF 攻撃において、攻撃者はレスポンスを読み取る必要がありません。
意図した状態変更操作が行われさえすれば良いわけです。

したがって、simple request に該当するリクエストについては、
CORS ポリシーだけでリクエストの送信を阻止することはできません。

:::message
今回想定する正規アプリケーションは SPA ですが、
攻撃者は Fetch API だけでなく、HTML のフォーム送信も利用できます。

フォーム送信でもプリフライトリクエストは発生しません。
ただし、クッキーの付与条件には違いがあるため、
これについてはステップ 2 で補足します。
:::

## プリフライトリクエストを必要とするリクエストに限定する

では、CORS ポリシーによる防御を成立させるために、
プリフライトリクエストが必要となるリクエストに限定することはできないのでしょうか？

例えば、以下のような方法が考えられます。

| 方法 | 防御の仕組み |
| --- | --- |
| カスタムヘッダの必須化 | CORS-safelisted ではないヘッダを要求する |
| Content-Type の制限 | `application/json` など、simple request の条件を満たさない Content-Type を要求する |

特に、カスタムヘッダを必須とする方法では、
`GET` や `POST` であっても cross-origin な Fetch API のリクエストにおいてプリフライトが必要になります。

また、HTML のフォーム送信では、任意のカスタムヘッダを付与することができません。

なお、ここで重要なのは、
正規 SPA がこれらのヘッダを付与するだけでは不十分であるという点です。

サーバ側でも、要求するヘッダや Content-Type が指定されていないリクエストを拒否する必要があります。

つまり、**ステップ 1 の防御を成立させるために、ステップ 3 での検証が必要になる** わけです。

これについては、ステップ 3 で改めて解説します。

## ステップ 1 のまとめ

ここまでの内容を整理してみましょう。

| リクエストの性質 | プリフライトの要否 | CORS による送信の阻止 |
| --- | --- | --- |
| GET (追加ヘッダなし) | 不要 | 不可 |
| POST (simple request) | 不要 | 不可 |
| POST (application/json) | 必要 | 可能 |
| PUT, PATCH, DELETE | 必要 | 可能 |
| 非 safelisted なカスタムヘッダ付きのリクエスト | 必要 | 可能 |

※ いずれも cross-origin な Fetch API のリクエストを想定し、攻撃者のオリジンは CORS ポリシーで許可されていないものとします。

ステップ 1 では、適切な CORS ポリシーと API の受理条件を組み合わせることで、攻撃のチェーンを断ち切ることができます。

しかし、simple request などによってリクエストの送信が可能であったとしても、
まだ CSRF 攻撃が成立するとは限りません。

次に、送信されるリクエストに認証クッキーが付与されるかどうかについて考えていきましょう。

# ステップ 2：リクエストに認証クッキーが付与されるか

ステップ 1 において、攻撃者が API に対してリクエストを送信できたとします。

しかし、リクエストを送信できたというだけでは、まだ CSRF 攻撃は成立しません。

今回想定する攻撃が成立するためには、
そのリクエストに **ユーザの認証クッキーが付与される** 必要があります。

ここで関係してくるのが、クッキーの SameSite 属性です。

## SameSite 属性による防御

SameSite 属性は、リクエストにクッキーを付与するかどうかを、
サイトの関係などに応じて制御するための属性です。

サーバがクッキーを発行する際に、`Set-Cookie` ヘッダで指定することができます。

```http
Set-Cookie: session=xxx; HttpOnly; Secure; SameSite=Lax
```

SameSite 属性には、以下の 3 つの値を指定できます。

![Strict は same-site に限ります。Lax は加えて safe method による一部のトップレベルナビゲーションを許容します。None は SameSite による制限を外し、Secure の指定が必要です。](/images/spa-api-csrf-defense-chain/samesite-values.png =480x)

| 値 | 挙動 |
| --- | --- |
| `Strict` | same-site なリクエストにのみクッキーを付与する |
| `Lax` | same-site なリクエストに加え、一部の cross-site なナビゲーションにもクッキーを付与する |
| `None` | same-site / cross-site を問わず、SameSite による付与の制限を行わない |

なお、`None` を指定する場合には、`Secure` 属性も指定する必要があります。

https://developer.mozilla.org/ja/docs/Web/HTTP/Reference/Headers/Set-Cookie

## Fetch API におけるクッキーの付与

ここで、ステップ 1 の攻撃者サイトのコード例を思い出してみましょう。

Fetch API でリクエストを送信する際に、`credentials: "include"` を指定していました。

これは、cross-origin なリクエストにおいても、
クッキーなどの認証情報を付与するための指定です。

しかし、この指定によって SameSite 属性による制限を回避できるわけではありません。

`credentials: "include"` を指定していたとしても、
SameSite 属性によってクッキーの付与が制限されていれば、認証クッキーは送信されません。

つまり、リクエスト自体は API に到達したとしても、
ユーザの権限で状態変更操作を行うことができないわけです。

これにより、ステップ 2 で攻撃のチェーンを断ち切ることができます。

## 今回考えるケースにおける有効性

ここで、先ほどの 4 つのケースを振り返ってみましょう。

SameSite 属性では、オリジンではなくサイトの関係に着目するため、
以下の 2 つのグループにまとめて考えることができます。

| ケース | 攻撃者サイト → API |
| --- | --- |
| ①・③ | cross-site |
| ②・④ | same-site |

では、それぞれのケースにおいて、SameSite 属性によるクッキーの付与条件を整理してみましょう。

![Fetch API の場合、①③は cross-site なので Strict と Lax で認証クッキーが付きません。②④は same-site のため付く場合があります。None では全ケースで SameSite による制限がありません。](/images/spa-api-csrf-defense-chain/samesite-cookie.png =480x)

| SameSite 属性 | ケース①・③ (cross-site) | ケース②・④ (same-site) |
| --- | --- | --- |
| `Strict` | 付与されない | 付与され得る |
| `Lax` | 付与されない | 付与され得る |
| `None` | 付与され得る | 付与され得る |

※ Fetch API でのリクエストを想定し、SameSite 属性による制限の有無に着目しています。

ケース①・③では、`Strict` や `Lax` を指定することで、
攻撃者によるリクエストへの認証クッキーの付与を阻止できます。

一方、ケース②・④ではどうでしょうか？

攻撃者サイトと API は異なるオリジンに存在していますが、
サイトとしては同一であると判定されます。

そのため、**SameSite 属性を Strict に設定していたとしても、認証クッキーは付与され得ます。**

これが、SameSite 属性を利用した CSRF 防御の限界です。

なお、今回考える 4 つのケースでは、正規 SPA と API はいずれも same-site であるため、
`Strict` や `Lax` を指定していても、正規 SPA からのリクエストは SameSite 属性によって制限されません。

:::details 補足：HTML のフォーム送信との違い

ここまでは Fetch API を用いた攻撃について考えてきましたが、
HTML のフォーム送信など、トップレベルナビゲーションを伴うリクエストでは、
クッキーの付与条件が一部異なります。

`SameSite=Lax` の場合、cross-site なリクエストであっても、
GET などの safe method を用いたトップレベルナビゲーションにはクッキーが付与され得ます。

そのため、ステップ 1 で解説した safe method の誤用には注意が必要です。

### SameSite 属性を省略した場合

SameSite 属性を省略した場合の挙動は、ブラウザの実装によって異なります。

例えば、Chromium 系ブラウザでは、基本的には `Lax` に相当する挙動となりますが、
クッキーの作成から約 2 分以内であれば、
cross-site なトップレベルの POST リクエストにもクッキーが付与され得るという例外があります。

これは、明示的に `SameSite=Lax` を指定した場合には適用されない挙動です。

https://www.chromium.org/updates/same-site/test-debug/

このような実装の違いも存在するため、
SameSite 属性は明示的に指定しておくことをおすすめします。

### 第三者クッキーの制限

ブラウザによる第三者クッキーの制限などによっても、
Fetch API とトップレベルナビゲーションでクッキーの付与条件が異なる場合があります。

`SameSite=None` を指定したからといって、必ずクッキーが付与されるわけではありません。

:::

## ステップ 2 のまとめ

SameSite 属性は、cross-site な攻撃者に対して有効な防御機構です。

しかし、サイト単位で機能する仕組みであるため、
same-site な別オリジンからの攻撃については防御することができません。

では、攻撃者がリクエストを送信でき、
更に認証クッキーも付与される場合はどうすれば良いのでしょうか？

次に、サーバ側で攻撃のチェーンを断ち切るための防御機構について考えていきましょう。

# ステップ 3：サーバがリクエストを受理するか

ここまでで、攻撃者が API に対してリクエストを送信でき、
更に、そのリクエストにユーザの認証クッキーが付与されたとします。

しかし、サーバ側でそのリクエストを拒否することができれば、
まだ CSRF 攻撃の成立を阻止することができます。

最後に、サーバ側で攻撃のチェーンを断ち切るための防御機構について考えていきましょう。

## Origin ヘッダ検証による防御

ブラウザから送信されるリクエストには、
リクエストの送信元のオリジンを示す `Origin` ヘッダが付与される場合があります。

例えば、`https://app.example.com` から API に対して POST リクエストを送信した場合、
以下のようなヘッダが付与されます。

```http
Origin: https://app.example.com
```

ここで重要なのは、`Origin` ヘッダはブラウザによって付与されるものであり、
**攻撃者サイトの JavaScript から任意の値に書き換えることができない** という点です。

そのため、サーバ側で `Origin` ヘッダの値を検証し、
正規 SPA のオリジンと一致しないリクエストを拒否することで、CSRF 攻撃を防御できます。

![認証クッキーが付いた POST が届いても、正規 API は Origin が許可した送信元と一致するかを確認します。不一致なら状態変更を行わず、例では 403 を返します。](/images/spa-api-csrf-defense-chain/origin-rejected.png =520x)

https://developer.mozilla.org/ja/docs/Web/HTTP/Reference/Headers/Origin

### CORS ポリシーとの違い

ここで、ステップ 1 で解説した CORS ポリシーとの違いについて整理しておきましょう。

どちらもオリジンに着目した防御機構ですが、
リクエストを拒否する主体が異なります。

![プリフライトで許可が得られなければ、ブラウザは本リクエストを送りません。Origin ヘッダ検証では、サーバがリクエストを受け取った後、状態変更の前に拒否します。](/images/spa-api-csrf-defense-chain/enforcement-points.png =480x)

| 防御機構 | リクエストを拒否する主体 | 防御するステップ |
| --- | --- | --- |
| CORS ポリシー (プリフライトリクエスト) | ブラウザ | ステップ 1 |
| Origin ヘッダ検証 | サーバ | ステップ 3 |

Origin ヘッダ検証では、リクエストが simple request であるかどうかに関係なく、
サーバ側でリクエストの受理を拒否することができます。

つまり、**ステップ 1 の防御を通過したリクエストについても防御できる** わけです。

### 今回考えるケースにおける有効性

今回考える 4 つのケースについて、
それぞれ許可するべき Origin ヘッダの値を整理してみましょう。

![①②で許可するのは https://example.com、③④では https://app.example.com です。送信先がどこであっても、許可値には送信元である正規 SPA のオリジンを使います。](/images/spa-api-csrf-defense-chain/allowed-origins.png =480x)

| ケース | 許可するオリジン |
| --- | --- |
| ①・② | `https://example.com` |
| ③・④ | `https://app.example.com` |

いずれのケースにおいても、攻撃者サイトのオリジンは正規 SPA のオリジンとは異なります。

そのため、正規 SPA のオリジンとの完全一致によって検証を行うことで、
4 つのケースすべてにおいて防御が可能です。

![ケース④では app.example.com と evil.example.com はどちらも API と同一サイトです。許可する Origin を https://app.example.com に限定すると、送信元を区別できます。](/images/spa-api-csrf-defense-chain/origin-allowlist.png =480x)

:::message
Origin ヘッダが存在しない場合や、値が `null` である場合についても注意が必要です。

これらのリクエストを無条件で許可するのではなく、
拒否するか、別の防御機構によって安全性を確認する必要があります。
:::

なお、`Sec-Fetch-Site` ヘッダを利用した防御機構も存在します。
ただし、`same-site` を許可する場合には、SameSite 属性と同様に、
same-site な別オリジンからの攻撃を防御できない点に注意が必要です。

また、CSRF トークンを利用した防御機構も存在します。
それぞれの詳細については、以下にまとめました。

:::details Sec-Fetch-Site ヘッダ検証による防御

リクエストの送信元に関する情報を取得するためのヘッダとして、
Fetch Metadata Request Headers と呼ばれるものも存在します。

そのうち、今回着目するのが `Sec-Fetch-Site` ヘッダです。

`Sec-Fetch-Site` ヘッダは、リクエストの送信元と送信先のオリジン・サイトの関係を示すヘッダです。

以下の 4 つの値を取り得ます。

| 値 | 意味 |
| --- | --- |
| `same-origin` | 同一オリジンからのリクエスト |
| `same-site` | 同一サイトの別オリジンからのリクエスト |
| `cross-site` | 異なるサイトからのリクエスト |
| `none` | アドレスバーへの URL 入力など、特定のサイトを起点としないリクエスト |

こちらも `Origin` ヘッダと同様に、
攻撃者サイトの JavaScript から任意の値に書き換えることはできません。

https://developer.mozilla.org/ja/docs/Web/HTTP/Reference/Headers/Sec-Fetch-Site

### 今回考えるケースにおける有効性

では、今回考える 4 つのケースにおいて、
`Sec-Fetch-Site` ヘッダにはどのような値が付与されるのでしょうか？

| ケース | SPA → API | 攻撃者サイト → API |
| --- | --- | --- |
| ① | `same-origin` | `cross-site` |
| ② | `same-origin` | `same-site` |
| ③ | `same-site` | `cross-site` |
| ④ | `same-site` | `same-site` |

まず、`same-origin` のみを許可する場合を考えてみましょう。

この場合、4 つのケースすべてにおいて攻撃者からのリクエストを拒否できます。

しかし、ケース③・④では、正規 SPA からのリクエストも拒否されてしまいます。

では、`same-site` についても許可するとどうなるのでしょうか？

| 許可する値 | 正規 SPA が動作するケース | 攻撃を阻止できるケース |
| --- | --- | --- |
| `same-origin` のみ | ①・② | ①・②・③・④ |
| `same-origin`, `same-site` | ①・②・③・④ | ①・③ |

ケース②・④では、攻撃者からのリクエストも `same-site` となるため、防御できなくなります。

つまり、`Sec-Fetch-Site` ヘッダから分かるのは、
あくまで送信元と送信先の関係であり、**送信元の具体的なオリジンまでは分からない** わけです。

そのため、SPA と API が異なるサブドメインに存在し、
同一サイト内の攻撃者についても考慮する場合には、
Origin ヘッダ検証など、別の防御機構が必要になります。

なお、`Sec-Fetch-Site` ヘッダが存在しない場合についても、
無条件で許可するのではなく、別の検証を行うか拒否する必要があります。

:::

:::details CSRF トークンによる防御

ここまで、リクエストの送信元に関するヘッダを利用した防御機構について考えてきました。

一方、攻撃者が知り得ない値をリクエストに含めることを要求することで、
CSRF 攻撃を防御する方法も存在します。

これが、**CSRF トークン** を利用した防御です。

例えば、サーバ側でセッションに紐づく CSRF トークンを管理する場合、
以下のような流れで検証を行います。

1. サーバが推測困難な CSRF トークンを生成し、ユーザのセッションに紐づける
2. 正規 SPA が API から CSRF トークンを取得する
3. 正規 SPA が状態変更リクエストに CSRF トークンを含める
4. サーバが CSRF トークンの値を検証する

![正規 SPA は API からトークンを取得して、状態変更リクエストに明示的に含めます。API はセッションに紐づく値と照合し、例では一致した場合に 200 OK を返します。](/images/spa-api-csrf-defense-chain/csrf-token-check.png =520x)

ここで重要なのは、認証クッキーとは異なり、
CSRF トークンは正規 SPA が明示的にリクエストに含める必要があるという点です。

例えば、以下のようなリクエストヘッダを利用します。

```http
X-CSRF-Token: <csrf-token>
```

攻撃者サイトからのリクエストには認証クッキーが付与され得ますが、
攻撃対象のユーザのセッションに紐づく CSRF トークンについては、正しい値を指定することができません。

そのため、サーバ側で CSRF トークンの検証に失敗し、
ステップ 3 で攻撃のチェーンを断ち切ることができます。

この方法は、CSRF トークンが適切に管理され、攻撃者から取得できないことを前提として、
今回考える 4 つのケースすべてにおいて有効です。

なお、CSRF トークンの管理方法には複数のパターンが存在しますが、
今回は詳細については割愛します。

https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html#token-based-mitigation

:::

## Content-Type の検証による防御

ここで、ステップ 1 の最後に触れた、
プリフライトリクエストが必要となるリクエストに限定する方法について考えてみましょう。

ステップ 1 では、攻撃者サイトから以下のようなリクエストを送信する例を紹介しました。

```js
fetch("https://api.example.com/api/profile", {
  method: "POST",
  credentials: "include",
  headers: {
    "Content-Type": "text/plain",
  },
  body: JSON.stringify({
    displayName: "example",
  }),
});
```

リクエストボディは JSON 形式ですが、
Content-Type を `text/plain` とすることで、simple request として送信することができました。

では、サーバ側で Content-Type の検証を行い、
`application/json` 以外のメディアタイプを持つリクエストや、
Content-Type が指定されていないリクエストを拒否する場合はどうなるのでしょうか？

攻撃者が取り得る方法を整理してみましょう。

![許可しない別オリジンからの POST を想定します。application/json はプリフライトで本リクエストを止め、simple request として届いた text/plain は JSON 専用の API が受理前に拒否します。](/images/spa-api-csrf-defense-chain/two-defense-points.png =520x)

| 攻撃者が指定する Content-Type | 結果 |
| --- | --- |
| `text/plain` など、simple request となるもの | API には到達するが、Content-Type の検証によって拒否される (ステップ 3) |
| `application/json` | プリフライトリクエストによって送信を阻止される (ステップ 1) |

※ 攻撃者サイトのオリジンが CORS ポリシーで許可されていないことを前提とします。

つまり、攻撃者がどちらの方法を選択したとしても、
いずれかのステップで攻撃のチェーンを断ち切ることができます。

ステップ 1 で解説したカスタムヘッダの必須化についても、同様の考え方です。

このように、ステップ 1 とステップ 3 の防御を組み合わせることで、
CSRF 攻撃を防御することができます。

https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html#disallowing-simple-requests

### JSON API であれば安全なのか？

ここで、SPA + API 構成において、
API が JSON 形式のデータを受け取るように実装されている場合を考えてみましょう。

このような API であれば、自ずと Content-Type が `application/json` に限定され、
先ほどの防御が成立するようにも思えます。

しかし、必ずしもそうとは限りません。

**リクエストボディを JSON としてパースすることと、Content-Type を検証することは別の操作** だからです。

![Content-Type の検証はヘッダの値が許可されたメディアタイプかを確認します。JSON のパースはボディを読み取って値に変換します。片方に成功しても、もう片方の結果はわかりません。](/images/spa-api-csrf-defense-chain/parse-and-verify.png =480x)

フレームワークによっては、Content-Type に関係なく、
リクエストボディを JSON としてパースすることが可能な場合があります。

そのため、JSON API であるというだけでは、
simple request を拒否できているとは限らないことに注意してください。

## ステップ 3 のまとめ

ここまで解説したサーバ側の防御機構について、整理してみましょう。

| 防御機構 | 検証するもの | 特徴 |
| --- | --- | --- |
| Origin ヘッダ検証 | 送信元のオリジン | 正規 SPA のオリジンを個別に許可できる |
| Sec-Fetch-Site ヘッダ検証 | オリジン・サイトの関係 | 送信元の具体的なオリジンまでは識別できない |
| CSRF トークン | 攻撃者が知り得ない値 | トークンの適切な生成・管理が必要 |
| Content-Type の検証 | リクエストのメディアタイプ | CORS ポリシーと組み合わせて防御する |

このように、サーバ側でリクエストを検証することによって、
ステップ 1・2 の防御を通過したリクエストについても、攻撃の成立を阻止することができます。

これで、CSRF 攻撃のチェーンを構成する 3 つのステップと、
それぞれに対応する防御機構について解説しました。

# 具体例：Hono における CSRF 防御

ここまで、特定のフレームワークに依存しない形で、
CSRF 攻撃が成立する条件と、それぞれの防御機構について解説してきました。

では、実際に SPA + API 構成でアプリケーションを実装する場合、
どのような点に注意する必要があるのでしょうか？

今回は、Hono を具体例として考えてみましょう。

https://hono.dev/

## JSON のパースと Content-Type の検証

先ほど、JSON API であるというだけでは、
simple request を拒否できているとは限らないという話をしました。

例えば、Hono で JSON API を実装する場合、
以下のように `c.req.json()` を利用してリクエストボディを取得することができます。

```ts
app.post("/api/profile", async (c) => {
  const body = await c.req.json();

  // プロフィールの更新処理

  return c.json({ success: true });
});
```

ここで、`c.req.json()` の実装を確認してみましょう。

https://github.com/honojs/hono/blob/main/src/request.ts

実は、`c.req.json()` では、リクエストボディを JSON としてパースする際に、
Content-Type が `application/json` であるかどうかの検証は行われません。

![Hono の c.req.json() はリクエストボディを JSON としてパースします。Content-Type が application/json かどうかは、このメソッドでは検証されません。](/images/spa-api-csrf-defense-chain/hono-request-json.png =440x)

この挙動について、Hono の開発者である yusukebe さんに伺ったところ、
Web 標準の `Request` オブジェクトの `json()` メソッドと同じ挙動になるように実装しているとのことでした。

実際に、Fetch Standard における `json()` メソッドの仕様を確認してみると、
リクエストボディを JSON としてパースする処理は定義されていますが、
Content-Type を検証する処理は定義されていません。

https://fetch.spec.whatwg.org/#dom-body-json

一方、Hono では、リクエストの検証を行いたい場合のためにバリデーション機能が提供されており、
検証済みのデータを `c.req.valid("json")` で取得することができます。

https://hono.dev/docs/guides/validation

つまり、Hono では **リクエストボディのパースと検証が別の機能として提供されており**、
どのような検証を行うかについては、アプリケーションの開発者に委ねられているわけです。

![c.req.json() ではパース結果を取得します。バリデーションを使う場合は開発者が検証条件を定め、検証を通った値を c.req.valid("json") で取得します。](/images/spa-api-csrf-defense-chain/hono-validation.png =480x)

ここで、CSRF 防御の観点に立ち返ってみましょう。

`c.req.json()` を利用してリクエストボディを取得するだけでは、
ステップ 1 で紹介したような、Content-Type が `text/plain` であるリクエストについても、
リクエストボディが有効な JSON 形式であればパースできてしまいます。

そのため、他の防御機構が存在しない場合には、
JSON API であっても CSRF 攻撃が成立する可能性があります。

Content-Type の検証を CSRF 防御の一環として利用するのであれば、
アプリケーション側で適切に検証を行う必要があるわけです。

## Content-Type の明示的な検証

Content-Type の検証を防御機構として利用するのであれば、
例えば、以下のように明示的に検証を行う必要があります。

```ts
app.post("/api/profile", async (c) => {
  const contentType = c.req.header("Content-Type");
  const mediaType = contentType
    ?.split(";")[0]
    .trim()
    .toLowerCase();

  if (mediaType !== "application/json") {
    return c.text("Unsupported Media Type", 415);
  }

  const body = await c.req.json();

  // プロフィールの更新処理

  return c.json({ success: true });
});
```

これにより、JSON 形式のデータを持つ `text/plain` のリクエストについても、
状態変更処理を行う前に拒否することができます。

![記事の Hono の実装例では、先に Content-Type のメディアタイプを検証します。application/json 以外や未指定なら 415 を返し、一致した場合に c.req.json() で本文をパースします。](/images/spa-api-csrf-defense-chain/json-media-type.png =480x)

適切な CORS ポリシーと組み合わせることで、
ステップ 1 あるいはステップ 3 で攻撃のチェーンを断ち切ることができるわけです。

:::details 補足：Hono のバリデーション機能について

Hono の `validator("json", ...)` では、Content-Type のチェックが行われます。

ただし、Content-Type が条件を満たさない場合には、
空のオブジェクトが検証関数に渡されるという挙動になっています。

https://github.com/honojs/hono/blob/main/src/validator/validator.ts

そのため、必ずしもリクエストが拒否されるとは限らず、
検証関数の実装によって挙動が異なります。

バリデーション機能を利用する場合についても、
どのような条件でリクエストが拒否されるのかを確認することが重要です。

:::

:::details 補足：Hono の CSRF ミドルウェアについて

Hono には、CSRF 防御用の `csrf()` ミドルウェアも存在します。

https://hono.dev/docs/middleware/builtin/csrf

このミドルウェアでは、主に `GET`, `HEAD`, `OPTIONS` 以外のメソッドで、
simple request に用いられる Content-Type を持つリクエストについて、
Origin ヘッダや Sec-Fetch-Site ヘッダの検証を行います。

なお、これらのヘッダの検証は OR 条件で組み合わされています。

例えば、Origin ヘッダで正規 SPA のオリジンのみを許可していても、
Sec-Fetch-Site ヘッダで `same-site` を許可する設定を追加すると、
同一サイト内の攻撃者からのリクエストもミドルウェアを通過し得ることに注意してください。

また、`csrf()` は API が受け付ける Content-Type を `application/json` に限定するものではありません。

:::

# まとめ

今回は、SPA + API 構成における CSRF 攻撃の成立条件を 3 つのステップに分解し、
それぞれの防御機構について解説しました。

重要なのは、単に「CORS を設定しているから大丈夫」「SameSite 属性を指定しているから大丈夫」と考えるのではなく、
攻撃者が取り得るそれぞれの経路について、**どのステップで攻撃のチェーンを断ち切ることができるのか** を考えることです。

それぞれの防御機構の仕組みと限界を理解した上で、
自身のアプリケーションの構成に応じた CSRF 防御を行っていきましょう！

ここまで読んでいただきありがとうございました！
