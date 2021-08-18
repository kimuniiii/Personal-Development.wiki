## 概要

UIデザイン手法で「Atomic Design」を採用しているので  
Atomic Designをどう運用していくか？の全体方針を決める

## 大前提

- Atomic Designはあくまで「コンポーネントを分解する時にこういう考え方をするといいよ」というアドバイスに過ぎない
- なので、どういう形で実装されるかは実践するエンジニア・デザイナー次第ってこと
- 例えば実装時にうちのプロダクトではTemplatesは使わなさそうなので4階層でやりますとかもあり
- チームやプロダクトに合わせた構成でやっていくのが1番、というのは共通認識として持つ

## Atomic Designの考え方

![Atomic Design](https://user-images.githubusercontent.com/59758368/119109759-689fe900-ba5c-11eb-822a-8788cde5e3fc.png)

（何の観点で「atoms・molecules・organisms」を分けるか？）

atoms・molecules・organismsを「表示」と「ロジック」という観点でグルーピングする

（用語の定義）

- Presentational Component : 表示に責務を持つコンポーネント
- Container Component : ロジックに責務を持つコンポーネント

## 全体方針

### atoms

1. 特定のプロダクト(Webサイト)についての知識を持たない
2. 基本的な Web UI としての知識(機能)しか持たない
3. map関数なし・useReducerなし・API通信なし
4. スタイルは「動的」にPropsとして渡すようにする
5. スタイルに関する型引数は基本的に「オプショナルなパラメータ」にする（汎用性を上げるため）
6. 関数の仮引数で必ず「デフォルト引数」を設定する（デフォルト引数の値はSPに合わせる）

#### atomsレイヤーのディレクトリ構成

```
// PC・SP共通
atoms / Button
|- index.tsx
|- index.stories.tsx
|- index.test.tsx（追加予定）
```

#### サンプルコード

```tsx
import type { VFC } from 'react';

type Props = {
  buttonText: string
  /**
   * スタイルに関するパラメータはオプショナル（？）にする
   */
  width?: string
  height?: string
  onClick: React.MouseEventHandler<HTMLButtonElement>
}

export const Button: VFC<Props> = ({ buttonText, width = '100px', height = '100px' }) => {
  return <StButton width={width} height={height} onClick={onClick}>{buttonText}</StButton>
}

const StButton = styled.button<Pick<Props, 'width' | 'height'>>`
  width: ${({ width }) => width};
  height: ${({ height }) => height};
`
```

### molecules

1. 特定のプロダクト (Webサイト) についての知識を持たない
2. なので、画面内のどこでどのように使用されるかという「画面内レイアウト」には責任を持たない
3. いくつかのコンポーネントを組み合わせて構成されるような Web UI の知識 (機能) を持つ
4. map関数あり・useReducerなし・API通信なし
5. 「スタイル」は固定しない（`<Some width={'100px'} />` ではなく `<Some width={width} />` にする）
6. 型引数は基本的に「オプショナルなパラメータ」にしないようにする（たとえば、onClickとか）

```tsx
import type { VFC } from 'react';

import { Button } from 'src/components/atoms/Button'

type Props = {
  width: string
  height: string
  onClick: React.MouseEventHandler<HTMLButtonElement>
}

export const MultipleButton: VFC<Props> = ({ width, height, onClick }) => {
  return (
    <div>
      <Button width={width} height={height} onClick={onClick} />
      <Button width={width} height={height} onClick={onClick} />
   </div>
  )
}
```

#### ディレクトリ構成

```bash
// Pc・Sp共通

molecules / RadioButton
  |- index.tsx
  |- index.stories.tsx
  |- index.test.tsx
```

### organisms

1. 特定のプロダクト (Webサイト) についての知識を持つ
2. それ単体で Web サイト内で存在できる
3. map関数あり・useReducerあり・API通信あり
4. コンポーネント単位での「スタイル」と「レイアウト」に責務を持つ

#### ディレクトリ構成

```bash
// Pc・Spで分ける

organsims
|- PlanCard
   |- Pc 
     |- index.tsx
   |- Sp
    |- index.tsx
```

### templates

1. 各デバイスの画面単位での「レイアウト」に責務を持つ
2. pagesからpropsを受け取ってorganismsに流すだけのエージェント的な位置付け

#### ディレクトリ構成

```bash
// Pc・Spで分ける

templates
|- TopPage
   |- Pc
    |- index.tsx
   |- Sp
    |- index.tsx
```

## 参考文献

[Atomic Designを実践して得た学びと失敗](https://tech.connehito.com/entry/learn-and-failure-atomic-design)  
[Atomic Designはなぜ難しいか？どうやって解消するか？](https://zenn.dev/sterashima78/articles/0cf4bb52112c7b#atomic-design-%E3%81%AF%E9%9B%A3%E3%81%97%E3%81%84)