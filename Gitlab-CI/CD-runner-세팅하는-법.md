# Gitlab CI/CD
Gitlab에서 `CI/CD` 스크립트를 실행하기 위한 `runner` 를 세팅하는 가이드

1. 서버에서 runner 컨테이너 실행

```shell
docker run --detach \
--name gitlab-runner \
--restart always \
--volume /srv/gitlab-runner/config:/etc/gitlab-runner: \
--volume /var/run/docker.sock:/var/run/docker.sock \
gitlab/gitlab-runner:latest

```
gitbal-runner라는 이름으로 컨테이너가 생성됨

2. runner로 접속

```shell
docker container exec -it gitlab-runner bash
```

3. runner와 프로젝트 연동

{{image.png}}

```shell
gitlab-runner register -n \
--url https://<Your Gitlab URL>/ \
--registration-token <Your Gitlab Token> \
--description gitlab-runner \
--executor docker \
--docker-image docker:latest \
--docker-volumes /var/run/docker.sock:/var/run/docker.sock
```