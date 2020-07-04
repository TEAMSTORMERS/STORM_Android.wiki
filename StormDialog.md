## StormDialog 사용방법

### `StormDialogBuilder(dialogType: Int)`

자주 사용할 것 같은 형태의 dialog는 dialogType으로 StringBuilder companion object에 미리 정의해놓고 사용할 수 있음
이 경우 단순히 dialogType 파라미터 하나만으로 build()가 가능

현재 정의된 dialogType은
- const val CODE_FOR_PARTICIPATION = 1

### `StormDialogBuilder(@DrawableRes imageRes: Int, title: String)`

커스텀하기를 원하는 경우 사용

#### 필수 파라미터
- imageRes: Int
- title: String

#### 빌드 파라미터
- contentRes: Int?
- buttonArray: ArrayList<StormDialogButton>?
- horizontalButtonArray: ArrayList<StormDialogButton>?

- 빌드 파라미터의 경우 setter를 이용하여 적용 가능

### `StormDialogButton`
버튼을 추가 하고자 할 때 해당 모델을 이용

#### 프로퍼티
- val text: String,
- val listener: StormDialogButton.OnClickListener

해당 모델에 원하는 데이터를 입력한 후 ArrayList의 형태로 빌더에 사용 가능

예제 코드

```
val buttonArray = ArrayList<StormDialogButton>()

        buttonArray.add(
            StormDialogButton(
                "확인",
                object :
                    StormDialogButton.OnClickListener {
                    override fun onClick() {
                        Toast.makeText(applicationContext, "확인 눌렀음", Toast.LENGTH_SHORT).show()
                    }
                })
        )

        buttonArray.add(
            StormDialogButton(
                "취소",
                object :
                    StormDialogButton.OnClickListener {
                    override fun onClick() {
                        Toast.makeText(applicationContext, "취소 눌렀음", Toast.LENGTH_SHORT).show()
                    }
                })
        )

        buttonArray.add(
            StormDialogButton(
                "삭제",
                object :
                    StormDialogButton.OnClickListener {
                    override fun onClick() {
                        Toast.makeText(applicationContext, "삭제 눌렀음", Toast.LENGTH_SHORT).show()
                    }
                })
        )

        StormDialogBuilder(
            R.drawable.h_roundstart_popup_symbol,
            "테스트입니다"
        )
            .setContentRes(R.layout.view_participation_code)
            .setButtonArray(buttonArray)
            .setHorizontalArray(buttonArray)
            .build()
            .show(supportFragmentManager, StormDialog.TAG)
    }
```

### 결과 이미지 
<img src="https://user-images.githubusercontent.com/57310034/86512469-8e6cd100-be3d-11ea-8cb6-f234648c984f.png" width="40%" height="40%" title="예제" alt="StormDialog"></img>


