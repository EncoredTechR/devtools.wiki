## [New features]

### 1. Github Repository에 Release 생성하기 (구현 된 feature)
  - Github의 API를 활용하는 방법을 학습할 수 있었음
    - [Github API 활용을 위한 R 패키지 - rgithub](https://github.com/cscheid/rgithub)
  - `devtools` 내에 `github_GET`, `github_POST` 함수가 구현되어 있다.
    - 이 함수들을 활용해서 Github API를 호출하는 새로운 R 함수들을 만들 수 있음
  - [Github API 문서](https://developer.github.com/v3/repos/contents/#get-contents)
  - Task 해결을 위해 구현한 함수
    - [`gist`에 업로드 함](https://gist.github.com/dy-kim/869c5d863860b4fef82258b6509767e9)
    - `github.R` 파일 내에 구현
    - `github_create_release(owner, repo, tag_name, target_commitish = "master”, release_name, text = NULL, auth_token)`
    - `github_get_latest_release(owner, repo)`


### 2. Github Repository에서 R package의 version 가져오기
  - `devtool`s의 `remote_package_name.github_remote` 함수를 참고해서 구현할 것
  - `base`의 `packages version` 함수 참고
    - 버전에 대한 string 들을 서로 비교 가능하게해줌


### 3. Github repository 내의 실제 contents들에 대한 접근
  - [Github API 문서](https://developer.github.com/v3/repos/contents/#get-contents)
  - 두 번째 feature인 package version 가져오기에서도 활용되고 있다.
  - `Force 시리즈 패키지들`의 predict 결과(JSON)를 그래프로 그리는데 활용할 수 있을 것 같다.


***


## [Overhaul]
### 1. `install_github` 함수의 문제 파악하기
  - devtools에 대한 이해가 조금 더 높아진듯
  - 버그의 실체를 알아내고 근본적인 해결에 좀 더 다가갈 수 있을듯
