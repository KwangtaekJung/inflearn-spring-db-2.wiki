## [Wiki Home](https://github.com/KwangtaekJung/KwangtaekJung.github.io/wiki)
- 강의: https://www.inflearn.com/course/%EC%8A%A4%ED%94%84%EB%A7%81-db-2/dashboard
- 강사: 김영한

## 섹션 0. 강의 소개
### 강의 소개

## 섹션 1. 데이터 접근 기술 - 시작
- SQLMapper
  - JdbcTemplate 
  - MyBatis
- ORM 관련기술
  - JPA, Hibernate
  - 스프링데이터 JPA 
  - Querydsl

### 데이터 접근 기술 진행 방식 소개

### 프로젝트 설정과 메모리 저장소

### 프로젝트 구조 설명1 - 기본

### 프로젝트 구조 설명2 - 설정

### 프로젝트 구조 설명3 - 테스트

### 데이터베이스 테이블 생성

### 정리

## 섹션 2. 데이터 접근 기술 - 스프링 JdbcTemplate
### JdbcTemplate 소개와 설정

### JdbcTemplate 적용1 - 기본

### JdbcTemplate 적용2 - 동적 쿼리 문제

### JdbcTemplate 적용3 - 구성과 실행

### JdbcTemplate - 이름 지정 파라미터 1

### JdbcTemplate - 이름 지정 파라미터 2

### JdbcTemplate - 이름 지정 파라미터 3

### JdbcTemplate - SimpleJdbcInsert

### JdbcTemplate 기능 정리

### 정리

## 섹션 3. 데이터 접근 기술 - 테스트
### 테스트 - 데이터베이스 연동

### 테스트 - 데이터베이스 분리

### 테스트 - 데이터 롤백

### 테스트 - @Transactional

### 테스트 - 임베디드 모드 DB

### 테스트 - 스프링 부트와 임베디드 모드

### 정리

## 섹션 4. 데이터 접근 기술 - MyBatis
### MyBatis 소개

### MyBatis 설정

### MyBatis 적용1 - 기본

### MyBatis 적용2 - 설정과 실행

### MyBatis 적용3 - 분석

### MyBatis 기능 정리1 - 동적 쿼리

### MyBatis 기능 정리2 - 기타 기능

### 정리

## 섹션 5. 데이터 접근 기술 - JPA
### JPA 시작

### ORM 개념1 - SQL 중심적인 개발의 문제점

### ORM 개념2 - JPA 소개

### JPA 설정

### JPA 적용1 - 개발

### JPA 적용2 - 리포지토리 분석

### JPA 적용3 - 예외 변환

### 정리

## 섹션 6. 데이터 접근 기술 - 스프링 데이터 JPA
### 스프링 데이터 JPA 소개1 - 등장 이유

### 스프링 데이터 JPA 소개2 - 기능

### 스프링 데이터 JPA 주요 기능

### 스프링 데이터 JPA 적용1

### 스프링 데이터 JPA 적용2

### 정리

## 섹션 7. 데이터 접근 기술 - Querydsl
### Querydsl 소개1 - 기존 방식의 문제점

### Querydsl 소개2 - 해결

### Querydsl 설정

### Querydsl 적용

### 정리

## 섹션 8. 데이터 접근 기술 - 활용 방안
### 스프링 데이터 JPA 예제와 트레이드 오프

### 실용적인 구조

### 다양한 데이터 접근 기술 조합

### 정리

## 섹션 9. 스프링 트랜잭션 이해
### 스프링 트랜잭션 소개
- Spring 트랙잭션 추상화 
- PlatformTransactionManager
  - DataSourceTransactionManager ==> JdbcTransactionManager
  - JpaTransactionmanager
  - HibernateTransactionmanager

### 프로젝트 생성
- Spring Data Jpa
- H2 Database
- Lombok

### 트랜잭션 적용 확인
- TransactionSynchronizationManager.isActualTransactionActive()
- TransactionSynchronizationManager.isCurrentTransactionReadOnly()
- AopUtils.isAopProxy()

### 트랜잭션 적용 위치
- 클래스에 적용하면 메서드는 자동 적용
- 우선 순위 규칙
  - 1.클래스의 메서드
  - 2.클래스의 타입
  - 3.인터페이스의 메서드
  - 4.인터페이스의 타입
    - 인터페이스에 @Transactional 적용 가능하나 권장하지 않는 방식이다. 
    - AOP가 적용되지 않는 경우가 있기 때문에 가급적 구체 클래스에 사용하는 것이 좋다.
- 상속 관계에서 @Transactional 동작은?
  - Java Annotation은 기본적으로 상속되지 않는다.
  - Meta Annotation인 @Inherited을 붙이면 Annotation을 상속할 수 있다.
    - @Transactional에는 기본적으로 @Inherited가 설정되어 있다.
