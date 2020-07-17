**Glide 이미지 로딩 라이브러리**

     implementation "com.github.bumptech.glide:glide:4.10.0"
     kapt "com.github.bumptech.glide:compiler:4.10.0"

**Material 디자인 라이브러리(NavigationView 디자인 사용)**

    implementation 'com.google.android.material:material:1.0.0'

**실시간 통신을 위한 Socket 라이브러리**

    implementation ('io.socket:socket.io-client:1.0.0') { exclude group: 'org.json', module: 'json' }

**서버통신을 위한 Retrofit 라이브러리**

    implementation 'com.google.code.gson:gson:2.8.6'  
    implementation 'com.squareup.retrofit2:retrofit:2.7.1'  
    implementation 'com.squareup.retrofit2:converter-gson:2.7.1'

**Firebase SDK Google 로그인 연동**

    implementation 'com.google.firebase:firebase-analytics:17.2.2'  
    implementation 'com.google.firebase:firebase-auth:18.0.0'  
    implementation 'com.google.android.gms:play-services-auth:18.0.0'


**Kakao  SDK로그인 연동**

    implementation group: project.KAKAO_SDK_GROUP, name: 'usermgmt', version: project.KAKAO_SDK_VERSION

**Splash, 라운드 대기중 로딩 화면 구현을 위한 Lottie 라이브러리**

    implementation 'com.airbnb.android:lottie:3.4.1'

**내부 Database 구축을위한 Room 라이브러리**

    implementation "androidx.room:room-runtime:2.2.5"
    
**drawing 관련 라이브러리**

    implementation 'com.github.gcacace:signature-pad:1.3.1'
			