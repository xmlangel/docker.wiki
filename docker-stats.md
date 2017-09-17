docker status 는 docker 의 상태를 확인 할수 있다.

```
docker stats --all --format  "table {{.ID}}\t{{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.NetIO}}\t{{.BlockIO}}\t{{.MemPerc}}"
```


````
docker stats --all --format \
"table \
{{.ID}}\
\t{{.Name}}\
\t{{.CPUPerc}}\
\t{{.MemUsage}}\
\t{{.NetIO}}\
\t{{.BlockIO}}\
\t{{.MemPerc}}"
````

