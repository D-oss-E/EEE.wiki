# 1)Git/Github PR로 이름쓰기 실습
-실습과정설명 글 및 후기(소감)

## Push하는 방법

push는 마지막으로 커밋한 사항을 git repository 에 올리겠다는 뜻입니다. push가 안되면 원격 서버에 변경사항이 저장되지 않습니다.
다시말해, 프로젝트를 공유하고 싶을 때 리모트 저장소에 Push할 수 있습니다. 
이 명령은 git push [리모트 저장소 이름] [브랜치 이름]으로 단순합니다. commit 까지만 실행했다면 현재의 변경 내용은 아직 로컬 저장소의 HEAD 안에 머물고 있을 것입니다. 이제 이 변경 내용을 원격 서버로 올리기 위해 아래 명령을 실행합니다.
위 명령어 중 origin과 master는 각각 리모트 저장소와 브랜치를 의미합니다.
또한 -u는 원격저장소로부터 업데이트를 받은 후 push를 한다는 의미입니다.
 Clone한 사람이 여러 명 있을 때, 다른 사람이 Push한 후에 Push하려고 하면 Push할 수 없기 때문에 먼저 다른 사람이 작업한 것을 가져와서 머지한 후에 Push할 수 있습니다.
그리고 다른 브랜치를 발행하려면 master를 원하는 브랜치 이름으로 바꿔주어야 합니다.
뭔가 변경될 때마다 해야 할 일은 간단히 다음과 같을 것입니다.
pull -> commit -> push

## Pull Request 방법

타겟 프로젝트의 저장소를 자신의 저장소로 Fork 한다. fork로 생성한 본인 계정의 저장소에서 clone or download 버튼을 누르고 표시되는 url을 복사한다. 터미널을 켠다. 자신의 컴퓨터에서 작업을 하기 위해서 Fork한 저장소를 로컬에 clone 한다. 로컬 저장소에 원격 저장소를 추가한다. 위 작업과 동일하게 github 저장소에서 clone or download 메뉴를 통해서 확인한 url을 사용한다. 자신의 로컬 컴퓨터에서 코드를 추가하는 작업은 branch를 만들어서 진행한다. 자신이 사용하는 코드 편집 툴을 활용하여 수정 작업을 진행한다. 작업이 완료되면, add, commit, push를 통해서 자신의 github repository에 수정사항을 반영한다. push 진행시에 branch 이름을 명시해주어야 한다. push 완료 후 본인 계정의 github 저장소에 들어오면 Compare & pull reqeust 버튼이 활성화 되어 있다. 해당 버튼을 선택하여 메시지를 작성하고 PR을 생성한다.

## Rebase 하는 이유와 방법

Rebase를 사용하여 보기 좋은 히스토리를 만든다. commit을 역사의 한단위 '블럭'이라 하고 블럭들의 모임을 'tree'라 할 때 내가 쌓은 블럭을 잠시 빼고 기준이 되는 tree를 최신 업데이트 한 후에 그 위에 다시 내 블럭을 쌓아 올릴 때 쓸 수 있다.

## troubleshooting 사례 설명

clone에서 Fork한 후 README 파일을 열어 각자의 이름을 저장하는 과정에서 도중에 clone의 파일이 바뀌어 문제가 있었다. 
```c
$ git remote –v
$ git remote add upstream https://github.com/D-oss-E/EEE
$ git fetch upstream master
$ git reset --hard upstream/master
$ ls
$ git push origin develop -d\
$ git push origin develop –f
```
로 해결할 수 있었다.

## 소감

 생소한 주제로 프로그래밍을 해서 어려웠지만 이번 SW캠프를 통해 새로운 프로그래밍 방법을 알게 되어 좋았다. 나중에 취업 후 기회가 생기면 이 프로그램을 유용하게 사용할 수 있을 것 같다. 프로그래밍을 하면서 오류도 많이 났지만 강사님과 조교님의 친절한 설명 덕분에 오류가 잘 해결되었고 협력 프로그래밍의 유용성에 대해 알게되었다. 익숙해진다면 아주 편리하게 자주 이용할 것이다. 


# 2)uftrace 프로젝트 소개

## uftrace란?

uftrace는 C/C++로 작성된 프로그램의 실행을 추적하고 분석하는 것이다.
리눅스 프로그램으로 작성하고 리눅스의 frace 프레임 워크에 영향을 받았으며 사용자 공간 프로그램을 지원한다.

## virtualbox + ubuntu server 세팅법

virtualbox를 install한 후 새로만들기 버튼을 이용해서 Linux-Ubuntu(64bit)로 가상 머신을 설정한다.
메모리 크기를 1096MB로 설정한 후 파일 위치를 ubuntu로 크기를 2GB 설정한다.
계정 생성 후 로그인하고, 저장소를 ubuntu로 설정한다.

## uftrace 설치방법

다음과 같이 빌드한다.
```Linux
$ make
$ sudo make install
$ gcc -pg <program>
$ uftrace <command> <options> <program>
```

## uftrace 사용법

uftrace와 함께 해당 프로그램 실행한 후 실행 결과를 데이터로 저장하고, 저장된 데이터를 분석한다.

`record`: 프로그램을 실행하고 추적 데이터를 저장한다.

`report`: 추적 데이터의 성능 통계를 보여준다.

`info`: 추적 데이터의 시스템 및 프로그램 정보를 보여준다.

`script`: 기록된 추적 데이터에 대한 스크립트를 실행한다.

`graph`: 추적 데이터에서 함수 호출 그래프를 보여준다.

`dump`: 하위 레벨 추적 데이터를 표시한다.

# uftrace osseu17 실습 설명

기록된 데이터를 사용한다.
```Linux
$ cd uftrace.data.nmap_nmap.org/
```

기록된 cmdline을 확인한다.
```Linux
# cmdline : uftrace record -t 5us -d uftrace.data.nmap_nmap.org ./nmap nmap.org 
```

중요하지않으니 무시하고 넘어간다.
```Linux
 [ 7673] | _GLOBAL__sub_I__ZN3DNS7Factory13progressiveIdE() {
 7.245 us [ 7673] | open();
 21.938 us [ 7673] | read();
 59.669 us [ 7673] | } /* _GLOBAL__sub_I__ZN3DNS7Factory13progressiveIdE */
 6.125 us [ 7673] | _GLOBAL__sub_I__Z16set_program_namePKc();
 [ 7673] | _GLOBAL__sub_I_o() {
 5.718 us [ 7673] | NmapOps::NmapOps();
```


 