## MapStruct란?  
- Dto<->Entity간 객체 Mapping을 편하게 도와주는 라이브러리
- 비슷한 라이브러리로 [ModelMapper](https://velog.io/@kimview/ModelMapper)가 있다.
- ModelMapper는 변환과정에서 리플랙션이 발생한다. MapStruct는 컴파일 시점에 구현체를 만들어내기 때문에 리플랙션이 발생하지 않아 보다 빠르다.
- [리플랙션이란?](https://middleearth.tistory.com/72)

## MapStruct 적용
1. dependency 추가
```gradle
dependencies {
    ...
    implementation 'org.mapstruct:mapstruct:1.5.3.Final'
    annotationProcessor 'org.mapstruct:mapstruct-processor:1.5.3.Final'
    ...
}
``` 
주의할 점은 MapSturct가 Lombok보다 뒤에 Dependency 선언이 되어야 한다.
MapStruct는 Lombok의 getter, setter, builder를 이용하여 생성되므로 Lombok보다 먼저 선언되는 경우 정상적으로 실행할 수 없다.

2. <1.4.2.Final> 버전 선택 이유
- 안정성 높은 버전
- Lombok 라이브러리 선언 순서에 따른 버그 fix
- Collection Mapping의 strictness 완화
- Builder 패턴 사용 클래스 개선

## Mapstruct 사용법
