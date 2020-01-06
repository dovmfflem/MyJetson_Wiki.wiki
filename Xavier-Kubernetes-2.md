# Base System 구축하기 2
* Kubernetes는 Swap 메모리가 있으면 설치 혹은 동작되지 않습니다. 따라서 Swap메모리를 비활성화 시켜야 하는데 이 동작은 재부팅이 되면 다시 Swap메모리가 활성화 되어 재부팅시 다시 실행해야 합니다.
```
$sudo swapoff -a
```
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

* 설치된 패키지를 최신버전으로 업데이트 합니다.
```
$sudo apt update
$sudo apt dist-upgrade
```

* sudo 없이 Docker 명령을 사용하려면 Docker 그룹에 현재 사용자를 추가해야 합니다. (참고:[https://docs.docker.com/install/linux/linux-postinstall/](https://docs.docker.com/install/linux/linux-postinstall/))
```
$sudo groupadd docker
$sudo usermod -aG docker $USER
$newgrp docker
```
* 이후 재부팅을 하면 Text 모드로 부팅됩니다.