Welcome to the docker wiki!

Build 하기.
tag 이름을 달아주느것이 좋음.

```
#!/bin/bash
NAME=$1
docker build --tag $NAME .
```