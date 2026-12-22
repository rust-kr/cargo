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

### 실험적 병렬 프론트엔드 활성화하기

권장 사항: `.cargo/config.toml`에 다음 내용을 추가해 주세요:

```toml
[build]
rustflags = "-Zthreads=8"
```

이 [`rustflags`][build.rustflags] 필드는 러스트 컴파일러의 [병렬 프론트엔드<sup>(parallel frontend)</sup>][parallel-frontend-blog]를 활성화하고, 러스트 컴파일러가 `n`개의 스레드를 사용하도록 만듭니다. 스레드 수가 증가할수록 성능 향상 폭은 줄어들지만, 기본적으로 `n`의 값은 시스템에서 가용 가능한 코어의 수에 따라 결정됩니다. 최대 `8`개의 스레드를 사용하는 것을 권장합니다.

따라오는 장단점:
- ✅ 더 짧은 빌드 시간 (both `cargo check` and `cargo build`)
- ❌ **나이틀리 버전의 러스트와 [안정적이지 않은 카고 기능][codegen-backend-feature]이 요구됨**

[parallel-frontend-blog]: https://blog.rust-lang.org/2023/11/09/parallel-rustc/
[parallel-frontend-issue]: https://github.com/rust-lang/rust/issues/113349
[build.rustflags]: ../reference/config.md#buildrustflags

### 대안적인 링커 사용하기

