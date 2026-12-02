# 패키지 레이아웃

카고는 새 카고 [패키지][def-package]를 살펴보기 쉽도록 하기 위해 관습적<sup>(conventional)</sup>인 파일 배치를 사용합니다:

```text
.
├── Cargo.lock
├── Cargo.toml
├── src/
│   ├── lib.rs
│   ├── main.rs
│   └── bin/
│       ├── named-executable.rs
│       ├── another-executable.rs
│       └── multi-file-executable/
│           ├── main.rs
│           └── some_module.rs
├── benches/
│   ├── large-input.rs
│   └── multi-file-bench/
│       ├── main.rs
│       └── bench_module.rs
├── examples/
│   ├── simple.rs
│   └── multi-file-example/
│       ├── main.rs
│       └── ex_module.rs
└── tests/
    ├── some-integration-tests.rs
    └── multi-file-test/
        ├── main.rs
        └── test_module.rs
```

* `Cargo.toml`과 `Cargo.lock`은 패키지의 최상단에 위치해 있습니다. (*패키지 루트 경로*)
* 소스 코드는 `src` 디렉토리로 들어갑니다.
* 기본 라이브러리 파일은 `src/lib.rs`입니다.
* 기본 실행 파일은 `src/main.rs`입니다.
    * 다른 실행 파일들은 `/src/bin/`에 위치될 수 있습니다.
* 벤치마크는 `benches` 디렉토리로 들어갑니다.
* 예시 파일들은 `examples` 디렉토리로 들어갑니다.
* 통합 테스트는 `tests` 디렉토리로 들어갑니다.

바이너리 파일이나 예제, 혹은 통합 테스트가 여러 소스 파일로 구성되어 있다면, `main.rs` 파일을 `src/bin`, `examples`, `benches` 혹은 `tests` 하위 디렉토리 내의 추가 [*모듈*][def-module]들과 함께 배치해 보세요. 실행 파일의 이름은 디렉토리 이름과 동일하게 지정됩니다.

> [!NOTE]
> 통상적으로 호환성 문제가 없는 한 바이너리, 예제, 벤치마크 및 통합 테스트는 케밥 케이스(`kebab-case`) 명명 규칙을 따릅니다. (예: 기존에 존재하는 바이너리 이름과의 호환성) 이러한 타겟 내의 모듈은 [러스트 표준](https://rust-lang.github.io/rfcs/0430-finalizing-naming-conventions.html)을 준수하여 스네이크 케이스(`snake_case`)를 사용합니다.

러스트의 모듈 시스템에 대해 [러스트 공식 책][book-modules]에서 더 자세히 알아볼 수 있습니다.

타겟을 수동으로 설정하는 방법에 대해 더 알아보려면 [타겟 설정하기][Configuring a target]를 확인해 보세요.
카고가 어떻게 타겟 이름을 자동으로 추론하는지 더 알아보려면 [타겟 자동 탐색][Target auto-discovery]을 확인해 보세요.

[book-modules]: ../../book/ch07-00-managing-growing-projects-with-packages-crates-and-modules.html
[Configuring a target]: ../reference/cargo-targets.md#configuring-a-target
[def-package]:           ../appendix/glossary.md#package          '"package" (glossary entry)'
[def-module]:            ../appendix/glossary.md#module           '"module" (glossary entry)'
[Target auto-discovery]: ../reference/cargo-targets.md#target-auto-discovery
