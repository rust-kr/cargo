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

잠재적인 해결책에는 다음이 있습니다.
- [`Cargo.lock`를 추적하지 않음][why-have-cargolock-in-version-control]
  - 풀리퀘스트가 생성되는 빈도<sup>(PR velocity></sup>에 따라, 많은 버전들이 테스트되지 않을 수 있습니다.
  - 빌드의 결정성<sup>(determinism)</sup>을 희생하여야 합니다.
- 지속적 통합 작업이 최신 종속성을 검증하도록 하지만 실패하여도 계속 진행되도록 설정하기
  - CI 서비스에 따라 어떤 서비스에서는 실패 여부를 파악하기 어려울 수 있습니다.
  - 풀리퀘스트가 생성되는 빈도에 따라 필요 이상의 더 많은 리소스가 사용될 수도 있습니다.
- 정기적으로 최신 버전의 종속성을 검증하는 지속적 통합 작업 설정하기
  - 호스트형 지속적 통합 서비스의 경우 오랫 동안 방치되어 소극적으로 유지보수된 패키지에 대한 예약된 작업<sup>(schedule)</sup>을 비활성화할 수도 있습니다.
  - 지속적 통합 서비스에 따라, 장애에 대응할 수 있는 사람들에게 알림이 전달되지 않을 수도 있습니다.
  - 종속성 배포 주기와 조율하지 않으면, 충분히 많은 버전을 테스트할수 없을 수도 있고 불필요한 테스트를 수행할 수도 있습니다.
- [Dependabot]이나 [RenovateBot]을 이용하는 등, 정기적으로 종속성을 풀리퀘스트를 통해 업데이트함
  - PR 마다 종속성을 한정시키거나, 여러 종속성 업데이트를 하나의 풀리퀘스트로 처리할 수도 있습니다.
  - 오직 필요한 리소스만 사용하게 됩니다.
  - 지속적 통합의 리소스와 종속성 버전을 조율하도록 주기를 설정합니다. 

다음은 깃허브 액션을 사용하여 종속성을 검증하는 지속적 통합 작업의 예시입니다.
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
노트:
- [`CARGO_RESOLVER_INCOMPATIBLE_RUST_VERSIONS`](../reference/config.md#resolverincompatible-rust-versions)는 [러스트 버전](../reference/rust-version.md)에 의해 [리졸버<sup>(종속성 해결기, resolver)</sup>](../reference/resolver.md)가 선택된 종속성을 제한하지 않는 것을 확실히 합니다.

플랫폼별 혹은 러스트 버전별 실패가 발생할 위험이 높은 프로젝트의 경우, 더 많은 조합을 테스트하는 것이 바람직할 수도 있습니다.

## `rust-version` 검증하기

[`rust-version`](../reference/manifest.md#the-rust-version-field)을 명시하는 패키지를 배포할 때, 해당 필드의 정확도를 검증하는 것이 중요합니다.

아래 써드파티 도구들은 이러한 작업을 더 쉽게 할수 있도록 도와줍니다.
- [`cargo-msrv`](https://crates.io/crates/cargo-msrv)
- [`cargo-hack`](https://crates.io/crates/cargo-hack)

다음은 깃허브 액션을 이용하여 해당 작업을 수행하는 예시입니다.
```yaml
jobs:
  msrv:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v6
    - uses: taiki-e/install-action@cargo-hack
    - run: cargo hack check --rust-version --workspace --all-targets --ignore-private
```
이 스크립트는 철저한 검증과 실행 시간<sup>(turnaround time)</sup> 사이의 균형을 맞춥니다.
- 대부분의 프로젝트가 플랫폼에 종속적인 것 처럼 최소 한 가지 플랫폼은 사용됩니다. 플랫폼에 특정된 종속성에 대한 검증을 해당 프로젝트에서 수행할 것으로 신뢰합니다.
- `cargo check`는 기여자들이 겪게 될 대부분의 이슈들이 실행 동작<sup>(behavior)</sup>이 아니라 API의 사용 가능 여부<sup>(availability)</sup>일 것으로 가정합니다.
- 패키지의 `rust-version`에 관심을 갖는 주체가 레지스트리를 통한 검증된 프로젝트의 소비자 뿐이라고 가정하므로, 아직 배포되지 않은 패키지는 검증 대상에서 제외합니다.

## 경고 확인하기

일반적으로, 많은 프로젝트들이 로컬 개발 환경에서는 엄격하지 않으면서도, 공식 브랜치에서는 "경고 없는 깔끔한 상태"를 선호합니다.
[`build.warnings = "deny"`] 를 사용하여 경고가 존재할 때 지속적 통합 작업을 실패시킬 수 있습니다.

다음은 깃허브 액션을 통해 경고를 확인하는 지속적 통합 작업의 예시입니다.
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

고려하면 좋은 점:
- 지속적 통합 작업이 새로운 툴체인<sup>(toolchain)</sup> 버전의 도입으로 실패할 수도 있습니다. 경고를 고려할 떄는, 호환성에 대한 보장이 제한적이기 떄문입니다.
  툴체인을 출시 시점마다 업그레이드하는 풀리퀘스트를 생성할 수 있도록 자동화된 작업을 툴체인 버전을 고정해 두는 것을 고려해 보세요.
- 플랫폼과 기능<sup>(features)</sup>의 조합, 패키지/빌드 타겟의 조합을 선택하는 것에 대해 <sup>(하나도 빠뜨리지 않는)</sup>철저함과 실행 시간 사이의 균형을 맞춰보세요.
- 어떤 지속적 통합 시스템들은 예를 들어 [`clippy-sarif`]를 깃허브에서 사용하는 것 처럼 린트<sup>(lint)</sup> 결과을 제보하는 직접적인 통합 기능을 갖추고 있기도 합니다.

## lockfile이 업데이트 되었는지 확인하기

오래된 lockfile을 그대로 가지고 있으면 [lockfile를 커밋함으로써 얻을 수 있는 이점][benefits of committing a lockfile][why-have-cargolock-in-version-control]이 사라집니다.

다음은 깃허브 액션을 이용하여 오래된 lockfile을 확인하는 예시입니다.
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
