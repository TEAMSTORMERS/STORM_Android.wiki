
## (A-1항목) ConstraintLayout을 이용한 xml🔗

<br>

**1️⃣ constraintLayout의 다양한 속성 활용**


✅ Fragment에 들어갈 뷰들은 위아래가 잘라먹힐 가능성이 있어 모두 chain으로 묶은 뒤 bias 값을 조정하였음

✅ View의 width, height 값을 constraint_percent 속성으로 적용하였기 때문에 대부분 match_constraint를 사용하였음

✅ width나 height값을 constraint_percent로 조정한 뒤, constraintDimensionRatio 속성으로 나머지 값을 결정하였음

(fragment_host_round_setting.xml / fragment_round_meeting_expend.xml / fragment_round_start.xml / fragment_waiting_for_starting_project.xml / etc.)

<br>

**ex) fragment_host_round_setting.xm (chain속성)**

~~~kotlin  
<ImageView  
	  android:id="@+id/imageview_symbol"  
	  android:layout_width="0dp"  
	  android:layout_height="0dp"  
	  android:src="@drawable/host_b_1_symbol"  
	  app:layout_constraintBottom_toTopOf="@+id/textview_roundnumber"  
	  app:layout_constraintEnd_toEndOf="parent"  
	  app:layout_constraintHeight_percent="0.158"  
	  app:layout_constraintStart_toStartOf="parent"  
	  app:layout_constraintTop_toTopOf="parent"  
	  app:layout_constraintVertical_bias="0.74"  
	  app:layout_constraintVertical_chainStyle="packed"  
	  app:layout_constraintWidth_percent="0.144" />  
	  
	<TextView  
	  android:id="@+id/textview_roundnumber"  
	  android:layout_width="wrap_content"  
	  android:layout_height="wrap_content"  
	  android:fontFamily="@font/notosans_bold"  
	  android:text="ROUND 1"  
	  android:textSize="15sp"  
	  android:layout_marginStart="23dp"  
	  android:layout_marginTop="38dp"  
	  app:layout_constraintBottom_toTopOf="@+id/textview_round_goal"  
	  app:layout_constraintStart_toStartOf="parent"  
	  app:layout_constraintTop_toBottomOf="@+id/imageview_symbol" />
~~~
<br>

**ex) activity_main.xml (constraintHeight_percent)**
          
~~~kotlin 
<ImageView  
          android:id="@+id/imageView_background_red_radius"  
          android:layout_width="match_parent"  
          android:layout_height="0dp"  
          android:background="@drawable/background_red_radius"  
          android:elevation="10dp"  
          app:layout_constraintEnd_toEndOf="parent"  
          app:layout_constraintHeight_percent="0.548"  
          app:layout_constraintHorizontal_bias="0.0"  
          app:layout_constraintStart_toStartOf="parent"  
          app:layout_constraintTop_toTopOf="parent" />
~~~
<br>

**2️⃣ 제약조건의 연관성**

✅ 화면의 크기의 변화가 있어도 겹쳐지지 말아야할 뷰들은 서로 제약 조건을 갖도록 하였음

✅ 뷰의 위치는 부모보다는 최대한 가까운 뷰에게 제약조건을 걸고 여백을 통해 지정하였음

✅ 제약 조건을 주지 않아도 위치가 결정되는 경우가 있었지만 각 뷰의 상대적 위치를 확실하게 하기 위해 가까운 뷰와 제약 조건을 가짐

<br>

**3️⃣ match_parent, wrap_content, match_constraint의 사용**

- GridRecyclerView의 item으로 들어갈 layout들은 해당 속성을 사용하기 어려워 길이 값을 하드코딩하였음

- 그 외에는 해당 속성을 모두 사용하였음

<br>

 **ConstraintLayout을 사용하지 않은 레이아웃**
 
- [ ] **CustomView를 위한 레이아웃**
 
	➡️ view_card_custom.xml

	➡️ view_botton_custom.xml

 - [ ] **ViewPager2의 아이템 레이아웃 (최상위 레이아웃의 가로세로가 match_parent가 아니면 예외가 발생하여 FrameLayout으로 해결)**

	➡️ item_round_info_card.xml

	➡️ item_card_detail.xml

<br>

**📌 A-1가 사용된 파일의 화면**

![readme1](https://user-images.githubusercontent.com/52772787/87803510-883f1180-c88d-11ea-95ee-c42f7d7532fd.png)
