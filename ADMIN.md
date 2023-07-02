# 관리자 모드
<br/>
<details><summary>admin 로그인</summary>
ID : admin <br/>
PW : 123
</details>

<br/>

---

<br/>

## admin 로그인
![admin 로그인](https://user-images.githubusercontent.com/119985173/236879062-3617044b-c3b1-4f07-8057-dda5eaa262ec.PNG)
```js
if($_SESSION['id']=="admin"){
			echo "<li>
			<p><a href='./adminmusicList.php'>
				음악 관리
			</a></p>
			</li>
			";
		}
		?>
```
> - **관리자모드로 설정해둔 아이디와 비밀번호로 로그인을 해야지만 메뉴에 음악관리가 생기도록 구현했습니다.**
> - **세션 값에 admin이 일치할 때만 음악 관리가 생깁니다.**
<br/>
 
## admin 음악관리
![admin 음악관리](https://user-images.githubusercontent.com/119985173/236879065-077d775a-9697-46f2-b9a1-287fd46b307e.PNG)
```js
[adminmusicList.php]

<?php
	session_start();
  $conn = mysqli_connect("#","#","#","#");
  $sql = "select * from musiclists order by musiclists.m_no desc LIMIT 30 ";
  $result = mysqli_query($conn, $sql);
  $list = "";
  $total= mysqli_num_rows($result);
  while($row=(mysqli_fetch_array($result))) {
    $list2 = "";
    $result2=mysqli_query($conn,$sql);
    foreach ($arr as $value) {
        if($row['kinds']=='$value'){
            $list2=$list2;
        }else{
            $list2.="<option value='{$value}'>{$value}</option>";
        };
    };
    $list = $list."
    <li class='adminli'>
        <form action='./process/music_update.php' method='post'>
            <input type='hidden' name='no' value='{$row['m_no']}'>
            <img class='album' src='{$row['photourl']}'>
            <h4><input type='text' name='title' value='{$row['title']}'></h4>
            <div class='subtitle'>
                <p><input type='text' name='name' value='{$row['name']}'></p>
                <select name='kinds'>
                    <option value='{$row['kinds']}'>{$row['kinds']}</option>
                    <?=$list2?>
                </select>
                <p><input type='number' name='date' value='{$row['date']}'></p>
            </div>
            <p class='light'><textarea name='contents' cols='150' rows='3'>{$row['contents']}</textarea></p>
            <button type='submit'>M</button>
        </form>
        
        <form action='./process/music_delete.php' method='post'>
            <input type='hidden' name='no' value='{$row['m_no']}'>
            <button type='submit'>X</button>
        </form>

    </li>
    ";
  }
	if(mysqli_num_rows($result)==0){
		$list= "<h5>검색 결과가 존재하지 않습니다.</h5>";
	}
?>
```

```js
[music_delete.php]

<?php
	$conn= mysqli_connect("localhost","hanyoko","gks2060!","hanyoko");
	$sql= "delete from musiclists where m_no={$_POST['no']}";
	$result = mysqli_query($conn, $sql);

	if($result){
	?>
	<script>
		alert("삭제 되었습니다.");
		history.back();
	</script>
	<?php
	}else{
		echo $sql;
	}
?>
```
> - **음악 관리 내에서 노래 제목 / 가수명 / 장르 / 발매일 / 설명 모두 수정 가능하도록 구현했습니다.**
> - **M 버튼을 누르면 동일한 데이터베이스에 수정하고자 하는 내용이 새롭게 저장되며 수정되도록 구현했습니다.**
> - **X 버튼을 누르면 `delete from musiclists where m_no={$_POST['no']}` 데이터베이스를 삭제하는 sql문이 실행되어 MySQL에 저장된 데이터베이스가 삭제됩니다.**