고려해 볼 만한 사항: 대안적인 링커<sup>(linker)</sup>를 설치하고 설정하기. 대안적인 링커의 예시로는 [LLD](https://lld.llvm.org/), [mold](https://github.com/rui314/mold), [wild](https://github.com/davidlattimore/wild) 등이 있음. 예를 들어 mold를 리눅스 환경에 설치한다면, `.cargo/config.toml`에 다음을 추가할 수도 있습니다:

```toml
[target.'cfg(target_os = "linux")']
# GCC 12 버전 이상이 설치되어 있을 경우의 mold 설정
rustflags = ["-C", "link-arg=-fuse-ld=mold"]

# 그 외의 경우의 mold 설정
linker = "clang"
rustflags = ["-C", "link-arg=-fuse-ld=/path/to/mold"]
```

의존성들이 병렬적으로 빌드될 수 있지만, 의존성을 모두 링크하는 작업은 빌드가 끝났을 때 한 번 일어납니다. 그렇기 때문에 링크 작업이 빌드 시간의 대부분을 차지할 수도 있습니다. 이는 특히 증분 재빌드<sup>(incremental rebuilds)</sup>에서 두드러지는 현상입니다. 보통 러스트가 사용하는 링커는 이미 상당히 빠르기 때문에, 대안적인 링커를 사용하면서 얻는 이점이 항상 많이 존재하는 것은 아닙니다. 하지만 모든 경우가 그렇지는 않습니다. 예를 들어 `x86_64-unknown-linux-gnu`를 제외한 나머지 리눅스 타겟은 여전히 상당히 느린 리눅스 시스템 링커를 사용합니다. (더 자세한 내용은 [rust#39915](https://github.com/rust-lang/rust/issues/39915)를 참고해 주세요.)

따라오는 장단점:
- ✅ 더 짧은 링크 시간
- ❌ 모든 사용 사례를 지원하지 않을 수도 있음. 특히 C나 C++ 의존성을 사용하는 경우가 해당함.

### 전체 워크스페이스에 대한 기능 리졸브하기

고려해 볼 만한 사항: 프로젝트의 `.cargo/config.toml`에 다음 내용을 추가해 주세요:

```toml
[resolver]
feature-unification = "workspace"
```

`cargo`를 호출할 때, 선택한 워크스페이스 멤버에 따라 [특정 기능<sup>(feature)</sup>이 활성화 됩니다][resolver-features]. 하지만 애플리케이션 개발에 기여하는 과정에서는 애플리케이션 내의 여러 패키지를 빌드하고 테스트해야 할 수도 있습니다. [`feature-unification`][feature-unification]를 통해 현재 빌드하고 테스트하는 패키지와 관계 없이 동일한 의존성 기능을 활성화함으로써 기존 의존성 빌드 결과를 더 많이 재사용할 수 있습니다.

따라오는 장단점:
- ✅ 워크스페이스 내에서 서로 다른 패키지를 빌드할 때 재빌드 횟수가 줄어듬
- ❌ **나이틀리 버전의 러스트와 [안정적이지 않은 카고 기능][codegen-backend-feature]이 요구됨**
- ❌ 특정 기능을 활성화한 패키지는 해당 기능을 활성화해야 하지만 활성화하지 않은 다른 패키지의 버그가 가려질 수도 있음
- ❌ `--workspace`를 통한 기능 통합이 적합하지 않은 경우 이 방식 역시 적합하지 않음

[resolver-features]: ../reference/resolver.md#features
[feature-unification]: ../reference/unstable.md#feature-unification

## 빌드되는 코드 줄이기

### 사용하지 않는 의존성 지우기

[`cargo::unused_dependencies`](../reference/lints.md#unused_dependencies) 는 대부분의 사용하지 않는 의존성을 적은 오탐<sup>(false positive)</sup>으로 식별합니다.

그 외의 경우에는, 숨겨진 [`cargo::unused_dependencies`] 검사 결과를 주기적으로 검토해 주세요:
```console
$ CARGO_LOG=cargo::diagnostics::rules::unused_dependencies=debug cargo check --workspace --all-targets
```
이 명령어는 다음과 같은 경우에 사용하지 않을 가능성이 있는 의존성을 표시합니다:
- 레지스트리 및 깃 의존성
- [`package.rust-version`]가 너무 오래되어 `[lints.cargo]`를 사용할 수 없는 경우
- 의존성이 전이 의존성<sup>(transitive dependency)</sup>의 버전을 제한하는데 사용되고 있을 *가능성이 있는* 경우 (대신 `[target."cfg(false)".dependencies]`를 사용해 보세요.)
- 의존성이 전이 의존성의 기능을 활성화하는데 사용되고 있을 *가능성이 있는* 경우
- your `[dev-dependencies]` as there is not a way yet to ensure all consumers of these are built
- `[dev-dependencies]`에 선언된 의존성. 의존성을 사용하는 모든 대상이 빌드되는지 보장할 방법이 없기 때문에 표시됩니다. <sup>(예: 문서 주석에는 사용되지만 실제 코드에 사용되지 않는 의존성을 사용되지 않는다고 린트함.)</sup>

코드를 변경하다 보면 더 이상 사용되지 않아 제거할 수 있는 의존성을 놓치기 쉽습니다.

따라오는 장단점:
- ✅ 더 짧은 전체 빌드 및 링크 시간
- ❌ 오탐된 결과 중 사용되지 않는 의존성을 걸러내고 식별하는데 더 많은 노력이 필요함

[`cargo::unused_dependencies`]: ../reference/lints.md#unused_dependencies
[`package.rust-version`]: ../reference/rust-version.md

### 의존성에서 사용하지 않는 기능 제거하기

권장 사항: 다음과 같은 서드파티 도구를 사용하여 주기적으로 의존성에서 사용되지 않아 제거할 수 있는 기능을 점검합니다:
[cargo-features-manager](https://crates.io/crates/cargo-features-manager),
[cargo-unused-features](https://crates.io/crates/cargo-unused-features).

코드를 변경하다 보면 더 이상 사용되지 않아 제거할 수 있는 의존성을 놓치기 쉽습니다. 해당 서드파티 도구들을 사용함으로써 빌드되는 전이 의존성을 줄이고 빌드되는 크레이트 내 코드의 양을 줄일 수 있습니다. 기능은 원하는 동작이나 성능 변화를 위해 사용될 수 있으며, 이러한 용도가 컴파일이나 테스트만으로는 드러날 수 있지 않을 수 있으므로 기능을 제거할 때는 각별한 주의가 필요합니다.

따라오는 장단점:
- ✅ 더 짧은 전체 빌드 및 링크 시간
- ❌ 실제로 사용하는 기능을 부정확하게 사용하지 않는다고 플래깅<sup>(flagging)</sup>할 수 있음
