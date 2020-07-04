## Conflict 발생 시 대처 방법

PR후 `merge`를 하려고 했더니 자동으로 `merge`할 수 없고 `conflict`를 해결하라는 메시지가 뜬다
- 간단한 경우
>`Github`에서 제공하는 편집기로 해결
- 복잡한 경우
> 1. 작업하던 브랜치에 merge 하려는 타겟 브랜치를 merge함(이미지 참고)
> 2. 이후 충돌 메시지가 뜨면 ! 표시가 있는 파일을 IDE에서 수정 (Conflict 해결)
> ![img](https://files.slack.com/files-pri/T0169519G1W-F0160CFN3LP/image.png)
> 3. 해결 후에는 assemble 실행
> ![img](https://sopt-storm.slack.com/files/U0165P6UG8K/F016F3YBX4J/image.png)
> 4. 별다른 문제가 없다면 커밋
> ![img](https://files.slack.com/files-pri/T0169519G1W-F016DPH111T/image.png)
> 5. 커밋 메시지는 자동으로 입력됨(수정 가능, 선택)
> ![img](https://files.slack.com/files-pri/T0169519G1W-F0160CFN3LP/image.png)
> 6. Github PR에서 merge 진행 (conflict가 없어짐)