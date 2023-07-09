# 🖥 메인 페이지

<br/>

# 📖 Menu

<br/>

## YZA 메인화면
![YZA 메인화면](https://user-images.githubusercontent.com/119985173/236879070-3e0cf877-e03d-4859-bf89-8b21c92fb97f.PNG)
```css
@keyframes opacityDiv {
	0%{
		opacity: 0;
	}
	100%{
		opacity: 1;
	}
}

.pade{
	position: absolute;
	top: 50%;
	left: 50%;
	transform: translate(-50%,-50%);
	width: 600px;
	height: 300px;
	overflow: hidden;
	transition: 2s;
	opacity: 0;
	animation: opacityDiv 3s 1s;
	animation-fill-mode: both;
}
```
> - **`@keyframes opacityDiv` 을 설정하고, `animation` 효과를 사용해서 YZA가 opacity가 커지며 천천히 나타나도록 구현했습니다.**
<br/>

```js
<?php
$conn= mysqli_connect("#","#","#","#");
$sql= "select * from member where id='{$_POST['id']}'";
$result= mysqli_query($conn,$sql);
if(mysqli_num_rows($result)==1){
	$row = mysqli_fetch_array($result);
	if($row['pw']==$_POST['pw']){
		session_start();
		$_SESSION['id']=$_POST['id'];
	}else{
	?>
	<script>
		alert("아이디 또는 비밀번호가 틀렸습니다.");
		history.back();
	</script>
	<?php	
	}
	if(isset($_SESSION['id'])){
	?>
	<script>
		alert("로그인 되었습니다.");
		location.href="/playlist/main.php"
	</script>

	<?php
		echo "로그인 되었습니다.";
	}
}else{
	?>
	<script>
		alert("비밀번호를 틀렸습니다.");
		history.back();
	</script>
	<?php	
}

?>
```
> - **로그인에 성공하면 자동으로 Main 페이지로 넘어갑니다.**
> - **`location.href="/playlist/main.php` 로그인에 성공 시 `main.php` 로 넘어가도록 구현했기때문 !**
> - **mousewheel 이벤트를 활용하여 마우스를 드래그 했을 때 한페이지씩 이동하도록 구현했습니다.**
<br/>
 
```js
const menu= document.querySelector(".menu");
const Lp= document.querySelector(".Lp");
Lp.addEventListener("click",function(){
	menu.classList.add("on");
})


const menuClose = document.querySelector(".menu_close");
menuClose.addEventListener("click",function(){
	menu.classList.remove("on");
})
```
```css
@keyframes rotate365 {
	0%{
		transform: rotate(0deg);
	}
	100%{
		transform: rotate(360deg);

	}

}

section .Lp{
	position: fixed;
	top: 0;
	right: 0;
	width: 200px;
	height: 200px;
	text-align: center;
	background: url(../images/Vinyl-PNG-Picture.png) center center no-repeat;
	background-size:contain;
	display: flex;
	justify-content: space-around;
	transition: 1s;
	animation: rotate365 2s linear infinite;
	cursor: pointer;
	z-index: 2;
}
```
> - **LP판이 정지한 상태로 있는 것보다 LP판을 재생시킬 때처럼 돌아가는 것이 시각적으로 더 좋을 것 같다는 생각에 `@keyframes rotate365` 를 이용해서 LP판이 계속 돌아가는 효과를 구현해보았습니다.**
> - **오른쪽 상단에 위치한 LP판을 클릭하면 오른쪽에서 메뉴가 나타나고, X를 누르면 사라지도록 구현했습니다.**
<br/>
 
## 로그아웃 상태의 메뉴
![로그아웃 된 메뉴](https://user-images.githubusercontent.com/119985173/236879080-5ca6abe8-7115-4969-a575-0930d732ad71.PNG)
```js
<?php
				session_start();
				if($_SESSION['id']){
					echo "<li>
					<p><a href='./mymusic_list.php?id='{$_SESSION['id']}'>
						{$_SESSION['id']}의 MUSIC
					</a></p>
					</li>
					";
				}
				?>
```
> - **로그인이 되기 전에는 개인의 플레이리스트가 메뉴에 존재하지않습니다.**
> - **SESSION에 id값이 담겨있어야만 "id의 MUSIC"이라는 목록이 생성됩니다.**
<br/>
 
## 로그인 상태의 메뉴
![로그인 된 메뉴](https://user-images.githubusercontent.com/119985173/236879083-d00fafd8-ee50-40c5-b7eb-0c355a2a1b85.PNG)
> - **"test"라는 아이디로 로그인 했기 때문에, test의 MUSIC이라는 메뉴 목록이 생긴 것을 확인할 수 있습니다.**
> - **메뉴의 목록으로는 메인 / 나만의 음악 리스트 / 음악 업로드 / 전체 음악 리스트 가 있습니다.**
<br/>

---

<br/>

# 💻 Main
<br/>
 
##  YZA 설명
![YZA 설명](https://user-images.githubusercontent.com/119985173/236879072-77b70b5b-e11f-4861-a8c4-8ba2f9e0da44.PNG)
> - **YZA에 대한 설명을 간락하게 작성해보았습니다.**
<br/>
 
## 음악감상
![음악 감상](https://user-images.githubusercontent.com/119985173/236879100-302e2995-5ecb-49d0-bd3c-ba62465c6d13.PNG)
> - **플레이리스트 컨셉에 맞도록 음악을 감상해볼 수 있는 파트를 만들었습니다.**
> - **재생버튼을 누르면 음악이 재생됩니다.**
<br/>
 
## 전체 노래 목록
![전체 노래 목록](https://user-images.githubusercontent.com/119985173/236879107-245d3d1f-931c-42f3-b9bb-648444449ea4.PNG)
```js
<?php
			$str="";
			foreach ($arr as $value) {
				$str0="";
				$sql= "select * from musiclists where kinds='{$value}' LIMIT 2 ";	
				$result= mysqli_query($conn, $sql);
							
				while($row=mysqli_fetch_array($result)){
					$str0.="<li>
						<div class='album'>
							<img src='{$row['photourl']}'>
						</div>
						<div class='content'>
							<h4>{$row['title']}</h4>
							<p>{$row['name']}</p>
							<p>{$row['date']}</p>
							<p class='light'>{$row['contents']}</p>
						</div>
					</li>";
				}

				$str.="<div class='kind off'>
				<p>{$value}</p>
					<div class='kindBg'>
						<div class='kindDesc'>
							<ul>".$str0."</ul>
						</div>
					</div>
				</div>";
			}		
		?>
		
		<section class="mainSec">
			<div class="purplediv">
				<h1>What's your favorite?</h1>
			</div>
			<div class="kinds">
				<?=$str?>
			</div>

			<script>
				const kinds=document.querySelectorAll(".kinds .kind");
				for (let i = 0; i < kinds.length; i++) {
					kinds[i].addEventListener("click",function(){
					kinds[i].classList.toggle("off");
					kinds[i].classList.toggle("on");
				});
				}
			</script>
		</section>		
	</div>
```
> - **홈페이지 내에 등록되어 있는 전체 음악을 확인할 수 있는 부분을 구현했습니다.**
> - **앨범 종류로는 K-POP / POP / CLASSIC / ROCK / JAZZ / HIPHOP 6가지로 구분해두었습니다.**
<br/>
 
## 클릭한 앨범들
![클릭한 앨범들](https://user-images.githubusercontent.com/119985173/236879113-c8f38ee6-ff6a-47db-b981-a4216c821174.PNG)
> - **확인하고자 하는 앨범을 클릭하면 앨범이 열리며 최대 2개의 대표 음악이 설명과 함께 펼쳐집니다.**
> - **앨범의 크기에 맞게 자동적으로 공간 조절이 됩니다.**
<br/>
 
## 전체 앨범 클릭
![전체 앨범 클릭](https://user-images.githubusercontent.com/119985173/236879111-bfa73c95-9a36-4bb2-9987-6e2c2cabbaf5.PNG)
> - **전체 앨범을 클릭한 모습입니다.**
> - **한 페이지에 채워질 수 있도록 크기와 간격을 조절해서 깔끔하게 정리될 수 있도록 구현해보았습니다.**
<br/>
 