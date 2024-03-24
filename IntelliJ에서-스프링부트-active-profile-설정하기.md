IntelliJ로 스프링부트 환경에서 개발을 진행 할 때 active profile 설정마다 다르게 할 수 있습니다.

1. IntelliJ 상단에 `Edit Configurations...`을 클릭합니다.

2. IntelliJ Community 무료버전인 경우 `Modify options`에서 `Add VM options`을 선택합니다.

3. VM options 입력 항목에 `-Dspring.profiles.active={active profile}`을 추가합니다.

4. Spring Boot를 실행합니다.


