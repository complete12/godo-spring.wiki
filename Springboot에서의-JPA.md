# Springboot에서의 JPA (JPA / Hibernate / Spring Data JPA)
- JPA : 자바 어플리케이션에서 관계형 데이터베이스를 사용하는 방식을 정의한 인터페이스 (기술 명세)
- Hibernate : JPA를 구현한 구현체/라이브러리
- Spring Data JPA : Spring에서 개발자에게 제공하는 JPA 구현 모듈 (예. Repository)

참고 : https://suhwan.dev/2019/02/24/jpa-vs-hibernate-vs-spring-data-jpa/
## @Entity
- javax.persistence.Entity
- org.hibernate.annotations.Entity<br>
javax.persistence.Entity 의 속성 + 비표준 hibernate의 몇 가지 추가 속성<br>
-> 추가 기능은 hibernate의 AnnotationConfiguration을 직접 사용하거나 hibernate가 JPA 제공자 인 경우에만 작동.

## 컬럼 타입 Timestamp 이슈
- https://heowc.tistory.com/56
- https://www.popit.kr/java-8-datetime-%EC%99%80-jpahiberante-%EA%B7%B8%EB%A6%AC%EA%B3%A0-%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8/

### Lombok
#### 설치 시 주의사항 : 의존성 (dependency) 명시 + IDE 설치 필요

참고(eclipse) : https://stackoverflow.com/questions/45461777/lombok-problems-with-eclipse-oxygen/45463023
<br>
참고(intelliJ) :  https://galid1.tistory.com/531 <br>https://ilovejinwon.tistory.com/49

#### 개념

참고 : https://cheese10yun.github.io/lombok/

#### 사용방법
