# 왜 카고가 존재하는가

## 사전 지식

아시다시피 러스트에서는 라이브러리 또는 실행 가능한 프로그램<sup>(executable program)</sup>을 [*크레이트*][def-crate]라고 부릅니다. 크레이트는 러스트 컴파일러인 `rustc`를 통해 컴파일됩니다. 러스트를 처음 시작할 때, 사람들이 제일 처음 접하게 되는 소스 코드는 고전적인 "hello world" 프로그램입니다. 이 프로그램은 `rustc`를 직접 호출하여 컴파일할 수 있습니다:

```console
$ rustc hello.rs
$ ./hello
Hello, world!
```

위 명령어가 파일 이름을 명시적으로 지정하도록 요구했다는 점에 주목해주세요. 다른 프로그램을 컴파일하는 데에 `rustc`를 직접 사용하려고 한다면, 다른 CLI 명령어를 실행해야 합니다. 특정 컴파일러 플래그나 외부 의존성을 지정하여야 한다면, 필요한 명령어는 더 구체적이어야 할 것입니다. (더 복잡해지기도 할 것입니다.)

게다가, 대부분의 복잡한<sup>(non-trivial)</sup> 프로그램들은 외부 라이브러리에 의존성을 가집니다. 그러므로 *해당 라이브러리의 의존성에도* 간접적으로<sup>(transitively)</sup> 의존하게 됩니다. 필요한 모든 의존성의 올바른 버전을 확보<sup>(obtain)</sup>하고 최신 상태로 유지하는 작업을 수동으로 수행하는 것은 오류가 발생하기 쉬운 작업입니다.

크레이트와 `rustc`만으로 작업하는 것 대신, 더 고차원의 ["*패키지*"][def-package] 추상화와 [*패키지 매니저*][def-package-manager]를 도입함으로써 위에서 언급한 작업의 어려움을 피할 수 있습니다.

## 카고의 등장

*카고*는 러스트 패키지 매니저입니다. 러스트 [*패키지*][def-package]가 다양한 의존성을 선언할 수 있도록 하며, 항상 재현 가능한 빌드를 보장합니다.

이러한 목표를 달성하기 위해, 카고는 다음 네 가지 작업을 수행합니다:

* 다양한 패키지 정보를 담고 있는 메타데이터 파일을 도입합니다.
* 패키지 의존성을 가져오고 빌드합니다.
* 올바른 매개변수와 함께 `rustc`나 다른 빌드 도구를 호출하고 패키지를 빌드합니다.
* 러스트 패키지를 더 쉽게 다룰 수 있도록 일종의 관습<sup>(convention)</sup>을 도입합니다.

카고는 주어진 프로그램이나 라이브러리를 빌드하는 데 필요한 명령어를 상당 부분 표준화<sup>(normalize)</sup>합니다. 앞에서 보았듯이, 동일한 명령어가 서로 다른 [*빌드 결과물<sup>(artifacts)</sup>*][def-artifact]을 빌드하게 되는데, 빌드 결과물의 이름에 관계없이 카고가 사용될 수 있습니다. `rustc`를 직접 호출하는 것 대신, `cargo build`와 같이 범용적인 명령어를 대신 실행할 수 있게 되고, 이는 카고가 올바른 `rustc` 호출 명령을 구성하는 작업을 대신 처리하도록 합니다. 게다가, 카고는 빌드 결과물에 대해 정의한 모든 의존성을 자동으로 [*레지스트리*][def-registry]에서 가져오고, 필요에 따라 해당 의존성이 빌드 과정에 포함되도록 구성합니다.

카고 프로젝트를 빌드할 줄 알게 되면, *모든* 카고 프로젝트를 빌드할 수 있게 된다는 말은 크게 과장된 말이 아닙니다.

[def-artifact]:         ../appendix/glossary.md#artifact         '"artifact" (glossary entry)'
[def-crate]:            ../appendix/glossary.md#crate            '"crate" (glossary entry)'
[def-package]:          ../appendix/glossary.md#package          '"package" (glossary entry)'
[def-package-manager]:  ../appendix/glossary.md#package-manager  '"package manager" (glossary entry)'
[def-registry]:         ../appendix/glossary.md#registry         '"registry" (glossary entry)'
