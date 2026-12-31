# tintwork: 設計

asuforce.com のデザインを、複数のサイトで使い回すための CSS 集。tokens、base、フォントを配布している。

## 方針

CSS フレームワークではない。トークン、base、フォント、2 サイト以上で実際に使う部品だけを持つ。ビルドはなく、素の CSS を git タグで配る。見た目は asuforce.com に統一する。asuforce.com の `DESIGN.md` が正で、ここは値を移した写しになる。利用側が独自の値を持つのは、そのサイト固有の意味を持つ色（グラフ色など）だけにする。

## 構成

```text
tintwork/
├── tokens.css        # :root のトークン（色、フォント、幅、イージング）
├── base.css          # reset、body、focus-visible、skip-link、.container
├── fonts.css         # @font-face（フォントファイルは fonts/ を相対参照）
└── fonts/            # 公式配布の woff2 と、各ファミリのライセンス文
```

asuforce.com にだけ残すもの: ゴースト、月面、星、着地の動き、ナビやセクションなどのページ固有部品。
利用側にだけ残すもの: ナビの固定位置・切り替え処理、記事本文のスタイルなど、そのサイトの構造に依存するもの。2 サイト以上で使うことになった時点で `components/` へ移す。

## 配り方

```mermaid
flowchart LR
    F["tintwork<br/>tokens / base / fonts<br/>tag: v0.1.0"]
    F -- "npm git dependency<br/>github:Asuforce/tintwork#v0.1.0" --> V["Vite サイト"]
    F -- "npm git dependency" --> A["Astro サイト"]
    F -- "タグ指定で取得し、サイト側にコミット" --> S["ビルドに npm を使わない静的サイト"]
```

- Vite と Astro のサイトは `import '@asuforce/tintwork/tokens.css'` のように CSS を読み込む（`fonts.css`、`tokens.css`、`base.css` の順）。Astro も Vite ベースなので同じ書き方になる。
- npm を使わないサイトは、タグを指定して CSS とフォントを取得し、サイトのリポジトリにコミットする。ビルド時に外部へ依存しない。
- 更新は tintwork 側でタグを切り、各サイトが任意のタイミングでタグを上げる。全サイトを同時に直す必要はない。

## トークン

asuforce.com の `:root` のうち、サイトを問わず使えるものだけを移す。ゴースト、月面、星、着地の位置など、サイト固有の変数は asuforce.com に残す。

| 役割 | トークン | ダーク | ライト |
|---|---|---|---|
| 背景 | `--bg` | #000000 | #f5f4f0 |
| 面 | `--surface` | #1c1c1c | 同じ |
| 罫線 | `--rule` | rgba(255,255,255,0.2) | rgba(0,0,0,0.2) |
| 本文 | `--text` | #ffffff | #111111 |
| 本文（弱） | `--text-soft` | #c8c8c8 | #444444 |
| 補助文字 | `--muted` | #8a8a8a | #6b6b6b |
| アクセント（塗り） | `--accent` | #c0fe04 | 同じ |
| アクセント上の文字 | `--on-accent` | #000000 | 同じ |
| アクセント（文字） | `--accent-text` | #c0fe04 | #4a6800 |
| フォーカスの輪 | `--focus` | #c0fe04 | #111111 |
| スクロールバー | `--thumb` | #c0fe04 | #111111 |
| 警告（文字／背景、任意） | `--tw-warn-text`、`--tw-warn-bg` | #f5c66c / #302612 | #7a5200 / #fff1d6 |
| 危険・エラー（文字／背景、任意） | `--tw-err-text`、`--tw-err-bg` | #ffacac / #351c20 | #b3261e / #fce8e7 |
| 成功（文字／背景、任意） | `--tw-ok-text`、`--tw-ok-bg` | #6fcf97 / #16291e | #1a6b3c / #e6f3ea |
| フォント | `--font`、`--display`、`--mono` | 下の表 | |
| 文字の役割（任意） | `--tw-type-heading-lg`、`--tw-type-heading-md`、`--tw-type-heading-sm`、`--tw-type-body`、`--tw-type-support`、`--tw-type-label`、`--tw-type-caption` | 1.5rem、1.25rem、1.125rem、1rem、0.875rem、0.8125rem、0.75rem | 同じ |
| 余白（任意） | `--tw-space-4`、`--tw-space-6`、`--tw-space-8`、`--tw-space-10`、`--tw-space-12`、`--tw-space-14`、`--tw-space-16`、`--tw-space-24`、`--tw-space-32`、`--tw-space-48` | 基本 4/8/12/16/24/32/48px、密なUI用半段 6/10/14px | 同じ |
| レイアウト | `--nav-h`、`--gutter` | 56px、clamp(16px, 4vw, 48px) | |
| 動き | `--ease` | cubic-bezier(0.16, 1, 0.3, 1) | |

ライトの切り替えは `:root[data-theme="light"]` で行う。属性を付ける script は各サイトが持つ。

状態色を使う場合は、同じ状態の文字色と背景色を利用側の CSS で指定し、「要確認」などの文言を表示する。各組み合わせは両テーマで通常サイズの文字に対する WCAG AA のコントラスト比（4.5:1 以上）を満たす。読み込みだけでは状態色は適用されない。

