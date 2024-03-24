### 1. OpenJdk 다운받기
```bash
docker pull openjdk:17
```

### 2. Docker로 Spring 서버 실행하기
```bash
docker run -it --rm --name metlife-server -v $(pwd)/build/libs:/home/metlife-server -p 8080:80 openjdk:17 bash -c " java -jar -Dspring.profiles.active=prod home/metlife-server/core-0.0.1-SNAPSHOT.jar"
```
### 3. Dockerfile로 빌드하기
`Dockerfile`이 있는 폴더에서 다음 명령어를 실행하여 DokerImage를 만듭니다.
```bash
docker build --tag metlife-server .
```

### 4. Docker MySQL 실행하기
MySQL Docker 이미지 다운로드 받기
```bash
docker pull mysql:8
```

MySQL Docker 컨테이터 생성 및 실행하기
```bash
docker run --name metlife-mysql -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=metlife -d -p 3306:3306 mysql:8 --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci
```
MySQL Docker 컨테이너 접속하기
```bash
docker exec -it metlife-mysql bash  

bash-4.4# mysql -u root -p
Enter password: root 

Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 9
Server version: 8.0.33 MySQL Community Server - GPL

Copyright (c) 2000, 2023, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| metlife <---       |
| mysql              |
| performance_schema |
| sys                |
+--------------------+

```
