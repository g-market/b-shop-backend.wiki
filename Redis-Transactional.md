## Redis Transaction 적용

1. redis command (multi / exec) 을 활용한 트랜잭션과 롤백


2. Transactional 어노테이션을 활용한 트랜잭션과 롤백

> 레디스에서 `@Transactional` 선언전 트랜잭션을 사용하려면 JDBC나 JPA의 트랜잭션 매니저에 붙여서 사용해야합니다. 
>  
> 따라서 서비스에서 레디스만 사용하고 트랜잭션 매니저가 없다면   
> `@Transactional`사용못하고 직접 redis 트랜잭션(multi/exec)를 써야합니다.  
> 
> 현재 저희는 JPA 트랜잭션 매니저를 사용하기에 이를 붙이면 됩니다.  
> JDBC를 사용하면 JDBC를 붙이는 방법을 사용하면 됩니다.

3. RedisConfig

트랜잭션 매니저를 추가한다. 이때 JDBC나 JPA를 추가로 사용합니다.

ref : https://docs.spring.io/spring-data/data-redis/docs/current/reference/html/#tx.spring



```java
@RequiredArgsConstructor
@Configuration
public class RedisConfig {

	private final RedisProperties redisProperties;

	@Bean
	public RedisTemplate<String, Object> redisTemplate() {
		RedisTemplate<String, Object> redisTemplate = new RedisTemplate<>();
		redisTemplate.setConnectionFactory(redisConnectionFactory());
		redisTemplate.setKeySerializer(new StringRedisSerializer());
		redisTemplate.setValueSerializer(new StringRedisSerializer());
		redisTemplate.setEnableTransactionSupport(true);
		return redisTemplate;
	}

	@Bean
	public StringRedisTemplate stringRedisTemplate() {
		StringRedisTemplate stringRedisTemplate = new StringRedisTemplate(redisConnectionFactory());
		// explicitly enable transaction support
		stringRedisTemplate.setEnableTransactionSupport(true);
		return stringRedisTemplate;
	}

	@Bean
	public RedisConnectionFactory redisConnectionFactory() {
		return new LettuceConnectionFactory(redisProperties.getHost(), redisProperties.getPort());
	}

	@Bean
	public PlatformTransactionManager transactionManager() {
		return new JpaTransactionManager();
	}
}

```

### 주의할 점

RedisTemplate 생성할 때 트랜잭션 기능을 켠다. 

단, 이때 `StringRedisTemplate`와 `RedisTemplate`를 별도로 사용한다면 별도로 추가해줘야한다.
  
`RedisTemplate`에만 기능을 on하고 비즈니스 로직에서 `StringRedisTemplate`을 사용한다면 트랜잭션 어노테이션이 작동하지 않는다. 

StringRedisTemplates는 기본적으로 RedisTemplate를 상속하고 있지만 트랜잭션 기능이 on 되어있지 않기 때문이다.

```java
// stringRedisTemplate
public class StringRedisTemplate extends RedisTemplate<String, String> {

	public StringRedisTemplate() {
		setKeySerializer(RedisSerializer.string());
		setValueSerializer(RedisSerializer.string());
		setHashKeySerializer(RedisSerializer.string());
		setHashValueSerializer(RedisSerializer.string());
	}
```

### 참고 자료

- https://docs.spring.io/spring-data/data-redis/docs/current/reference/html/#tx.spring
- https://sabarada.tistory.com/177
- https://sabarada.tistory.com/178
- https://gompangs.tistory.com/entry/Spring-Redis-Template-Transaction
- https://jjeda.tistory.com/13