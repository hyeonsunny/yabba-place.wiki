# 상황
2025.06.12 기준 [spring initializr](https://start.spring.io/)에서 공식적으로 릴리스된 최신의 안정 버전(GA, General Availability)은 3.5.0였으므로 선택됨. <br>
하지만 query dsl 설정 후 build 시 **QueryDSL의 annotation processor 설정이 비어**있는 에러 발생.

### 개발환경
- spring boot 3.5.0
- spring data jpa
- query dsl
- jdk 17
- mysql
- docker
- swagger

### 에러 로그
```text
❯ ./gradlew clean build                                              
> Task :compileQuerydsl FAILED

[Incubating] Problems report is available at: file:///{사용자경로}/IdeaProjects/yabba-place/build/reports/problems/problems-report.html

FAILURE: Build failed with an exception.

* What went wrong:
Execution failed for task ':compileQuerydsl'.
> Annotation processor 'com.querydsl.apt.jpa.JPAAnnotationProcessor' not found

* Try:
> Run with --stacktrace option to get the stack trace.
> Run with --info or --debug option to get more log output.
> Run with --scan to get full insights.
> Get more help at https://help.gradle.org.

Deprecated Gradle features were used in this build, making it incompatible with Gradle 9.0.

You can use '--warning-mode all' to show the individual deprecation warnings and determine if they come from your own scripts or plugins.

For more on this, please refer to https://docs.gradle.org/8.14.2/userguide/command_line_interface.html#sec:command_line_warnings in the Gradle documentation.

BUILD FAILED in 1s
4 actionable tasks: 4 executed
```

### build.gradle
```xml
plugins {
	id 'java'
	id 'org.springframework.boot' version '3.5.0'
	id 'io.spring.dependency-management' version '1.1.4'
	id 'com.ewerk.gradle.plugins.querydsl' version '1.0.10'
}

group = 'com.yabba'
version = '0.0.1-SNAPSHOT'

java {
	toolchain {
		languageVersion = JavaLanguageVersion.of(17)
	}
}

repositories {
	mavenCentral()
}


dependencies {
	implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
	implementation 'org.springframework.boot:spring-boot-starter-web'

	runtimeOnly 'com.mysql:mysql-connector-j'

	implementation 'com.querydsl:querydsl-jpa:5.0.0:jakarta'
	annotationProcessor 'com.querydsl:querydsl-apt:5.0.0:jakarta'
	annotationProcessor 'jakarta.annotation:jakarta.annotation-api'
	annotationProcessor 'jakarta.persistence:jakarta.persistence-api'

	implementation 'org.springdoc:springdoc-openapi-starter-webmvc-ui:2.5.0'

	testImplementation 'org.springframework.boot:spring-boot-starter-test'
	testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
}

querydsl {
	jpa = true
	querydslSourcesDir = "src/main/generated"
}
```

## 목표
QueryDSL 설정 완료 후 docker-compose build, mysql connection, swagger 접속 경로 확인


## 행동
- build.gradle에서 querydsl-apt:5.0.0:jakarta 설정이 정확한지 확인
- annotationProcessor 누락 여부 확인
- IntelliJ annotation processing 활성화
- ./gradlew clean build 또는 ./gradlew compileQuerydsl 실행
➡️ 해결되지 않음

공식적으로 릴리스된 최신의 안정 버전이라고는 하나, 플러그인은 spring boot의 최신버전과 호환되지 않을 가능성이 있으므로
플러그인을 삭제하고 수동 설정시도

```xml

```


## 결과