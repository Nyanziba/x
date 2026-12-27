# lowir

Emela 構文のカーネルソースまたは SSA IR から、C コンパイラ・外部アセンブラ・外部リンカを使わずに AArch64 機械語（Mach-O `.o` / 署名付き単独 `MH_EXECUTE` / アセンブリテキスト）を直接出力する純 Emela コンパイラライブラリ．

すべての公開関数は純粋（`uses {}`）で、`js`・`wasm`・`native` の全ターゲットで同一の結果を返します．

```emela
import Lowir

fn build_object(src: String) -> Bytes fails Lowir.LowirError {
  Lowir.compile_to_macho_object(src)
}
```

## 主な公開関数（`Lowir`）

| 関数 | 返すもの |
|---|---|
| `compile_to_asm(src)` | Emela ソースから生成した AArch64 アセンブリ文字列 |
| `compile_to_macho_object(src)` | AArch64 Mach-O 再配置可能オブジェクト（`.o`）の `Bytes` |
| `compile_to_standalone_exec(src, entry)` | 埋め込み SHA-256 署名（`LC_CODE_SIGNATURE`）付き単独 Darwin arm64 `MH_EXECUTE` の `Bytes` |
| `parse_source(src)` | Emela ソースを `Ir.Module` へ降格 |
| `verify_and_optimize(mod, optimize)` | SSA 検証・定数畳み込み・DCE・制御簡約 |
| `compile_module_to_asm(mod, opts)` | `Ir.Module` からアセンブリ出力 |
| `compile_module_to_macho_object(mod, opts)` | `Ir.Module` から Mach-O `.o` 出力 |
| `compile_module_to_standalone_exec(mod, entry, opts)` | `Ir.Module` から署名付き `MH_EXECUTE` 出力 |

## 内部モジュール

- `Ir` / `Verify` / `Opt`: ブロック引数付き SSA IR・検証器・最適化パス
- `Regalloc`: コアレッシング付き 2 バンク（汎用 + 24 本 NEON SIMD）線形走査レジスタ割付器
- `Arm64` / `Lower` / `Peephole`: AArch64 仮想命令・命令選択（NEON `2D` / `4S`・`LD3`/`ST3`・`LD4`/`ST4`・`PRFM`）・ピープホール最適化
- `Encode`: AArch64 32bit 機械語エンコーダ
- `Macho` / `Sha256`: 64bit Mach-O ライタおよび純 Emela SHA-256 `LC_CODE_SIGNATURE` 署名器
- `Frontend`: Emela 構文フロントエンド
