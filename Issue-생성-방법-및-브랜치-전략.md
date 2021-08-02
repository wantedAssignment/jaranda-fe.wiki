## 이슈 생성부터 코드 리뷰까지 (with `Git-flow`)

### 1. 이슈 생성

- github repository에 개발할 단위에 해당하는 이슈를 생성한다
- 생성 방법은 컨벤션을 참고한다
    - 주의 : 컨벤션에 맞게 이슈를 생성해야 한다


### 2. develop 브랜치로 checkout

- 프로젝트 브랜치 관리 전략은 Git-flow를 따른다

    > [우린 Git-flow를 사용하고 있어요 - 우아한형제들 기술 블로그](https://woowabros.github.io/experience/2017/10/30/baemin-mobile-git-branch-strategy.html)

- 최초 `clone`한 repository의 브랜치는 `main` 브랜치일 것이다.

![image](https://user-images.githubusercontent.com/52649378/127494335-5a6344c2-7e2e-4d59-9284-a99d96ac29a5.png)

- `clone`한 repository에 들어간 후 `develop` 브랜치로 `checkout`한다

![image](https://user-images.githubusercontent.com/52649378/127494374-765d786e-4a51-4659-9577-353dec00212e.png)

  
    $ git checkout develop


-  🚨 만약 `remote`(github 사이트)의 `develop` 브랜치와 `local`(개인 PC)의 `develop` 브랜치의 작업 내역(히스토리)가 일치하지 않는다면 최신화를 진행한다
### 즉, 피쳐딸때 무조건 `develop` 브랜치에서 `git pull` 를 한다! (안하면 매우 복잡해짐)

    
    $ git pull
    또는
    $ git pull origin develop

### 3. 작업할 이슈에 해당하는 feature 브랜치를 생성

- 이슈 번호에 해당하는 `feature` 브랜치를 생성한다
    - 이슈 번호는 아래 캡쳐의 네모 박스로 확인할 수 있다

       ![image](https://user-images.githubusercontent.com/52649378/127494258-a28fd0c1-24e6-4151-8d51-1478dbecedd6.png)

- Git-flow를 따라서 `feature` 브랜치의 포맷은 `feature/기능#(이슈번호)`
- `develop` 브랜치로 `checkout`한 상태에서 `feature/기능#{이슈 번호}` 브랜치를 생성한다

    ```
    $ git checkout -b feature/history#5
    ```

### 4. 이제 그 브랜치에서 작업한다.