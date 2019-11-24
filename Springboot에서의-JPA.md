# Springboot에서의 JPA (JPA / Hibernate / Spring Data JPA)
- JPA : 자바 어플리케이션에서 관계형 데이터베이스를 사용하는 방식을 정의한 인터페이스 (기술 명세)
- Hibernate : JPA를 구현한 구현체/라이브러리
- Spring Data JPA : Spring에서 개발자에게 제공하는 JPA 구현 모듈 (예. Repository)

참고 : https://suhwan.dev/2019/02/24/jpa-vs-hibernate-vs-spring-data-jpa/
## @Entity 등 동일한 어노테이션
- javax.persistence.Entity
- org.hibernate.annotations.Entity<br>
javax.persistence.Entity 의 속성 + 비표준 hibernate의 몇 가지 추가 속성<br>
-> 추가 기능은 hibernate의 AnnotationConfiguration을 직접 사용하거나 hibernate가 JPA 제공자 인 경우에만 작동.