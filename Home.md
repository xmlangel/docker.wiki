Welcome to the docker wiki!
# Dockerfile 만들기
- Dockerfile 을 만들어 이미지를 만들수 있다.
- && 로 연결하면 Docker 이미지를 만들때 용량을 줄일수 있다.
- 이유는 RUN 하나당 하나의 이미지를 만드므로.

```
FROM ubuntu:14.04
RUN apt-get update \
&& apt-get install vim wget sudo -y
```

#Build 하기.

tag 이름을 달아 주느것이 나중에 관리하기 용이함

docker build --tag kmkim-image.

```
#!/bin/bash
NAME=$1

run(){
	docker build --tag $NAME .
}


usage(){
	echo "-------------------------------------------------------------------------"
    echo "[ Usage ] $0 <TAG_NAME>"
    echo "$0 TAG_NAME"
    echo "-------------------------------------------------------------------------"
}


if [ $# -eq 1 ]
        then
                run
        else
                usage
                exit
        fi
```
# Run
```
#!/bin/bash
CONTAINER_NAME_NUM=$1
echo test$CONTAINER_NAME_NUM | docker run -i --name test$CONTAINER_NAME_NUM kmkim-image cat
```

#전체 이미지와 Docker 컨테이너 삭제
```
#!/bin/bash
# Delete all containers
docker rm -f $(docker ps -a -q)
# Delete all images
docker rmi $(docker images -q)

```