# 새 패키지 생성하기

카고로 새 [패키지][def-package]를 시작하려면 `cargo new`를 실행해 주세요:

```console
$ cargo new hello_world --bin
```

바이너리 프로그램을 만드는 것이 목표이기 때문에 `--bin`을 포함합니다: 만약 여러분이 라이브러리를 만든다면 `--lib`를 입력해야 할 것입니다. 이 명령어는 `git` 저장소를 기본값으로 생성하기도 합니다. 원치 않는다면, `--vcs none`을 입력해 주세요.

이제 카고가 어떤 것들을 생성해 주었는지 확인해 봅시다:

```console
$ cd hello_world
$ tree .
.
├── Cargo.toml
└── src
    └── main.rs

1 directory, 2 files
```

`Cargo.toml`을 더 자세히 살펴보겠습니다:

```toml
[package]
name = "hello_world"
version = "0.1.0"
edition = "2024"

[dependencies]

```

이 파일은 [***매니페스트***][def-manifest] 파일이라고 불립니다. 매니페스트 파일은 카고가 여러분의 패키지를 컴파일하는 데 필요한 모든 메타데이터를 담고 있습니다. 매니페스트 파일은 [TOML] 포맷으로 작성되어 있기도 합니다. (/tɑməl/ <sup>(타몰/TAH-muhl)</sup>이라고 읽습니다.)

`src/main.rs`에는 다음 내용이 있습니다:

```rust
fn main() {
    println!("Hello, world!");
}
```

카고는 "hello world" 프로그램을 생성해 줍니다. [*바이너리 크레이트*][def-crate]라고도 알려져 있는 파일입니다. 이 파일을 컴파일해 보겠습니다:

```console
$ cargo build
   Compiling hello_world v0.1.0 (file:///path/to/package/hello_world)
```

그다음 이 명령어를 실행해 보겠습니다:

```console
$ ./target/debug/hello_world
Hello, world!
```

`cargo run` 명령어를 사용하여 컴파일하고 실행할 수도 있습니다. 이는 단 한 단계로 진행됩니다. (마지막에 컴파일한 이후로 코드에 변화가 생기지 않았다면 `Compiling`이 표시되지 않을 것입니다.):

```console
$ cargo run
   Compiling hello_world v0.1.0 (file:///path/to/package/hello_world)
     Running `target/debug/hello_world`
Hello, world!
```

이제 새로운 파일을 확인할 수 있을 것입니다. 바로 `Cargo.lock` 파일입니다. 이 파일은 패키지 의존성에 대한 정보를 담고 있습니다. 아직 아무 의존성이 없으므로, 아직은 아주 흥미롭지는 않은 파일입니다.

배포할 준비가 되었다면, `cargo build --release` 명령어를 사용하여 파일들을 최적화 옵션과 함께 컴파일할 수 있습니다:

```console
$ cargo build --release
   Compiling hello_world v0.1.0 (file:///path/to/package/hello_world)
```

`cargo build --release`는 생성되는 바이너리를 `target/debug` 대신 `target/release`에 저장합니다.

디버그 모드로 컴파일하는 것은 개발 시에는 기본 설정입니다. 컴파일러가 최적화 작업을 수행하지 않으므로 컴파일 시간이 더 짧습니다. 하지만 코드는 더 느리게 동작할 것입니다. 릴리즈 모드는 컴파일하는 데에 더 오랜 시간이 소요되지만, 코드는 더 빠르게 동작합니다.

[TOML]: https://toml.io/
[def-crate]:     ../appendix/glossary.md#crate     '"crate" (glossary entry)'
[def-manifest]:  ../appendix/glossary.md#manifest  '"manifest" (glossary entry)'
[def-package]:   ../appendix/glossary.md#package   '"package" (glossary entry)'