```
public class AnnotationInheritTest {

    @Test
    void annotationInheritTest() {
        Annotation[] annotations = Parent.class.getAnnotations();
        for (Annotation annotation : annotations) {
            System.out.println("Parent: " + annotation.annotationType());
        }
        Annotation[] annotations1 = SubClass.class.getAnnotations();
        for (Annotation annotation : annotations1) {
            System.out.println("SubClass: " + annotation.annotationType());
        }

    }

    @MyAnnotation
    static class Parent {
    }

    static class SubClass extends Parent {
    }
}
```
```
@Inherited
@Retention(RetentionPolicy.RUNTIME)
public @interface MyAnnotation {
}
```
### 트랜잭션 AOP 주의 사항 - 프록시 내부 호출1
- ![image](https://github.com/KwangtaekJung/inflearn-spring-db-2/assets/78452555/59be7b5b-04f0-4aa0-9d1d-bc516d3acc80)
- ![image](https://github.com/KwangtaekJung/inflearn-spring-db-2/assets/78452555/15c2169d-2130-4b63-82f3-d2f13bd1a5c2)
  - @Transactional를 사용하는 트랙잭션 AOP는 프록시를 사용하고 프록시를 사용하면 메서드 내부 호출에 대해서 AOP Proxy를 적용할 수 없다.

### 트랜잭션 AOP 주의 사항 - 프록시 내부 호출2
- 프록시 방식의 AOP 한계를 해결하는 방법
  - 별도 클래스로 분리한다.
  - ??

### 트랜잭션 AOP 주의 사항 - 초기화 시점
- 우선 스프링 빈의 이벤트 라이프 사이클은 다음과 같다.
  - 스프링 컨테이너 생성 → 스프링 빈 생성 → 의존 관계 주입 → 초기화 콜백(@PostConstruct) → 사용 → 소멸전 콜백(@PreDestroy) → 스프링 종료
  - 초기화 콜백은 SpringFramework에 의해 호출된다.
- 초기화 코드(@PostConstruct)에 @Transactional을 함께 사용하면 트랙잭션이 적용되지 않는다.
  - 초기화 코드가 먼저 호출되고, 그 다음에 트랙잭션 AOP가 적용되기 때문에 초기화 코드 수행 시점에는 트랜잭션이 적용되지 않는다.
  - 해결 방안
    - ApplicationReadyEvent 이벤트 사용한다. 
### 트랜잭션 옵션 소개
- 예외 발생 시 스프링 트랙잭션의 기본 정책
  - 언체크 예외인 'RuntimeException', 'Error'와 그 하위 예외가 발생하면 롤백한다.
  - 체크 예외인 'Exception'과 그 하위 예외 들은 커밋한다.
  - rollbakFor
  - noRollbackFor
  - propagation
  - isolation
  - timeout
  - label
  - readOnly
    - 프레임워크
      - JdbcTemplate은 읽기 전용 트랜잭션 안에서 변경 기능을 실행하면 예외를 던진다.
      - JPA(하이버네이트)는 읽기 전용 트랜잭션의 경우 커밋 시점에 플러시를 호출하지 않는다. 변경 감지를 위한 스냅샷 객체도 생성하지 않는다.
    - JDBC 드라이버
      - 읽기 전용 트랜잭션에서 변경 쿼리가 발생하면 예외를 던진다.
      - 읽기, 쓰기 데이터 베이스를 구분해서 요청한다.
    - 데이터베이스
      - 데이터베이스에 따라 읽기 전용 트랜잭션의 경우 읽기만 하면 되므로, 내부에서 성능 최적화가 발생한다.

### 예외와 트랜잭션 커밋, 롤백 - 기본
- 기본적인 스프링 트랜잭션 AOP는 completing 이라고 로그에 남겨서 commit 되었는지 rollback 되었는지 구분할 수 없다.
- 다음 설정을 추가해보자.
```
logging.level.org.springframework.transaction.interceptor=TRACE
logging.level.org.springframework.jdbc.datasource.DataSourceTransactionManager=DEBUG
#JPA log
logging.level.org.springframework.orm.jpa.JpaTransactionManager=DEBUG  # <==========
logging.level.org.hibernate.resource.transaction=DEBUG

# JPA SQL
logging.level.org.hibernate.SQL=DEBUG  # <=== 하이버네이트가 생성하고 실행하는 SQL을 확인할 수 있다.
logging.level.org.hibernate.type.descriptor.sql.BasicBinder=TRACE  # <=== SQL에 바인딩되는 파라미터를 확인할 수 있다.
spring.jpa.show-sql=true  # System.out 콘솔을 통해 SQL이 출력되므로 권장하지 않는다. 이전 설정은 logger로 통해 출력되는 방식이었기에 이 설정을 켜면 로그가 중복 출력되는 것도 문제임.
```

### 예외와 트랜잭션 커밋, 롤백 - 활용

### 정리

## 섹션 10. 스프링 트랜잭션 전파1 - 기본
### 스프링 트랜잭션 전파1 - 커밋, 롤백

### 스프링 트랜잭션 전파2 - 트랜잭션 각각 두 번 사용

### 스프링 트랜잭션 전파3 - 전파 기본
- ![image](https://github.com/KwangtaekJung/inflearn-spring-db-2/assets/78452555/96cdb54e-dafe-43fe-8a1d-8e9b8fd1a08f)
- 스프링은 외부 트랜잭션과 내부 트랜잭션을 묶어서 하나의 트랜잭션으로 만들어준다.
- ![image](https://github.com/KwangtaekJung/inflearn-spring-db-2/assets/78452555/69b6a98d-6eb7-43e8-aeed-35d6b0fa0e80)
- 스프링은 이해를 돕기 위해 논리 트랜잭션과 물리 트랜잭션이라는 개념으로 나눈다.
- 원칙
  - 모든 논리 트랜잭션이 커밋되어야 물리 트랜잭션이 커밋된다.
  - 하나의 논리 트랜잭션이라도 롤백되면 물리 트랜잭션은 롤백된다.

### 스프링 트랜잭션 전파4 - 전파 예제
- 스프링은 어떻게 외부/내부 트랜잭션을 묶어서 동작하게 할까?
  - inner에서 txManager.getTransaction() 하면 outer에서 생성한 txManager를 가져오게 된다. (inner.isNewTransaction()으로 확인 가능함.)
  - 결국 txManager는 1개인 셈인데 어떻게 commit을 2번 할 수 있을까?  `==> 외부에 참여한 내부 트랜잭션에서는 commit이 발생하지 않는다.`
![image](https://github.com/KwangtaekJung/inflearn-spring-db-2/assets/78452555/1796ffae-f8bf-4cb4-bd9c-add94ead1fd8)

### 스프링 트랜잭션 전파5 - 외부 롤백

### 스프링 트랜잭션 전파6 - 내부 롤백
- Inner Transaction
  - Participating in existing transaction
  - Participating transaction failed - marking existing transaction as rollbackonly
- Outer Transaction
  - Global transaction is marked as rollback-only but transactional code requested commit
  - UnexpectedRollbackException
![image](https://github.com/KwangtaekJung/inflearn-spring-db-2/assets/78452555/40f6b848-2866-46ef-a985-6ce70de97338)


### 스프링 트랜잭션 전파7 - REQUIRES_NEW
![image](https://github.com/KwangtaekJung/inflearn-spring-db-2/assets/78452555/65d2031a-149d-4639-baba-756edaefe25b)
![image](https://github.com/KwangtaekJung/inflearn-spring-db-2/assets/78452555/7db12580-8f33-4333-b6f2-0665e06a387d)

### 스프링 트랜잭션 전파8 - 다양한 전파 옵션
- REQUIRED
- REQUIRES_NEW
- SUPPORT
  - 기존 트랜잭션 없으면, 없는 대로 진행하고 있으면 참여한다.
- NOT_SUPPORT
- MANDATORY
  - 의무 사항으로 기존 트랜잭션이 없으면 예외가 발생한다.
- NEVER
- NESTED
  - 기존 트랜잭션 없음: 새로운 트랜잭션을 생성한다.
  - 기존 트랜잭션 있음: 중첩 트랜잭션을 만든다.
    - 중첩 트랜잭션은 외부 트랜잭션의 영향을 받지만, 중첩 트랜잭션은 외부에 영향을 주지 않는다.
    - 중첩 트랜잭션이 롤백 되어도 외부 트랜잭션은 커밋할 수 있다.
    - 외부 트랜잭션이 롤백 되면 중첩 트랜잭션도 함께 롤백된다.
  - 참고
    - JDBC savepoint 기능을 사용한다. DB 드라이버에서 해당 기능을 지원하는지 확인이 필요하다.
    - 중첩 트랜잭션은 JPA에서는 사용할 수 없다

### 정리

## 섹션 11. 스프링 트랜잭션 전파2 - 활용

### 트랜잭션 전파 활용1 - 예제 프로젝트 시작

### 트랜잭션 전파 활용2 - 커밋, 롤백

### 트랜잭션 전파 활용3 - 단일 트랜잭션

### 트랜잭션 전파 활용4 - 전파 커밋

### 트랜잭션 전파 활용5 - 전파 롤백
![image](https://github.com/KwangtaekJung/inflearn-spring-db-2/assets/78452555/2d520d65-13fb-4972-a790-e1486fef539d)
- 클라이언트 A는 LogRepository로 부터 넘어온 Runtime Exception을 받게 된다.
  - MemberService도 Runtime Exception을 받으므로 물리 트랙잭션으로 롤백 요청을 하게 된다. 
  - 이미 롤백 상황이기에 LogRepository에서 마킹한 rollbackOnly 설정을 참고하지 않는다.

### 트랜잭션 전파 활용6 - 복구 REQUIRED
![image](https://github.com/KwangtaekJung/inflearn-spring-db-2/assets/78452555/7d2a6d20-d81c-4ebb-b84c-1a3c7950bb38)
- 클라이언트 A는 UnexpectedRollbackException을 받게 된다.

### 트랜잭션 전파 활용7 - 복구 REQUIRES_NEW
![image](https://github.com/KwangtaekJung/inflearn-spring-db-2/assets/78452555/ca1c9c5a-b0f2-4896-b282-0557725d6408)

### 정리

## 섹션 12. 다음으로
### 다음으로

