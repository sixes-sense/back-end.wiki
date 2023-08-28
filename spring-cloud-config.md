# Spring Cloud Config
## 개념
Spring Cloud Config는 마이크로서비스 아키텍처에서 중앙 집중식 외부 설정 관리를 지원하는 솔루션입니다. <br>
설정 정보는 하나의 중앙 서버에 저장되고, 모든 클라이언트 애플리케이션은 이 중앙 서버를 통해 해당 설정을 로드합니다. <br>
이렇게 하면 애플리케이션의 환경별 설정 정보를 쉽게 관리하고 변경할 수 있습니다. <br>

Spring Cloud Config는 클라우드 네이티브 애플리케이션의 설정 관리 문제를 효과적으로 해결해주며, 쉽게 확장 및 유지 관리할 수 있는 방법을 제공합니다.

## 주요기능
- Centralized Configuration
모든 애플리케이션과 서비스의 설정을 한 곳에서 중앙 집중적으로 관리할 수 있습니다.
- Version Control
설정을 Git, SVN과 같은 버전 관리 시스템에 저장함으로써 변경 이력을 추적할 수 있습니다. 이는 롤백, 감사 및 비교 등을 용이하게 합니다.
Dynamic Updates: Spring Cloud Config Server는 설정이 변경될 경우 이를 자동으로 감지하고, 연결된 클라이언트에게 알릴 수 있습니다. 이를 통해 서비스를 재시작하거나 재배포 없이도 설정을 적용할 수 있습니다.
- Secure Data Management
민감한 정보나 시크릿을 안전하게 저장하고 액세스 할 수 있습니다. HashiCorp Vault와의 통합이나 Spring Cloud Config의 암호화/복호화 기능을 통해 이를 구현할 수 있습니다.
- Profile-specific Configuration
서비스가 여러 환경 (개발, 테스트, 스테이징, 프로덕션 등)에서 동작하는 경우, 각 환경에 맞는 프로필을 통해 설정을 다르게 적용할 수 있습니다.
- Multiple Format Support
설정 데이터는 여러 포맷(YAML, Properties 등)을 지원하므로 다양한 설정 형태에 적용할 수 있습니다.
- Client Libraries
Spring Cloud Config Client 라이브러리는 자바, 스프링 부트와 함께 쉽게 사용할 수 있으며, 다른 언어나 프레임워크에서도 HTTP API를 통해 쉽게 접근할 수 있습니다.


## Server

## Client
### build.gradle
```implementation 'org.springframework.cloud:spring-cloud-starter-config'``` <br>
이 부분이 추가가 안되면 **Cannnot load driver class: ${example.example}** 에러가 나옴
