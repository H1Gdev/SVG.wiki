# [Rust](https://www.rust-lang.org/)

- [the book,](https://doc.rust-lang.org/book/)
- [The Rust Reference](https://doc.rust-lang.org/reference/)
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/)
- [GitHub](https://github.com/rust-lang/)
- [Rust Foundation](https://foundation.rust-lang.org/)

## Programming Language

### [Comments](https://doc.rust-lang.org/book/ch03-04-comments.html)

```rust
// コメント文

/* コメント文 */
```

#### Documentation Comments

```rust
//!

///
```
- Markdown使用可

### [Variables](https://doc.rust-lang.org/book/ch03-01-variables-and-mutability.html)

```rust
// 不変変数(Immutable Variable)
// 値100をxに拘束する
let x      = 100;
let x: i32 = 100; // 型注釈あり

// 宣言
let x;
let x: i32; // 型注釈あり
// 初期化
x = 100;
```

```rust
// 可変変数(Mutable Variable)
let mut x      = 100;
let mut x: i32 = 100; // 型注釈あり
```

```rust
// 参照型(Reference)

// 不変参照(Immutable Reference)
let r       = &x;
let r: &i32 = &x; // 型注釈あり

// 可変参照(Mutable Reference)
let r           = &mut x;
let r: &mut i32 = &mut x; // 型注釈あり

// 参照外し(Dereference)
// 明示的な参照外し
let x = (*r).clone();
// 暗黙的な参照外し
let x = r.clone();

// 文字列リテラルへの参照
let s       = "Rust";
let s: &str = "Rust"; // 型注釈あり

// スライス型(Slice Type)
let slice       = &s[..];  // "Rust"
let slice       = &s[1..]; //  "ust"
let slice       = &s[..3]; // "Rus"
let slice: &str = &s[..3]; // 型注釈あり
```

```rust
// 型キャスト
let y = x as u32;
```

- 命名規則: `snake_case`
- 型推論(Type Inference) -> Hindley-Milner型推論
- シャドーイング(Shadowing)
- 格納場所
  - スタック(Stack)
    - 固定長のデータ型
  - ヒープ(Heap)
    - 可変長のデータ型(new()メソッドなど)
    - [Box<T>](https://doc.rust-lang.org/std/boxed/struct.Box.html)

#### Constants

```rust
const X: i32 = 100;
```

- 命名規則: `SNAKE_CASE`
- 定数式のみ代入可能
- 型注釈(Type Annotation)は必須

### [Data Types](https://doc.rust-lang.org/book/ch03-02-data-types.html)

#### Scalar Types

| データ型         | 符号     | ビット長           | データ型 | 基準型 |
|------------------|----------|-------------------:|----------|:------:|
| 整数型           | 符号付き |               8bit | i8       |        |
|                  |          |              16bit | i16      |        |
|                  |          |              32bit | i32      | ○     |
|                  |          |              64bit | i64      |        |
|                  |          |             128bit | i128     |        |
|                  |          | アーキテクチャ依存 | isize    |        |
|                  | 符号なし |               8bit | u8       |        |
|                  |          |              16bit | u16      |        |
|                  |          |              32bit | u32      |        |
|                  |          |              64bit | u64      |        |
|                  |          |             128bit | u128     |        |
|                  |          | アーキテクチャ依存 | usize    |        |
| 浮動小数点数型   | 符号付き |              32bit | f32      |        |
|                  |          |              64bit | f64      | ○     |
| 論理型           | -        |               8bit | bool     | ○     |
| 文字型 (Unicode) | -        |              16bit | char     | ○     |

##### Literals

| リテラル     | 表現         | 接頭辞  | 値             |
|--------------|--------------|---------|----------------|
| 数値         | 整数(10進数) | なし    | `100`          |
|              | 整数(16進数) | 0x      | `0x64`         |
|              | 整数(8進数)  | 0o      | `0o144`        |
|              | 整数(2進数)  | 0b      | `0b01100100`   |
|              | 整数(バイト) | b       | `b'd'`         |
|              | 浮動小数点数 | なし    | `100.0`        |
| 論理値       | -            | -       | `true` `false` |
| 文字         | -            | -       | `'d'`          |
| 文字列       | -            | -       | `"Rust"`       |

- 数値リテラル(Number Literal)は`_`を区切り文字として使用可

```rust
// 整数(2進数), 接尾辞あり
let x : u8 = 0b0110_0100_u8;
```

#### Compound Types

| データ型         | 要素の型 | 要素数 | 基準型           |
|------------------|----------|--------|:----------------:|
| 配列型           | 同じ     | 固定   | スカラー型に準拠 |
| タプル型         | 異なる   | 固定   | スカラー型に準拠 |
| 構造体型         | 異なる   | 固定   | -                |
| タプル構造体型   | 異なる   | 固定   | -                |
| ユニット構造体型 | -        | なし   | -                |
| 列挙型           | 異なる   | 固定   | -                |

##### Array Type

```rust
let a           = [1, 2, 3, 4, 5];
let a: [i32; 5] = [1, 2, 3, 4, 5]; // 型注釈あり

let a = [3; 5];
let a = [3, 3, 3, 3, 3];

let x = a[0];
let y = a[1];
let z = a[2];
```

##### Tuple Type

```rust
let t                 = (500, 6.4, 1);
let t: (i32, f64, u8) = (500, 6.4, 1); // 型注釈あり

let (x, y, z) = t;
let x = t.0;
let y = t.1;
let z = t.2;
```

##### [Structs](https://doc.rust-lang.org/book/ch05-00-structs.html)

```rust
// 定義
struct User {
    // フィールド(Fields)
    name: String,
    birth: u32,
    sex: char,
    height: f32,
    active: bool,
}

// 実装
impl User {
    // メソッド
    // `&self`は`self: &Self`のシンタックスシュガー
    fn age(&self, year: u32) -> u32 {
        year - self.birth
    }

    // 関連関数(Associated Functions)
    fn create(name: String, birth: u32, sex: char, height: f32, active: bool) -> Self {
        User { name, birth, sex, height, active }
    }
}
// ※分割が可能
impl User {
    // 実装
}

// インスタンス化
let john = User {
    // 順不同
    active: true,
    birth: 1978,
    height: 168.9,
    name: String::from("John"),
    sex: 'm',
};

// フィールド
let active = !john.active;

// 省略手法
let joe = User {
    // 同名の変数がある場合はフィールド名のみで可
    active,
    name: String::from("Joe"),
    // 上記以外のフィールドは別インスタンスを参照
    ..john
};
```

- 構造体の命名規則: `PascalCase`
- フィールドの命名規則: `snake_case`
- メソッドの命名規則: `snake_case`

###### Tuple Structs

```rust
// 定義
struct Color(i32, i32, i32);

// インスタンス化
let black = Color(0, 0, 0);
```

###### Unit-Like Structs

```rust
// 定義
struct NoFields;
```

##### [Enums](https://doc.rust-lang.org/book/ch06-01-defining-an-enum.html)

```rust
// 定義
enum IpAddrKind {
    // バリアント(Variants)
    V4,
    V6,
}

// 実装
impl IpAddrKind {
    // メソッド
    fn is_v4(&self) -> bool {
        matches!(self, IpAddrKind::V4)
    }
}

// インスタンス化
let ip_addr_kind = IpAddrKind::V4;
```

```rust
// 定義
enum IpAddrKind {
    V4 = 4,
    V6 = 6,
}

let ip_addr_kind = IpAddrKind::V4;
// 列挙型をi32にキャストする
let value = ip_addr_kind as i32;
```

```rust
// 定義
enum Shape {
    // フィールドなし
    None,
    // フィールドあり・フィールド名あり
    Line {x1: i32, y1: i32, x2: i32, y2: i32},
    Circle {x: i32, y: i32, r: i32},
    // フィールドあり・フィールド名なし
    Rect(i32, i32, i32, i32),
    Text(String),
}

// インスタンス化
let none = Shape::None;
// フィールドあり・フィールド名あり
let line = Shape::Line {x1: 100, y1: 200, x2: 300, y2: 400};
let circle = Shape::Circle {x: 100, y: 200, r: 50};
// フィールドあり・フィールド名なし
let rect = Shape::Rect(100, 200, 300, 400);
let text = Shape::Text(String::from("Hello."));
```

- 列挙型の命名規則: `PascalCase`
- バリアントの命名規則: `PascalCase`

##### [Traits](https://doc.rust-lang.org/book/ch10-02-traits.html)

```rust
// 定義
trait Summary {
    // メソッド
    fn summarize(&self) -> String;

    fn title(&self) -> String {
        // 既定の実装
        String.from("Title");
    }
}

// 実装(User構造体に)
impl Summary for User {
    fn summarize(&self) -> String {
        format!("{} ({}) {}, {}, {}", self.name, self.sex, self.birth, self.height, self.active)
    }
}
```

```rust
// 関数
fn func(summary: impl Summary) -> impl Summary {
    summary.summarize();
    summary
}
```

- トレイトの命名規則: `PascalCase`
- 実装でメソッドをオーバーライドした場合、そのメソッドから既定の実装の呼び出しは不可

##### [Generic Data Types](https://doc.rust-lang.org/book/ch10-01-syntax.html)

- 型パラメーター(Type Parameter)

```rust
// 構造体
struct Point<T> {
    x: T,
    y: T,
}
// 実装
impl<T> Point<T> {
    fn new(x: T, y: T) -> Self {
        Point {x, y}
    }
}

let p = Point { x: 1, y: 1 };
let p: Point<i32> = Point { x: 1, y: 1 }; // 型注釈あり
let p: Point<_> = Point { x: 1, y: 1 }; // 型注釈あり(型パラメーターは型推論)
// `_`は型プレースホルダー(Type Placeholder)

// 列挙型
enum Result<T, E> {
    Ok(T),
    Err(E),
}

// トレイト
trait Creator<T> {
    fn new(x: T, y: T) -> Self;
}

// 関数
// トレイト境界(Trait Bound)
fn func<T>(x: T, y: T) -> T where
    T: std::cmp::PartialEq + std::ops::Add<Output = T> + std::ops::Sub<Output = T> {
    if x == y {       // std::cmp::PartialEq
        return x - y; // std::ops::Sub
    }
    x + y             // std::ops::Add
}
// 等価
fn func<T: std::cmp::PartialEq + std::ops::Add<Output = T> + std::ops::Sub<Output = T>>(x: T, y: T) -> T {
    if x == y {       // std::cmp::PartialEq
        return x - y; // std::ops::Sub
    }
    x + y             // std::ops::Add
}
```

##### [Lifetimes](https://doc.rust-lang.org/book/ch10-03-lifetime-syntax.html)


### Statements and Expressions

式指向言語(Expression-based Language)

- 式(Expressions)
  - 値を持つ(値を返す)
  - `;`は不要
- 文(Statements)
  - 値を持たない(値を返さない)
  - `;`で終わる

### [Operators](https://doc.rust-lang.org/book/appendix-02-operators.html#operators)

- `++`(インクリメント演算子)と`--`(デクリメント演算子)はない

### [Control Flow](https://doc.rust-lang.org/book/ch03-05-control-flow.html)

- `{}`(ブロック)は省略不可
- 条件式の結果は必ずは`bool`

#### if Expressions

```rust
if x % 4 == 0 {
    // 処理
} else if x % 2 == 0 {
    // 処理
} else {
    // 処理
}
```

#### match Expressions

```rust
match x {
    // 単一
    100 => /* 処理 */,
    // 複数
    200 | 300 | 400 => /* 処理 */,
    // 範囲指定
    0..=99 | 101..=199 => /* 処理 */,
    _ => {
        // 処理1
        // 処理2
    },
}
```
- 処理が単一の場合は、`{}`(ブロック)を省略可
- 全ての条件を網羅しなければならない

#### while Expressions

```rust
while x <= 200 {
    // 処理
}
```
- `Unit`が返る

#### for Expressions

```rust
let scores = [90, 80, 85, 70, 95]; // コレクション
for score in scores.iter() {
    // 処理
}
```
- `Unit`が返る

#### loop Expressions

```rust
loop {
    // 処理
}
```

#### break Expressions

```rust
// while, forの場合は値を返すことが不可
break;
// loopの場合は値を返すことが可
break 100;
```

#### continue Expressions

```rust
continue;
```

### [Functions](https://doc.rust-lang.org/book/ch03-03-how-functions-work.html)

```rust
// エントリーポイント
fn main() {
    // 引数なし
    // 戻り値なし

    // コマンドライン引数
    // args[0]: コマンド名
    // args[1]: 第一引数
    let args: Vec<String> = std::env::args().collect();
}
```

```rust
// 戻り値なし
fn func() {
    // 処理
}
// 等価
fn func() -> () {
    // 処理
}
```
- 空のタプル`()`のことを`Unit`と呼ぶ(データ型と値の両方を表す)
- 戻り値を省略した場合は、暗黙的に`Unit`が返る

```rust
fn func(x: i32, y: i32) -> i32 {
    if x == y {
        return x - y;
    }
    // 式の結果を返す
    x + y
}
```

- 高階関数(Higher-Order Functions)を定義可能
- 命名規則: `snake_case`

#### [Closures](https://doc.rust-lang.org/book/ch13-01-closures.html)

匿名関数(Anonymous Functions)のこと

```rust
// v1. 関数
fn  add_one_v1   (x: u32) -> u32 { x + 1 }
// v2. クロージャー
let add_one_v2 = |x: u32| -> u32 { x + 1 };
// v3. 型注釈を省略
let add_one_v3 = |x|             { x + 1 };
// v4. 単一式なので中括弧を省略
let add_one_v4 = |x|               x + 1  ;
```

- 変数のキャプチャー機能あり
- クロージャー(または関数)の処理から暗黙的に実装されるトレイト
  1. [FnOnce](https://doc.rust-lang.org/std/ops/trait.FnOnce.html)
     - 少なくとも1回呼び出すことが可能
     - すべてのクロージャーに実装される
  2. [FnMut](https://doc.rust-lang.org/std/ops/trait.FnMut.html)
     - 複数回呼び出すことが可能
     - キャプチャーされた値を変更する可能性がある
  3. [Fn](https://doc.rust-lang.org/std/ops/trait.Fn.html)
     - 複数回呼び出すことが可能
     - 冪等性がある


### [Macros](https://doc.rust-lang.org/book/ch19-06-macros.html)

マクロは`コンパイル時`にコードに展開される。

- マクロ(Macros)
  - 宣言型(Declarative Macros)
  - 手続型(Procedural Macros)
    - カスタム派生(Custom Derive Macros)
    - 属性(Attribute-Like Macros)
    - 関数(Function-Like Macros)

```rust
// 宣言型
#[macro_export]
macro_rules! <NAME> {
    ( <PATTERN_0> ) => { /* コードを生成 */ };
    ( <PATTERN_1> ) => { /* コードを生成 */ };
}
```

- [Pattern Syntax](https://doc.rust-lang.org/reference/macros-by-example.html)

```rust
// 手続型
use proc_macro::TokenStream;
use quote::quote;
use syn;

// カスタム派生
#[proc_macro_derive(<TRAIT_NAME>)]
pub fn <NAME>_derive(input: TokenStream) -> TokenStream {
    // コードを生成
}
// 使用(構造体または列挙型)
#[derive(<TRAIT_NAME>)]
struct User;

// 属性
#[proc_macro_attribute]
pub fn <NAME>(attr: TokenStream, item: TokenStream) -> TokenStream {
    // コードを生成
}
// 使用
#[<NAME>(<A>, <T>, <T>, <R>)]
fn func() {
}

// 関数
#[proc_macro]
pub fn <NAME>(input: TokenStream) -> TokenStream {
    // コードを生成
}
// 使用
<NAME>!();
```

- `Rustソースコード` -> [syn](https://crates.io/crates/syn)     -> `Synデータ構造`
- `Synデータ構造`    -> [quote](https://crates.io/crates/quote) -> `Rustソースコード`

[The Little Book of Rust Macros](https://veykril.github.io/tlborm/)

### [Understanding Ownership](https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html)

- 所有権(Ownership)
  - ルール
    - ある値(データ)の所有者(変数)は常に1つ
    - スコープ外になる時に値は破棄される
  - 移動(Move)
  - 複製(Copy, Clone)
  - 借用(Borrowing)
    - 参照(References)
      - 不変参照(Immutable References)は同時に複数持てる
      - 可変参照(Mutable References)は同時に1つしか持てない
    - スライス(Slices)

```rust
let s = String::from("Rust");

// 移動
let s1 = s;
// 複製
let s1 = s.clone();
// 借用
let s1 = &s;
```

### [Error Handling](https://doc.rust-lang.org/book/ch09-00-error-handling.html)

- 例外(Exception)はない

#### Unrecoverable Errors

```rust
panic!("crash and burn")
```

#### Recoverable Errors

`std::result::Result<T, E>`型

- `unwrap()`メソッド
  - `Ok`  -> T型のインスタンスを返す
  - `Err` -> `panic!()`を呼び出す
- `expect()`メソッド
  - `Ok`  -> T型のインスタンスを返す
  - `Err` -> 指定したメッセージを出力して`panic!()`を呼び出す

エラー処理を委譲する場合は、`std::result::Result<T, E>`型を戻り値にする。

```rust
use std::fs::File;

// `std::io::Result<T>`型 -> `std::result::Result<T, std::io::Error>`型

// ?演算子
fn open_file(filename: &String) -> std::io::Result<File>
{
    // `Err`の場合は戻り値のエラーの型に変換して戻る
    let mut file = File::open(filename)?;
    Ok(file)
}
// 等価
fn open_file(filename: &String) -> std::io::Result<File>
{
    match File::open(filename) {
        Ok(mut file) => Ok(file),
        Err(e) => Err(e),
    }
}
```

### [Modules](https://doc.rust-lang.org/book/ch07-00-managing-growing-projects-with-packages-crates-and-modules.html)

```
// モジュールツリー
- crate
  - module_a
    - module_a_a
      - module_a_a_a
      - func_a
      - func_b
      - StructA
  - module_b
    - module_b_a
      - module_b_a_a
      - func_a
      - func_b
      - StructA
```

```rust
// src/<MODULES>.rs
// 定義
mod module_a {
    mod module_a_a {
        mod module_a_a_a {
        }
        fn func_a() {}
        fn func_b() {}
        struct StructA {
            field_a: String,
            field_b: String,
        }
    }
}
pub mod module_b {
    pub mod module_b_a {
        pub mod module_b_a_a {
        }
        pub fn func_a() {}
        pub fn func_b() {}
        pub struct StructA {
            pub field_a: String,
            pub field_b: String,
        }
    }
}
```

---
モジュールを個々のファイルに分ける場合:

```
// ファイルツリー
- src
  - <MODULES>.rs
  - module_a.rs
  - module_a
    - module_a_a.rs
    - module_a_a
      - module_a_a_a.rs
  - module_b.rs
  - module_b
    - module_b_a.rs
    - module_b_a
      - module_b_a_a.rs
```

```rust
// src/<MODULES>.rs
mod module_a;
pub mod module_b;
```

```rust
// src/module_a.rs
mod module_a_a;
```

```rust
// src/module_a/module_a_a.rs
mod module_a_a_a;
fn func_a() {}
fn func_b() {}
struct StructA {
    field_a: String,
    field_b: String,
}
```

```rust
// src/module_a/module_a_a/module_a_a_a.rs
```

```rust
// src/module_b.rs
pub mod module_b_a;
```

```rust
// src/module_b/module_b_a.rs
pub mod module_b_a_a;
pub fn func_a() {}
pub fn func_b() {}
pub struct StructA {
    pub field_a: String,
    pub field_b: String,
}
```

```rust
// src/module_b/module_b_a/module_b_a_a.rs
```

- 命名規則: `snake_case`

- パス(Path)
  - 絶対パス(Absolute Path): ルート(crate)からのパス
  - 相対パス(Aelative Path): 現在の要素からのパス
  - `crate`: ルート
  - `self`: 同一階層
  - `super`: 親階層
  - `::`: 区切り文字
- アクセス制御
  - デフォルトの可視範囲
    - 自身と同一階層のモジュールと要素(Siblings)
    - 自身の上位階層のモジュールと要素(Parent)
  - デフォルトのアクセス修飾子
    - ルート: 可視(public)
    - モジュール: 不可視(private)

```rust
use std::string::String;
String::from("Rust");
// 等価
std::string::String::from("Rust");
```

```rust
// モジュールまで
use std::io;
// 複数
use std::io::{Error, ErrorKind};
// すべて
use std::io::prelude::*;
```
- [std::prelude](https://doc.rust-lang.org/std/prelude/)
  - すべてのRustプログラムにデフォルトで組み込まれているスコープ(例: std::string::String, std::result::Result)

### [Common Collections](https://doc.rust-lang.org/book/ch08-00-common-collections.html)

- Sequences
  - [Vec](https://doc.rust-lang.org/std/vec/struct.Vec.html)
  - [VecDeque](https://doc.rust-lang.org/std/collections/struct.VecDeque.html)
  - [LinkedList](https://doc.rust-lang.org/std/collections/struct.LinkedList.html)
  - [String](https://doc.rust-lang.org/std/string/struct.String.html)
    - UTF-8
    - Vec<u8>
- Maps
  - [HashMap](https://doc.rust-lang.org/std/collections/hash_map/struct.HashMap.html)
    - Hashトレイト
    - Eqトレイト
  - [BTreeMap](https://doc.rust-lang.org/std/collections/struct.BTreeMap.html)
- Sets
  - [HashSet](https://doc.rust-lang.org/std/collections/hash_set/struct.HashSet.html)
  - [BTreeSet](https://doc.rust-lang.org/std/collections/struct.BTreeSet.html)
- Misc
  - [BinaryHeap](https://doc.rust-lang.org/std/collections/struct.BinaryHeap.html)

### [Formatter](https://doc.rust-lang.org/std/fmt/)

- [Display](https://doc.rust-lang.org/std/fmt/trait.Display.html)
  - `{}`
- [Debug](https://doc.rust-lang.org/std/fmt/trait.Debug.html)
  - `{:?}`
  - `{:#?}`

```rust
// データ型を出力する
fn print_type_of<T>(_: &T) {
    println!("{}", std::any::type_name::<T>())
}
print_type_of(&x);
```

## Build System

- [Rustup](#rustup) ツールチェーン
- [Rustc](#rustc)   コンパイラー
- [Cargo](#cargo)   パッケージマネージャー

### [Rustup](https://github.com/rust-lang/rustup)

- [The rustup book](https://rust-lang.github.io/rustup/)

```shell
rustup <SUBCOMMAND>
```

| SUBCOMMAND     | 機能             |
|----------------|------------------|
| update         | 更新             |
| self uninstall | アンインストール |

- Linuxでは`gcc`も必要

### Rustc

- [The rustc book](https://doc.rust-lang.org/rustc/)
- [Guide to Rustc Development](https://rustc-dev-guide.rust-lang.org/)

#### Borrow Checker

### [Cargo](https://github.com/rust-lang/cargo)

- [The Cargo Book](https://doc.rust-lang.org/cargo/)
- [TOML(Tom’s Obvious, Minimal Language)](https://toml.io/)
- [Crates.io](https://crates.io/)

```shell
cargo <SUBCOMMAND>
```

| SUBCOMMAND      | 機能                 |
|-----------------|----------------------|
| new             | パッケージを新規作成 |
| new --lib       |                      |
| ckeck           |                      |
| build           |                      |
| build --release |                      |
| update          | クレートを更新       |
| run             |                      |
| run --release   |                      |
| test            | テストを実行         |
| bench           |                      |
| doc --open      |                      |
| publish         |                      |

#### Cargo Project

```
- <PROJECT>
  - Cargo.toml
    - [package]
      - name            // パッケージ名
    - [dependencies]
      - <PACKAGE_NAME>
  - Cargo.lock          // buildで固定したクレートのバージョン
  - src
    - main.rs           // Crate Root File(Binary)
    - lib.rs            // Crate Root File(Library)
    - <MODULES>
      - *.rs            // Crate Files
  - target
    - debug
    - release
  - tests               // Integration Tests
    - *.rs              // Test Crate Files
```

```
- <WORKSPACE>
  - Cargo.toml
    - [workspace]
      - members
  - Cargo.lock          // 個々のプロジェクトには作成されない
  - <PROJECT>
    - Cargo.toml
  - <PROJECT>
    - Cargo.toml
  - target              // 個々のプロジェクトには作成されない
    - debug
    - release
```

- パッケージ(Package): ひとつ以上のクレート群のこと
- パッケージ名の命名規則: `kebab-case`
- ソースファイルの命名規則: `snake_case`

#### [Tests](https://doc.rust-lang.org/book/ch11-00-testing.html)

- テスト機構
  - 単体テスト(Unit Tests)
  - 統合テスト(Integration Tests)
  - ベンチマークテスト(Benchmark Tests) ※Nightlyでのみ使用可能
  - ドキュメントテスト(Documentation Tests)

```shell
# スレッド数を指定して実行
cargo test -- --test-threads=1

# 標準出力を表示(省略時は失敗時のみ表示される)
cargo test -- --show-output

# `ignore`テストのみを実行
cargo test -- --ignored
# `ignore`テストを含めて実行
cargo test -- --include-ignored

# 名前を指定して単体テストを実行
cargo test <UNIT_TESTS_NAME>

# パッケージ名を指定して単体テストを実行
cargo test -p <PACKAGE_NAME>

# 名前を指定して統合テストを実行
cargo test --test <INTEGRATION_TEST_NAME>
```

##### Unit Tests

```rust
#[cfg(test)] // `cargo test`でのみビルド
mod tests {
    use super::*;

    #[test]
    fn ut_works() {
        // Assertion形式
        assert!(1 != 2);
        assert_eq!(2 + 2, 4, "two plus two does not equal four");
        assert_ne!(2 + 2, 5);
    }

    #[test]
    fn ut_works() -> Result<(), String> {
        // Result形式
        if 2 + 2 == 4 {
            Ok(())
        } else {
            Err(String::from("two plus two does not equal four"))
        }
    }

    #[test]
    #[should_panic] // panicが起こることをテストする
    fn ut_works() {
    }

    #[test]
    #[ignore] // 通常のテストでは実行しないテスト
    fn ut_works() {
    }
}
```

##### Integration Tests

`tests`ディレクトリにテストを作成する

```rust
#[test]
fn it_works() {
}
```

※バイナリクレート(Binary Crate)での使用は不可

##### Documentation Tests

https://doc.rust-lang.org/book/ch14-02-publishing-to-crates-io.html#making-useful-documentation-comments
(TODO)








- Rustの並列処理
  - moveキーワード


type 型エイリアス

複合型は、それぞれの要素の型に依存(Copyトレイトを実装していればOKってことかな)


staticライフタイム指定子

Copyトレイト
→ =代入演算子でバイト列を複製
cloneトレイト

RUST_BACKTRACE 環境変数




アノテーション(Annotation)
属性(attribute)



[rustfmt](https://github.com/rust-lang/rustfmt)



[LLVM](https://llvm.org/)

(コンパイル時)
Rustソースコード
↓
LLVM中間コード
↓
実行可能バイナリ

高い安全性を保ちながら、並列性を担保し、細かなリソース操作も可能にしたプログラミング言語

cargoから取得するのはソースファイルっぽい


コンパイル時
ボローチェッカー(Borrow Checker)
https://doc.rust-lang.org/book/ch10-03-lifetime-syntax.html
静的解析
- リソースの所有者
- リソースの生存期間(ライフタイム)

 type checking
borrow checking


並列処理
メモリ安全性
スレッドセーフ

ダングリングポインタ
メモリリーク


Unsafe Rust
https://doc.rust-lang.org/book/ch19-01-unsafe-rust.html
 - Union



$HOME/.rustup
$HOME/.cargo
$HOME/.cargo/bin
$HOME/.cargo/env
$HOME/.cargo/registry
