# 빌드 성능 최적화하기

카고 설정 옵션과 소스 코드 구성 방식은 사용자의 상황에 따라 중요하지 않을 수도 있는 다른 요소들보다 우선순위를 앞으로 당김으로써 빌드 성능을 향상시킬 수 있습니다.

런타임 성능을 최적화할 때와 마찬가지로, 이러한 변화들을 실제로 중요하게 여기는 워크플로우를 기준으로 성능 검증을 해 주세요. 여기서 제공하는 내용이 일반적인 가이드라인이고 각자의 상황이 다를 수도 있기 때문에, 이러한 접근 방식 중 일부는 실제 사용 사례<sup>(use-case)</sup>에서 빌드 성능을 오히려 저하시킬 수도 있습니다.

고려할 만한 워크플로우의 예시는 다음과 같습니다:
- 개발 중 컴파일러 피드백 확인 (코드 변경 사항 적용 이후 `cargo check` 실행하기)
- 개발 중 테스트 확인 (코드 변경 사항 적용 이후 `cargo test` 실행하기)
- CI 빌드

## 카고와 컴파일러 설정

카고는 디버깅, 런타임 성능, 빌드 성능, 바이너리 크기 등 여러 요소 간의 균형을 맞추도록 설계된 기본 설정을 사용합니다. 이 섹션에서는 빌드 성능을 극대화하기 위해 고안된 이러한 기본 설정을 변경하는 여러 가지 방법을 다룹니다.

