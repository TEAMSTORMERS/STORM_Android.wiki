## Conflict 발생 시 대처 방법

PR후 `merge`를 하려고 했더니 자동으로 `merge`할 수 없고 `conflict`를 해결하라는 메시지가 뜬다
- 간단한 경우
>`Github`에서 제공하는 편집기로 해결
- 복잡한 경우
> 1. 작업하던 브랜치에 merge 하려는 타겟 브랜치를 merge함<br>
> <img src="https://user-images.githubusercontent.com/57310034/86520428-263edf00-be7f-11ea-9643-f5c56a1920d5.png" height="300px"/><br>
> 2. 이후 충돌 메시지가 뜨면 ! 표시가 있는 파일을 IDE에서 수정 (Conflict 해결)<br>
> <img src="https://user-images.githubusercontent.com/57310034/86520427-263edf00-be7f-11ea-8e2b-519ed1e8e1ea.png" height="300px"/><br>
> 3. 해결 후에는 assemble 실행<br>
> <img src="https://user-images.githubusercontent.com/57310034/86520430-2808a280-be7f-11ea-96be-8c0a73390736.png" height="300px"/><br>
> 4. 별다른 문제가 없다면 커밋 <br>
> 5. 커밋 메시지는 자동으로 입력됨(수정 가능, 선택) <br>
> <img src="https://user-images.githubusercontent.com/57310034/86520423-2048fe00-be7f-11ea-8925-2e7feb36faad.png" height="300px"/><br>
> 6. Github PR에서 merge 진행 (conflict가 없어짐)
