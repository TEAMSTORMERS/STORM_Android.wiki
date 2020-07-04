## StromEditText

### 예제 코드
```
<com.stormers.storm.customwidget.StormEditText
        android:id="@+id/textview_round_goal"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginHorizontal="23dp"
        android:hint="라운드 목표"
        android:layout_marginTop="13dp"
        app:showRemoveAll="true"
        app:layout_constraintBottom_toTopOf="@+id/edittext_round_time"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/textview_roundnumber" />
```

### 사용해야 하는 속성
#### 전체 삭제 버튼 사용 유무
- `app:showRemoveAll`
  * format : boolean
- `android:hint `
  * format : string

- `android:layout_width`
- `android:layout_height`

> 이 외에는 자동으로 설정되니 디자인이 변경되면 `style.xml`에서 수정