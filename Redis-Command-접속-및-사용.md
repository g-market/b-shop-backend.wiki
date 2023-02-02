1. 저희 Repository에 올라간 docker-compose를 실행합니다. <br/>
`docker-compose up -d`

2. Redis 컨테이너에 접속을 진행합니다. <br/>
`docker exec -it b-shop-redis /bin/bash`

3. Container 내부의 쉘에서 Redis-cli 실행(호스트와 포트를 지정하지 않으면 127.0.0.1:6379 사용) <br/>
`redis-cli`