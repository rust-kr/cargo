# 기존 카고 패키지에 기여하기

카고를 사용하는 기존에 존재하는 [패키지][def-package]를 다운로드한다면, 진행하기가 매우 쉽습니다.

우선, 어딘가에서 패키지를 다운로드 합니다. 이 예제에서는 GitHub 저장소를 통해 클론할 수 있는 `regex` 크레이트를 사용해 보겠습니다.

```console
$ git clone https://github.com/rust-lang/regex.git
$ cd regex
```

빌드하려면 `cargo build`를 입력해 주세요.

```console
$ cargo build
   Compiling regex v1.5.0 (file:///path/to/package/regex)
```

실행하면 패키지와 함께 종속성을 모두 가져오고 빌드할 것입니다.

[def-package]:  ../appendix/glossary.md#package  '"package" (glossary entry)'
