# Spring Framework 7.1 마이그레이션

이 프로젝트를 Spring Framework 6.2.x에서 7.1.0으로 올리면서 확인한 설정과 해결한 문제를 기록합니다.

## 주요 버전

| 항목 | 현재 프로젝트 설정 |
| --- | --- |
| Java | 21 |
| Spring Framework | 7.1.0 |
| Tomcat | 11.0.29 |
| Jakarta Servlet API | 6.1.0 |
| MyBatis-Spring | 4.1.0 |

Tomcat 11은 Servlet 6.1을 구현하며, 프로젝트의 `jakarta.servlet-api`도 이미 6.1.0이므로 별도로 올릴 필요가 없었습니다. 이 의존성은 `provided` 범위로 선언되어 있어 실행 시 Servlet API는 Tomcat이 제공합니다.

## WebJars 버전 없는 경로를 찾지 못하는 문제

### 증상

마이그레이션 후 다음처럼 Bootstrap 버전을 생략한 WebJars URL을 찾지 못했습니다.

```text
http://localhost:8080/webjars/bootstrap/css/bootstrap.min.css
```

### 원인과 해결

Spring 7에서는 기존 `webjars-locator-core` 대신 `webjars-locator-lite`를 사용합니다. 버전 없는 URL을 실제 WebJars 리소스 경로로 찾도록 기존 locator 의존성을 다음으로 교체했고, 문제는 해결되었습니다.

```xml
<dependency>
  <groupId>org.webjars</groupId>
  <artifactId>webjars-locator-lite</artifactId>
  <version>1.1.5</version>
</dependency>
```

현재 프로젝트의 Bootstrap WebJar 버전은 `5.3.8`입니다. `ServletConfig.java`에는 `/webjars/**` 리소스 핸들러가 설정되어 있습니다. 문제가 재발하면 의존성과 리소스 핸들러 설정을 확인하고 재빌드·재배포한 뒤 위 URL을 다시 확인합니다. 원인 구분을 위해 버전을 명시한 다음 URL도 확인할 수 있습니다.

```text
http://localhost:8080/webjars/bootstrap/5.3.8/css/bootstrap.min.css
```

버전 명시 URL은 정상이고 버전 없는 URL만 실패한다면 locator 설정을 우선 확인합니다. 반대로 둘 다 실패하면 리소스 핸들러, WebJar 의존성, 배포 상태 등도 확인해야 합니다.

## 참고 자료

- [Spring Framework WebJars locator 관련 이슈](https://github.com/spring-projects/spring-framework/issues/27619)
- [Tomcat 11 마이그레이션 가이드](https://tomcat.apache.org/migration-11.0.html)