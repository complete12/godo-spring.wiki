## 이슈
@SpringBootApplication 사용하는 메인 클래스 Run 결과
<br>
`cannot access org.springframework.core.env.environmentcapable` 에러와 함께
<br>
```
public static void main(String[] args) {
		SpringApplication.run(ToyprojectApplication.class, args);
	}
```
SpringApplication에서 ToyprojectApplication.class를 실행할 수 없는 상황.

## 개발 환경
- Mac OS (모하비) : eclipse STS -> IntelliJ Community Edition
- Winows (10) : eclipse STS

-> 윈도우즈 환경에서 sts 툴을 사용하여 초기 프로젝트 생성 및 셋팅 후, 맥에서 gradle 프로젝트 import 위해 Git 업로드
<br>
-> .gitignore 는 따로 설정 없이, git 에서 기본 제공해주는 포맷으로 설정하여 git 업로드 후 맥 sts에서 import
<br>
-> bild 새로 할때마다 변경점 생겨, .gitignore 파일 수정 : .classpath, *.class 제외하도록 설정<br>
-> spring boot 버전 변경 (2.2.2.BUILD-SNAPSHOT -> 2.2.1.RELEASE)하여 작업 후 git commit/push
<br>
-> 맥에서 sts->intelliJ 툴로 개발환경 바꾸며, git에 올린 소스 파일 pull 하여 개발
<br>
-> **Compile Failed 에러 발생 (위에 기재한 오류 메시지)**

## 이슈 트래킹
- 스프링부트 라이브러리와 코어 간 버전 불일치 : https://stackoverflow.com/questions/53620406/could-not-find-main-class-spring-boot-application

=> .m2 디렉토리 삭제 (미해결)
- 라이브러리 중 하위 버전을 쓰는 경우 conflict : https://knight76.tistory.com/entry/Spring-NoClassDefFoundError-EnvironmentCapable-%EC%B2%98%EB%A6%AC

=> spring initializer 이용 및 `gradle --refresh-dependencies` 명령어, ./gradle/cache 디렉토리 삭제 등으로 싱크 시도 (미해결)
- gradle 프로젝트 import 시 환경 설정 초기화 :  https://jojoldu.tistory.com/364
=> intellij에서, **.idea 디렉토리 삭제 후 설정 초기화하여 재설정 (해결)**

## 교훈
- 로컬 작업 시 개발 툴을 빈번하게 바꾸지 말자
- .gitignore 파일을 상세하게 작성하자
- 개발 환경 구축 시 구축한 환경은 내가 잘 파악하도록 하자 (추후 개발 환경 바뀔 때 삽질 방지)