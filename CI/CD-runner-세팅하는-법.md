# Gitlab CI/CD

Gitlab에서 `CI/CD` 스크립트를 실행하기 위한 `runner` 를 세팅하는 가이드

## 1. 서버에서 runner 컨테이너 실행

```shell
# previous
docker run --detach \
--name gitlab-runner \
--restart always \
--volume /srv/gitlab-runner/config:/etc/gitlab-runner \
--volume /var/run/docker.sock:/var/run/docker.sock \
gitlab/gitlab-runner:latest
```

```shell
# New
docker run -d \
--name gitlab-runner \
--restart always \
--network gitlab-runner-net \
--volume /srv/gitlab-runner/config:/etc/gitlab-runner \
--volume /var/run/docker.sock:/var/run/docker.sock \
gitlab/gitlab-runner:latest
```



gitbal-runner라는 이름으로 컨테이너가 생성됨

## 2. runner로 접속

```shell
docker container exec -it gitlab-runner bash
```

## 3. runner와 프로젝트 연동
[![runnersetting.png](https://i.postimg.cc/SK2NGzYD/runnersetting.png)](https://postimg.cc/QBD38CbT)
- Settings -> CI/CD -> Runners 에서
- `Gitlab URL` 과 `Token`을 확인

```shell
# previous
gitlab-runner register -n \
--url https://<Your Gitlab URL>/ \
--registration-token <Your Gitlab Token> \
--description gitlab-runner \
--executor docker \
--docker-image docker:latest \
--docker-volumes /var/run/docker.sock:/var/run/docker.sock
```

```shell
# New
gitlab-runner register -n \
--url http://mentoring-gitlab.gabia.com/ \
--registration-token GR1348941D9duUJ3yj2usK4X8eaQ7 \
--description gitlab-runner \
--tag-list "gitlab-runner" \
--executor docker \
--docker-privileged \
--docker-image docker:latest \
--docker-volumes "/certs/client"
```

## 4. Runner 확인

[![Snipaste-2023-01-26-15-48-27.png](https://i.postimg.cc/4d3C1D0Z/Snipaste-2023-01-26-15-48-27.png)](https://postimg.cc/B8RwSVsw)
