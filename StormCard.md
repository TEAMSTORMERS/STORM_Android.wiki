## StormCard

### 사용 가능한 속성
> - `android:elevation`
> - `app:showHeartButton`
>   - 우측 상단 하트 버튼의 노출 여부
> - `app:isTouchable`
>   - 더블 탭으로 하트를 선택가능한지 여부

### 하트 선택 여부
`val isLiked = stormcard_main.heartState` 로 접근 가능
`storm_main.heartState = true / false` 로 programmatically 하게 하트 상태 수정 가능

### 주의
> 커스텀뷰가 속하게 될 레이아웃에 대한 가로/세로 길이를 설정하는 것이 무척 어려워 (리사이클러뷰 아이템으로도 활용되기 때문에) 하드코딩 한 상태이니 `layout_width` 와 `layout_height` 는 `wrap_content` 로 설정해야함

### 예제 코드
```
<com.stormers.storm.customwidget.StormCard
        android:id="@+id/stormcard_main"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        app:showHeartButton="true"
        app:isTouchable="true"
        android:elevation="10dp"/>
```

### 결과 

![image](https://user-images.githubusercontent.com/57310034/86558856-74de9d00-bf95-11ea-9a41-0d07b9b6eab5.png)
