# Base System 구축하기 4

* 고정 IP 설정을 위해 netplan.io를 설치합니다.
```
$sudo apt install netplan.io
```
>자세한 설명은 해당링크에서 확인한다. [https://netplan.io/examples#using-dhcp-and-static-addressing](https://netplan.io/examples#using-dhcp-and-static-addressing)

* 설정을 위한 yaml파일 작성
```
network:
 version: 2
 renderer: networkd
 ethernets:
  eth0:
   addresses: 
    - 10.0.0.116/24
   gateway4: 10.0.0.1
   nameservers:
    addresses: [1.1.1.1, 8.8.8.8]

```
> 제 설정을 참고하셔서 알맞는 IP를 고정 IP로 사용하시기 바랍니다. 쿠버네티스로 연결된 디바이스들의 IP를 연속으로 할당하는 것이 사용하기 편합니다.

