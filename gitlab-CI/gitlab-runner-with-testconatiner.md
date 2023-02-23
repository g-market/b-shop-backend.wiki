# CI/CD 파이프라인 설계 및 구현
- Gitlab-CI 로 테스트 자동화 환경을 구축
- 테스트 이후 CI
- CD 파이프라인 구축
    - Spring boot 프로젝트 docker image로 배포
    - docker image gitlab container registry에 업로드
    - 서버 VM에서 해당 이미지 내려받고 실행

# CI 파이프라인 구체화
CI 파이프라인은 해당 과정에서 빌드, 테스트, 그리고 테스트커버리지에 대한 시각화작업(jacoco)를 수행한다. 현재 커버리지에 대한 명확한 정의를 내리지 않아 빌드과정에서 에러가 발생하기 때문에 커버리지에 대한 설정은 막아놓은 상태이다.

- [x] coverage를 5% 정도로 낮추고 실행했을 때 커버리지가 보이는지 확인필요 <- 안됨.. 

해당 파이프라인은 테스트 컨테이너를 사용한 통합, 단위 테스트를 develop, main 브랜치로 Merge request가 발생할 때 수행이 된다.  
테스트 컨테이너를 사용하기 위해 DinD(docker in dockder) 환경을 구성했다. build과 test단계의 에러를 구분하기 위해 빌드를 테스트를 제외하고 수행하도록 설정했다. -> (`./gradlew build -x test`)  
다음은 gitlab-ci.yml 스크립트이다.
```yaml
build:
  rules:
    -  if : '$CI_MERGE_REQUEST_TARGET_BRANCH_NAME == "main" || $CI_MERGE_REQUEST_TARGET_BRANCH_NAME == "develop"'
  image: openjdk:17-alpine
  stage: build
  before_script:
    - echo "$APPLICATION_YAML" > "src/main/resources/application.yml"
  script:
    - ./gradlew clean
    - ./gradlew build -x test
  artifacts:
    paths:
      - build/libs/*.jar
    expire_in: 10 min

test:
  rules:
    - if: '$CI_MERGE_REQUEST_TARGET_BRANCH_NAME == "main" || $CI_MERGE_REQUEST_TARGET_BRANCH_NAME == "develop"'
  variables:
    GRADLE_OPTS: "-Dorg.gradle.daemon=false"
    # Instruct Testcontainers to use the daemon of DinD.
    DOCKER_HOST: "tcp://docker:2375"
    # Improve performance with overlayfs.
    DOCKER_DRIVER: overlay2
    DOCKER_TLS_CERTDIR: ""

  image: openjdk:17-alpine
  stage: test
  tags:
    - gitlab-runner
  services:
    - name: docker:dind
  script:
    - ./gradlew test
  coverage: '/    - Instruction Coverage: ([0-9.]+)%/'
  artifacts:
    paths:
      - build/reports/jacoco/test/jacoco*.xml
    reports:
      junit: build/test-results/test/**/TEST-*.xml
```
# CD
배포를 위한 선행단계로 dockerfile로 이미지를 만들고 해당 이미지를 컨테이너 레지스트리로 업로드 하는 작업이 필요하다.
현재 프로젝트 환경변수(application.yml)에 필요한 정보들이 외부에서 주입받도록 설정되어있어 환경변수를 어떻게 적용해야하는지에대한 고민이 필요하다.

```shell
docker run -d \
  --name b-shop-test \
  -p 8080:8080 \
  -e ACCESS-EXPIRED-TIME=3600000 \
  -e ACCESSTOKEN-URL=https://api.hiworks.com/open/auth/accesstoken \
  -e ACTIVE-PROFILE=local \
  -e CART-EXPIRED-TIME=86400000 \
  -e CLIENT-ID=g9weeb6q1rsgirhtgcxsmyj4wt7ktcer6045c8d8d357e7.34276869.open.apps \
  -e CLIENT-SECRET=9a1n7i7p1qz8ih2knpy3jgrpcbcedbyf \
  -e DB-PASSWORD=1234 \
  -e DB-URL=“jdbc:mysql://b-shop-database:3306/bshop_db” \
  -e DB-USERNAME=root \
  -e DDL-AUTO=create \
  -e FETCH-SIZE=100 \
  -e LOCAL-DOMAIN=http://b-shop.com \
  -e LOG-LEVEL=debug \
  -e USER-URL=https://api.hiworks.com/user/v2/me \
  -e TOKEN-SECRET=localSecretKey123456789876543210 \
  -e SERVER-PORT=8080 \
  -e PROD-DOMAIN=https://b-shop.com \
  -e PROD-URL=https://139.150.73.182 \
  -e REDIS-HOST=172.22.0.2 \
  -e REDIS-PORT=6379 \
  -e REFRESH-EXPIRED-TIME=1209600000 \
  -e MINIO-ENDPOINT=http://localhost:9000 \
  -e MINIO_BUCKET=images \
  -e MINIO_PASSWORD=minio1234 \
  -e MINIO_USER=minio \
  -e MINIO_NO_IMAGE_URL=http://localhost:9000/images/No_Image.jpg \
  --network test_net \
  test
```


---

