# Base System 구축하기

* GUI를 disable 한다. GUI 모드가 기본으로 enable되어 있으며 기본적으로 시스템 리소스를 잡아먹기 때문이다.
```
$sudo systemctl set-default multi-user.target
````
> 이렇게 하면 해당 디바이스는 텍스트모드, CLI(Command Line Interface)로 기본 부팅된다.
> 만약 되돌리고 싶다면 `graphical.target` 으로 변경하면 된다.


* 동작모드를 최대 전력 소비모드로 바꾸고 Fan 모드를 quiet에서 cool로 변경한다. quiet모드일때는 뜨거워질때까지 동작하지 않는데 cool로 해야 계속 시원한 상태로 있는다.
```
$sudo nvpmodel -m 0 -d cool
```
-q 옵션으로 설정을 확인해본다
```
$sudo nvpmodel -q
NV Fan Mode:cool
NV Power Mode: MAXN
0
```
* 추가로 최대성능을 발휘하고 싶으면 `jetson_clocks`를 실행한다. 이 명령어는 DVFS를 동작하지 않게 만들어 최대 성능을 발휘한다. 기본모드, nvpmodel -m 0, jetson_clocks 순으로 성능이 빨라진다.
```
$sudo jetson_clocks
```