余白トークンは 4px 基準の基本 7 段（4/8/12/16/24/32/48px）と、密な UI 向けの半段（6/10/14px）からなる任意利用の値で、両テーマで共通。20px は候補外のままとしている。読み込みだけでは既存の余白は変わらない。

## 文字の役割

共通トークンは、見出し・本文・補足・ラベル・キャプションの大きさを明示して使うための任意利用の値で、両テーマで共通。読み込んだだけで既存の文字サイズは変わらない。24px を超える大きな見出しや主要な数値の階層は利用側で決める。

| トークン | サイズ | 用途 | 推奨 line-height（目安） |
|---|---|---|---|
| `--tw-type-heading-lg` | 1.5rem（24px） | セクション見出し | 1.25〜1.35 |
| `--tw-type-heading-md` | 1.25rem（20px） | 中見出し | 1.25〜1.35 |
| `--tw-type-heading-sm` | 1.125rem（18px） | 小見出し・カード見出し | 1.3〜1.4 |
| `--tw-type-body` | 1rem（16px） | 本文 | 1.5〜1.6 |
| `--tw-type-support` | 0.875rem（14px） | 補足文・メタ情報 | 1.5〜1.6 |
| `--tw-type-label` | 0.8125rem（13px） | UI ラベル・状態文言 | 1.35〜1.45 |
| `--tw-type-caption` | 0.75rem（12px） | 注記・キャプション | 1.35〜1.45 |

- 11px は新設せず `--tw-type-caption`（12px）へ寄せる。
- 15px は新設せず、役割に応じて `--tw-type-body`（16px）または `--tw-type-support`（14px）へ寄せる。
- `line-height` はトークン化せず、上の推奨目安を利用側の CSS で指定する。

人名や更新情報は、操作や状態と誤認しないように文字で表示する。意味のある状態には短い文言を添え、色だけでは区別しない。金額や日付など桁を比較する表示には `font-variant-numeric: tabular-nums` を使い、等幅書体までは強制しない。

## フォント

| 用途 | ファミリ | ライセンス | 配布元 |
|---|---|---|---|
| 見出し（700） | D-DIN | OFL 1.1（予約フォント名 "D-DIN"） | https://github.com/amcchord/datto-d-din |
| 本文（300、400） | Archivo | OFL 1.1 | https://github.com/Omnibus-Type/Archivo |
| 番号と日付（400） | JetBrains Mono | OFL 1.1 | https://github.com/JetBrains/JetBrainsMono |

- 3 ファミリとも公式の woff2 を無加工でリポジトリに入れ、ライセンス文を同じ場所に置く。D-DIN には `FONTLOG.txt` も添える。形式変換、サブセット化、名前変更はしない。
- Archivo は npm の再配布パッケージ（fontsource）ではなく、公式リポジトリの静的な woff2 を使う。可変フォントではなく Light と Regular の 2 本になる。
- D-DIN と Archivo には日本語の字形がない。スタックの末尾に `"Hiragino Kaku Gothic ProN"`、`"Noto Sans JP"` を足してある。
- フォントを単体で販売しない。配布元の名前を宣伝に使わない。

## 公開に向けた方針

- リポジトリは public にする。トークン、CSS、フォント、README、この文書だけを置き、特定サイトの内部構成、サーバーのアドレス、認証情報は入れない。
- 利用側のサイト名や非公開リポジトリの名前は、README とこの文書に書かない。
- CSS 部分は MIT、フォントは各ファミリの OFL に従う。README にこの 2 つの区分を書く。

## 決めること

1. `components/` に最初に入れる部品。ナビのリンク、ボタン、カードのうち、2 サイトで実際に使うものから選ぶ。
2. README に載せる見本ページを置くか。置くなら静的な 1 ページにして、GitHub Pages か Cloudflare で公開する。

## 進め方

1. リポジトリを作り、asuforce.com の `:root`、reset、base を移す。
2. フォントファイルと `OFL.txt` を入れ、`fonts.css` を書く。
3. asuforce.com を最初の利用者にして、見た目が変わらないことを実画面で確かめる。
4. v0.1.0 のタグを切る。
5. 他のサイトは、それぞれの立ち上げや改修のタイミングで取り込む。

## 任意読み込みのナビゲーション

`components/navigation.css` は任意で読み込む。縦型・下部・横型のナビに共通する面、項目、操作状態を提供する。v0.2.0 から外周とリンクの角は直角を既定にし、形状を変える必要がある場合は利用側の CSS で上書きする。固定位置や現在地の線の向きは利用側で決める。

```text
components/navigation.css
├── .tw-nav                  面と余白
├── .tw-nav--clear            透明面、非対応時は不透明
├── .tw-nav--column / --bottom 並び方
└── .tw-nav__link             hover / aria-current / focus
利用側
└── 固定位置、幅、ブレークポイント、スクロール状態、アニメーション
```

ライムは現在地、青はhover、フォーカスは既存の `--focus` に従う。ライトでは文字用の暗いアクセントと青を使う。ページ固有の切り替え処理やゴースト・月は共有しない。
