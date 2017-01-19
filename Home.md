Welcome to the docker wiki!

Build 하기.
tag 이름을 달아주느것이 좋음.

```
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

