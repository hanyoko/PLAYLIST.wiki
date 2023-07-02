# 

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

## 뮤직리스트
![뮤직리스트](https://user-images.githubusercontent.com/119985173/236879086-6fbd19ca-2d07-407e-8e91-df92c14027e0.PNG)

## 사용자의 뮤직리스트(담기 전)
![사용자의 뮤직리스트(담기 전)](https://user-images.githubusercontent.com/119985173/236879093-c02830eb-bcbc-41c8-a3d0-fb5ebfd4a072.PNG)

## 원하는 음악을 담았을 때
![원하는 음악을 담았을 때](https://user-images.githubusercontent.com/119985173/236879099-4c7e1e28-1ad9-47bf-9a80-f9059ff5aff7.PNG)

## 사용자의 뮤직리스트(담기 후)
![사용자의 뮤직리스트(담기 후)](https://user-images.githubusercontent.com/119985173/236879096-9597f68a-cc42-4766-bcf6-8e62f51e7168.PNG)

