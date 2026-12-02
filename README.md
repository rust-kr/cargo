# 카고

> 번역 참고
> 
> 한국어 문서와 주석에서는 국립국어원의 외래어 표기보다 **한국어 개발 현장에서 일반적으로 사용하는 용어와 표기**를 우선하여 번역하였습니다.
> 
> | 국립국어원 표기 | 사용할 표기 |
> | --------------- | ----------- |
> | 디렉터리        | 디렉토리    |
> | 서드파티        | 써드파티    |
> | 타깃            | 타겟        |
> | 리팩터링        | 리팩토링    |
> | 리포지터리      | 레포지토리  |
> | 프런트엔드      | 프론트엔드  |
> | 데스크톱        | 데스크탑    |
> | 윈도            | 윈도우      |

카고<sup>(Cargo)</sup>는 러스트 프로젝트의 의존성을 다운로드하고 프로젝트에 다운로드하는 역할을 담당합니다.

**카고 시작해 보기**, [카고 책][The Cargo Book]에서 더 알아보세요.

**카고 자체를 개발해 보기**, [카고 기여자 가이드][Cargo Contributor Guide]를 읽어 보세요.

[The Cargo Book]: https://doc.rust-lang.org/cargo/
[Cargo Contributor Guide]: https://rust-lang.github.io/cargo/contrib/

> 카고 바이너리는 러스트와 함께 카고 팀에 의해 유지 보수되고 있습니다.
> 이러한 기여는 더 넓은 생태계를 활용할 수 있도록 하는 데에 목표를 두고 있습니다.
> 그 외에 이 크레이트<sup>(crate)</sup>를 (바이너리 혹은 라이브러리로) 사용하는 경우, 카고 팀은 주로 카고 자체에서 사용하기 위한 목적으로 카코를 유지 보수하며, 이를 외부에서 사용되는 것을 의도하지 않습니다 (전이적 의존성<sup>(transitive dependency)</sup>으로 사용되는 경우는 제외). 따라서 이 크레이트의 API는 대폭 변경될 수도 있습니다.


## 소스 컴파일하기

### 사전 요구 사항

카고를 빌드하는 데에는 다음 도구들이 요구됩니다:

