Welcome to the nestjs-example wiki!

Nestjs-example 을 만들면서 학습했던 내용입니다.

## Auth
### Token
HTTP 요청은 stateless 로, 모든 요청은 독립적입니다. 웹서비스가 복잡한 요구사항을 받게 되면서 상태를 저장할 수 있는 기능이 요구되었고, 이로 인해 쿠키, 세션이 등장했습니다.

서버는 쿠키를 이용해서 유저의 브라우저에 데이터를 넣을 수 있습니다. 요청이 들어오면 서버에서는 요청ㅇ에 대한 데이터와 함께 브라우저가 저장했으면 하는 데이터를 쿠키에 넣어서 응답합니다. 브라우저에 저장된 쿠키는 유저가 ㅇ웹사이트에 방문할 때 마다 요청과 함께 보내지게 되어, 인증, 다국어 등 여러 기능을 제공할 수 ㅇ있게 됩니다.

요청은 독립적이기 때문에 요청할 때마다 서버에게 어떤 유저인지 ㅇ알려주어야 했고 여기서 세션이 상용됩니다.  유저가 로그인하면 서버는 세션 DB 에 유저 정보를 저장합니다. 세션 Id 는 쿠키를 통해 브라우저에 저장ㅇ되고, 웹사이트에서 요청을 보낼때마다 함께 보내지게 됩니다. 세션 ID 를 통해 세션 DB 에 유저가 있다면 원하는 요청에 대한 응답을 한다. 모든 유저 정보는 서버에 있게된다. 유저는 오직 세션 ID 만 갖게 된다

 즉, 서버는 모든 요청ㅇ에 대해 쿠키에 ㅇ있는 세션 IDD 를 확ㅇ인행야 한다. 유저가 늘어날수록 DB 리소스가 필요함

로긍인이 되면 서버는 세션에 저장하는 대신, 유저의 중ㅇ요 정보와 사인 알고리즘을 통해 토큰을 생성하여 유저에게 보냅니다. 서버는 토큰이 유효한지 판단하고 ....

세션을 이용하면 특정 유저를 쫓아내고 싶을때 세션을 삭제하기만 하면 된다. 넷플릭스처럼 공유 계정에 대해 로긍인이 몇명, 몇명이 시청하는지 ㅏㅇㄹ숭있습. 서버는 누가 로그인했는지 저장했고 세션 DB 가 있어서 이를 모두 추적할 수 있다. 보통 reddis 를 사용한다

서버가 세션을 들고ㅇ있으면 서버가 여러대로 로드밸런싱을 할때 문제가 발생한다.

access 토큰이 60초 만료가 ㅇ있ㅇ으면 이를 저장해양 한다. 그냥 db 에 하면 부하증가, 레디스에 저장

jwt 토큰ㅇ은 토큰 정보가 json ㅇ으로 만들어져있다 -> 정보, 권한 등 여러 정보를 가진다
서버를 여러대 띄우든, 유저가 많든 디비를 히트안해서 부하 없ㅇ음. 암호화 기법에 의존함


## Graphql`
### Dataloader 란

## Git
### upstream 이란
어느 두 개에 대한 관계를 표현하는 용어입니다. push 와 pull 을 기준으로 A 에서 B 로 push 한다면 B 가 upstream 이 됩니다.

예를 들어 B 의 저장소를 fork 했다면, B 의 저장소가 upstream 이 됩니다. (확인필요)
만일 원격저장소와 로컬저장소의 관계에서는 원격저장소가 upstream 입니다. 

보통 로컬저장소에서 branch 를 생성하고 여기서 작업한 커밋을 원격저장소에 push 할 때, 어느 저장소로 push 해야될지 모르므로 아래와 같이 작성해야 합니다.
```
git push origin feature/-
git pull origin feature/-
```

하지만 upstream 을 미리 적용해주면 아래처럼 push, pull 명령만 해주면 됩니다.
```
git push
git pull
```

설정하는 방법은 아래와 같습니다.
1. default 로 현재 브랜치 이름을 upstream 으로 지정합니다.
```
git config --global push.default current
```

2. 직접 설정할 수 있습니다.
```
git branch --set-upstream-to=<remote branch> <local branch>
```



### Git flow 명령
git flow 는 브랜치를 횽율적으로 관리하기 위해 사용하는 규칙입니다. 여기서는 git flow 의 개념이 아닌, git 에서 제공하는 git flow 기능 중, release 의 동작에 대해 작성합니다.

1. git flow release start <version>
  dev 브랜치에서 release 브랜치를 만들로 checkout 합니다.
2. 개발자는 release 브랜치에서 원하는 작업을 진행합니다. (ex. version update)
3. git flow release finish <version>
  release 브랜치를 main 에 merge 합니다. 그리고 tag release-<version> 을 만들고 dev 에 merge 합니다. release 브랜치는 
  삭제되고 dev 로 checkout 합니다.

이후에는 main, dev 레포지토리에 push 하고, tag 를 push 하여 production 에 배포할 수 있습니다.

tag 는 특정 커밋에 대한 또 다른 이름입니다. 커밋은 checkout 하여 내용을 수정할 수 있지만 tag 는 수정불가능합니다. 목적이 정해져있지는 않지만 보통 버전을 release 할 때 사용합니다. 
제품 1.0 이 릴리즈 될 때 태깅을 합니다. 이후, 1.1 버전을 개발할 때는 커밋으로만 관리하다가 1.1 이 완성되면 다시 태깅하고 릴리즈합니다.




## Docker
### Layer 구조
이미지는 layer 단위로 의존성을 가지고 있습니다. 말은 어렵지만 실제로 보면 이해하기 쉽습니다. 아래 과정을 실제로 해봅시다.

1. ubuntu 이미지 기반의 컨테이너를 생성하고 임의의 파일을 생성합니다.
```
docker run -it --name ubuntu-test ubuntu /bin/bash
touch testfile
```

2. ctrl + p, q 로 컨테이너에서 빠져나온 후에 방금 만든 컨테이너를 이미지로 commit 합니다.
```
docker commit ubuntu-test ubuntu-test:0.0.1
```

위 과정을 거치면 ubuntu:latest, ubuntu-test:0.0.1 두 개의 이미지를 확인할 수 있고, 두 이미지의 크기는 동일하다는 것을 볼 수 있습니다. 하지만 실제로 우리가 새로 생성한 ubuntu-test:0.0.1 는 ubuntu:latest 이미지에 변경된 컨테이너의 구조만을 저장한 이미지를 붙인 것으로, 실제로는 testfile 만큼의 크기만 갖고 있습니다. 한마디로 ubuntu-test:0.0.1 는 ubuntu:latest 를 의존하며, 단순히 하나의 커밋이 늘어난 것과 동일한 구조입니다. 


### tag 란
tag 는 이미지에 새로운 이름을 부여하는 작업입니다. 위에서 만든 ubuntu-test:0.0.1 에 tag-test tag 하면 ubuntu-test:0.0.1 이미지는 tag-test 라는 이름으로도 접근할 수 있게 됩니다.

docker hub 의 모든 이미지 이름은 고유해야 하므로, tag 를 이용하여 고유한 이름을 만들고 이를 push 해야합니다.

## k8s


