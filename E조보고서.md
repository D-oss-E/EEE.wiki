1)Git/Github PR로 이름쓰기 실습
-실습과정설명 글 및 후기(소감)

Push하는 방법

Pull Request 방법
타겟 프로젝트의 저장소를 자신의 저장소로 Fork 한다. fork로 생성한 본인 계정의 저장소에서 clone or download 버튼을 누르고 표시되는 url을 복사한다. 터미널을 켠다. 자신의 컴퓨터에서 작업을 하기 위해서 Fork한 저장소를 로컬에 clone 한다. 로컬 저장소에 원격 저장소를 추가한다. 위 작업과 동일하게 github 저장소에서 clone or download 메뉴를 통해서 확인한 url을 사용한다. 자신의 로컬 컴퓨터에서 코드를 추가하는 작업은 branch를 만들어서 진행한다. 자신이 사용하는 코드 편집 툴을 활용하여 수정 작업을 진행한다. 작업이 완료되면, add, commit, push를 통해서 자신의 github repository에 수정사항을 반영한다. push 진행시에 branch 이름을 명시해주어야 한다. push 완료 후 본인 계정의 github 저장소에 들어오면 Compare & pull reqeust 버튼이 활성화 되어 있다. 해당 버튼을 선택하여 메시지를 작성하고 PR을 생성한다.

Rebase 하는 이유와 방법

Rebase를 사용하여 보기 좋은 히스토리를 만든다. commit을 역사의 한단위 '블럭'이라 하고 블럭들의 모임을 'tree'라 할 때 내가 쌓은 블럭을 잠시 빼고 기준이 되는 tree를 최신 업데이트 한 후에 그 위에 다시 내 블럭을 쌓아 올릴 때 쓸 수 있다.