기본 설정을 오버라이드<sup>(override)</sup>하는데 사용되는 경로는 다음과 같습니다:
- [`Cargo.toml` 매니페스트](../reference/profiles.md)
  - 프로젝트에 기여하는 모든 개발자가 변경할 수 있음
  - 지원되는 설정 항목이 제한적임 (지원 항목 확장에 대해서는 [#12738](https://github.com/rust-lang/cargo/issues/12738)를 참고해 주세요.)
- [`$WORKSPACE_ROOT/.cargo/config.toml` 설정 파일](../reference/config.md)
  - 프로젝트에 기여하는 모든 개발자가 변경할 수 있음
  - `Cargo.toml`과 다르게, `cargo`를 어느 디렉토리에서 실행했는지에 따라 설정의 적용 여부가 달라짐 ([#2930](https://github.com/rust-lang/cargo/issues/2930)를 참고해 주세요.)
- [`$CARGO_HOME/.cargo/config.toml` 설정 파일](../reference/config.md)
  - 개발자가 자신의 개발 환경에 대한 기본 설정을 제어하는데 사용할 수 있음

### 생성되는 디버그 정보의 양 줄이기

권장 사항: `Cargo.toml`이나 `.cargo/config.toml`에 다음 내용을 추가하세요.

```toml
[profile.dev]
debug = "line-tables-only"

[profile.dev.package."*"]
debug = false
```

이 내용은 다음과 같은 동작을 유발합니다:
- (개발 명령어에 기본값인) [`dev` 프로필](../reference/profiles.md#dev)을 다음으로 변경합니다:
  - 워크스페이스 멤버에 대한 [디버그 정보](../reference/profiles.md#debug)를 유용한 패닉 백트레이스를 얻는 수준으로 제한함
  - 의존성에 대한 디버그 정보를 생성하지 않음

따라오는 장단점<sup>(trade-offs)</sup>:
- ✅ 더 빠른 코드 생성 (`cargo build`)
- ✅ 더 빠른 링크 시간
- ✅ `target` 디렉토리가 더 작은 공간을 사용함
- ❌ 고품질의 디버그 경험을 위해서는 [`--profile debug`](../reference/profiles.md#debug-profile)를 통한 전체 재빌드가 요구됨

### 대안적인 코드 생성<sup>(codegen)</sup> 백엔드 사용하기

권장 사항:

- Cranelift 코드 생성 백엔드의 rustup 컴포넌트 설치
    ```console
    $ rustup component add rustc-codegen-cranelift-preview --toolchain nightly
    ```
- `Cargo.toml` 이나 `.cargo/config.toml`에 추가:
    ```toml
    [profile.dev]
    codegen-backend = "cranelift"
    ```
- 카고를 `-Z codegen-backend` 인자와 함께 실행하거나 [`codegen-backend`](../reference/unstable.md#codegen-backend) 기능을 `.cargo/config.toml`에서 켜 주세요.
  - 현재 이 기능은 불안정한<sup>(unstable)</sup> 기능이므로 이 과정이 요구됩니다.

이 설정은 기본 LLVM 백엔드 대신 [Cranelift 코드 생성 백엔드](https://github.com/rust-lang/rustc_codegen_cranelift)를 기계어를 생성할 때 사용하도록 [`dev` 프로필](../reference/profiles.md#dev)을 변경합니다. Cranelift 백엔드는 LLVM보다 빠르게 코드를 생성하고, 이를 통해 개선된 빌드 성능을 이끌어낼 수 있습니다.

따라오는 장단점:
- ✅ 더 빠른 코드 생성 (`cargo build`)
- ❌ **나이틀리<sup>(nightly)</sup> 버전의 러스트와 [안정적이지 않은 카고 기능][codegen-backend-feature]이 요구됨**
- ❌ 생성된 코드의 런타임 성능 저하
  - `cargo test`의 빌드 부분을 빠르게 하긴 하지만, 실행 부분에 있어서는 빌드 시간이 늘어날 수 있음
- ❌ [특정 타겟](https://github.com/rust-lang/rustc_codegen_cranelift?tab=readme-ov-file#platform-support)만 지원함
- ❌ 모든 러스트 기능을 지원하지 않을 수도 있음 (예: 스택 되감기<sup>(unwinding)</sup>)

[codegen-backend-feature]: ../reference/unstable.md#codegen-backend

### Enable the experimental parallel frontend

Recommendation: Add to your `.cargo/config.toml`:

```toml
[build]
rustflags = "-Zthreads=8"
```

This [`rustflags`][build.rustflags] will enable the [parallel frontend][parallel-frontend-blog] of the Rust compiler, and tell it to use `n` threads. The value of `n` should be chosen according to the number of cores available on your system, although there are diminishing returns. We recommend using at most `8` threads.

Trade-offs:
- ✅ Faster build times (both `cargo check` and `cargo build`)
- ❌ **Requires using nightly Rust and an [unstable Rust feature][parallel-frontend-issue]**

[parallel-frontend-blog]: https://blog.rust-lang.org/2023/11/09/parallel-rustc/
[parallel-frontend-issue]: https://github.com/rust-lang/rust/issues/113349
[build.rustflags]: ../reference/config.md#buildrustflags

### Use an alternative linker

Consider: installing and configuring an alternative linker, like [LLD](https://lld.llvm.org/), [mold](https://github.com/rui314/mold) or [wild](https://github.com/davidlattimore/wild). For example, to configure mold on Linux, you can add to your `.cargo/config.toml`:

```toml
[target.'cfg(target_os = "linux")']
# mold, if you have GCC 12+
rustflags = ["-C", "link-arg=-fuse-ld=mold"]

# mold, otherwise
linker = "clang"
rustflags = ["-C", "link-arg=-fuse-ld=/path/to/mold"]
```

While dependencies may be built in parallel, linking all of your dependencies happens at once at the end of your build, which can make linking dominate your build times, especially for incremental rebuilds. Often, the linker Rust uses is already fairly fast and the gains from switching may not be worth it, but it is not always the case. For example, Linux targets besides `x86_64-unknown-linux-gnu` still use the Linux system linker which is quite slow (see [rust#39915](https://github.com/rust-lang/rust/issues/39915) for more details).

Trade-offs:
- ✅ Faster link times
- ❌ Might not support all use-cases, in particular if you depend on C or C++ dependencies

### Resolve features for the whole workspace

Consider: adding to your project's `.cargo/config.toml`

```toml
[resolver]
feature-unification = "workspace"
```

When invoking `cargo`,
[features get activated][resolver-features] based on which workspace members you have selected.
However, when contributing to an application,
you may need to build and test various packages within the application,
which can cause extraneous rebuilds because different sets of features may be activated for common dependencies.
With [`feature-unification`][feature-unification],
you can reuse more dependency builds by ensuring the same set of dependency features are activated,
independent of which package you are currently building and testing.

Trade-offs:
- ✅ Fewer rebuilds when building different packages in a workspace
- ❌ **Requires using nightly Rust and an [unstable Cargo feature][feature-unification]**
- ❌ A package activating a feature can mask bugs in other packages that should activate it but don't
- ❌ If the feature unification from `--workspace` doesn't work for you, then this won't either

[resolver-features]: ../reference/resolver.md#features
[feature-unification]: ../reference/unstable.md#feature-unification

## Reducing built code

### Removing unused dependencies

The [`cargo::unused_dependencies`](../reference/lints.md#unused_dependencies) will identify most unused dependencies with few false positives.

For everything else, periodically review hidden [`cargo::unused_dependencies`] results:
```console
$ CARGO_LOG=cargo::diagnostics::rules::unused_dependencies=debug cargo check --workspace --all-targets
```
This will show potential unused dependencies for
- registry and git dependencies
- when your [`package.rust-version`] is too old to use `[lints.cargo]`
- when your dependency *might* be used to constrain a version on a transitive dependency (instead use `[target."cfg(false)".dependencies]`)
- when your dependency *might* be used to activate features on a transitive dependency
- your `[dev-dependencies]` as there is not a way yet to ensure all consumers of these are built

When changing code,
it can be easy to miss that a dependency is no longer used and can be removed.

Trade-offs:
- ✅ Faster full build and link times
- ❌ It takes effort to identify unused dependencies from among the false positives

[`cargo::unused_dependencies`]: ../reference/lints.md#unused_dependencies
[`package.rust-version`]: ../reference/rust-version.md

### Removing unused features from dependencies

Recommendation: Periodically review unused features from dependencies for removal using third-party tools like
[cargo-features-manager](https://crates.io/crates/cargo-features-manager),
[cargo-unused-features](https://crates.io/crates/cargo-unused-features).

When changing code,
it can be easy to miss that a dependency's feature is no longer used and can be removed.
This can reduce the number of transitive dependencies being built or
reduce the amount of code within a crate being built.
When removing features, extra caution is needed because features
may also be used for desired behavior or performance changes
which may not always be obvious from compiling or testing.

Trade-offs:
- ✅ Faster full build and link times
- ❌ May incorrectly flag features as unused
