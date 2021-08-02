# Pull Request

- PR의 제목은 commit 컨벤션과 형식을 동일하게 진행
- PR 제목
    - `{type}({이슈 스크린}) {이슈 제목}`
    - type은 git convention의 type 값과 동일하게 작성
        - 해당 PR의 작업에 적절한 type을 선택
    - 예시
        - 이슈 제목 : `[게시글 상세 조회] 본문, 추가 내용 컴포넌트 개발`
        - PR 제목 : `feature(게시글 상세 조회): 본문, 추가 내용 컴포넌트 개발`
- PR 내용
    - 작업한 내용을 보여줌
    - 작업한 이슈를 닫아주는 문장 추가
        - `closes #{이슈 번호}`
- 추가 정보
    - Reviewers: 리뷰를 해 줄 사람을 추가
    - Assignees : 작업할 사람을 추가
    - Labels: PR에 해당하는 이슈와 동일한 라벨을 추가
    - Projects: 개발바닥 Project 추가
    - Milestones: 추가하지 않음
- 예시 1 (연결된 이슈 번호 : 2)

    ```
    feature(게시글 상세 조회): 본문, 추가 내용 컴포넌트 개발

    ### 작업 내용
    - 게시글 본문 컴포넌트 개발
    - 게시글 추가 내용 컴포넌트 개발
    - 게시글 레이아웃 개발

    closes #2
    ```
**closes #이슈번호**가 있어야 PR 머지하면 자동으로 이슈가 닫힌다.

- 예시 2


![image](https://user-images.githubusercontent.com/52649378/127496721-dcf2a9d2-7b41-40c8-81b1-fcdaeff74b97.png)