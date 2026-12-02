# 테스트

카고의 `cargo test` 명령어로 테스트를 실행할 수 있습니다. 카고는 두 경로에서 테스트를 찾습니다: `src` 내 각각의 파일과 `tests/` 경로에 있는 모든 테스트를 읽습니다. `src` 경로에 있는 테스트는 유닛 테스트<sup>(unit test)</sup>나 [문서 테스트][documentation tests]이어야 합니다. `tests/` 내의 테스트는 통합 테스트<sup>(integration test)</sup>여야 합니다. 따라서 `tests` 경로 내 파일에서 크레이트를 임포트하여야 합니다.

아래 예제는 [패키지][def-package]에서 `cargo test`를 실행하는 예시입니다. 지금은 테스트가 존재하지 않습니다:

```console
$ cargo test
   Compiling regex v1.5.0 (https://github.com/rust-lang/regex.git#9f9f693)
   Compiling hello_world v0.1.0 (file:///path/to/package/hello_world)
     Running target/test/hello_world-9c2b65bbb79eabce

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```

패키지에 테스트가 있었다면 실제 테스트의 개수와 함께 더 많은 출력 결과를 확인할 수 있었을 것입니다.

필터를 전달하여 특정 테스트만 실행할 수도 있습니다:

```console
$ cargo test foo
```

이 명령어는 `foo`가 이름에 들어간 모든 테스트를 실행합니다.

`cargo test`는 추가적인 검사도 수행합니다. 패키지에 포함한 모든 예제 코드를 컴파일하여 여전히 정상적으로 컴파일되는지 확인합니다. 문서 테스트도 실행하여 문서 주석에 있는 샘플 코드들이 정상적으로 컴파일되는지 확인하기도 합니다.
테스트를 작성하고 구성하는 방법에 대한 전반적인 내용을 확인하려면 러스트 문서의 [테스트 가이드][testing]를 참고해 주세요. 카고에서 지원하는 여러 스타일의 테스트에 대해 더 알아보고 싶다면 [카고 타겟: 테스트][Cargo Targets: Tests]를 참고해 주세요.

[documentation tests]: ../../rustdoc/write-documentation/documentation-tests.html
[def-package]:  ../appendix/glossary.md#package  '"package" (glossary entry)'
[testing]: ../../book/ch11-00-testing.html
[Cargo Targets: Tests]: ../reference/cargo-targets.html#tests
