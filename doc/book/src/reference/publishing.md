# crates.io에 패키지 출시하기

세상으로 공유해 보고 싶은 라이브러리가 생겼다면, 이제 [crates.io]에 출시해 볼 시간입니다! 크레이트를 배포한다는 것은 특정 버전의 크레이트를 [crates.io]에 업로드하여 호스팅하는 것을 의미합니다.

크레이트를 출시할 때는 주의해야 할 점이 있습니다. 출시는 [일반적으로 보통 영구적](https://crates.io/policies#package-ownership)이라는 점입니다. 한 번 출시된 버전은 절대 덮어쓸 수 없으며, 코드 또한 삭제할 수 없습니다. 하지만 배포될 수 있는 버전의 개수에는 제한이 없습니다.

## 첫 출시 전 단계

우선 API 토큰을 발급받으려면 [crates.io] 계정이 필요합니다. 계정을 만드려면 [홈페이지][crates.io]를 방문하여 깃허브를 통해 로그인합니다. (현재는 깃허브 계정이 필수입니다.) 또한 [계정 설정](https://crates.io/settings/profile) 페이지에서 이메일 주소를 등록하고 인증해야 합니다. 이 과정이 완료되었다면 [API 토큰을 생성](https://crates.io/settings/tokens)하고 복사합니다. 페이지를 한 번 나오면 해당 토큰을 다시는 볼 수 없습니다.

그 다음 [`cargo login`] 명령어를 실행해 주세요.

```console
$ cargo login
```

그 다음 단계로는 앞서 말했던 토큰을 입력합니다.
```console
please paste the API Token found on https://crates.io/me below
abcdefghijklmnopqrstuvwxyz012345
```

이 명령어는 카고에 API 토큰을 전해 주고 로컬 머신의 `~/.cargo/credentials.toml` 파일에 해당 토큰을 저장합니다. 토큰은 **비밀 정보**<sup>(secret)</sup>이므로 그 누구와도 공유해서는 안 된다는 점을 명심해 주세요. 어떠한 이유로든 유출되었다면, 즉시 해당 토큰을 폐기<sup>(revoke)</sup>하여야 합니다.

> [!NOTE]
> [`cargo logout`] 명령어가 `credentials.toml` 파일로부터 토큰을 삭제하는 데 사용될 수 있습니다. 더 이상 로컬 머신에 토큰이 필요하지 않을 때 유용하게 사용될 수 있는 기능입니다.

## 새 크레이트를 배포하기 전

[crates.io]에서 크레이트의 이름은 선착순으로 할당<sup>(first-come-first-serve)</sup>된다는 점을 명심해 주세요. 한 번 이름이 사용된다면 이 이름은 다른 크레이트에서 사용할 수 없습니다.

여러분의 크레이트가 더 쉽게 검색되고 찾아질 수 있도록 `Cargo.toml`의 [여러분이 지정할 수 있는 메타데이터](manifest.md)를 확인해 보세요! 배포하기 전에, 아래 필드들을 채워 놓았는지 확인해 주세요:

- [`license` 또는 `license-file`][`license` or `license-file`]
- [`description`]
- [`homepage`]
- [`repository`]
- [`readme`]

필수 사항은 아니지만 [`keywords`]와 [`categories`]를 포함하는 것도 좋습니다.

라이브러리를 배포한다면, [러스트 API 가이드라인][Rust API Guidelines]를 참고하면 좋습니다.

### 크레이트 패키징하기

다음 단계로는 크레이트를 패키징하고 [crates.io]에 업로드하는 것이 있습니다. 이 단계를 진행하기 위해 [`cargo publish`] 하위 명령어<sup>(subcommand)</sup>를 사용할 예정입니다. 이 명령어는 다음 단계들을 수행합니다:

1. 패키지에 대해 몇 가지 검증 작업을 수행합니다.
2. 소스 코드를 `.crate` 파일로 압축합니다.
3. `.crate` 파일을 임시 디렉토리에서 압축 해체하고 컴파일되는지 확인합니다.
4. `.crate` 파일을 [crates.io]에 업로드합니다.
5. 레지스트리가 업로드된 패키지를 등록하기 전에 몇 가지 추가 검증 작업을 수행합니다.

크레이트를 배포하기 전에 경고나 오류가 없는지 확인하기 위해 `cargo publish --dry-run` (혹은 동일한 작업을 수행하는 [`cargo package`])를 실행하는 것이 권장됩니다. 이 명령어는 위에 나열된 단계 중 첫 세 단계를 수행합니다.

```console
$ cargo publish --dry-run
```

생성된 `.crate` 파일은 `target/package` 디렉토리에서 확인할 수 있습니다. 현재 [crates.io]는 `.crate` 파일에 대해 10MB의 파일 크기 제한을 두고 있습니다. 테스트 데이터, 웹사이트 문서, 코드 생성 관련 파일들 등 패키지를 빌드하는 데 필요하지 않은 대용량 에셋이 실수로 패키지에 포함되지는 않았는지 확인하기 위해 `.crate` 파일의 크기를 확인하는 것이 좋을 수도 있습니다. 다음 명령어를 통해 어떤 파일들이 포함되는지 확인할 수 있습니다:

```console
$ cargo package --list
```

카고는 자동으로 버전 관리 시스템에 의해 무시<sup>(ignore)</sup>되는 파일들을 무시합니다. 하지만 추가로 무시할 파일들을 지정하고 싶다면 매니페스트의 [`exclude` 키](manifest.md#the-exclude-and-include-fields)를 사용할 수도 있습니다.

```toml
[package]
# ...
exclude = [
    "public/assets/*",
    "videos/*",
]
```

포함할 파일들을 명시적으로 나열하는 방식을 선호한다면, 카고는 [`include` 키](manifest.md#the-exclude-and-include-fields)도 지원합니다. `include` 키를 설정하면 기존의 `exclude` 키 설정은 무시됩니다:

```toml
[package]
# ...
include = [
    "**/*.rs",
]
```

## 크레이트 업로드하기

배포할 준비가 되었다면 [`cargo publish`] 명령어를 사용하여 [crates.io]에 크레이트를 업로드해 보세요:

```console
$ cargo publish
```

이게 전부입니다! 이재 여러분의 첫 크레이트가 올라왔습니다!

## 기존 크레이트의 새 버전 배포하기

새 버전을 릴리즈하기 위해 `Cargo.toml`에 명시된 [`version` 값](manifest.md#the-version-field)을 변경해 주세요. 이때 [SemVer 규칙](semver.md)이 적용된다는 점을 명심해 주세요. SemVer 규칙은 어떤 버전 호환되는 버전인지에 대한 가이드라인을 제공합니다. 그 다음 위에서 설명한 대로 새로운 버전을 배포하기 위해 [`cargo publish`]를 실행해 주세요.

> [!TIP]
> 전체 릴리즈 과정에 대해 생각해 보고 자동화할 수 있는 부분을 자동화해 보세요.
>
> 각 버전은 다음 내용을 담고 있어야 합니다:
> - 가급적 [수동으로 정리된](https://keepachangelog.com/en/1.0.0/) 변경 이력<sup>(changelog)</sup> 항목. 그래도 아무것도 없는 것보단 AI로 생성한 것이 더 낫습니다.
> 배포된 커밋을 가리키는 [Git 태그<sup>(tag)</sup>](https://git-scm.com/book/en/v2/Git-Basics-Tagging)
>
> 다양한 워크플로우를 대표하는 써드 파티 도구의 예시는 다음과 같습니다(알파벳순):
> - [cargo-release](https://crates.io/crates/cargo-release)
> - [cargo-smart-release](https://crates.io/crates/cargo-smart-release)
> - [release-plz](https://crates.io/crates/release-plz)
>
> 더 자세한 내용은 [crates.io](https://crates.io/search?q=cargo%20release)를 참고해 주세요.

## crates.io 기반 크레이트 관리하기

크레이트 관리는 주로 [crates.io] 웹 인터페이스보다 CLI 도구인 `cargo`를 통해 이루어집니다. 이를 위해 카고는 크레이트를 관리할 수 있는 몇 가지 하위 명령어를 제공합니다.

### `cargo yank`

크레이트를 배포할 때 이런저런 이유로(문법 오류, 파일의 누락 등)으로 해당 버전이 망가지는<sup>(broken)</sup> 경우가 발생할 수 있습니다. 이런 상황에서 사용할 수 있도록, 카고는 크레이트를 "끌어내는<sup>(yank)</sup>" 기능을 지원합니다.

```console
$ cargo yank --version 1.0.1
$ cargo yank --version 1.0.1 --undo
```

끌어내기는 그 어떤 코드도 삭제하지 *않습니다*. 이 기능은 예를 들어 실수로 업로드된 시크릿을 지우는 등의 작업을 수행하도록 의도된 기능이 아닙니다. 그런 일이 발생하였다면, 해당 시크릿을 당장 재설정하여야 합니다.

끌어내진 버전은 새로운 의존성의 대상으로 지정될 수는 없지만, 기존 의존성은 계속 작동하게 됩니다. [crates.io]의 주요 목표 중 하나는 시간이 지나도 불변하는 영구적인 저장소<sup>(archive)</sup> 역할을 하는 것입니다. 따라서 특정 버전의 삭제를 허용하는 것은 이러한 목표에 어긋납니다. 본질적으로 패키지를 끌어낸다는 것은 `Cargo.lock` 파일을 사용하는 모든 패키지가 망가지지 않고, 앞으로 새롭게 생성되는 `Cargo.lock` 파일에는 끌어내려진 버전이 포함되지 않는 것을 의미합니다.

### `cargo owner`

크레이트는 여러 사람이 함께 작업하는 경우가 흔하며, 주 관리자가 시간이 지나면서 바뀔 수도 있습니다! 오직 크레이트의 소유자<sup>(owner)</sup>만 해당 크레이트의 새 버전을 배포할 수 있지만, 소유자가 다른 소유자를 추가로 지정할 수도 있습니다.

```console
$ cargo owner --add github-handle
$ cargo owner --remove github-handle
$ cargo owner --add github:rust-lang:owners
$ cargo owner --remove github:rust-lang:owners
```

이 명령어에 전달되는 소유자 ID는 깃허브 내 유저네임<sup>(username)</sup> 혹은 깃허브 내 팀 이름이어야 합니다.

`-add`에 유저네임을 전달하면, 해당 유저는 "지명된<sup>(named)</sup>" 소유자로 초대되고, 해당 크레이트의 전체 권한을 가지게 됩니다. 크레이트의 버전을 배포하고 끌어내릴 수 있을 뿐 아니라, 소유자를 제거할 수도 있게 됩니다. 이때 제거할 수 있는 소유자에는 자신을 소유자로 만든 소유자도 *포함합니다*. 말할 필요도 없겠지만, 완전히 신뢰하지 못하는 사람을 지명된 소유자로 지정해서는 안 됩니다. 지명된 소유자가 되려는 사람이 있다면, 해당 유저는 이전에 [crates.io]에 로그인한 적이 있어야 합니다.

`--add`에 팀 이름을 전달하면 그 팀은 해당 크레이트에 대한 제한된 권한을 가진 "팀" 소유자로 초대됩니다. 팀 소유자는 크레이트의 버전을 배포하거나 끌어내릴 권한이 있지만, 소유자를 제거할 권한을 가지지는 *않습니다*. 팀을 사용하면 소유자들을 그룹 단위로 관리하기 더 편할 뿐 아니라 악의적으로 행동하는 소유자들이 있는 경우 조금 더 안전합니다.

팀 이름에 사용되는 구문은 `github:org:team` (위 예시 참조) 입니다. 팀을 소유자로 초대하려면, 초대하려는 소유자는 반드시 그 팀의 구성원이어야 합니다. 이러한 제약은 팀으로 추가된 소유자를 제거할 때는 적용되지 않습니다.

## 깃허브 권한

깃허브는 팀 구성원 정보에 대한 공개 접근을 쉽게 허용하지 않습니다. 그러므로 팀을 다루는 과정에서 다음과 같은 메세지를 접할 가능성이 높습니다:

> 표시되는 메세지: It looks like you don’t have permission to query a necessary property from GitHub to complete this request. You may need to re-authenticate on [crates.io] to grant permission to read GitHub org memberships.
>
> 한국어 번역: 이 요청을 완료하기 위해 깃허브로부터 필요한 항목을 조회할 권한을 가지고 있지 않는 것으로 보입니다. 깃허브 팀 구성원을 읽을 권한을 부여하려면 [crates.io]에서 재인증해야 할 수도 있습니다.

이 메세지는 기본적으로 "팀을 조회하려고 시도하였지만 다섯 단계로 구성된 구성원 접근 제어 중 한 단계에서 접근이 거부되었습니다"라는 상황을 한 메세지로 포괄적으로 나타내는 것입니다. 이는 과장이 아닙니다. 깃허브의 팀 접근 제어는 엔터프라이즈급<sup>(Enterprise Grade)</sup>입니다.

이에 대한 가장 가능성이 높은 원인으로는 이 기능이 추가되기 전에 마지막으로 로그인 하는 것이 있습니다. 원래는 사용자를 인증할 때 권한을 *전혀* 요청하지 않았습니다. 왜냐하면 로그인하는 것 외에는 유저의 토큰으로 그 어떠한 작업도 수행하지 않았기 때문입니다. 하지만 이제 여러분의 권한으로 팀 구성원을 조회하기 위해 [`read:org` 스코프<sup>(scope)</sup>][oauth-scopes]가 필요해졌습니다.

이 스코프를 사용하지 못하도록 거부할 수도 있습니다. 이 스코프를 거부할 경우 팀 기능이 추가되기 이전에 작동하던 모든 기능들은 계속 작동할 것입니다. 하지만 소유자로서 팀을 추가하거나 팀 소유자로서 크레이트를 배포할 수 없게 됩니다. 팀에는 속하지만 아에 자신이 소유하지는 않은 크레이트를 배포하려고 할 때에도 이 에러가 표시될 것입니다.

나중에 마음이 바뀌거나 [crates.io]가 충분한 권한을 부여받았는지 단순히 확실하지 않은 경우, 언제든 <https://crates.io/>에서 재인증할 수 있습니다. 재인증을 시도할 경우 [crates.io]에 필요한 스코프가 모두 부여되어 있지 않다면, 해당 권한을 부여할 것인지 확인받게 됩니다.

깃허브에서 정보를 조회할 때 발생할 수 있는 또 다른 장애물로는 조직에서 써드파티 접근을 차단하고 있을 수 있다는 점이 있습니다. 이를 확인하려면 다음 주소를 확인해 볼 수 있습니다:

```text
https://github.com/organizations/:org/settings/oauth_application_policy
```

여기서 `:org`는 해당 조직의 이름입니다. (예: `rust-lang`) 그러면 다음과 같은 화면을 보게 될 것입니다:

![조직 접근 제어](../images/org-level-acl.png)

이 페이지에서 [crates.io]를 명시적으로 해당 조직의 블랙리스트에서 제거하거나, 단순히 "Remove Restrictions<sup>(제한 제거)</sup>" 버튼을 클릭하여 모든 써드파티 애플리케이션이 데이터에 접근할 수 있도록 허용할 수도 있습니다.

또 다른 방법으로는, [crates.io]가 `read:org` 스코프를 요청하였을 때, 해당 조직 옆에 위치한 "Grant Access<sup>(접근 허용)</sup>" 버튼을 클릭하여 [crates.io]를 화이트리스트에 추가할 수도 있습니다:

![인증 접근 제어](../images/auth-level-acl.png)

### 깃허브 팀 접근 오류 해결하기

깃허브 팀을 크레이트 소유자로 추가하려고 할 때 다음과 같은 오류가 발생할 수도 있습니다:

```text
error: failed to invite owners to crate <crate_name>: api errors (status 200 OK): could not find the github team org/repo
```
이 경우에는 [깃허브 애플리케이션 설정 페이지][the GitHub Application settings page]로 이동한 다음 crates.io가 `Authorized OAuth Apps`<sup>(승인된 OAuth 앱)</sup> 목록에 등록되어 있는지 확인하여야 합니다. 등록되어 있지 않다면 <https://crates.io/>로 이동하여 권한을 부여하여야 합니다. 그 다음 깃허브 애플리케이션 설정 페이지로 돌아와 목록에서 crates.io 애플리케이션을 클릭하고 조직이 초록색 표시 마크와 함께 "Organization access" 목록에 포함되어 있는지 확인합니다. `Grant`이나 `Request`라고 적혀 있는 버튼이 있다면, 접근 권한을 부여하거나 조직의 소유자에게 권한을 요청하여야 합니다.

[Rust API Guidelines]: https://rust-lang.github.io/api-guidelines/
[`cargo login`]: ../commands/cargo-login.md
[`cargo logout`]: ../commands/cargo-logout.md
[`cargo package`]: ../commands/cargo-package.md
[`cargo publish`]: ../commands/cargo-publish.md
[`categories`]: manifest.md#the-categories-field
[`description`]: manifest.md#the-description-field
[`documentation`]: manifest.md#the-documentation-field
[`homepage`]: manifest.md#the-homepage-field
[`keywords`]: manifest.md#the-keywords-field
[`license` or `license-file`]: manifest.md#the-license-and-license-file-fields
[`readme`]: manifest.md#the-readme-field
[`repository`]: manifest.md#the-repository-field
[crates.io]: https://crates.io/
[oauth-scopes]: https://developer.github.com/apps/building-oauth-apps/understanding-scopes-for-oauth-apps/
[the GitHub Application settings page]: https://github.com/settings/applications
