# Exercise 2 — Enable Actuator + Prometheus (Gradle)

## Việc cần làm

### 1. `build.gradle` — thêm 2 dependency
```groovy
implementation 'org.springframework.boot:spring-boot-starter-actuator'
runtimeOnly 'io.micrometer:micrometer-registry-prometheus'