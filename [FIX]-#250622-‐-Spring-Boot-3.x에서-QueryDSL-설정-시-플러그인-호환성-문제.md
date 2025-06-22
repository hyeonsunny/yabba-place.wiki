# 목차
1. [상황](#-상황)
2. [목표](#-목표)
3. [행동](#-행동)
4. [결과](#-결과)
5. [관련 지식 정리](#-관련-지식-정리) <br>
  5-1. [Spring boot 3.x에서 QueryDSL 설정 권장 방법](#-Spring-boot-3.x에서-QueryDSL-설정-권장-방법) <br>
  5-2. [Spring Boot 2.x vs 3.x 차이점](#-Spring-boot-2.x-vs-3.x-차이점)

***

# 상황
2025.06.12 기준 [spring initializr](https://start.spring.io/)에서 공식적으로 릴리스된 최신의 안정 버전(GA, General Availability)은 3.5.0였으므로 선택됨.
<br>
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

<br>

# 목표
QueryDSL 설정 완료 후 docker-compose build, mysql connection, swagger 접속 경로 확인

<br>

# 행동
- build.gradle에서 querydsl-apt:5.0.0:jakarta 설정이 정확한지 확인
- annotationProcessor 누락 여부 확인
- IntelliJ annotation processing 활성화
- ./gradlew clean build 또는 ./gradlew compileQuerydsl 실행

**➡️ 해결되지 않음**

<br>
공식적으로 릴리스된 최신의 안정 버전이라고는 하나, 플러그인은 spring boot의 최신버전과 호환되지 않을 가능성이 있으므로 플러그인을 삭제하고 **수동 설정시도**

```xml
plugins {
 id 'java'
 id 'org.springframework.boot' version '3.5.0'
 id 'io.spring.dependency-management' version '1.1.4'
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
 annotationProcessor 'jakarta.persistence:jakarta.persistence-api'
 annotationProcessor 'jakarta.annotation:jakarta.annotation-api'

 implementation 'org.springdoc:springdoc-openapi-starter-webmvc-ui:2.5.0'

 testImplementation 'org.springframework.boot:spring-boot-starter-test'
 testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
}

def generated = 'src/main/generated'

tasks.withType(JavaCompile) {
 options.getGeneratedSourceOutputDirectory().set(file(generated))
}

sourceSets {
 main.java.srcDirs += [generated]
}

clean {
 delete file(generated)
}
```
<br>

# 결과
Spring Boot 3.5.0 에서 QueryDsl 플러그인 삭제 후 수동 설정 성공. <br>
새로운 버전을 사용하는 프로젝트라면.. 초기 설정 시 항상 호환성 문제를 확인하자.<br>
<br>

# 관련 지식 정리
## Spring boot 3.x에서 QueryDSL 설정 권장 방법

### `com.ewerk.gradle.plugins.querydsl` 플러그인 현황
현재 최신 버전은 1.0.10이고, 이 플러그인은 더 이상 활발하게 개발되지 않고 있다. 특히 Spring Boot 3.x (Jakarta EE)와의 호환성을 고려한 업데이트가 없는 상태로 확인된다.
<br>
**참고)** 
[Gradle](https://plugins.gradle.org/plugin/com.ewerk.gradle.plugins.querydsl)
[GitHub](https://github.com/ewerk/gradle-plugins/tree/master/querydsl-plugin) 
<br>

### Spring Boot에서 공식 지원하는 QueryDSL 플러그인은 없다
Spring Boot 2.x에서 플러그인을 사용했기 때문에 3.x에서 사용 가능할거라 생각할 수 있지만
3.x에서는 호환성 문제 때문에 수동 설정이 권장된다.
<br>

### Spring Boot 3.x에서 권장되는 방법
Spring Boot 버전이 3.0으로 올라가면서 QueryDSL 수동 설정이 표준<br>
**참고)** 
[DEV Community](https://dev.to/markliu2013/spring-boot-3-integrate-querydsl-with-gradle-2mfp)
[JHipster](https://www.jhipster.tech/tips/003_tip_add_querydsl_support.html)

<br>

## Spring Boot 2.x vs 3.x 차이점
### Spring Boot 2.x (javax 패키지)
```xml
plugins {
    id 'com.ewerk.gradle.plugins.querydsl' version '1.0.10'
}

dependencies {
    implementation 'com.querydsl:querydsl-jpa' // :jakarta 없음
    annotationProcessor 'com.querydsl:querydsl-apt'
}

querydsl {
    jpa = true
    querydslSourcesDir = "src/main/generated"
}
```
* javax 패키지 기반
* com.ewerk.gradle.plugins.querydsl 플러그인이 정상 작동
* `:jakarta` 분류자 불필요


### Spring Boot 3.x (jakarta 패키지)
```xml
// 플러그인 사용 시 호환성 문제 발생 가능
dependencies {
    implementation 'com.querydsl:querydsl-jpa:5.0.0:jakarta' // :jakarta 필수
    annotationProcessor 'com.querydsl:querydsl-apt:5.0.0:jakarta'
}
```
* jakarta 패키지 기반
* 기존 플러그인이 jakarta 네임스페이스를 완전히 지원하지 않음
* 수동 설정이 더 안정적

### 플러그인 vs 수동설정
- **Spring Boot 2.x**: 플러그인 사용 가능하고 문제없음
- **Spring Boot 3.x**: 플러그인보다는 수동 설정이 권장됨 (호환성 문제)

