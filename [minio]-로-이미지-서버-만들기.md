# Minio란?

![image](https://raw.githubusercontent.com/minio/minio/master/.github/logo.svg?sanitize=true)

> MinIO 는 AWS 의 S3 SDK 와 호환되는 오픈소스 오브젝트 스토리지 서버  
> 프로젝트에서 이미지 서버로 활용하고자 함

1. 이미지 업로드, 다운로드(조회)의 편리함
2. RDB에 binary로 이미지를 저장하는 방식의 단점을 보완할 수 있다.
    - binary형태의 큰 데이터는 DB에서 관리하기 힘듦
    - 크기가 크기때문에 입출력 시 DB병목 발생
3. url 경로로 이미지 데이터를 참조 가능
4. AWS S3와 동일한 인터페이스를 제공하여 오브젝트를 상호 이관할 수 있음
5. 간단하게 Distributed 모드(Cluster구성)로 변경하여 HA 시스템 구축이 가능하다 [참고](https://oingdaddy.tistory.com/241)

