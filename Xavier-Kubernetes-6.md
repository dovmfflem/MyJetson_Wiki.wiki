# Base System 구축하기 6

* worker 노드의 설정은 master노드와 동일하게 하지만 설치가 완료된 후 `kubeadm init`가 아닌 `kubeadm join`을 사용한다는 것에 차이가 있다.

* worker 노드에서 `sha256`의 긴 해쉬값을 적는것이 상당히 힘들다. 어쩔수 없는것 같은데 쉽게 하는 방법을 찾고 있다.
> `sudo kubeadm init` 에서 `>`를 사용해 파일로 결과값을 넣는 방법이 제일 유력한것 같다. 

* 만약 이전에 `kubeadm`을 사용한 적이 있고 단순 종료를 해서 설정파일들이 남아 아래와 같은 에러가 발생된다
```
$ sudo kubeadm init
[init] Using Kubernetes version: v1.14.3
[preflight] Running pre-flight checks
error execution phase preflight: [preflight] Some fatal errors occurred:
[ERROR FileAvailable--etc-kubernetes-manifests-kube-apiserver.yaml]: /etc/kubernetes/manifests/kube-apiserver.yaml already exists
[ERROR FileAvailable--etc-kubernetes-manifests-kube-controller-manager.yaml]: /etc/kubernetes/manifests/kube-controller-manager.yaml already exists
[ERROR FileAvailable--etc-kubernetes-manifests-kube-scheduler.yaml]: /etc/kubernetes/manifests/kube-scheduler.yaml already exists
[ERROR FileAvailable--etc-kubernetes-manifests-etcd.yaml]: /etc/kubernetes/manifests/etcd.yaml already exists
```
> 그렇다면 `sudo kubeadm reset`을 통해 초기화를 한번 시키면 재실행에 문제가 없을 것이다.

* Pod의 삭제
```
$ kubectl delete -f gpu-test.yaml
```
* Pod의 확인
```
$ kubectl get pods --all-namespaces
```

* Pod의 확인2
```
$ kubectl get pods
```
