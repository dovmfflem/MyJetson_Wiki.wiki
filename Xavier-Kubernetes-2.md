# Base System 구축하기 2
* Docker에서 런타임을 Nvidia런타임으로 변경한다. 파일의 위치는 /etc/docker/daemon.json 입니다.
```
$sudo vi /etc/docker/daemon.json
```
```
{
**  “default-runtime”: “nvidia”,**  
  “runtimes”: {
    “nvidia”: {
      “path”: “nvidia-container-runtime”,
      “runtimeArgs”: []
     }
   }
}
```
>추가된 부분은 볼드처리 했습니다. 기본 런타임을 변경하면 모든 Docker 명령어 및 모든 Docker 기반 도구가 GPU에 접근할 수 있게 됩니다.