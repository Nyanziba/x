# text

String の置き換え，切り分け，桁揃えなど，core の `String` にまだない関数と，文字の種類の判定，小さなパーサを書くための `Cursor` を持つ．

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

## Text.Cursor

文字列と，その中の今いる場所を持つ値．文字列を先頭から少しずつ読む．読むと，先へ進んだ新しい Cursor が返る．元の Cursor は動かないので，別の読み方を試すときは元の Cursor をもう一度使う．

型を読む方法は trait `Parse` の impl に書く．どの impl を使うかは，結果の型で決まる．

```emela
import Text.Cursor.{Cursor, Parse, SyntaxError}

type Version(major: Int, minor: Int)
  derive Show

impl Version: Parse {
  fn parse(input) {
    (major, c) = Parse.parse(input)
    (minor, c) = Parse.parse(c.expect("."))
    (Version(major:, minor:), c)
  }
}

fn version(s: String) -> Version fails SyntaxError {
  Cursor.parse_all(s)
}

version("1.20") # Version(major: 1, minor: 20)
version("1.x")  # SyntaxError(message: "expected an integer", line: 1, column: 3)
```

`version("1.20")` は次の順に読む．`|` が Cursor の場所．

| 読むもの | 前 | 後 | 得た値 |
|---|---|---|---|
| Int | `\|1.20` | `1\|.20` | `1` |
| `"."` | `1\|.20` | `1.\|20` | |
| Int | `1.\|20` | `1.20\|` | `20` |
| 終わり | `1.20\|` | | |

| 関数 | 返すもの |
|---|---|
| `from_string(s) -> Cursor` | `s` の先頭の Cursor |
| `parse_all[A: Parse](s) -> A fails SyntaxError` | `s` 全体を読んだ値．後に何か残れば失敗 |
| `peek(c) -> Option[Int]`，`next(c) -> Option[(Int, Cursor)]` | 次の code point．終わりなら `None` |
| `eat(c, literal) -> Option[Cursor]` | `literal` の後の Cursor．違えば `None` |
| `expect(c, literal) -> Cursor fails SyntaxError` | `literal` の後の Cursor．違えば失敗 |
| `take_while(c, f) -> (String, Cursor)`，`skip_while(c, f) -> Cursor` | `f` を満たす code point が続くところまで進む |
| `many(c, item) -> (List[A], Cursor)` | `item` が `None` を返すまで繰り返す |
| `separated(c, separator, item) -> (List[A], Cursor)` | `separator` で区切った 1 個以上の値 |
| `text_until(c, end) -> String`，`rest(c) -> String` | `c` から `end` まで，または最後までの文字列 |
| `is_at_end(c) -> Bool`，`expect_end(c) -> () fails SyntaxError` | 終わりにいるか |
| `syntax_error(c, message) -> SyntaxError` | `c` の行と列を持つエラー．`fail c.syntax_error("expected a name")` と書く |

- 「ここにはない」は Option，「書き方が間違っている」は `fails SyntaxError` で返す．Option なら次の候補を試し，失敗ならそこで全体が止まる
- `Int`，`Float`，`Bool` に `Parse` の impl がある．どれも読めるところまで読み，後に何が続くかは見ない．`12ab` から Int を読むと 12 と `ab` になる
- `List` の impl はない．区切りが形式ごとに違うので，`separated` に書く
- 空白は自動で飛ばさない．`c.skip_while(CodePoint.is_whitespace)` と書く
- 入れ子の括弧のように，自分を呼び直して読む形式は，入れ子の深さだけスタックを使う

速さは入力の長さに比例する．5 桁の数をカンマで区切った文字列では，10 万個が native で 24 ミリ秒，40 万個が 99 ミリ秒だった（Apple Silicon，1 回の測定）．`Text.span` を繰り返すと，呼ぶたびに残りを写すので，1 万個で 2 秒以上かかる．

### 参考にした実装

- Rust の [syn](https://docs.rs/syn/latest/syn/parse/trait.Parse.html)：結果の型で読み方を選ぶ trait `Parse`
- Elm の [elm/parser](https://github.com/elm/parser)：場所だけを進め，文字列は最後にまとめて切り出す
- Haskell の [megaparsec](https://github.com/mrkkrp/megaparsec)：行と列は，読み進めながら数えず，エラーを作るときに求める

Rust の winnow や nom，megaparsec には，入力の種類（文字列，バイト列，字句の列）をまとめる trait もある．Emela の trait には関連型がなく同じ形では書けないので，入力は String だけにした．

## 仕様との関係

- 位置を数で受け取る関数はない．`[target.string]` が「位置を数で受け取る API はない」と決めているので，区切り，接頭辞，文字の種類で切る
- 一致は code point の並びで見て，書記素クラスタの境界は見ない．`String.contains` や `split` と同じ
- `pad_start` と `pad_end` の `width` は `String.length` と同じ書記素クラスタの数．画面での幅ではないので，全角と半角が混ざると列はそろわない
- 見つからないときは Option を返す（`[lib.api-rules]`）
- どの関数も公開されている API だけで書いていて，js，wasm，native で動く

## std に入れる前に決めること

- `Cursor` と `Parse` を std に入れるか．std の JSON，Duration，Instant のパーサは，それぞれ code point のリストを自分で読み進めている（emela-lang/emela#1100）
- 文字の種類を Unicode の一般カテゴリまで広げるか（emela-lang/emela#1090）
- 空の `old` を渡した `replace` を「変えない」にするか，文字の間すべてに入れるか
- 全角を 2 と数える，画面での幅の桁揃えを持つか
