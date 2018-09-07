## 용어 정의
- local : 로컬 저장소
- remote : 원격 저장소
- target 브랜치 : 마크업 작업물 전달 시 pull/push 대상 브랜치

※ 브랜치(branch)란 : https://backlog.com/git-tutorial/kr/stepup/stepup1_1.html
## 현재 운용중인 git 프로세스
- <span style="color:#e11d21"><strong>퍼블리셔 local : </strong></span> 담당 개발자 remote pull > 작업 > commit > push
- <span style="color:#0052cc"><strong>개발자 local : </strong></span> remote pull > 작업 > commit > push (to remote)
- <span style="color:#0052cc">**개발자 remote**</span> : merge request <span style="color:#009800">=> 메인 저장소에 병합</span>

## 이슈
-  **잦은 파일 충돌** : (퍼블리셔) pull 명령어 실행 시, 파일 충돌이 잦아 작업물 전달에 어려움이 있음
=> 현재 퍼블리셔의 local 에서는 1개의 master 브랜치를 사용 중이며,
이곳에서 각 담당 개발자들의 소스를 그때그때마다 pull 하는 구조 (개발자별로 master 브랜치 내용이 상이하기때문에 충돌이 날 수 밖에 없음)
- **병렬 작업의 어려움** : 현재 master 브랜치 1개만 사용하고 있어 프로젝트(담당 개발자)가 다른 경우 병렬로 작업하기 어려움

## 신규 운용 정책
![](https://user-images.githubusercontent.com/13867024/45209834-ee899f00-b2c8-11e8-8c0d-ed6260f5cfad.PNG)
* ⓐ 메인 저장소 Fork : 메인 저장소를 Fork 하여 리모트 저장소를 생성합니다.

* ⓑ 협업용 브랜치 생성 : 퍼블리셔와 개발자가 협업해야 하는 프로젝트인 경우 각 담당 <span style="color:#0052cc">**개발자**</span>는 신규 브랜치를 생성합니다.

* ⓒ pull/push : <span style="color:#e11d21">**퍼블리셔**</span>는 담당 개발자가 생성한 브랜치에서(로) pull/push 합니다.

* ⓓ 브랜치 스위칭 : A, B브랜치를 스위칭하며 작업 가능합니다.

* ⓔ 작업물 병합 : <span style="color:#0052cc">**개발자**</span>는 퍼블리셔가 push한 내용을 master 브랜치에 병합해줍니다.
<span style="color:#0052cc">※ 위 과정에서 생긴 충돌 이슈는 각 개발자가 해결합니다.</span>

* ⓕ 최종 결과물 병합 요청 (메인 저장소) : <span style="color:#0052cc">**개발자**</span>는 최종 결과물을 메인 저장소로 merge request 합니다.

## Settings
## <span style="color:#e11d21">퍼블리셔</span> : git 설정 (최초 설정)
참고 : https://git-scm.com/book/ko/v2/Git-도구-Reset-명확히-알고-가기
1. local 저장소 생성 (기존 데이터가 존재한다면 초기화 후 새롭게 설정)
```
git init
```
2. 작업자 정보 등록
```
git config –local user.name ‘마크업담당자 영문명’
git config –local user.email ‘마크업담당자 메일주소’
```
3. 담당 개발자의 remote 연결 <span style="color:#e11d21">(개발자가 추가될 때마다 실행)</span>
```
git remote add [별칭] [reomte git url]
```
ex) [@서윤아](dooray://1387695619080878080/members/1601495518076222425 "member")저장소 연결
```
[pubDev@isddb godo-50.13]$ git remote add devA https://seoyoonah@git.godo.co.kr/seoyoonah/godo-50.13.git
```
4. remote 연결 확인
```
git remote -v
```
![image.png](/files/2278238186916049383)
## <span style="color:#e11d21">퍼블리셔</span> : 작업 직전 설정
- remote 소스 당겨받기 (개발자 저장소의 브랜치를 반영해주어야 하기 때문에 꼭 해당 과정을 거쳐야 합니다.)
```
git pull [remote 명]
```
ex) 연결한 devA의 reomte 소스 당겨받기
```
[pubDev@isddb godo-50.13]$ git pull devA
```
※ 해당 과정에서 pull 이 잘 받아지지 않는 경우,(작업내역 혼재) reset 시킨다.
```
git reset --hard HEAD
```
<span style="color:#e11d21">(위 명령어는 현재 브랜치의 마지막 커밋으로 되돌아가는 행위)</span>

## <span style="color:#0052cc">개발자A</span> : 협업용 브랜치 생성
- 마크업 작업 전, 담당개발자는 퍼블리셔가 pull/push 할 target 브랜치를 생성해주어야 합니다.
```
git branch [브랜치명(별칭)]
```
ex) 개발자의 remote에 markup_A라는 브랜치 생성 (신규로 파일이 생성되는 경우, 해당 브랜치에는 생성한 파일이 포함되어있어야 합니다.)
```
[developer@isddb godo-50.13]$ git branch markup_A
```

## <span style="color:#e11d21">퍼블리셔</span> : 브랜치 checkout
- (협의필요) 해당 내용이 복잡하다면 이 과정은 개발 담당자가 셋팅해줍니다.
- target 브랜치가 생성되면 퍼블리셔도 로컬에 브랜치를 생성하며 동시에 target 브랜치를 checkout 합니다.
```
git checkout -b [local 브랜치명] [remote명]/[remote 브랜치명]
```
ex) 'developerA'라는 별칭으로 target 브랜치를 checkout 받으며 로컬 브랜치를 생성합니다.
```
[pubDev@isddb godo-50.13]$ git checkout -b devloperA devA/markup_A
```
- 브랜치가 잘 생성되었는지 확인합니다.
```
git branch
```
![image.png](/files/2278238842624462877)

