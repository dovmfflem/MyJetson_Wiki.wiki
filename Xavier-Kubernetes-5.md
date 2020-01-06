# Base System 구축하기 5

* kubernetes 설치
```
# 필요 패키지를 설치한다.
$ sudo apt-get install apt-transport-https curl -y

# gpg key를 가져와서 등록한다.
$ curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -

# sources.list.d에 kubernetes.list를 등록한다.
$ echo "deb https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee -a /etc/apt/sources.list.d/kubernetes.list

# 패키지 내역을 업데이트한다.
$ sudo apt-get update

# Kubernetes 패키지를 설치한다.
$ sudo apt-get install -y kubelet kubeadm kubectl kubernetes-cni
```

* `sudo kubeadm init`로 kubenetes를 시작하기 전 docker.service를 enable한다. (하지 않으면 warning 발생)
```
$sudo systemctl enable docker.service
$sudo kubeadm init
```
> [WARNING IsDockerSystemdCheck]: detected "cgroupfs" as the Docker cgroup driver. The recommended driver is "systemd". Please follow the guide at https://kubernetes.io/docs/setup/cri/
Warning이 발생했다. 관련 내용을 찾아보면 cgroup driver를 systemd로 교체하면 된다.
참고한 블로그 : [https://blog.naver.com/weplayicecream/221498635944](https://blog.naver.com/weplayicecream/221498635944)
```
$sudo vi /lib/systemd/system/docker.service
```
>> ExecStart=/usr/bindockerd -H fd:// --containerd=/run/containerd/containerd.sock을 아래의 내용으로 바꾼다.
ExecStart=/usr/bin/dockerd --exec-opt native.cgroupdriver=systemd
수정한 후 docker를 재시작해줍니다
```
$ sudo systemctl daemon-reload
$ sudo systemctl restart docker
$ sudo docker info | grep -i cgroup
```

* kubeadm init이 종료되면 join할 수 있는 명령어와 긴 토큰이 나온다. 이걸 그대로 다른 노드에 입력하면 지금 설정한 Master 노드와 연결된다.