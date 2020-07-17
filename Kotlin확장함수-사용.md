## (A-2항목) Kotlin collection의 확장함수 사용 / Custom 확장함수 사용📝'

**1️⃣ Custom 확장함수**

  **ExtFunctionSubstring.kt**

    fun String.substringForMinute() : Int = this.substring(0,2).toInt()
**- 라운드 설정단계에서 소요시간을 서버에 Int값으로 전달해주기 위해 뒤에 숫자만 빼내어 int값으로 바꿔주는 확장함수**
    
**RoundSettingFragment.kt**

    import com.stormers.storm.util.substringForMinute
    
    textview_roundsetting_time.text.toString().substringForMinute()

**- 확장함수를 import해준 뒤 사용하였다.**

**2️⃣ Collection확장함수**

