# Base System 구축하기

***

* GUI를 disable 한다. GUI 모드가 기본으로 enable되어 있으며 기본적으로 시스템 리소스를 잡아먹기 때문이다.
```
sudo systemctl set-default multi-user.target
````
> 이렇게 하면 해당 디바이스는 텍스트모드, CLI(Command Line Interface)로 기본 부팅된다.
> 만약 되돌리고 싶다면 `graphical.target` 으로 변경하면 된다.

* 동작 모드를 최대전력 소비 모드로 변경한다.


