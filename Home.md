Welcome to the docker wiki!

#Build 하기.

tag 이름을 달아 주느것이 나중에 관리하기 용이함

docker build --tag whatap-agent .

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
#전체 이미지와 Docker 컨테이너 삭제
```
#!/bin/bash
# Delete all containers
docker rm -f $(docker ps -a -q)
# Delete all images
docker rmi $(docker images -q)

```