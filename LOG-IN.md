# 로그인을 위한 페이지들
<br/>

# YZA
<br/>
 
## YZA 시작화면
![YZA 시작화면](https://user-images.githubusercontent.com/119985173/236879075-e0ced4c0-3cbf-496b-93c4-9731f3674580.PNG)
> - #### 깔끔한 화면을 구현하고 싶다는 생각이 있어서 필요한 버튼만 출력되도록 했으며, 사용자가 필요한 활동을 클릭했을 때 나타나도록 구현했습니다.
<br/>
 
## YZA 로그인 전
![YZA 로그인 전](https://user-images.githubusercontent.com/119985173/236879068-19495748-ad81-42a3-b3aa-4b8f38248604.PNG)

```php
[index.php]

	<div id="wrap">
		<div class="main">
			<a href="main.php"><h1>YZA</h1></a>
			<button class="login">YZA</button>
			<div class="logdiv">
				<form action="./process/login_process.php" method="post">
					<input type="text" name="id" placeholder="ID" required>
					<input type="password" name="pw" placeholder="PASSWORD" required>
					<button type="submit">Log In</button>
				</form>
			</div>
			<script src="js/login.js"></script>
			<a href="./join.php"><button class="joinUs">Join Us</button></a>

			<?php
					session_start();
					if(isset($_SESSION['id'])){
				?>
				<script>
					document.querySelector(".logdiv").innerHTML = `
						<p class="logout"><?=$_SESSION['id']."님 안녕하세요."?></p>
						<form action="./process/logout_process.php" method="post">
							<button type="submit">Log out</button>
						</form>
						`;
				</script>
				<?php
					}
				?>
			<?php
					session_start();
					if(isset($_SESSION['id'])){
				?>
				<script>
					document.querySelector(".joinUs").style.display = "none";
				</script>
				<?php
					}
				?>
		</div>
	</div>
```
```js
[login.js]

let login= document.querySelector("button.login");
let logindiv= document.querySelector(".logdiv");
let div="";
login.addEventListener("click",function(){
	logindiv.classList.toggle("on");
})
```
```css
.logdiv{
	height: 0px;
	transition: .5s;
	overflow: hidden;
}
.logdiv.on{
	height: 200px;
}
```
> - #### 가장 위에 위치한 YZA를 클릭하면 Main 페이지로 이동하도록 구현했습니다. <br/>
> - #### 첫번째 버튼인 YZA를 클릭하면 Log In을 할 수 있도록, ID와 Password의 input 창과 Log In button이 나타납니다. <br/>
> - #### `index.php` 를 보면, class="logdiv" 안에 ID(input) / Password(input) / Log In(button)이 있지만 나타나지 않습니다. css의 `overflow: hidden` 을 사용해서 숨겨두었고, JS의 `addEventListener("click")` 에 `toggle` 기능으로 `.on` class를 입력했다가 삭제했다가 할 수 있도록 구현했습니다. <br/>
> - #### 가장 아래에 위치한 Join Us를 클릭하면 회원가입 페이지로 넘어가게됩니다. <br/>

<br/>

---
<br/>

# Join Us
<br/>
 
## 회원가입
![회원가입](https://user-images.githubusercontent.com/119985173/236879118-3afc38d4-a43a-493b-979d-697e46ef9dcc.PNG)
> - #### 항목으로는 아이디, 비밀번호, 비밀번호 확인, 이름, 휴대폰 번호, 주소 이렇게 생성해두었습니다.
<br/>

### 회원가입 정규표현식
```js


<script>
		let idChecking = false;
			async function idCh(){
				let useridInput = document.querySelector("#userid");
				try{
					const res = await fetch(`http://hanyoko.dothome.co.kr/playlist/process/idcheck_process.php?id=${useridInput.value}`);
					console.log(res);
					const result = await res.text();
					console.log(result);
					if(result=="yes"){
                        document.querySelector("#idtext").innerHTML = "이미 등록된 아이디입니다.";
                    }else {
                        document.querySelector("#idtext").innerHTML = "사용가능한 아이디입니다.";
                    }
					idChecking = true;
				}
				catch(e){
					console.log(e);
				}
			}
			//회원가입 체크
			let success = 0;
			function joinUsCh(){

				//비밀번호 체크
				let pw = document.getElementById("userPw").value;
				let pwCh = document.getElementById("userPwCh").value;

				if(pw !== pwCh){
					document.getElementById("pwError").innerHTML="";
					document.getElementById("pwChError").innerHTML="비밀번호가 동일하지 않습니다.";
					if(pw.search(/[0-9]/g) < 0 || pw.search(/[a-z]/g) < 0 || pw.search(/[A-Z]/g) < 0 || pw.search(/[!@#$%^&*]/g) < 0){
						document.getElementById("pwError").innerHTML="8자 이상으로 영대소문자, 숫자, 특수문자를 조합하여 입력해주세요.";
						return false;
					}else if(pw.search(/\s/) > 0) {
						document.getElementById("pwError").innerHTML="공백 없이 입력해주세요.";
						return false;
					}else {
						document.getElementById("pwError").innerHTML="확인되었습니다.";
						success += 1;
						successCh();
					}
					return false;
				}else{
					document.getElementById("pwError").innerHTML="";
					document.getElementById("pwChError").innerHTML="";
					if(pw.length < 8 || pw.search(/[0-9]/g) < 0 || pw.search(/[a-z]/g) < 0 || pw.search(/[A-Z]/g) < 0 || pw.search(/[!@#$%^&*]/g) < 0) {
						document.getElementById("pwError").innerHTML="8자 이상으로 영대소문자, 숫자, 특수문자를 조합하여 입력해주세요.";
						return false;
					}else if(pw.search(/\s/) > 0) {
						document.getElementById("pwError").innerHTML="공백 없이 입력해주세요.";
						return false;
					}else {
						document.getElementById("pwError").innerHTML="확인되었습니다.";
						document.getElementById("pwChError").innerHTML="확인되었습니다.";
						success += 1;
						successCh();
					}
				}

				//이름 체크
				let name = document.getElementById("userName").value;
				
				if(name.length <= 0){
					document.getElementById("nameText").innerHTML="이름을 입력해주세요.";
					if(name.search(/\s/) > 0){
						document.getElementById("nameText").innerHTML="공백 없이 입력해주세요.";
						return false;
					}
					return false;
				}else{
					document.getElementById("nameText").innerHTML="확인되었습니다.";
					success += 1;
					successCh();
				}

				//휴대폰 번호 체크
				let phone = document.getElementById("userPhone").value;

				if(phone.length < 11){
					document.getElementById("phoneText").innerHTML="휴대폰 번호를 다시 확인해주세요.(ex: 01012345678)";
					return false;
				}else if(phone.search(/\s/) > 0){
					document.getElementById("phoneText").innerHTML="공백 없이 입력해주세요.";
					return false;
				}else{
					document.getElementById("phoneText").innerHTML="확인되었습니다.";
					success += 1;
					successCh();
				}

				//주소체크
				let address = document.getElementById("userAddress").value;

				if(address.length <= 0){
					document.getElementById("addressText").innerHTML="주소를 다시 확인해주세요.";
					return false;
				}else if(address.search(/\s/) > 0){
					document.getElementById("addressText").innerHTML="공백 없이 입력해주세요.";
					return false;
				}else {
					document.getElementById("addressText").innerHTML="확인되었습니다.";
					success += 1;
					successCh();
				}
			
			}

			function successCh(){
				if(success == 5 && idChecking == true){
					return true;
				}
			}
		</script>
```
<br/>

## 아이디 중복체크(이미 등록된 아이디)
![아이디 중복체크(이미 등록된 아이디)](https://user-images.githubusercontent.com/119985173/236879098-5d3c550f-39ac-4f77-ad0b-a6a32025a0c6.PNG)
> - #### 데이터베이스와 연결해두어, 데이터베이스 내에 동일한 아이디가 있으면 "이미 등록된 아이디입니다." 라고 출력되도록 했습니다.
<br/>
 
## 아이디 중복체크(사용가능한 아이디)
![아이디 중복체크(사용가능한 아이디)](https://user-images.githubusercontent.com/119985173/236879097-94fc80f3-fece-451d-9a1d-3c6d04e6ff0a.PNG)
> - #### 데이터베이스 내에 존재하지 않는 아이디라면, "사용가능한 아이디입니다" 라고 출력되고 통과되도록 구현했습니다.
> - #### 조건이 통과되면, `success += 1;` 를 사용해서 1씩 올라가도록 했습니다.
<br/>
 
## 비밀번호 체크
![비밀번호 체크](https://user-images.githubusercontent.com/119985173/236879088-56c642be-e79f-4872-be90-57ae5d8c0bac.PNG)
> - #### 비밀번호는 정규표현식을 사용하여 규칙으로 8자 이상으로 영대소문자, 숫자, 특수문자를 조합하여 입력하도록 했습니다.
<br/>
 
## 비밀번호 확인 
![비밀번호 확인](https://user-images.githubusercontent.com/119985173/236879089-cda6a296-8514-473f-ade3-9de50d1119cf.PNG)
> - #### 비밀번호가 정규표현식 조건을 통과했으며, 동일하다면 "확인되었습니다" 라고 출력되도록 구현했습니다.
<br/>
 
## 이름 / 휴대폰 번호 / 주소 확인
![이름 확인](https://user-images.githubusercontent.com/119985173/236879102-0abb05f3-c654-436b-b8b5-562a90bb920b.PNG)
![휴대폰 번호 확인](https://user-images.githubusercontent.com/119985173/236879122-d11dc42f-f7f4-463c-843d-8200b3b3433d.PNG)
> - #### 이름, 휴대폰번호 그리고 주소는 입력하지 않는다면 "다시 확인해주세요" 라는 문구가 출력되도록 했고, 입력이 되었다면 정상적으로 통과되도록 구현했습니다.
<br/>
 
## 회원가입완료
![회원가입 완료](https://user-images.githubusercontent.com/119985173/236879115-55d2331a-1cc1-4807-97fc-f2cabf164678.PNG)
> - #### SUBMIT 버튼을 눌렀을 때, 모든 조건이 통과되어 `success`가 5가 되었으면 "환영합니다." 라는 알림창이 출력되도록 구현했습니다.
<br/>
 
---

<br/>
 
# Log In
<br/>
 
## 로그인 시도
![로그인 시도](https://github.com/hanyoko/PLAYLIST/assets/119985173/4ddc1af9-02e7-44d3-91c2-5adff72069c5)
> - #### 회원가입 했던 아이디와 비밀번호 입력
<br/>
 
## 아이디 또는 비밀번호 틀렸을 때
![틀렸을 때](https://github.com/hanyoko/PLAYLIST/assets/119985173/fac026eb-d1d3-4b90-af0c-1076445688d0)
> - #### 아이디 또는 비밀번호가 데이터베이스에 저장된 값과 틀리면, "아이디 또는 비밀번호가 틀렸습니다." 라는 알림창이 출력되도록 구현했습니다. 
<br/>
 
## 로그인 완료
![로그인 완료](https://user-images.githubusercontent.com/119985173/236879085-04ed54a8-8c1b-4cce-9db4-2ed0b448a014.PNG)
> - #### 입력한 아이디와 비밀번호가 데이터베이스와 일치하면 "로그인 되었습니다." 라는 알림창이 출력되도록 구현했습니다.
<br/>
 
## 로그인이 되어 있을 때
![로그인이 되어있을 때](https://github.com/hanyoko/PLAYLIST/assets/119985173/bb8ff0fe-949d-4b34-bb01-333a219a3b48)
```js
<?php
					session_start();
					if(isset($_SESSION['id'])){
				?>
				<script>
					document.querySelector(".logdiv").innerHTML = `
						<p class="logout"><?=$_SESSION['id']."님 안녕하세요."?></p>
						<form action="./process/logout_process.php" method="post">
							<button type="submit">Log out</button>
						</form>
						`;
				</script>
				<?php
					}
				?>
			<?php
					session_start();
					if(isset($_SESSION['id'])){
				?>
				<script>
					document.querySelector(".joinUs").style.display = "none";
				</script>
				<?php
					}
				?>
```
> - #### 로그인이 되어 있으면 저장된 아이디 값을 받아와서 `<p class="logout"><?=$_SESSION['id']."님 안녕하세요."?></p>` 에 담아줍니다.
> - #### 로그인 전에 출력되던 아이디와 비밀번호은 사라지고 "아이디님 안녕하세요." 라는 문구가 출력됩니다.
> - #### Join Us 버튼 역시 `display: none` 으로 사라지도록 구현했습니다.
<br/>
 
## 로그아웃 되었을 때
![로그아웃 되었을 때](https://user-images.githubusercontent.com/119985173/236879078-254d2cba-8ae6-40e1-ae60-74bb10d51a50.PNG)
> - #### Log out 버튼을 누르면 "로그아웃 되었습니다." 라는 문구가 출력됩니다.
<br/>
 

