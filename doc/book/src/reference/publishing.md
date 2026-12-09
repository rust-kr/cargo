# crates.io에 패키지 출시하기

세상으로 공유해 보고 싶은 라이브러리가 생겼다면, [crates.io]에 출시해 볼 시간입니다! 크레이트를 배포한다는 것은 특정 버전의 크레이트를 [crates.io]에 업로드하여 호스팅하는 것을 의미합니다.

크레이트를 출시할 때는 주의해야 합니다. 출시는 [일반적으로 보통 영구적](https://crates.io/policies#package-ownership)이기 때문입니다. 한 번 출시된 버전은 절대 덮어쓸 수 없으며, 코드 또한 삭제할 수 없습니다. 하지만 배포될 수 있는 버전의 개수에는 제한이 없습니다.

## 첫 출시 전 단계

우선 API 토큰을 발급받으려면 [crates.io] 계정이 필요합니다. 계정을 만들려면 [홈페이지][crates.io]를 방문하여 깃허브를 통해 로그인합니다. (현재는 깃허브 계정이 필수입니다.) 또한 [계정 설정](https://crates.io/settings/profile) 페이지에서 이메일 주소를 등록하고 인증해야 합니다. 이 과정이 완료되었다면 [API 토큰을 생성](https://crates.io/settings/tokens)하고 복사합니다. 페이지를 한 번 나오면 해당 토큰을 다시는 볼 수 없게 됩니다.

그다음 [`cargo login`] 명령어를 실행해 주세요.

```console
$ cargo login
```

그다음으로는 앞서 말했던 토큰을 입력합니다.
```console
please paste the API Token found on https://crates.io/me below
abcdefghijklmnopqrstuvwxyz012345
```

이 명령어는 카고에 API 토큰을 알려 주고 로컬 머신의 `~/.cargo/credentials.toml` 파일에 해당 토큰을 저장합니다. 토큰은 **비밀 정보<sup>(secret)</sup>**이므로 그 누구와도 공유해서는 안 된다는 점을 명심해 주세요. 어떠한 이유로든 유출되었다면, 즉시 해당 토큰을 폐기<sup>(revoke)</sup>해야 합니다.

> [!NOTE]
> [`cargo logout`] 명령어가 `credentials.toml` 파일로부터 토큰을 삭제하는 데 사용될 수 있습니다. 더 이상 로컬 머신에 토큰이 필요하지 않을 때 유용할 수 있는 기능입니다.

## 새 크레이트를 배포하기 전에

[crates.io]에서 크레이트의 이름은 선착순으로 할당<sup>(first-come-first-serve)</sup>된다는 점을 명심해 주세요. 한 번 이름이 사용된다면 이 이름은 다른 크레이트에서 사용할 수 없습니다.

여러분의 크레이트가 더 쉽게 검색되고 찾아질 수 있도록 `Cargo.toml`의 [여러분이 지정할 수 있는 메타데이터](manifest.md)를 확인해 보세요! 배포하기 전에, 다음 필드를 채워 놓았는지 확인해 주세요:

- [`license` 또는 `license-file`][`license` or `license-file`]
- [`description`]
- [`homepage`]
- [`repository`]
- [`readme`]

필수 사항은 아니지만 [`keywords`]와 [`categories`]를 포함하는 것도 좋습니다.

라이브러리를 배포한다면, [러스트 API 가이드라인][Rust API Guidelines]를 참고하면 좋습니다.

### 크레이트 패키징하기

다음 단계로는 크레이트를 패키징하고 [crates.io]에 업로드하는 것이 있습니다. 이 단계를 위해 [`cargo publish`] 하위 명령어<sup>(subcommand)</sup>를 사용할 예정입니다. 이 명령어는 다음 단계들을 수행합니다:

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

카고는 자동으로 버전 관리 시스템에 의해 무시되는 파일들을 무시합니다. 하지만 추가로 무시할 파일들을 지정하고 싶다면 매니페스트의 [`exclude` 키](manifest.md#the-exclude-and-include-fields)를 사용할 수도 있습니다.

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

## Uploading the crate

When you are ready to publish, use the [`cargo publish`] command
to upload to [crates.io]:

```console
$ cargo publish
```

And that’s it, you’ve now published your first crate!

## Publishing a new version of an existing crate

In order to release a new version, change [the `version` value](manifest.md#the-version-field) specified in your `Cargo.toml` manifest.
Keep in mind [the SemVer rules](semver.md) which provide guidelines on what is a compatible change.
Then run [`cargo publish`] as described above to upload the new version.

> [!TIP]
> Consider the full release process and automate what you can.
>
> Each version should include:
> - A changelog entry, preferably [manually curated](https://keepachangelog.com/en/1.0.0/) though a generated one is better than nothing
> - A [git tag](https://git-scm.com/book/en/v2/Git-Basics-Tagging) pointing to the published commit
>
> Examples of third-party tools that are representative of different workflows include (in alphabetical order):
> - [cargo-release](https://crates.io/crates/cargo-release)
> - [cargo-smart-release](https://crates.io/crates/cargo-smart-release)
> - [release-plz](https://crates.io/crates/release-plz)
>
> For more, see [crates.io](https://crates.io/search?q=cargo%20release).

## Managing a crates.io-based crate

Management of crates is primarily done through the command line `cargo` tool
rather than the [crates.io] web interface. For this, there are a few subcommands
to manage a crate.

### `cargo yank`

Occasions may arise where you publish a version of a crate that actually ends up
being broken for one reason or another (syntax error, forgot to include a file,
etc.). For situations such as this, Cargo supports a “yank” of a version of a
crate.

```console
$ cargo yank --version 1.0.1
$ cargo yank --version 1.0.1 --undo
```

A yank **does not** delete any code. This feature is not intended for deleting
accidentally uploaded secrets, for example. If that happens, you must reset
those secrets immediately.

The semantics of a yanked version are that no new dependencies can be created
against that version, but all existing dependencies continue to work. One of the
major goals of [crates.io] is to act as a permanent archive of crates that does
not change over time, and allowing deletion of a version would go against this
goal. Essentially a yank means that all packages with a `Cargo.lock` will not
break, while any future `Cargo.lock` files generated will not list the yanked
version.

### `cargo owner`

A crate is often developed by more than one person, or the primary maintainer
may change over time! The owner of a crate is the only person allowed to publish
new versions of the crate, but an owner may designate additional owners.

```console
$ cargo owner --add github-handle
$ cargo owner --remove github-handle
$ cargo owner --add github:rust-lang:owners
$ cargo owner --remove github:rust-lang:owners
```

The owner IDs given to these commands must be GitHub user names or GitHub teams.

If a user name is given to `--add`, that user is invited as a “named” owner, with
full rights to the crate. In addition to being able to publish or yank versions
of the crate, they have the ability to add or remove owners, *including* the
owner that made *them* an owner. Needless to say, you shouldn’t make people you
don’t fully trust into a named owner. In order to become a named owner, a user
must have logged into [crates.io] previously.

If a team name is given to `--add`, that team is invited as a “team” owner, with
restricted right to the crate. While they have permission to publish or yank
versions of the crate, they *do not* have the ability to add or remove owners.
In addition to being more convenient for managing groups of owners, teams are
just a bit more secure against owners becoming malicious.

The syntax for teams is currently `github:org:team` (see examples above).
In order to invite a team as an owner one must be a member of that team. No
such restriction applies to removing a team as an owner.

## GitHub permissions

Team membership is not something GitHub provides simple public access to, and it
is likely for you to encounter the following message when working with them:

> It looks like you don’t have permission to query a necessary property from
GitHub to complete this request. You may need to re-authenticate on [crates.io]
to grant permission to read GitHub org memberships.

This is basically a catch-all for “you tried to query a team, and one of the
five levels of membership access control denied this”. That is not an
exaggeration. GitHub’s support for team access control is Enterprise Grade.

The most likely cause of this is simply that you last logged in before this
feature was added. We originally requested *no* permissions from GitHub when
authenticating users, because we didn’t actually ever use the user’s token for
anything other than logging them in. However to query team membership on your
behalf, we now require [the `read:org` scope][oauth-scopes].

You are free to deny us this scope, and everything that worked before teams
were introduced will keep working. However you will never be able to add a team
as an owner, or publish a crate as a team owner. If you ever attempt to do this,
you will get the error above. You may also see this error if you ever try to
publish a crate that you don’t own at all, but otherwise happens to have a team.

If you ever change your mind, or just aren’t sure if [crates.io] has sufficient
permission, you can always go to <https://crates.io/> and re-authenticate,
which will prompt you for permission if [crates.io] doesn’t have all the scopes
it would like to.

An additional barrier to querying GitHub is that the organization may be
actively denying third party access. To check this, you can go to:

```text
https://github.com/organizations/:org/settings/oauth_application_policy
```

where `:org` is the name of the organization (e.g., `rust-lang`). You may see
something like:

![Organization Access Control](../images/org-level-acl.png)

Where you may choose to explicitly remove [crates.io] from your organization’s
blacklist, or simply press the “Remove Restrictions” button to allow all third
party applications to access this data.

Alternatively, when [crates.io] requested the `read:org` scope, you could have
explicitly whitelisted [crates.io] querying the org in question by pressing
the “Grant Access” button next to its name:

![Authentication Access Control](../images/auth-level-acl.png)

### Troubleshooting GitHub team access errors

When trying to add a GitHub team as crate owner, you may see an error like:

```text
error: failed to invite owners to crate <crate_name>: api errors (status 200 OK): could not find the github team org/repo
```
In that case, you should go to [the GitHub Application settings page] and
check if crates.io is listed in the `Authorized OAuth Apps` tab.
If it isn't, you should go to <https://crates.io/> and authorize it.
Then go back to the Application Settings page on GitHub, click on the
crates.io application in the list, and make sure you or your organization is
listed in the "Organization access" list with a green check mark. If there's
a button labeled `Grant` or `Request`, you should grant the access or
request the org owner to do so.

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
