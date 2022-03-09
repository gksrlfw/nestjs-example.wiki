Welcome to the nestjs-example wiki!

## Nodejs
### Event loop 란

## Graphql
### Dataloader 란

## Git
### Git flow 란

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

위 과정을 거치면 ubuntu:latest, ubuntu-test:0.0.1 두 개의 이미지를 확인할 수 있고, 두 이미지의 크기는 동일하다는 것을 볼 수 ㅇ있습니다. 하지만 실제로 우리가 새로 생성한 ubuntu-test:0.0.1 는 ubuntu:latest 이미지에 변경된 컨테이너의 구조만을 저장한 ㅇ이미지를 붙인 것으로, 실제로는 testfile 만큼의 크기만 갖고 있습니다. 한마디로 ubuntu-test:0.0.1 는 ubuntu:latest 를 의존하며, 단순히 하나의 커밋이 늘어난 것과 동일한 구조입니다. 


### tag 란
tag 는 이미지에 새로운 이름을 부여하는 작업입니다. 위에서 만든 ubuntu-test:0.0.1 에 tag-test tag 하면 ubuntu-test:0.0.1 이미지는 tag-test 라는 이름으로도 접근할 수 있게 됩니다.

docker hub 의 모든 이미지 이름은 고유해야 하므로, tag 를 이용하여 고유한 이름을 만들고 이를 push 해야합니다.

## k8s