* `cargo`와 `rustc`
* [자신의 플랫폼에 호환되는](https://github.com/rust-lang/cc-rs#compile-time-requirements) C 컴파일러
* `git` (해당 저장소를 클론<sup>(clone)</sup>하는 목적으로 사용)

**다른 사전 요구 사항:**

다음 항목들이 플랫폼이나 필요에 따라 요구되기도 합니다.

* `pkg-config` — `libssl` 헤더/라이브러리와 같은 시스템 패키지를 찾을 수 있도록 도와주는 역할을 담당합니다. 벤더링된 OpenSSL이나 윈도우를 사용하는 등, 필요하지 않은 경우가 있을 수도 있습니다.
* OpenSSL - UNIX 계열 시스템에서 `vendored-openssl` 카고 기능을 사용하지 않는 경우에만 필요합니다.

  OpenSSL은 개발용 헤더를 필요로 하는데, 우분투의 apk나 yum을 통해 설치할 수 있는 `libssl-dev` 패키지나, macOS의 Homebrew를 통해 설치할 수 있는 `openssl` 패키지를 통해 설치할 수 있습니다.

  `vendored-openssl` 카고 기능을 사용하고 있다면, 시스템의 OpenSSL을 사용하기보다 OpenSSL 소스의 복사본을 통해 정적 빌드가 따로 진행됩니다.

  macOS에서는 일반적으로 Homebrew, MacPorts, pkgsrc를 통한 설치 방법을 확인할 수 있습니다.

  윈도우에서는 시스템에서 제공하는 Schannel을 대신 사용합니다.

  LibreSSL 또한 지원됩니다.

**선택적 시스템 라이브러리**:

빌드 시 다음 라이브러리의 벤더링된 버전이 자동으로 사용됩니다. 하지만, 시스템이 해당 라이브러리를 제공하고 `pkg-config`를 통해 찾을 수 있다면, 시스템 라이브러리가 대신 사용되기도 합니다:

* [`libcurl`](https://curl.se/libcurl/) — 네트워크 전송을 위해 사용함.
* [`libgit2`](https://libgit2.org/) — Git 의존성을 가져오는 데 사용함.
* [`libssh2`](https://www.libssh2.org/) — SSH를 통해 Git 저장소에 접근하는 데 사용함.
* 위에 기재한 C 라이브러리들에 의해 데이터 압축에 사용됨. (러스트 코드에서는 [`zlib-rs`](https://github.com/trifectatechfoundation/zlib-rs)를 대신 사용함.)

벤더링된 버전이 카고와 작동하는지 테스트된 버전이기 때문에 벤더링된 버전을 사용하는 것을 권장합니다.

### 컴파일

우선, 이 저장소를 클론해 주세요.

```
git clone https://github.com/rust-lang/cargo.git
cd cargo
```

`cargo`가 이미 설치되어 있다면, 단순히 다음 명령어를 실행해 주세요:

```
cargo build --release
```

## 카고에 새로운 하위 명령어 추가하기

카고는 카고 자체를 수정하지 않고도 새로운 하위 명령어를 확장할 수 있도록 설계되었습니다. 더 자세한 내용과 커뮤니티에서 개발된 잘 알려진 하위 명령어의 목록은 [위키 페이지][third-party-subcommands]를 참고해 주세요.

[third-party-subcommands]: https://github.com/rust-lang/cargo/wiki/Third-party-cargo-subcommands


## 릴리스

카고는 러스트와 함께 릴리스됩니다.
간단한 릴리스 노트는 [러스트 릴리스 노트][rel]에서 확인할 수 있습니다.
자세한 릴리스 노트는 [변경 이력 페이지<sup>(changelog)</sup>][changelog]에서 확인할 수 있습니다.

[rel]: https://github.com/rust-lang/rust/blob/master/RELEASES.md
[changelog]: https://doc.rust-lang.org/nightly/cargo/CHANGELOG.html

## 이슈 보고하기

버그를 찾으셨나요? 저희에게 알려 주시면 감사하겠습니다!

모든 이슈는 GitHub의 [이슈 트래커<sup>(issue tracker)</sup>][issues]를 통해 보고해 주세요.

[issues]: https://github.com/rust-lang/cargo/issues

## 기여하기

카고에 기여하는 안내의 모든 것들은 [**카고 기여 가이드**][Cargo Contributor Guide]에 있습니다. 해당 문서를 참고해 주세요.

코드 문서: <https://doc.rust-lang.org/nightly/nightly-rustc/cargo/>

## 라이선스

카고는 주로 MIT 라이선스와 Apache 라이선스(버전 2.0)를 조건에 따라 동시에 사용하여 배포됩니다.

[Apache 라이선스](LICENSE-APACHE)와 [MIT 라이선스](LICENSE-MIT) 페이지를 통해 더 자세한 내용을 확인해 보세요.

### 써드파티 소프트웨어

이 프로젝트는 OpenSSL Toolkit을 사용하기 위해 OpenSSL 프로젝트에서 개발한 소프트웨어가 포함되어 있습니다. (https://www.openssl.org/)

이 프로젝트는 바이너리 형태로는 링킹 예외 조항<sup>(linking exception)</sup>이 적용된 두 번째 버전의 GPL 라이선스<sup>(GNU General Public Licens</sup>가 적용되는 소프트웨어를 포함하고 있습니다. 해당 소프트웨어는 [업스트림<sup>(upstream)</sup> 저장소][1]에서 확인할 수 있습니다.

더 자세한 내용은 [써드파티 라이선스](LICENSE-THIRD-PARTY) 페이지를 참고해 주세요.

[1]: https://github.com/libgit2/libgit2