- 해당 브랜치에서 작업을 진행하면 됩니다. (pull > commit > push)

## (시뮬레이션) 현재 A프로젝트 진행 중인데, 갑자기 B프로젝트 작업을 해야하는데요? 
: A프로젝트 개발자 ≠ B프로젝트 개발자 (즉, pull/push의 대상이 되는 target 브랜치가 상이)

- 현재는 A브랜치에서 작업 진행 중 인데, <span style="color:#0052cc">중간에 다른 개발자(B)의 소스를 받아 작업을 해야하는 경우</span>를 설명합니다.
- 개발자B의 git remote 까지는 등록이 되어있다고 가정합니다.

- 개발자B는 브랜치를 생성합니다.
```
git branch [브랜치명(별칭)]
```
```
[developer@isddb godo-50.13]$ git branch markup_B
```
- 생성된 target 브랜치를 퍼블리셔 계정에서 로컬에 생성하며 동시에 checkout 합니다.
```
git checkout -b devloperB(별칭) devB/markup_B
```
- 브랜치가 잘 생성되었는지 확인합니다.
```
git branch
```
![image.png](/files/2280291668951426463)
- 해당 브랜치에서 작업을 진행하면 됩니다. (pull > commit > push)

## 브랜치 스위칭 (:writing_hand:중요)
: 각 개발자별로 생성한 브랜치를 스위칭하며 작업이 가능합니다. 
※ 프로젝트를 1개 이상 진행하는 경우, <span style="color:#e11d21">현재 위치한 브랜치를 반드시 확인하여 pull/push를 해야합니다.</span>
**만약 push 대상이 아닌 브랜치로 push를 하였다면 개발자에게 인지시켜주어야 합니다.**
```
git checkout [로컬 브랜치명]
```
ex) 개발자A 브랜치에서 작업하는 도중에 개발자B 브랜치로 스위칭하기
[스위칭 전] 개발자A 브랜치에 위치
![image.png](/files/2280368815589045269)
![image.png](/files/2280370027299551650)
=> A 브랜치에 존재하는 파일 내역


[스위칭 후] 개발자B 브랜치로 스위칭
```
[pubDev@isddb git-test]$ git checkout developerB
```
![image.png](/files/2280369090915548247)
![image.png](/files/2280371146535842738)
=> B 브랜치에 존재하는 파일 내역

**∴ A브랜치와 B브랜치에 있는 파일이 상이함을 확인 할 수 있음**

## stash
<span style="color:#e11d21">※ 작업내역이 남아있는 상태에서 브랜치를 스위칭 했을 때, 에러가 날 수 있습니다! 그런경우 스태시를 활용하면 됩니다.</span>
참고 : https://backlog.com/git-tutorial/kr/stepup/stepup1_3.html
- test.txt 파일을 수정한 상태
![image.png](/files/2291088363532556409)
- 작업내역을 임의의 공간에 담아두기
```
git stash
```
![image.png](/files/2291088743383421652)

- 작업내역 꺼내기
```
git stash pop
```
![image.png](/files/2291088885239151659)
## commit
: 작업이 완료된 후 작업 내역을 커밋합니다. (기존과 동일)
```
git commit -m '#100 Promotion'
```


## push
: commit 후, 개발자의 remote 브랜치로 push 합니다.
```
git push [remote명] [local 브랜치명]:[remote 브랜치명]
```
ex) 개발자B의 markup_B 브랜치로 로컬 브랜치(developerB) push
```
[pubDev@isddb godo-50.13]$ git push devB developerB:markup_B
```

## merge
: 각 개발자는 퍼블리셔가 push 한 내용을 origin/master로 병합합니다.
![image.png](/files/2280302942547986792)
※ merge > pull request 시, 체크박스가 디폴트로 체크되어있습니다. (병합하면서 해당 브랜치를 삭제하겠다는 뜻)
<span style="color:#e11d21">브랜치를 병합 후에도 사용하려면 체크를 해제해야합니다.</span>

## pull
: 프로젝트가 끝나면 브랜치를 삭제하는것이 좋지만, 매번 생성/삭제가 번거롭다면 각 개발자와 퍼블리셔가 협의하여 계속 사용 할 수도 있습니다. 
- 개발자는 해당 브랜치에서 origin/master를 pull 하여 싱크를 맞춰줍니다.
- 싱크를 맞췄다면 퍼블리셔는 pull 을 실행합니다.
```
git pull [remote명] [remote 브랜치명]:[local 브랜치명]
```
ex) 개발자B의 markup_B 브랜치 변경사항을 로컬 브랜치(developerB)에 pull
```
[pubDev@isddb godo-50.13]$ git pull devB markup_B:developerB
```

## 주의사항
### **<span style="color:#e11d21">퍼블리셔</span>**
- 모든 commit/push 전, 현재 위치한 브랜치를 반드시 확인해야합니다.
```
git branch
```
- 위 명령어로 확인했을 때 현재 push 해야 할 브랜치가 아니라면, 브랜치를 스위칭 하여 commit/push 해야합니다.
```
git checkout [브랜치명]
```
![image.png](/files/2280369090915548247)


### <span style="color:#0052cc">개발자</span>
- 각 개발자마다 master 브랜치의 내용이 상이하기 때문에 퍼블리셔가 push한 내역을 병합할 때 충돌이 발생할 수 있습니다.
- 프로젝트가 끝나면 협업 브랜치를 삭제해도 좋지만, 계속 사용할거라면 origin/master와 싱크를 맞춰주어야 합니다.