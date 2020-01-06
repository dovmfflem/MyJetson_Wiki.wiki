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
