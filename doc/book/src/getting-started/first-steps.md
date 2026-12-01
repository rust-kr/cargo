# 카고 첫발 내딛기

이 섹션에서는 `cargo` CLI 도구에 대해 간략하게 살펴봅니다. 카고가 새로운 [***패키지***][def-package]를 생성하고 패키지 내의 [***크레이트***][def-crate]를 컴파일하고, 컴파일된 프로그램을 실행할 수 있는 부분을 살펴볼 예정입니다.

카고로 새 패키지를 생성하려면, `cargo new` 명령어를 실행해 주세요.

```console
$ cargo new hello_world
```

카고는 바이너리 프로그램을 생성하는 `--bin`을 기본값으로 사용합니다. 라이브러리를 만드려면 `--lib`를 대신 사용할 수 있습니다.

카고가 어떤 파일을 생성하였는지 살펴보도록 합시다.

```console
$ cd hello_world
$ tree .
.
├── Cargo.toml
└── src
    └── main.rs

1 directory, 2 files
```

이 정도가 첫발을 내딛기에 필요한 파일 전체입니다. 우선 `Cargo.toml`을 확인해 보도록 합시다.

```toml
[package]
name = "hello_world"
version = "0.1.0"
edition = "2024"

[dependencies]
```

이 파일은 [***매니페스트<sup>manifest</sup>***][def-manifest] 파일이라고 부르는데, 매니페스트 파일은 카고가 여러분의 패키지를 컴파일하는 데 필요한 모든 메타데이터<sup>(metadata)</sup>를 가지고 있습니다.

`src/main.rs` 파일 안에는 이런 내용이 있습니다:

```rust
fn main() {
    println!("Hello, world!");
}
```

카고가 "hello world" 프로그램을 생성해 준 것입니다. 이 프로그램은 [***바이너리 크레이트<sup>(binary crate)</sup>***][def-crate]로도 알려져 있습니다. 이 파일을 컴파일해 보겠습니다.

```console
$ cargo build
   Compiling hello_world v0.1.0 (file:///path/to/package/hello_world)
```

그리고 아래 명령어를 실행해 주세요.

```console
$ ./target/debug/hello_world
Hello, world!
```

`cargo run` 명령어를 사용하여 컴파일하고 실행하는 것을 한 단계에 수행할 수도 있습니다.

```console
$ cargo run
     Fresh hello_world v0.1.0 (file:///path/to/package/hello_world)
   Running `target/hello_world`
Hello, world!
```

## 더 나아가기

카고를 사용하는 데 있어서 더 자세한 내용을 알아보고 싶다면, [카고 가이드](../guide/index.md)를 참고해 보세요.

[def-crate]:     ../appendix/glossary.md#crate     '"crate" (glossary entry)'
[def-manifest]:  ../appendix/glossary.md#manifest  '"manifest" (glossary entry)'
[def-package]:   ../appendix/glossary.md#package   '"package" (glossary entry)'
