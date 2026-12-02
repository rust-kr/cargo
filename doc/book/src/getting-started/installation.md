# 설치

## 러스트와 카고 설치하기

카고를 설치하는 가장 쉬운 방법은 [rustup]을 통해 [러스트][rust]의 최신 stable 버전을 설치하는 것입니다. `rustup`을 통해 러스트를 설치하면 `cargo` 도 같이 설치됩니다.

리눅스나 macOS 시스템에서는 다음과 같이 설치할 수 있습니다:

```console
curl https://sh.rustup.rs -sSf | sh
```

이 명령어를 실행하면 스크립트 파일이 다운로드되고 설치가 시작됩니다. 모든 과정이 정상적으로 진행되면, 다음 메시지를 확인할 수 있게 됩니다:

```console
Rust is installed now. Great!
```

윈도우에서는 [rustup-init.exe]를 다운로드하고 실행합니다. 이 설치 파일은 콘솔에서 설치를 시작하고, 설치가 성공적으로 완료되면 위의 메시지를 표시합니다.

그 이후, `rustup` 명령어를 사용하여 러스트와 카고의 `beta` 혹은 `nightly` 채널도 설치할 수 있습니다.

다른 설치 옵션이나 정보가 필요하다면, 러스트 웹사이트의 [설치][install-rust] 페이지를 참고해 보세요.

## 카고 소스를 빌드하고 설치하기

그 외 방법으로, [카고 소스를 빌드][compiling-from-source]할 수 있습니다.

[rust]: https://www.rust-lang.org/
[rustup]: https://rustup.rs/
[rustup-init.exe]: https://win.rustup.rs/
[install-rust]: https://www.rust-lang.org/tools/install
[compiling-from-source]: https://github.com/rust-lang/cargo#compiling-from-source
