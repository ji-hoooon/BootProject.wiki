### 이 페이지는 본 프로젝트를 수행하면서 지켜야할 규칙과 디버깅 과정, 리팩토링 등을 작성한 페이지 입니다.

* 이름 규칙
  * 메서드명 : camelCase
  * 클래스명 : PascalCase
  * 인스턴스명 : 클래스명의 맨 앞자리만 소문자
  * DB의 테이블명 및 필드명 : snake_case 

* 사용하는 쿼리
  * 쿼리 메서드
  * JPQL
```java
@Query("select b from Board b where b.title like concat('%', :keyword, '%')")
Page <Board> findKeyword(String keyword, Pageable pageable);
```
  * Native Query
```
@Query(value = "select now()", nativeQuery=true)
String getTime();
```

* 쿼리 성능 저하 문제
  * N+1 해결
: fetch join 이용
  * 일대다 연관관계 지연 로딩
: @EntityGraph 사용