# None Images
```
#!/bin/bash
docker rmi $(docker images -f "dangling=true" -q)
```
# RM all Container
````
#!/bin/bash
docker stop $(docker ps -a -q)
docker rm $(docker ps -a -q)
````