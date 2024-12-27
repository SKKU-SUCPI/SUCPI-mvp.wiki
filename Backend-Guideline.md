# 버전 및 환경

### 프로그래밍 언어
* Java 17
### 프레임워크
* Spring Boot 3.3.2
### 빌드 도구
* Gradle 8.8
### 환경
* 운영체제: Windows / macOS / Ubuntu
### 구조
* backend / sucpi
```
backend/sucpi
├── .gradle
├── build
├── gradle
│   └── wrapper
├── src
│   └── main
│       └── java/com/...
│           ├── controller
│           ├── dto
│           ├── entity
│           ├── repository
│           ├── service
│           ├── ApiResponse.java
│           ├── CorsConfig.java
│           ├── SucpiApplication.java
│           ├── test_dummyStudent.txt
│           └── test_dummyWeight.txt
├── resources
├── test
├── .gitignore
├── build.gradle
├── Dockerfile
├── gradlew
├── gradlew.bat
└── settings.gradle
 ```
   * controller
```
    ├── src
    │   └── main
    │       └── java/com/skku/sucpi
    │           ├── controller
    │           │   ├── CQStudentController.java
    │           │   ├── CQWeightController.java
    │           │   ├── DummyDataController.java
    │           │   ├── LeaderboardController.java
    │           │   ├── LQStudentController.java
    │           │   ├── LQWeightController.java
    │           │   ├── LRCContentController.java
    │           │   ├── LRCRatioController.java
    │           │   ├── RQStudentController.java
    │           │   ├── RQWeightController.java
    │           │   ├── StatisticsController.java
    │           │   ├── StudentController.java
    │           │   ├── StudentProfileController.java
    │           │   └── WeightController.java
    │           ├── dto
    │           ├── entity
    │           ├── repository
    |           └── service
```
   * dto
```
    ├── src
    │   └── main
    │       └── java/com/skku/sucpi
    │           ├── controller
    │           ├── dto
    │           │   ├── LRCRatioDTO.java
    │           │   ├── StatisticsDTO.java
    │           │   ├── StudentDTO.java
    │           │   ├── StudentLeaderboardDTO.java
    │           │   ├── StudentProfileDTO.java
    │           │   ├── StudentTestResultDTO.java
    │           │   ├── WeightDTO.java
    │           │   └── WeightTestResultDTO.java
    │           ├── entity
    │           ├── repository
    |           └── service
```
   * entity
```
    ├── src
    │   └── main
    │       └── java/com/skku/sucpi
    │           ├── controller
    │           ├── dto
    │           ├── entity
    │           │   ├── CQStudent.java
    │           │   ├── CQWeight.java
    │           │   ├── LQStudent.java
    │           │   ├── LQWeight.java
    │           │   ├── LRCContent.java
    │           │   ├── LRCRatio.java
    │           │   ├── RQStudent.java
    │           │   ├── RQWeight.java
    │           │   ├── Statistics.java
    │           │   └── Student.java
    │           │── repository
    |           └── service
```
   * repository
```
    ├── src
    │   └── main
    │       └── java/com/skku/sucpi
    │           ├── controller
    │           ├── dto
    │           ├── entity
    │           ├── repository
    │           │   ├── CQStudentRepository.java
    │           │   ├── CQWeightRepository.java
    │           │   ├── LQStudentRepository.java
    │           │   ├── LQWeightRepository.java
    │           │   ├── LRCContentRepository.java
    │           │   ├── LRCRatioRepository.java
    │           │   ├── StatisticsRepository.java
    │           │   └── StudentRepository.java
    |           └── service
```
   * service
```
    ├── src
    │   └── main
    │       └── java/com/skku/sucpi
    │           ├── controller
    │           ├── dto
    │           ├── entity
    │           ├── repository
    │           └── service
    │               ├── CQStudentService.java
    │               ├── CQWeightService.java
    │               ├── LQStudentService.java
    │               ├── LQWeightService.java
    │               ├── LRCContentService.java
    │               ├── LRCRatioService.java
    │               ├── RQStudentService.java
    │               ├── RQWeightService.java
    │               ├── StatisticsService.java
    │               ├── StudentProfileService.java
    │               ├── StudentService.java
    │               ├── WeightService.java
    │               └── WeightTestService.java
```

<br>
<br>


# 빌드 및 실행 방법

### 프로젝트 복제
<pre><code>git clone https://github.com/SKKU-SUCPI/SUCPI-mvp.git
cd SUCPI-mvp
</code></pre>
### 의존성 설치
<pre><code>./gradlew build
</code></pre>
### 애플리케이션 실행
<pre><code>./gradlew bootRun
</code></pre>
### 개발 서버 실행
//추후 추가 예정

<br>
<br>


# 기능 (API)

// 권한 부여 받은 후, Confluence 문서 확인

Link: [API 명세서][APILINK]

[APILINK]: https://skkusucpi.atlassian.net/wiki/spaces/~62581ff2a87271006921cf29/pages/17694840/API+-