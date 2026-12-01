# 종속성

[crates.io]에 호스트된 라이브러리를 종속성으로 사용하려면, `Cargo.toml`에 해당 종속성을 추가해 주세요.

[crates.io]: https://crates.io/

## 종속성 추가하기

`Cargo.tml`이 `[dependencies]` 섹션을 아직 가지고 있지 않다면 추가하고, 그다음 원하는 [크레이트][def-crate]의 이름과 버전을 나열해 보세요. 이 예제는 `time` 크레이트를 종속성으로 추가합니다.

```toml
[dependencies]
time = "0.1.12"
```

The version string is a [SemVer] version requirement. The [specifying
dependencies](../reference/specifying-dependencies.md) docs have more information about
the options you have here.

여기서 사용되는 버전 문자열은 [SemVer] 버전 요구 사항입니다. 여기서 사용할 수 있는 옵션에 대해 [의존성 지정하기](../reference/specifying-dependencies.md) 섹션에서 더 자세히 읽어 볼 수 있습니다.

[SemVer]: https://semver.org

`regex` 크레이트도 종속성으로 추가하려는 경우, 목록에 있는 모든 크레이트마다 `[dependencies]`를 추가할 필요가 없습니다. 다음 예제는 `time`과 `regex` 크레이트를 의존성으로 추가한 `Cargo.toml` 파일 전체의 모습입니다.

```toml
[package]
name = "hello_world"
version = "0.1.0"
edition = "2024"

[dependencies]
time = "0.1.12"
regex = "0.1.41"
```

`cargo build`를 재실행하면 카고가 새 종속성과 종속성들이 의존하는 종속성들을 모두 가져올 것입니다. 가져온 종속성들은 컴파일되고, `Cargo.lock`이 업데이트됩니다.

```console
$ cargo build
      Updating crates.io index
   Downloading memchr v0.1.5
   Downloading libc v0.1.10
   Downloading regex-syntax v0.2.1
   Downloading memchr v0.1.5
   Downloading aho-corasick v0.3.0
   Downloading regex v0.1.41
     Compiling memchr v0.1.5
     Compiling libc v0.1.10
     Compiling regex-syntax v0.2.1
     Compiling memchr v0.1.5
     Compiling aho-corasick v0.3.0
     Compiling regex v0.1.41
     Compiling hello_world v0.1.0 (file:///path/to/package/hello_world)
```

`Cargo.lock`에는 이러한 모든 종속성에 대해 어떤 리비전<sup>(revision)</sup>이 적용되었는지에 대한 정확한 정보가 담겨 있습니다.

이제 `regex` 크레이트가 업데이트되면, `cargo update`를 실행하기로 결정하기 전까지 동일한 리비전을 빌드하게 되는 것입니다.

이제 `regex` 라이브러리를 `main.rs`에서 사용할 수 있게 됐습니다.

```rust,ignore
use regex::Regex;

fn main() {
    let re = Regex::new(r"^\d{4}-\d{2}-\d{2}$").unwrap();
    println!("Did our date match? {}", re.is_match("2014-01-01"));
}
```

실행하면 다음이 출력될 것입니다.

```console
$ cargo run
   Running `target/hello_world`
Did our date match? true
```

[def-crate]:             ../appendix/glossary.md#crate             '"crate" (glossary entry)'
[def-package]:           ../appendix/glossary.md#package           '"package" (glossary entry)'
[def-package-registry]:  ../appendix/glossary.md#package-registry  '"package-registry" (glossary entry)'
