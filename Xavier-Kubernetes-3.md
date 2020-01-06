# Base System 구축하기 3

##Docker가 잘 설치되었고 GPU를 지원하는지 테스트한다.
* CUDA SDK 의 deviceQuery를 사용하여 GPU를 쿼리하는 Docker 이미지를 사용한다.
```
$docker run -it jitteam/devicequery ./deviceQuery
```

>실행하면 Docker이미지를 다운로드 받고 명령어가 실행되어 다음과 같은 화면이 출력된다. 
