* samba 패키지 설치
```
$sudo apt install samba
```

* samba 패스워드 설정 - 본인의 계정을 그대로 쓰는 것을 가정합니다.
```
$sudo smbpasswd -a keti
New SMB password:
Retype new SMB password:
Added user keti.
```
>keti은 본인의 계정명으로 바꾸시면 됩니다. 제 계정명은 keti입니다.

*samba config파일 수정 - /etc/samba/smb.conf 파일 수정
```
$sudo vi /etc/samba/smb.conf
```
```
#맨 밑에 추가, 위에 써있는 것을 참고합니다.
[keti]
    comment = keti shared foldee
    path = /home/keti
    valid users = keti
    browseable = yes
    guest ok = no
    read only = no
    create mask = 0777
```
* samba를 다시 시작 합니다.
```
$sudo /etc/init.d/samba-ad-dc restart
```

* 다른 pc에서 탐색기를 열고 주소에 `\\192.168.1.116\keti` 와 같이 \\[IP]\[계정] 으로 접속하면 계정과 비밀번호를 입력하고 접속됩니다.