```
stages:
  - build
  - test
  - visualization
  - package
  - deploy

build:
  rules:
    -  if : '$CI_MERGE_REQUEST_TARGET_BRANCH_NAME == "main" || $CI_MERGE_REQUEST_TARGET_BRANCH_NAME == "develop"'
    image: openjdk:17-alpine
    stage: build
    before_script:
      - echo "$APPLICATION_YAML" > "src/main/resources/application.yml"
    script:
      - ./gradlew clean
      - ./gradlew build -x test
    artifacts:
      paths:
        - build/libs/*.jar
      expire_in: 10 min

test:
  rules:
    - if: '$CI_MERGE_REQUEST_TARGET_BRANCH_NAME == "main" || $CI_MERGE_REQUEST_TARGET_BRANCH_NAME == "develop"'
    variables:
      GRADLE_OPTS: "-Dorg.gradle.daemon=false"
      # Instruct Testcontainers to use the daemon of DinD.
      DOCKER_HOST: "tcp://docker:2375"
      # Improve performance with overlayfs.
      DOCKER_DRIVER: overlay2
      DOCKER_TLS_CERTDIR: ""

    image: openjdk:17-alpine
    stage: test
    tags:
      - gitlab-runner
    services:
      - name: docker:dind
    script:
      - ./gradlew test
    coverage: '/ - Instruction Coverage: ([0-9.]+)%/'
    artifacts:
      paths:
        - build/reports/jacoco/test/jacoco*.xml
      reports:
        junit: build/test-results/test/**/TEST-*.xml

#https://docs.gitlab.com/ee/ci/testing/test_coverage_visualization.html
visualization:
  rules:
    - if: '$CI_MERGE_REQUEST_TARGET_BRANCH_NAME == "main" || $CI_MERGE_REQUEST_TARGET_BRANCH_NAME == "develop"'
    stage: visualization
    image: registry.gitlab.com/haynes/jacoco2cobertura:1.0.7
    script:
      - python /opt/cover2cover.py build/reports/jacoco/test/jacoco*.xml $CI_PROJECT_DIR/src/main/java/ > build/cobertura.xml
    needs: ["test"]
    artifacts:
      reports:
        coverage_report:
          coverage_format: cobertura
          path: build/cobertura.xml

package-and-push:
  rules:
    - if: '$CI_MERGE_REQUEST_TARGET_BRANCH_NAME == "main"'
  stage: package
  needs: ["test"]
  image: docker:latest
  services:
    - name: docker:dind
  before_script:
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY
  script:
    - docker pull $IMAGE_NAME:latest || true
    - docker build --cache-from $IMAGE_NAME:latest --tag $IMAGE_NAME:$CI_COMMIT_SHA --tag $IMAGE_NAME:latest .
    - docker push $IMAGE_NAME:$CI_COMMIT_SHA
    - docker push $IMAGE_NAME:latest
  after_script:
    - docker logout

deploy:
  rules:
    - if: '$CI_MERGE_REQUEST_TARGET_BRANCH_NAME == "main"'
  stage: deploy
  needs: ["test"]
  tags:
    - deployer
  before_script:
    ## Run ssh-agent (inside the build environment)
    - eval $(ssh-agent -s)

    ## ADD ssh-key to ssh-agent
    - chmod 400 "$SSH_KEY"
    - ssh-add "$SSH_KEY"

    ## ADD ssh known hosts
    - mkdir -p ~/.ssh touch /.ssh/known_hosts
    - cp "$SSH_KNOWN_HOSTS" ~/.ssh/known_hosts

    ## change permission
    - chmod 644 ~/.ssh/known_hosts
    - chmod 700 ~/.ssh
  script:
    ## SSH CONNECTION
    - ssh root@IP_ADDRESS
    - cd deploy
    ## PULL IMAGE
    - docker pull $IMAGE_NAME:latest
    - echo "$DEPLOY_ENV" >> .env
    ## BLUE_DEPLOY
    - echo "$BLUE_DEPLOY_YAML" >> blue_deploy.yml
    - docker-compose -f blue-deploy.yml down -v
    - docker-compose -f blue-deploy.yml --env-file .env up -d
    ## GREEN_DEPLOY TODO
    # - echo "$GREEN_DEPLOY_YAML" >> green_deploy.yml
    # - docker-compose -f green_deploy.yml down -v
    # - docker-compose -f green_deploy.yml --env-file .env up -d
  after_script:
    - exit

```

### 참고
https://gitlab.com/gitlab-org/gitlab-runner/-/issues/3251

https://cha-vi.tistory.com/entry/Docker-Docker-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%83%9D%EC%84%B1-%EB%B0%8F-%EC%9E%90%EB%8F%99-%EB%B0%B0%ED%8F%ACFastAPI-%EC%99%80-Gitlab-CICD%EB%A5%BC-%EA%B3%81%EB%93%A4%EC%9D%B8
https://velog.io/@jsb100800/Spring-boot-Test

https://medium.com/monday-9-pm/ci-cd-%ED%94%84%EB%A1%9C%EC%84%B8%EC%8A%A4-%EA%B5%AC%EC%B6%95%EA%B8%B0-2-f96b1217279e

https://nearhome.tistory.com/141

https://velog.io/@jsb100800/Spring-boot-Test

https://aidanbae.github.io/code/docker/dinddood/

https://nearhome.tistory.com/141

https://mns010.tistory.com/25

https://filip5114.github.io/GitLab-CI-Pipeline-SSH/