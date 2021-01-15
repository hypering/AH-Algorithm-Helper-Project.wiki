| 속성값                            | 설명                                                                                                          |
|-----------------------------------|---------------------------------------------------------------------------------------------------------------|
| application/x-www-form-urlencoded | 기본값으로, 모든 문자들은 서버로 보내기 전에 인코딩됨을 명시함.                                              |
| multipart/form-data               | 모든 문자를 인코딩하지 않음을 명시함. 이 방식은 <form> 요소가 파일이나 이미지를 서버로 전송할 때 주로 사용함.|  
 | text/plain                        | 공백 문자(space)는 "+" 기호로 변환하지만, 나머지 문자는 모두 인코딩되지 않음을 명시함.                         |  


변경 전 =>
     
     <form
        method="post"
        action={`${process.env.BASE_URL}/user/edit`}
      >    
변경 후 =>

    <form
        method="post"
        action={`${process.env.BASE_URL}/user/edit`}
        encType="multipart/form-data"
      >

encType 설정으로 이미지 데이터가 백엔드로 잘 넘어가서 이미지 업로드가 가능해졌다.

