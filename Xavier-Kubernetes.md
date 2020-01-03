# 베이스 시스템 구축하기
* GUI를 disable 한다. GUI 모드가 기본으로 enable되어 있으며 기본적으로 시스템 리소스를 잡아먹기 때문이다.
{.Bash}
    sudo systemctl set-default multi-user.target
