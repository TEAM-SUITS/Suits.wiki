# [Issue]
- 템플릿 사용
- 라벨 사용 방법

  <img src="https://user-images.githubusercontent.com/54733637/113898074-7d0a8800-9806-11eb-914a-511a8577faba.png" alt="라벨 사용 방법" width="400px" />

# [commit prefix]
- `feat:` a new feature for the user, not a new feature for a build script
- `fix:` bug fix for the user, not a fix to a build scripts
- `refactor:` refactoring production code
- `chore:` updating gulp tasks etc.; no production code change
- `docs:` changes to documentation
- `style:` formatting, missing semicolons, etc.; no code change
- `perf:` code improved in terms of processing performance
- `vendor:` update version for dependencies, packages.
- `test:` adding missing tests, refactoring tests; no production code change

# [git flow]
- 사용 방법
  ```bash
  1. 최초 1회
  git flow init

  2. 새로운 기능/컴포넌트 개발을 위한 feature 브랜치 생성
  git flow  feature start ___

  3. 기능/컴포넌트 구현 마치면 add 및 commit 하기

  4. feature finish하기
  git flow feature finish (해당 feature branch name)

  5. push하고 pull request 작성하기
  ```

- 하나의 commit을 하더라도 해당 commit을 위한 feature(branch)를 따서 작업하는 습관 들이기

- 이번 프로젝트의 feature branch 생성 기준

  - 프론트엔드 구현 시 컴포넌트 단위 또는 기능 단위

  - 백엔드 구현 시 기능 단위

# [pull request]
- pull request 최소 단위 : 컴포넌트 / 기능

- template

  ```c
  ## 개요

  - closes #__ (이슈 넘버)

  - (내용)


  ## 작업사항

  - (내용)
  ```