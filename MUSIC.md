# 🎵 MUSIC
<br/>
 
## 음악 등록하기
![음악 등록하기](https://user-images.githubusercontent.com/119985173/236879101-2d6647ff-7a5d-4036-81c5-123a62964032.PNG)
```js
<?php
    $file = $_FILES['photourl'];
    // var_dump($file);
    move_uploaded_file($file['tmp_name'], "../images/{$file['name']}");
    $conn= mysqli_connect("#","#","#","#");
    $imgurl= $file['tmp_name']==''? "/playlist/images/album/default.jpg": "/playlist/images/album/{$file['name']}";

    $date = substr($_POST['date'], 0, 4 );
    $sql = "insert into musiclists(title,name,date,kinds,contents,photourl)
    values('{$_POST['title']}','{$_POST['artist']}',{$date},'{$_POST['kinds']}','{$_POST['contents']}','{$imgurl}')"; 
    $result = mysqli_query($conn, $sql);
    // header("Location:../music_list.php");
    if($result){
        echo "성공";
        header("Location:../music_list.php");
    }else {
        echo $sql;
    }
?>
```
> - **음악 등록하기에서는 `<input type="text" name="title" id="title" required>` 와 같이 `required` 속성을 활용하여 빈칸을 채울 수 있도록 구현했습니다.**
> - **각 `input` 에 입력된 내용이 정상적으로 입력되면 성공을 `echo` 하고 music list로 이동하도록 했습니다.**
> - **만약, 앨범 사진을 등록하지 않는다면 default 값이 될 사진을 지정해두었습니다.**
<br/>
 
## 뮤직리스트
![뮤직리스트](https://user-images.githubusercontent.com/119985173/236879086-6fbd19ca-2d07-407e-8e91-df92c14027e0.PNG)
> - **등록되어있는 모든 음악이 출력되도록 했습니다**
> - **왼쪽 상단에 있는 각 장르가 적힌 `music_nav`를 통해 장르 별로 구분할 수 있도록 구현했습니다.**
> - **검색창을 통해 노래를 검색할 수 있습니다.**
> - **각 노래 하단에 위치한 카트를 클릭하면 사용자의 뮤직 리스트에 노래가 담깁니다.**
### K-POP
![K-POP](https://github.com/hanyoko/PLAYLIST/assets/119985173/80860e77-7f6b-4d1f-aed3-3650618df72b)
### JAZZ
![JAZZ](https://github.com/hanyoko/PLAYLIST/assets/119985173/02a974bd-58d6-4ad5-bd82-6d129e2c86d5)
> - **장르 중 하나를 클릭하면 값에 알맞은 노래만 출력되도록 했습니다.**
<br/>
 
## 뮤직리스트 검색
### 가수 검색
![newjeans](https://github.com/hanyoko/PLAYLIST/assets/119985173/7aec9055-3fa0-4fe5-86cd-b28bc10f6c5c)
### 제목 검색
![사랑앓이](https://github.com/hanyoko/PLAYLIST/assets/119985173/e2bb0c20-4562-47ab-a3cd-e9bc5b6804c0)
### 장르 검색
![hippop](https://github.com/hanyoko/PLAYLIST/assets/119985173/665545ab-0667-4d93-af9f-987d6fbeb8e9)
> - **MUSIC LIST 글자 아래에 위치한 검색창을 활용하여 노래 제목을 검색할 수 있습니다.**
> - **제목 뿐만 아니라 장르나 가수명을 검색해도 값에 맞는 노래가 출력됩니다.**
<br/>
 
## 사용자의 뮤직리스트(담기 전)
![사용자의 뮤직리스트(담기 전)](https://user-images.githubusercontent.com/119985173/236879093-c02830eb-bcbc-41c8-a3d0-fb5ebfd4a072.PNG)
> - test 아이디를 가진 사용자가 원하는 노래를 담기 전이기에 플레이리스트가 비어있는 상태입니다.
<br/>
 
## 원하는 음악을 담았을 때
![원하는 음악을 담았을 때](https://user-images.githubusercontent.com/119985173/236879099-4c7e1e28-1ad9-47bf-9a80-f9059ff5aff7.PNG)
```js
<?php
    $conn = mysqli_connect("#","#","#","#");
		session_start();
    $sql = "insert into musiccart(c_no,memberid)
    values('{$_POST['no']}','{$_SESSION['id']}')"; 
    $result = mysqli_query($conn, $sql);
    if($result){
				?>
				<script>
					alert("음악을 My Music에 담았습니다.");
					history.back();
				</script>
				<?php
    }elseif($_SESSION['id']==''){
				?>
				<script>
					alert("로그인 후에 이용하실 수 있는 기능입니다.");
					location.href="../index.php";
				</script>
				<?php
		}else {
        echo $sql;
    }
?>
```
> - **원하는 노래를 담으려고 할 때, 세션 id 값이 존재하면 id에 선택한 노래가 담기며 플레이리스트가 생성됩니다.**
> - **플레이리스트를 생성할 때, 로그인 상태라면 "음악을 my music에 담았습니다." 라는 알림창을 구현합니다.**
> - **플레이리스트를 생성할 때 로그아웃 상태라면 "로그인 후에 이용하실 수 있는 기능입니다." 라는 알림창을 구현합니다.**
<br/>
 
## 사용자의 뮤직리스트(담기 후)
![사용자의 뮤직리스트(담기 후)](https://user-images.githubusercontent.com/119985173/236879096-9597f68a-cc42-4766-bcf6-8e62f51e7168.PNG)
> - **나만의 플레이리스트에 담긴 노래는 하트 또는 장바구니 카트는 표시되지않습니다.**
> - **나만의 플레이리스트도 앨범 목록을 통해 값에 맞게 출력되도록 할 수 있습니다.**
<br/>
 