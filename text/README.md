# text

String の置き換え，切り分け，桁揃えなど，core の `String` にまだない関数と，文字の種類の判定を持つ．

```emela
import Text
import Text.CodePoint

Text.replace("a-b-c", "-", "+")     # "a+b+c"
Text.split_once("key=a=b", "=")     # Some(("key", "a=b"))
Text.strip_suffix("a.emel", ".emel") # Some("a")
Text.lines("a\r\nb\n")              # ["a", "b"]
Text.pad_start("7", 3, "0")         # "007"

# 先頭の数字とその残り
Text.span("12ab", CodePoint.is_ascii_digit) # ("12", "ab")

# パイプでつなぐ
"  a b" |> Text.trim_start() |> Text.replace(" ", "_") # "a_b"
```

core の関数と違い，`s.replace(...)` のようなメソッド呼び出しでは書けない．

## Text

| 関数 | 返すもの |
|---|---|
| `replace(s, old, new) -> String` | `old` をすべて `new` に替えたもの．`old` が空なら `s` のまま |
| `split_once(s, sep) -> Option[(String, String)]` | 最初の `sep` の前と後．なければ `None`．`sep` が空なら `Some(("", s))` |
| `strip_prefix(s, prefix) -> Option[String]` | `prefix` を外した残り．`prefix` で始まらなければ `None` |
| `strip_suffix(s, suffix) -> Option[String]` | `suffix` を外した残り．`suffix` で終わらなければ `None` |
| `span(s, f) -> (String, String)` | 先頭から `f` を満たす code point が続くところまでと，その残り |
| `lines(s) -> List[String]` | 行のリスト．行末は `\n` か `\r\n`．最後の行末の後に空の行は作らない |
| `words(s) -> List[String]` | 空白で区切った語のリスト．空の語は入らない |
| `repeat(s, count) -> String` | `s` を `count` 回並べたもの．`count` が正でなければ空 |
| `pad_start(s, width, fill) -> String` | `width` 文字になるまで前に `fill` を足したもの |
| `pad_end(s, width, fill) -> String` | `width` 文字になるまで後ろに `fill` を足したもの |
| `trim_start(s) -> String`，`trim_end(s) -> String` | 前だけ，後ろだけの空白を除いたもの |

## Text.CodePoint

`String.code_points` が返す Int を調べる．

| 関数 | True になるもの |
|---|---|
| `is_ascii_digit(n)` | `0` から `9` |
| `is_ascii_hex_digit(n)` | `0` から `9`，`a` から `f`，`A` から `F` |
| `is_ascii_lowercase(n)`，`is_ascii_uppercase(n)`，`is_ascii_letter(n)` | 英字の小文字，大文字，その両方 |
| `is_whitespace(n)` | `String.trim` が除く 25 文字 |

## 仕様との関係

- 位置を数で受け取る関数はない．`[target.string]` が「位置を数で受け取る API はない」と決めているので，区切り，接頭辞，文字の種類で切る
- 一致は code point の並びで見て，書記素クラスタの境界は見ない．`String.contains` や `split` と同じ
- `pad_start` と `pad_end` の `width` は `String.length` と同じ書記素クラスタの数．画面での幅ではないので，全角と半角が混ざると列はそろわない
- 見つからないときは Option を返す（`[lib.api-rules]`）
- どの関数も公開されている API だけで書いていて，js，wasm，native で動く

## std に入れる前に決めること

- `span` を繰り返して長い文字列を先頭から読むと，呼ぶたびに残り全体を写すので O(n²) になる．小さなパーサを書くには，読んでいる途中の位置を持つ型が別に要る（emela-lang/emela#1100）
- 文字の種類を Unicode の一般カテゴリまで広げるか（emela-lang/emela#1090）
- 空の `old` を渡した `replace` を「変えない」にするか，文字の間すべてに入れるか
- 全角を 2 と数える，画面での幅の桁揃えを持つか
