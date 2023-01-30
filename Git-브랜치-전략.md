# Git flow Stratgy

![img](https://velog.velcdn.com/images/ririti/post/8a56cb46-979a-4c34-9bd0-fecfe9322ab6/image.png)

## 사용 브랜치
- **main**: 제품으로 출시될 수 있는 브랜치
- **develop**: 다음 출시 버전을 개발하는 브랜치
- **feature**: 기능을 개발하는 브랜치
- ~~**release**: 이번 출시 버전을 준비하는 브랜치~~
- **hotfix**: 출시 버전에서 발생한 버그를 수정하는 브랜치

## Branching
최신 `develop` 브랜치를 기준으로 브랜칭
- `feature/{기능}`  ex : feature/기능명칭
- `hotfix/{#issue}` ex : hotfix/#123

**머지된 브랜치(끝난 브랜치)는 제거**    
**소문자 유지!**

## Merge Request
- `Squash Merge`를 기본으로 함
- `develop` 브랜치에 merge
- `Merge Request`시 `reviewer`를 지정해 리뷰 이후 merge

----
**참고**   
[https://dallog.github.io/git-branch-strategy/](https://dallog.github.io/git-branch-strategy/)  
[https://tecoble.techcourse.co.kr/post/2021-07-15-git-branch/](https://tecoble.techcourse.co.kr/post/2021-07-15-git-branch/)  
[https://jason-api.tistory.com/89](https://jason-api.tistory.com/89)  
[https://cjh5414.github.io/get-git-remote-branch/](https://cjh5414.github.io/get-git-remote-branch/)