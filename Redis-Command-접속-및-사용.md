## Redis 접속 방법 

1. 저희 Repository에 올라간 docker-compose를 실행합니다. <br/>
`docker-compose up -d`

2. Redis 컨테이너에 접속을 진행합니다. <br/>
`docker exec -it b-shop-redis /bin/bash`

3. Container 내부의 쉘에서 Redis-cli 실행(호스트와 포트를 지정하지 않으면 127.0.0.1:6379 사용) <br/>
`redis-cli`


### 간단한 명령어
1. `set key1 banana` >> OK
2. `get key1` >> "banana"
3. `get key2` >> nil >>> (특정 타입에 대한 값의 부재)
4. `dbsize` >> (integer) 1 >>>> 키가 몇 개인지를 확인할 수 있음
5. `flushall` >> 모든 값을 다 지움

