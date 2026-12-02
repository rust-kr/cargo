# 지속적 통합

## 시작해 보기

간단한 지속적 통합으로 프로젝트를 빌드하고 테스트할 수 있습니다.

### 깃허브 액션<sup>(GitHub Actions)</sup>

깃허브 액션을 이용하여 패키지를 테스트하려면, 샘플 파일 `.github/workflows/ci.yml`를 확인해 보세요.

```yaml
name: Cargo Build & Test

on:
  push:
  pull_request:

env:
  CARGO_TERM_COLOR: always

jobs:
  build_and_test:
    name: Rust project - latest
    runs-on: ubuntu-latest
    strategy:
      matrix:
        toolchain:
          - stable
          - beta
          - nightly
    steps:
      - uses: actions/checkout@v6
      - run: rustup update ${{ matrix.toolchain }} && rustup default ${{ matrix.toolchain }}
      - run: cargo build --verbose
      - run: cargo test --verbose

```

이 스크립트는 세 개의 릴리즈 채널<sup>(release channels)</sup>에서 모두 테스트를 수행합니다. (한 개의 툴체인 버전에서만 실패하더라도 모든 작업이 실패한 상태로 남게 됩니다.) 깃허브 UI에서 `"Actions" > "new workflow"`를 클릭하고 Rust를 선택하여 [기본 구성값](https://github.com/actions/starter-workflows/blob/main/ci/rust.yml)을 저장소에 추가할 수도 있습니다. 더 자세한 내용을 읽어보려면 [깃허브 액션 문서](https://docs.github.com/en/actions)를 참고해 주세요.

### 깃랩 지속적 통합

패키지를 깃랩 지속적 통합을 이용하여 테스트하려면, 샘플 파일 `.gitlab-ci.yml`를 확인해 보세요:

```yaml
stages:
  - build

rust-latest:
  stage: build
  image: rust:latest
  script:
    - cargo build --verbose
    - cargo test --verbose

rust-nightly:
  stage: build
  image: rustlang/rust:nightly
  script:
    - cargo build --verbose
    - cargo test --verbose
  allow_failure: true
```

이 스크립트는 stable 채널과 nightly 채널에서 테스트를 진행합니다. 하지만 nightly 채널에서 테스트가 실패하여도 전체 테스트가 실패한 상태로 남지 않습니다. 더 자세한 내용을 읽어보려면 [깃랩 지속적 통합 문서](https://docs.gitlab.com/ce/ci/yaml/index.html)를 참고해 주세요

### builds.sr.ht

sr.ht에서 패키지를 테스트 하려면, 샘플 파일 `.build.yml`을 확인해 보세요. `<your repo>`와 `your project`를 클론할 저장소와 클론된 경로로 변경하는 것을 잊지 말아주세요.

```yaml
image: archlinux
packages:
  - rustup
sources:
  - <your repo>
tasks:
  - setup: |
      rustup toolchain install nightly stable
      cd <your project>/
      rustup run stable cargo fetch
  - stable: |
      rustup default stable
      cd <your project>/
      cargo build --verbose
      cargo test --verbose
  - nightly: |
      rustup default nightly
      cd <your project>/
      cargo build --verbose ||:
      cargo test --verbose  ||:
  - docs: |
      cd <your project>/
      rustup run stable cargo doc --no-deps
      rustup run nightly cargo doc --no-deps ||:
```

이 스크립트는 stable 채널과 nightly 채널에서 문서를 테스트하고 빌드합니다. 하지만 nightly 채널에서 테스트가 실패하여도 전체 테스트가 실패한 상태로 남지 않습니다. 더 자세한 내용을 읽어보려면 [builds.sr.ht 문서](https://man.sr.ht/builds.sr.ht/)를 참고해 주세요.


### CircleCI

CircleCI에서 패키지를 테스트하려면, 샘플 파일 `.circleci/config.yml`를 확인해 보세요.

```yaml
version: 2.1
jobs:
  build:
    docker:
      # check https://circleci.com/developer/images/image/cimg/rust#image-tags for latest
      - image: cimg/rust:1.77.2
    steps:
      - checkout
      - run: cargo test
```

불안정한 테스트<sup>(flaky test)</sup> 감지, 캐싱, 빌드 결과물<sup>(artifact)</sup> 관리 등, 더 복잡한 파이프라인<sup>(pipeline)</sup>을 실행하려면 [CircleCI 구성 참조 문서](https://circleci.com/docs/configuration-reference/)를 참고해 주세요.

## 최신 종속성 검증하기

`Cargo.toml`에 [종속성을 지정할](../reference/specifying-dependencies.md) 때, 보통 종속성이 여러 버전 범위와 일치하도록 설정됩니다. 모든 버전 조합을 하나도 빠짐 없이<sup>(exhaustively)</sup> 테스트하느 것은 매우 어렵습니다. 최소한 최신 버전의 종속성만 확인함으로써, [`cargo add`]나 [`cargo install`]를 실행한 유저의 환경에서 테스트할 수 있습니다.

최신 버전을 테스트 할 때 고려할 만한 사항에는 다음이 있습니다.
- 로컬 개발이나 지속적 통합에 영향을 미칠 수 있는 외부적 요인 최소화하기
- 새로운 의존성 버전이 배포되는 빈도
- 프로젝트가 감수할 수 있는 위험 수준
- 지속적 통합 비용. 최대 병렬 실행<sup>(parallel runners)</sup> 수에 도달했을 때, 새로운 작업이 직렬화 되는 문제. <sup>(병렬적으로 동시에 실행되지 않음.)</sup>

Some potential solutions include:
- [Not checking in the `Cargo.lock`][why-have-cargolock-in-version-control]
  - Depending on PR velocity, many versions may go untested
  - This comes at the cost of determinism
- Have a CI job verify the latest dependencies but mark it to "continue on failure"
  - Depending on the CI service, failures might not be obvious
  - Depending on PR velocity, may use more resources than necessary
- Have a scheduled CI job to verify latest dependencies
  - A hosted CI service may disable scheduled jobs for repositories that
    haven't been touched in a while, affecting passively maintained packages
  - Depending on the CI service, notifications might not be routed to people
    who can act on the failure
  - If not balanced with dependency publish rate, may not test enough versions
    or may do redundant testing
- Regularly update dependencies through PRs, like with [Dependabot] or [RenovateBot]
  - Can isolate dependencies to their own PR or roll them up into a single PR
  - Only uses the resources necessary
  - Can configure the frequency to balance CI resources and coverage of dependency versions

An example CI job to verify latest dependencies, using GitHub Actions:
```yaml
jobs:
  latest_deps:
    name: Latest Dependencies
    runs-on: ubuntu-latest
    continue-on-error: true
    env:
      CARGO_RESOLVER_INCOMPATIBLE_RUST_VERSIONS: allow
    steps:
      - uses: actions/checkout@v6
      - run: rustup update stable && rustup default stable
      - run: cargo update --verbose
      - run: cargo build --verbose
      - run: cargo test --verbose
```
Notes:
- [`CARGO_RESOLVER_INCOMPATIBLE_RUST_VERSIONS`](../reference/config.md#resolverincompatible-rust-versions) is set to ensure the [resolver](../reference/resolver.md) doesn't limit selected dependencies because of your project's [Rust version](../reference/rust-version.md).

For projects with higher risks of per-platform or per-Rust version failures,
more combinations may want to be tested.

## Verifying `rust-version`

When publishing packages that specify [`rust-version`](../reference/manifest.md#the-rust-version-field),
it is important to verify the correctness of that field.

Some third-party tools that can help with this include:
- [`cargo-msrv`](https://crates.io/crates/cargo-msrv)
- [`cargo-hack`](https://crates.io/crates/cargo-hack)

An example of one way to do this, using GitHub Actions:
```yaml
jobs:
  msrv:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v6
    - uses: taiki-e/install-action@cargo-hack
    - run: cargo hack check --rust-version --workspace --all-targets --ignore-private
```
This tries to balance thoroughness with turnaround time:
- A single platform is used as most projects are platform-agnostic, trusting platform-specific dependencies to verify their behavior.
- `cargo check` is used as most issues contributors will run into are API availability and not behavior.
- Unpublished packages are skipped as this assumes only consumers of the verified project, through a registry, will care about `rust-version`.

## Checking for warnings

Customarily, projects want to be "warnings clean" on official branches while being lax for local development.
[`build.warnings = "deny"`] can be used to fail a CI job if warnings are present.

An example CI job to check for warnings using GitHub Actions:
```yaml
jobs:
  warnings:
    runs-on: ubuntu-latest
    env:
      CARGO_BUILD_WARNINGS: deny
    steps:
      - uses: actions/checkout@v6
      - run: rustup update stable && rustup default stable
      - run: rustup component add clippy
      - run: cargo clippy --all-targets --all-features --keep-going
```

Considerations:
- CI can fail due to new toolchain versions because there are limited compatibility guarantees around warnings.
  Consider pinning the toolchain version with an automated job that creates a PR to upgrade the toolchain on new releases.
- Balance between exhaustiveness and turnaround time in selecting the combinations of platforms, features, and package/build-target combinations to check
- Some CI systems have direct integration for reporting lints, e.g. using [`clippy-sarif`] with GitHub

## Ensuring the lockfile is updated

Having a stale lockfile negates the [benefits of committing a lockfile][why-have-cargolock-in-version-control].

An example CI job to check for stale lockfiles using GitHub Actions:
```yaml
jobs:
  lockfile:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: rustup update stable && rustup default stable
      - run: cargo update --workspace --locked
```

[`build.warnings = "deny"`]: ../reference/config.md#buildwarnings
[`cargo add`]: ../commands/cargo-add.md
[`cargo install`]: ../commands/cargo-install.md
[`clippy-sarif`]: https://crates.io/crates/clippy-sarif
[Dependabot]: https://docs.github.com/en/code-security/dependabot/working-with-dependabot
[RenovateBot]: https://renovatebot.com/
[why-have-cargolock-in-version-control]: ../faq.md#why-have-cargolock-in-version-control
