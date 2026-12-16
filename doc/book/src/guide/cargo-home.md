# 카고 홈

"카고 홈"은 다운로드 및 소스 캐시<sup>(cache)</sup>의 역할을 담당합니다. [크레이트][def-crate]를 빌드할 때, 카고는 다운로드된 빌드 의존성을 카고 홈에 저장합니다. `CARGO_HOME` [환경 변수][env]를 수정하여 카고 홈의 위치를 변경할 수도 있습니다. [home](https://crates.io/crates/home) 크레이트는 러스트 크레이트에서 이 홈의 위치를 필요한 경우 가져오는 기능을 제공합니다. 기본값으로 카고 홈은 `$HOME/.cargo/`로 지정돼 있습니다.

카고 홈의 내부 구조는 아직 안정적이지<sup>(stable)</sup> 않으며 언제든지 변경될 수 있다는 점을 유의해 주세요.

카고 홈은 다음 요소들을 가지고 있습니다:

## 파일:

* `config.toml`
	카고의 전역 설정 파일입니다. [레퍼런스의 설정 항목][config]을 확인해 보세요.

* `credentials.toml`
	[레지스트리][def-registry]에 로그인하는 데 사용되며 [`cargo login`]을 통해 로그인한 비공개 자격 증명입니다.

* `.crates.toml`, `.crates2.json`
	이 숨겨진 파일들은 [`cargo install`]을 통해 설치된 크레이트의 [패키지][def-package] 정보를 담고 있습니다. 절대 직접 수정하지 마세요!

## 디렉토리:

* `bin`
bin 디렉토리는 [`cargo install`]이나 [`rustup`](https://rust-lang.github.io/rustup/)으로 설치한 크레이트의 실행 파일들을 가지고 있습니다. 이러한 바이너리 파일에 접근할 수 있도록 해당 디렉토리의 경로를 `$PATH` 환경 변수에 추가해 주세요.

 *  `git`
	Git 소스는 여기에 저장됩니다:

    * `git/db`
		크레이트가 깃 저장소에 의존할 때, 카고는 해당 저장소를 베어 저장소<sup>(bare repository, Git의 내부 데이터를 담고 있는 Git 저장소)</sup> 형태로 디렉토리에 복제하고, 필요한 경우 업데이트를 진행합니다.

    * `git/checkouts`
		Git 소스가 사용된다면, `git/db` 내의 베어 저장소에서 이 경로로 필요한 커밋을 체크아웃<sup>(checkout)</sup>합니다.
		이 기능을 통해 컴파일러는 해당 의존성에 대해 지정된 커밋의 저장소에 포함된 커밋의 실제 파일에 접근할 수 있게 됩니다. 동일한 저장소의 서로 다른 커밋을 체크아웃할 수도 있습니다.

* `registry`
	([crates.io](https://crates.io/)와 같은) 크레이트 레지스트리의 패키지와 메타데이터가 여기에 저장됩니다.

  * `registry/index`
		이 인덱스는 어떤 레지스트리에 존재하는 모든 크레이트의 (버전, 의존성 등의) 메타데이터를 담고 있는 Git 베어 저장소입니다.

  *  `registry/cache`
		다운로드된 의존성이 이곳에 캐시로 저장됩니다. 크레이트들은 `.crate` 확장자로 명명되어 gzip 압축 파일로 압축됩니다.

  * `registry/src`
		패키지가 다운로드한 `.crate` 압축 파일을 필요로 한다면, 해당 압축 파일은 `registry/src`으로 압축 해제됩니다. 이 디렉토리에서는 rustc 컴파일러가 `.rs` 파일들을 찾게 됩니다.


## CI에서 카고 홈 캐싱하기

CI 과정에서 모든 크레이트 의존성을 다시 다운로드하는 것을 방지하기 위해 `$CARGO_HOME` 디렉토리를 캐싱할 수 있습니다. 하지만 해당 디렉토리 전체를 캐싱하는 것은 이미 다운로드한 소스 코드가 중복으로 포함되도록 하므로 보통 비효율적인 경우가 많습니다.
`serde 1.0.92`와 같은 크레이트에 의존하고 `$CARGO_HOME` 전체를 캐싱하게 된다면, 결국 소스를 두 번 캐싱하는 셈이 됩니다. `registry/cache` 내부의 `serde-1.0.92.crate`와 `registry/src` 내부의 압축 해제된 serde의 `.rs` 파일들이 동시에 존재하게 됩니다.
CI 서버에 캐시를 다운로드하고, 압축 해제하고, 다시 압축하고, 재업로드하는 데 시간이 걸릴 수 있으므로 빌드 속도가 불필요하게 느려질 수 있습니다.

[`cargo install`]로 설치된 바이너리를 캐싱하려면, `bin/` 폴더와 `.crates.toml` 파일, 그리고 `.crates2.json` 파일을 캐싱하여야 합니다.

여러 빌드에 걸쳐 아래 파일과 디렉토리만 캐싱하여도 충분히 효율적일 것입니다:

* `.crates.toml`
* `.crates2.json`
* `bin/`
* `registry/index/`
* `registry/cache/`
* `git/db/`



## 프로젝트의 모든 의존성 벤더링<sup>(vendoring)</sup>하기

[`cargo vendor`] 하위 명령어를 확인해 보세요.



## 캐시 비우기

이론상으로, 캐시의 어느 부분이든 언제든지 삭제할 수 있습니다. 그러면 어떤 크레이트가 필요해졌을 때 카고가 최선을 다해서 소스를 복원할 것입니다. 이는 압축 파일을 다시 압축 해제하거나, 베어 저장소에서 체크아웃하거나, 웹에서 소스를 다시 다운로드하는 등의 방법으로 이루어집니다.

또 다른 방법으로 [cargo-cache](https://crates.io/crates/cargo-cache)가 있는데, 이 크레이트는 캐시에서 선택한 부분만 비우거나 각 구성 요소의 크기를 CLI에서 표시할 수 있는 간단한 CLI 도구를 제공합니다.

[`cargo install`]: ../commands/cargo-install.md
[`cargo login`]: ../commands/cargo-login.md
[`cargo vendor`]: ../commands/cargo-vendor.md
[config]: ../reference/config.md
[def-crate]:     ../appendix/glossary.md#crate     '"crate" (glossary entry)'
[def-package]:   ../appendix/glossary.md#package   '"package" (glossary entry)'
[def-registry]:  ../appendix/glossary.md#registry  '"registry" (glossary entry)'
[env]: ../reference/environment-variables.md
