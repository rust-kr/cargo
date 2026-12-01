# Cargo.toml vs Cargo.lock

`Cargo.toml`과 `Cargo.lock`는 서로 다른 두 역할을 수행합니다. 이 내용에 대해 다루기 전에 요약을 간단하게 살펴보겠습니다.

* `Cargo.toml`은 더 넓은 의미에서 종속성을 설명하는 역할을 하고 유저가 작성합니다.
* `Cargo.lock`은 종속성들의 정확한 정보를 가지고 있고 카고에 의해 관리되어 직접 편집되어서는 안 됩니다.

확실하지 않다면 (예를 들어 git과 같은) 버전 컨트롤 시스템으로 추적해 보세요.
그 이유와 다른 대안적인 접근에 어떤 것이 있는지 더 깊이 알아보고 싶다면 [FAQ 섹션의 "왜 Cargo.lock를 버전 컨트롤 시스템으로 추적하나요?"](../faq.md#why-have-cargolock-in-version-control)를 읽어 보세요.
[최신 의존성 검증](continuous-integration.md#verifying-latest-dependencies)을 함께 사용해 보는 것을 권장합니다.

이제 조금 더 깊이 파고 들어가 보겠습니다.

`Cargo.toml`은 패키지에 대한 다양한 메타데이터를 지정할 수 있는 [**매니페스트**][def-manifest] 파일입니다. 예를 들어, 패키지가 다른 패키지에 의존한다는 것을 명시할 수 있습니다.

```toml
[package]
name = "hello_world"
version = "0.1.0"
edition = "2024"

[dependencies]
regex = { git = "https://github.com/rust-lang/regex.git" }
```

이 패키지는 `regex` 라이브러리 한 개의 종속성을 가지고 있습니다. 이 경우에는 `Cargo.toml`이 깃허브에 있는 특정한 git 저장소에 의존하도록 명시되어 있습니다. 다른 정보를 지정하지 않았으므로, 카고는 기본 브랜치의 가장 최신인 커밋을 사용하여 패키지를 빌드하는 것으로 간주합니다.

멋지게 들리지 않나요? 사실 한 가지 문제가 있습니다. 지금 패키지를 빌드하고 다른 사람에게 패키지를 복사해 준다고 가정해 보겠습니다. 내일 그 사람이 패키지를 빌드할 때 무언가 나쁜 일이 일어날 수도 있습니다. 그 사이에 `regex`에 커밋이 더 추가될 수 있고, 그 빌드가 여러분의 빌드에 포함되지 않은 새로운 커밋이 포함될 수 있는 것입니다. 사람들은 재현 가능한 빌드<sup>(reproducible build)</sup>를 원하기 때문에 이는 바람직하지 않을 수 있습니다.

이 문제를 특정한 `rev` 값을 `Cargo.toml`에 정의함으로써 해결할 수 있습니다. 이렇게 하면 카고가 정확히 어떤 리비전을 사용해야 하는지 알 수 있습니다.

```toml
[dependencies]
regex = { git = "https://github.com/rust-lang/regex.git", rev = "9f9f693" }
```

이제 전달해준 빌드가 동일해질 것입니다. 하지만 여기에는 큰 단점이 있습니다. SHA-1 해시 값을 라이브러리를 업데이트할 때마다 직접 확인해야 한다는 것입니다. 이는 번거로울 뿐 아니라 실수를 유발하기 쉽습니다.

`Cargo.lock`을 열어 보겠습니다. 이 파일이 존재하는 덕분에 직접 정확한 리비전을 추적하고 관리할 필요가 없습니다. 아래와 같은 매니페스트가 존재할 때 카고가 이 일을 대신 해 줄 것입니다.

```toml
[package]
name = "hello_world"
version = "0.1.0"
edition = "2024"

[dependencies]
regex = { git = "https://github.com/rust-lang/regex.git" }
```

카고는 빌드를 처음 할 때 가장 최신인 커밋을 가져와서 `Cargo.lock`에 그 정보를 기록합니다. `Cargo.lock` 파일은 이렇게 생겼습니다.

```toml
[[package]]
name = "hello_world"
version = "0.1.0"
dependencies = [
 "regex 1.5.0 (git+https://github.com/rust-lang/regex.git#9f9f693768c584971a4d53bc3c586c33ed3a6831)",
]

[[package]]
name = "regex"
version = "1.5.0"
source = "git+https://github.com/rust-lang/regex.git#9f9f693768c584971a4d53bc3c586c33ed3a6831"
```

이 파일에 빌드에 사용된 정확한 리비전을 포함하여 많은 정보가 추가된 것을 확인할 수 있습니다. 이제 패키지를 다른 사람에게 전달하면, 여러분이 `Cargo.toml`에 지정하지 않았더라도 그 사람은 정확히 똑같은 SHA 해시 값을 사용할 것입니다.

라이브러리의 새 버전을 사용할 준비가 되었다면, 카고가 종속성을 다시 계산하고 필요한 사항들을 대신 업데이트해 줄 수 있습니다.

```console
$ cargo update         # updates all dependencies
$ cargo update regex   # updates just “regex”
```

이 명령어는 새 리비전 정보를 이용하여 새로운 `Cargo.lock` 파일을 작성합니다. `cargo update`에 전달하는 인자는 사실 [패키지 ID 명세](../reference/pkgid-spec.md)이고 `regex`는 단지 이를 간략하게 표현한 명세라는 점을 유의해 주세요.

[def-manifest]:  ../appendix/glossary.md#manifest  '"manifest" (glossary entry)'
[def-package]:   ../appendix/glossary.md#package   '"package" (glossary entry)'
